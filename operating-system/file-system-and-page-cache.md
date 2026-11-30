# 文件系统与页缓存：VFS、inode、journal 与 fsync

> 一句话概括：文件系统把「一块块扇区」包装成「有名字、有权限、可随机读写、崩溃后还能自洽」的树，而真正决定程序行为的是三件事——
> **fd 指向的是打开文件描述而不是文件名，页缓存决定了 `write()` 返回时数据在哪，journal + `fsync` 决定了掉电后数据还在不在**；
> 把这三层分清，才能回答「为什么 `write` 成功了还会丢」「为什么 `df` 和 `du` 对不上」「为什么容器里写文件特别慢」。

预计阅读时间：大约 95 分钟

所属主题：[操作系统常见面试题总结](summary.md)

本文以 **Linux 6.12 LTS**、**ext4/XFS**、**glibc 2.39+**、**POSIX.1-2024** 为版本基线；源码锚点统一写成 `路径#函数`，并标注与旧内核的差异；文中出现的 `path:line` 行号仅对应 Linux v6.12 快照，跨版本请按函数名检索。硬件层（NAND、FTL、写放大、PLP、IOPS 与队列深度）见 [总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md)，本文链接而不复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1、5.1~5.3、6.1~6.3、9.1 | fd 是什么、`write` 之后数据在哪、硬链接与软链接、磁盘满了怎么查 |
| 中级（1~3 年） | 全部，重点 1.3~1.4、2.4~2.6、4.2~4.7、5.4~5.7、9 | 共享偏移、dcache、journal 三种模式、`fsync` 保证什么、回写参数 |
| 高级（3 年+） | 2.5、3.1~3.3、4.3、5.4~5.8、7、10 | address_space、jbd2 提交与 checkpoint、writeback 限流、Direct IO 取舍 |
| 选型 / 架构 | 3.5、4.5~4.7、7.2~7.5、8、10 | ext4/XFS/Btrfs 选型、RAID 与挂载选项、容器存储、持久化决策 |

目录：

1. 文件抽象：fd 只是索引
2. VFS：四个对象与路径解析
3. 磁盘布局：ext4、XFS、Btrfs 与选型
4. 一致性：journal、barrier 与 fsync
5. 页缓存：读、写、回写与 mmap
6. 文件类型、链接与权限
7. 存储栈：bio、blk-mq、调度器与 RAID
8. 容器与文件系统：overlayfs 与 volume
9. 排查手册：df/du、inode、只读挂载与 IO 卡顿
10. 工程判断：Direct IO、fsync 与写放大
11. 高频追问集

---

## 1. 文件抽象：fd 只是索引

### 1.1 「一切皆文件」抽象了什么，没抽象什么

**结论**：Unix 的文件抽象只统一了五个动作：`open` 拿句柄、`read`/`write` 搬字节、`lseek` 定位、`close` 释放、`ioctl` 逃生舱。它统一的是「字节流 + 名字 + 权限」，**没有**统一语义：socket 不能 `lseek`（`ESPIPE`），目录不能 `write`（`EISDIR`），终端有行缓冲，设备有寄存器副作用。

| 对象 | 是否有名字 | 可 seek | `read`/`write` 语义 | 实现 |
| --- | --- | --- | --- | --- |
| 普通文件 | 有（目录项） | 是 | 字节流，可稀疏 | inode + page cache |
| 目录 | 有 | 有限 | `read` 返回 `dirent`，`write` 不允许 | 目录数据块 / htree |
| 块设备 | 有（`/dev`） | 是 | 按块读写 | `def_blk_fops` |
| 字符设备 | 有（`/dev`） | 通常否 | 驱动自定义 | `file_operations` |
| FIFO / socket | 有 / 无 | 否 | 流或报文 | pipe buffer / 协议栈 |
| 符号链接 | 有 | — | 解析时跟随 | `i_link` 快速符号链接 |

**边界**：这套抽象让 `cat`、`tee`、`splice`、`sendfile` 能通用，但语义差异被推迟到运行时，只能靠 `fstat` 的 `S_IFMT` 判断。`io_uring` 按操作类型分派，本质是承认「统一接口 + 差异化语义」。**追问**：数据库为什么不用「一切皆文件」？因为 `read/write` 的隐式页缓存与预读恰好是它想绕开的，所以有了 `O_DIRECT` 和自管 buffer pool。

### 1.2 三层结构：fd 表 → file → inode

**结论**：一个 `open()` 在内核里产生**两个**对象，被**三张表**串起来：

| 层 | 结构 | 作用域 | 关键字段 | 生命周期 |
| --- | --- | --- | --- | --- |
| ① fd 表 | `struct files_struct`/`struct fdtable`（`include/linux/fdtable.h`） | 每进程 | `fd[]`、`open_fds` 位图、`close_on_exec` | `fork` 复制（`dup_fd`），`exec` 按 `O_CLOEXEC` 关闭 |
| ② 打开文件描述 | `struct file`（`include/linux/fs.h:1032`） | 全局，可共享 | `f_count`、`f_pos`、`f_flags`、`f_op`、`f_path`、`f_inode`、`f_mapping` | `f_count` 归零才释放 |
| ③ inode | `struct inode`（`fs.h:632`） | 全局，按「文件系统 + inode 号」唯一 | `i_ino`、`i_mode`、`i_nlink`、`i_size`、`i_op`、`i_fop`、`i_mapping` | `i_count==0 && i_nlink==0` 才回收 |

```c
struct file {                        /* include/linux/fs.h:1032 */
	atomic_long_t  f_count;          /* fd、fork、fdget 都加一 */
	fmode_t        f_mode;           /* FMODE_READ / FMODE_WRITE / FMODE_ATOMIC_POS */
	const struct file_operations *f_op;
	struct address_space *f_mapping; /* 指向 inode 的页缓存 */
	struct inode  *f_inode;
	unsigned int   f_flags;          /* O_APPEND / O_NONBLOCK / O_DIRECT ... */
	struct path    f_path;           /* {vfsmount, dentry}：这个名字从哪来 */
	struct mutex   f_pos_lock;       /* 多线程共享 fd 时保护 f_pos */
	loff_t         f_pos;            /* 读写位置：属于 file，不属于 fd */
	struct file_ra_state f_ra;       /* 每个打开文件的预读窗口 */
};
```

三个推论：**`f_pos` 在 `file` 上**，所以 `fork`/`dup` 共享偏移，两次独立 `open` 不共享；**`f_op` 在 `file` 上**，同一 inode 可被不同方式打开；**页缓存挂在 `inode->i_mapping` 上**，`close` 不丢缓存，`unlink` 也不立刻释放数据。打开路径是 `fs/open.c#do_dentry_open`（907 行）→ `vfs_open`（1083 行）。

### 1.3 fork/dup 共享偏移：一个可复现的实验

**结论**：`fork` 复制的是 **fd 表**（`fs/file.c#dup_fd`），不是 `struct file`；子进程的表项指向**同一个** `file`，因此共享 `f_pos`、`f_flags`、`f_count`。

```c
/* share_offset.c: 验证 fork 之后偏移共享 */
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/wait.h>
int main(void) {
	int fd = open("/tmp/offset-demo.txt", O_RDWR | O_CREAT | O_TRUNC, 0644);
	char b[4] = {0};
	write(fd, "0123456789", 10);          /* f_pos 前进到 10 */
	if (fork() == 0) {                    /* fd 表复制，file 共享 */
		lseek(fd, 0, SEEK_SET);           /* 把共享 f_pos 拨回 0 */
		read(fd, b, 3);                   /* 读到 "012"，共享 f_pos 变 3 */
		_exit(0);
	}
	wait(NULL);
	read(fd, b, 3);                        /* 父进程没 lseek，却从 3 开始读 */
	printf("%s\n", b);                     /* "345" 证明共享；"012" 说明独立 */
	close(fd);
	return 0;
}
```

子进程必须 `lseek(0)` 才能从 0 开始读（否则 `f_pos` 已是 10，读到 EOF）；**父进程故意不 `lseek`**，仍能从第 3 字节读到，就证明了共享——`strace -f -e trace=read,lseek` 会看到子进程一次 `lseek(3,0,SEEK_SET)`、`read(3,"012",3)`，父进程没有 `lseek` 却 `read(3,"345",3)`。

`dup` 同理：新 fd 号、同一个 `file`，`close` 原 fd 后新 fd 仍可用。`O_APPEND` 的特殊性在于内核在每次写前把 `f_pos` 设为 `i_size`，并在 inode 锁内完成「定位 + 写」，所以多个进程追加同一文件时单次 `write` 不会互相覆盖；跨多次 `write` 仍会交错。**边界**：共享 `file` 也共享 `f_flags`——一个线程设 `O_NONBLOCK`，所有共享者都受影响；`pread`/`pwrite` 不碰 `f_pos`，与 `read`/`write` 混用是常见 bug 源。

### 1.4 fd 泄漏与 ulimit：三层上限

**结论**：fd 泄漏表现为打开数持续上涨，最终 `EMFILE`/`ENFILE`，但上限有三层，要分清撞的是哪一层：

| 层 | 限制 | 默认值（典型） | 调整 | 超限错误 |
| --- | --- | --- | --- | --- |
| 每进程 fd 数 | `RLIMIT_NOFILE` | 软 1024，硬 1048576 | `ulimit -n`、`prlimit`、`limits.conf` | `EMFILE` |
| 每进程 fd 表容量 | 内核 `nr_open` | 1048576 | `/proc/sys/fs/nr_open` | `EMFILE`/`EINVAL` |
| 全系统文件数 | `fs.file-max` | 随内存自动计算 | `/proc/sys/fs/file-max` | `ENFILE` |

内核侧从 `files_struct` 内嵌的 64 项（`NR_OPEN_DEFAULT`）开始，超过就 `expand_fdtable()`（`fs/file.c:165`）分配更大的表；`alloc_fd()`（485 行）在 `open_fds` 位图找空位，`fd_install()`（588 行）写入表项，两者之间的窗口由 fdtable 的 RCU 保护。

```bash
ls /proc/<pid>/fd | wc -l
lsof -p <pid> | awk '{print $5}' | sort | uniq -c | sort -rn | head
cat /proc/<pid>/limits | grep "open files"
```

**边界**：`close()` 在多线程下不是立即释放——另一线程阻塞在 `read` 时，表项移除但 `file` 仍被引用；Linux 的 `close` 对 `EINTR` 不重试（POSIX 未定义），重试可能关掉别人刚复用的 fd。正确做法是全程 `O_CLOEXEC`。

---

## 2. VFS：四个对象与路径解析

### 2.1 四个对象与四张操作表

**结论**：VFS 不是「一个通用文件系统」，而是把「名字 → inode → 数据」翻译成具体文件系统回调的适配层。所有实现（ext4、XFS、NFS、proc、overlayfs）都填同样的表。

```mermaid
flowchart TB
    subgraph P["进程"]
        FD["fd 表<br/>fd 0..n → struct file *"]
    end
    FD --> F1["struct file<br/>f_pos / f_flags / f_op / f_count"]
    FD --> F2["struct file（另一进程/另一 fd）"]
    F2 -.->|"dup / fork 共享"| F1
    F1 --> D["struct dentry<br/>d_name / d_parent / d_inode"]
    F1 --> AS["struct address_space<br/>i_pages (XArray) / a_ops"]
    D --> I["struct inode<br/>i_ino / i_mode / i_nlink / i_size"]
    AS --> PC["page cache folio<br/>按 page index 索引"]
    I --> SB["struct super_block<br/>s_op / s_root / s_blocksize"]
    I -.->|"i_sb"| SB
    SB --> BDEV["块设备 / 远端存储 / 内存"]
```

| 对象 | 定义 | 操作表 | 职责 |
| --- | --- | --- | --- |
| `super_block` | `fs.h:1253` | `super_operations`（2216） | 一个已挂载文件系统实例：块大小、根 dentry、`statfs`、`sync_fs` |
| `inode` | `fs.h:632` | `inode_operations`（2127） | 一个文件/目录的元数据，及「按名字找子项」「创建/删除」 |
| `dentry` | `dcache.h:82` | `dentry_operations`（138） | 「名字 → inode」缓存项，构成目录树 |
| `file` | `fs.h:1032` | `file_operations`（2062） | 一次「打开」：`read_iter`/`write_iter`/`mmap`/`fsync`/`ioctl` |
| `address_space` | `fs.h:465` | `address_space_operations`（397） | 一个 inode 的页缓存视图：`read_folio`/`writepages` |

`address_space` 的关键字段：`host`、`i_pages`（XArray，key 是 **page index = 偏移 >> PAGE_SHIFT**）、`nrpages`、`a_ops`、`i_mmap`（映射该文件的 VMA 区间树）。**页缓存按 inode 而不是按文件组织**，这是 folio 化的基础。

### 2.2 superblock、mount 与命名空间

**结论**：`mount()` 做三件事：找到或创建 `super_block`（同一设备重复挂载可共享）、把新文件系统的根 dentry 挂到挂载点的 dentry 上（`vfsmount` 记录 `mnt_mountpoint`/`mnt_root`/`mnt_parent`）、把 `vfsmount` 挂进当前 mount namespace 的挂载树。

| 概念 | 机制 | 说明 |
| --- | --- | --- |
| 挂载树 | `struct mount`（`fs/mount.h`） | 每个挂载点是一棵树节点，`mnt_parent` 指向父挂载 |
| 命名空间 | `struct mnt_namespace` | 每进程看到独立挂载视图，容器隔离的基础 |
| 共享挂载 | `MS_SHARED`/`MS_SLAVE`/`MS_PRIVATE` | 挂载事件是否传播到 peer group |
| bind / idmapped | `MS_BIND`、`mount_setattr(MOUNT_ATTR_IDMAP)`（5.12+） | 不复制数据；后者按 UID/GID 映射视图，rootless 容器关键 |
| 新挂载 API | `fsopen`/`fsconfig`/`fsmount`（5.2+） | 替代字符串解析，overlayfs 多 lowerdir 靠它 |

**边界**：`super_block` 是「文件系统实例」不是「设备」，同一设备可挂多次（bind/不同命名空间），同一 `super_block` 也可有多个 `vfsmount`。卸载失败常见原因是还有进程的 cwd 或打开文件指向它；`umount -l` 只是从命名空间摘掉，等引用归零才真正释放。

### 2.3 inode：磁盘 inode 与内存 inode 不是一回事

**结论**：磁盘 inode 是固定大小的元数据块（ext4 默认 256B），存权限、大小、时间戳、块映射；内存 `struct inode` 是它的超集，多了 `i_count`（引用）、`i_state`（脏/回写/待释放）、`i_mapping`（页缓存）、`i_op`/`i_fop`、锁。

| 字段 | 磁盘 | 内存 | 作用 |
| --- | --- | --- | --- |
| `i_ino` | 有 | 有 | inode 号，**仅在单个文件系统内唯一** |
| `i_nlink` | 有 | 有 | 硬链接计数；0 表示「已删除但可能仍被打开」 |
| `i_size` / `i_blocks` | 有 | 有 | 逻辑大小 / 512B 块计数（`st_blocks`，`du` 的来源） |
| `i_count` | 无 | 有 | 内存引用：dentry、打开文件、正在回写 |
| `i_state` | 无 | 有 | `I_DIRTY_SYNC`/`I_DIRTY_DATASYNC`/`I_DIRTY_PAGES` |
| `i_mapping` | 无 | 有 | 指向 `address_space`，页缓存挂在这里 |

`(st_dev, st_ino)` 才是全局标识，所以 `find -inum`、`debugfs`、NFS `filehandle` 都带设备号。**边界**：ext4 的 inode 数在 `mkfs` 时固定（`-i bytes-per-inode` 默认 16384，`-N` 直接指定），小文件多会先耗尽 inode；XFS 动态分配，`df -i` 显示已分配/动态上限。ext4 的 `orphan_file`（5.15+）把待清理 inode 从全局链表改成 per-fs 文件，降低高并发删除的锁争用。

### 2.4 dentry 与 dcache：名字的缓存

**结论**：`dentry` 是「(父目录, 名字) → inode」的缓存项，有**正**（有 inode）、**负**（确认不存在，加速 `ENOENT`）、**未哈希/释放中**三种状态。dcache 用哈希表 + LRU 管理，命中时可以**不拿锁**（RCU walk），这是路径解析快的原因。

| 字段 | 作用 |
| --- | --- |
| `d_name` | `{hash, len, name}`，名字存在 dentry 尾部 |
| `d_parent` / `d_inode` | 父 dentry；负 dentry 的 `d_inode` 为 NULL |
| `d_lockref` | 引用计数 + 自旋锁（`lockref` 用 64 位原子打包） |
| `d_seq` | 序号，RCU 读者用它检测「读的过程中被改名/删除」 |
| `d_op` | 文件系统的 `d_hash`/`d_compare`/`d_delete`/`d_revalidate` |

`lookup_fast()`（`fs/namei.c:1656`）在允许时调 `__d_lookup_rcu()` 无锁查找并检查 `d_seq`；命中就 `step_into()`，不命中回退 `lookup_slow()` 拿引用、走 `i_op->lookup()`。回退成本是「重新加锁 + 重新验证」，所以**热路径 dcache 命中率决定 `open` 延迟**（命中 ~1µs，未命中要读目录块，几十 µs 到 ms）。**边界**：负 dentry 会缓存「不存在」，新建文件要 `d_instantiate`/`d_add` 覆盖；NFS 需要 `d_revalidate` 每次回源，否则看到过期缓存；dcache 是可回收 slab，「dcache 很大」不是泄漏。

### 2.5 路径解析：从字符串到 `struct file`

**结论**：`open("/a/b/c")` 是**逐分量**解析的：`link_path_walk()` 按 `/` 切分，每个分量先查 dcache（`lookup_fast`），再决定是否跟符号链接、跨挂载点；最后一个分量交给 `path_openat()`，由具体文件系统的 `i_op->lookup`/`->atomic_open` 创建或打开。

四步：`link_path_walk` 逐分量 → `lookup_fast`（`__d_lookup_rcu`，dcache 无锁）→ 未命中回退 `lookup_slow`（`i_op->lookup`，`d_alloc_parallel` 插入 dcache）→ 最后一段 `path_openat` → `vfs_open`。

四个易错点：**符号链接的最后一段**在 `open` 时跟随、在 `unlink` 时不跟随（`O_NOFOLLOW` 只对最后一段生效）；**`..` 在挂载点处会跨回父挂载**，是 `chroot` 逃逸的经典来源；**长路径成本是 O(分量数)**，`openat2(RESOLVE_BENEATH)`（5.6+）在内核做「不许逃出目录」检查；**`AT_EMPTY_PATH` + `linkat`** 可给 `O_TMPFILE` 匿名文件命名，实现无临时文件名的原子发布。

### 2.6 page cache 挂在 address_space 上

**结论**：每个 inode 有一个 `address_space`（`inode->i_mapping`），页缓存挂在这里；`file->f_mapping` 通常等于它。所以**页缓存的生命周期跟随 inode，不跟随 fd**：`close` 不丢缓存，`unlink` 后只要还有进程打开，缓存和 inode 都还在。

这解释了三件事：同一文件被两个进程打开，第二次读命中第一次的缓存（全局共享）；`write` 后立刻 `read` 能读到，因为都走同一个 `address_space`；`drop_caches` 能释放内存但不影响文件内容，因为缓存只是副本。**边界**：`O_DIRECT` 绕过页缓存（但仍可能 `invalidate_mapping_pages` 保证一致性），「DIO 写 + buffered 读」混用时读可能看到旧页；内核的 `i_dio_count`/`I_DIO_WILL_VERIFY` 只是尽力兜底。还有三个常见误解：

**fd 不是文件**（只是每进程表的下标，`file` 才是打开实例，`close` 一个 fd 不影响 `dup` 出来的另一个）；**`unlink` 不删数据**（只减 `i_nlink`，最后一个引用消失前数据仍在，所以 `df` 满但 `du` 小）；**VFS 不保证一致性**（只保证接口一致，一致性由具体文件系统 + journal 决定，换 NFS/FAT 后 `fsync` 语义会变弱）。

---

## 3. 磁盘布局：ext4、XFS、Btrfs 与选型

### 3.1 ext4：块组、extent、htree 与延迟分配

**结论**：ext4 把磁盘切成**块组**（每组自带块位图、inode 位图、inode 表），让元数据与数据局部化；文件数据用 **extent（连续块区间）** 而非块指针列表；大目录用 **htree（B 树哈希索引）**；写入用**延迟分配（delalloc）** 把分配推迟到回写，以便一次分配一大段连续块。

| 机制 | 实现 | 作用 | 边界 |
| --- | --- | --- | --- |
| 块组 | `struct ext4_group_desc` | 元数据/数据局部化，减少寻道 | 组多时 GDT 变大（`meta_bg`） |
| 多块分配 | `ext4_mb_new_blocks()`（`fs/ext4/mballoc.c:6136`） | buddy + 预分配，减少碎片 | 碎片严重时预分配失效 |
| extent | `ext4_ext_map_blocks()`（`fs/ext4/extents.c:4188`） | 一个 extent 最多 32768 块（128MB @4K） | 树深了要读索引块 |
| 延迟分配 | `ext4_da_write_begin/end()`（`fs/ext4/inode.c:2898`/`3048`） | 回写时才分配，便于连续布局 | 崩溃可能丢最近写；`nodelalloc` 可关 |
| htree | `ext4_dx_find_entry()`（`fs/ext4/namei.c:1735`） | 大目录 O(log n) 查找 | 小目录仍线性扫描 |
| 校验和 | `metadata_csum`（默认） | 检测元数据损坏 | 老内核不兼容 |

开启 extent 后 inode 的 `i_block[15]` 是 `ext4_extent_header` + 最多 4 个 `ext4_extent`（每个 12B：`ee_block`、`ee_len`、`ee_start_hi/lo`），超过 4 个就分配索引块，树高最多 5 层。**实践**：`filefrag -v file` 看 extent 与碎片；`dumpe2fs -h /dev/sdX` 看特性；`debugfs -R "stat <ino>" /dev/sdX` 看 inode（**离线/只读**）。

### 3.2 XFS：分配组、B+ 树与延迟日志

**结论**：XFS 为**大文件、大目录、高并发**设计：磁盘切成**分配组（AG）**，每个 AG 有自己的空闲空间 B+ 树、inode B+ 树和元数据，多个 AG 可并行分配；extent 用 B+ 树管理；日志用**延迟日志（CIL）** 把多条修改攒成一次日志写。

| 机制 | 实现 | 与 ext4 的差异 |
| --- | --- | --- |
| 分配组 AG | `xfs_agf`/`xfs_agi`，每 AG 独立锁 | ext4 是全局块组 + 分配器，XFS 并行度更高 |
| 空闲空间 | `bnobt`（按块号）+ `cntbt`（按长度） | ext4 用位图 + buddy |
| inode 分配 | `inobt`/`finobt` B+ 树，动态 | ext4 inode 数固定 |
| extent 映射 | `xfs_bmapi_write()`（`fs/xfs/libxfs/xfs_bmap.c:4386`） | inode 内联 extent 数随 inode 大小变 |
| 延迟日志 | `xlog_cil_commit()`（`fs/xfs/xfs_log_cil.c:1740`） | jbd2 是「事务 + 提交记录」，CIL 合并成大 log vector |
| 扩缩容 | 只能扩（`xfs_growfs`） | ext4 可离线缩小 |

延迟日志的价值：高并发小写时，jbd2 的「每事务一次提交 + 一次 flush」是瓶颈，CIL 把多条日志项攒进内存、一次写成连续 log vector，减少日志写次数和 `fsync` 等待；代价是回放要按 CIL 顺序重建、内存占用更高。**实践**：`xfs_info /mnt` 看 AG 数与块大小；`xfs_db -r -c "frag" /dev/sdX` 看碎片。删除大量小文件后 `df` 不降**不能**用「空间留在 AG 里等分配器复用」解释——删除会释放 extent，空闲计数随事务提交更新，`df` 应当恢复；持续不降要查可验证的原因：文件仍被打开（`lsof +L1`）、延迟日志里的 EFI（extent free intent）尚未提交/回放（`xfs_logprint`）、或空间被配额/快照等上层机制预留（`xfs_quota`、`lvs`）。

### 3.3 Btrfs/ZFS：CoW 与校验和

**结论**：Btrfs/ZFS 都是**写时复制 + 校验和 + 事务组**：修改数据不覆盖旧块，而是写新块、改指针，最后原子切换根指针。好处是快照几乎零成本、崩溃后总回到某个一致事务点、能检测静默损坏；代价是**随机写碎片化、写放大、元数据开销高**。

| 维度 | Btrfs | ZFS |
| --- | --- | --- |
| 结构 | CoW B 树 | CoW 块树 + uberblock |
| 校验和 | 每个数据/元数据块（默认 crc32c） | 每块（fletcher4/sha256） |
| 快照 | 新根指针，O(1) | 数据集快照，O(1) |
| RAID5/6 | 有 write hole，**不推荐** | RAIDZ 无 write hole（CoW + 事务组原子提交），代价是 resilver 慢、校验与容量开销 |
| 数据库 | `chattr +C` 或 `nodatacow` 关 CoW，`nodatasum` 关数据校验 | 无 per-file 关闭，不建议 |
| 自愈 | `btrfs scrub`（有冗余时） | `zpool scrub` |

**边界**：CoW 的「写新块」让原地覆盖变成随机分配，数据库 redo/undo 放在 Btrfs 上会产生碎片和写放大，所以通常给数据目录 `chattr +C`；校验和能发现损坏，但**没有冗余只能报错不能修**。RAIDZ 没有 RAID-5/6 的 write hole，是因为数据与校验都写新块、最后由 uberblock 原子切换根指针，半写的新块从未被引用；代价不在一致性而在运维与性能：**resilver 要遍历整个 vdev**（大容量盘以天计，期间冗余降级）、**变长条带与 padding 让小块的实际容量利用率低于名义的 `(n-p)/n`**、小随机写还要为校验做 read-modify-write。Btrfs 的 RAID5/6 反过来——parity 更新不与数据原子提交，write hole 真实存在，只适合可重建数据。

### 3.4 FAT/NTFS 与选型

| 维度 | FAT32 | exFAT | NTFS |
| --- | --- | --- | --- |
| 日志 | 无 | 无完整 journal | `$LogFile` |
| 权限 | 无 | 无 | ACL |
| 单文件上限 | 4GB | 16EB（理论） | 16EB |
| 用途 | U 盘、EFI 分区 | 大容量移动存储 | Windows 盘、双系统共享 |
| 边界 | 掉电易损坏 | 无日志，仍可能丢目录项 | Linux `ntfs3` 写支持有限，压缩/EFS 不支持 |

**结论**：跨平台共享盘优先 exFAT；Linux-only 不要用 FAT/NTFS 做数据库或日志盘；EFI 分区必须是 FAT（通常 FAT32），这是固件决定的。

| 场景 | 推荐 | 理由 | 避免 |
| --- | --- | --- | --- |
| 通用 Linux 服务器 | ext4 | 成熟、工具全、可缩容 | — |
| 大文件/大目录/高并发写 | XFS | AG 并行、B+ 树、延迟日志 | 需要缩容时 |
| 快照/校验/自愈 | Btrfs | CoW 快照、scrub、压缩 | RAID5/6、数据库目录（除非关 CoW） |
| 企业存储/重删/压缩 | ZFS | 端到端校验、ARC | 内存不足（ARC 吃内存） |
| 移动存储/跨平台 | exFAT | 大文件、免驱动 | 存唯一副本 |
| 数据库 | ext4/XFS + `O_DIRECT` | 可控缓存、成熟 | Btrfs CoW |

---

## 4. 一致性：journal、barrier 与 fsync

### 4.1 crash consistency：三种破坏

**结论**：掉电时文件系统面临三种「不按顺序落盘」的破坏，journal 就是为对抗它们设计的：

| 破坏 | 机制 | 例子 | journal 对策 |
| --- | --- | --- | --- |
| 撕裂写 | 一个块只写了一半 | `i_size` 更新了，块指针没更新 | 元数据先写日志，恢复时整块重放 |
| 顺序颠倒 | 数据未落盘，元数据已指向它 | 文件变大但内容是旧数据/全零 | `data=ordered` 保证数据先于元数据提交 |
| 部分事务 | 一组修改只落一部分 | 目录项加了，`i_nlink` 没加 | commit record 存在才重放，事务原子 |

**边界**：journal 保证的是**文件系统结构自洽**（不会出现目录项指向已释放 inode），不是**业务数据不丢**。`data=writeback` 下元数据提交了但数据没写，崩溃后能看到「大小 1MB、内容全零」的文件——结构自洽，内容错误。

### 4.2 journal 三种模式

ext4 的 `data=` 决定「数据是否进日志、何时写」：

| 模式 | 数据进日志 | 数据与元数据顺序 | 崩溃后 | 性能 | 适用 |
| --- | --- | --- | --- | --- | --- |
| `data=journal` | 是 | 全部走日志，提交即一致 | 数据与元数据都恢复 | 最慢（数据写两遍） | 极小文件、强一致 |
| `data=ordered`（**默认**） | 否 | **数据先写，元数据 commit 后生效** | 不会出现元数据指向未写数据 | 中（数据一遍、元数据两遍） | 绝大多数场景 |
| `data=writeback` | 否 | 无顺序保证 | 可能看到旧数据/全零 | 最快 | 可容忍旧数据的缓存 |

`ordered` 的实现在 jbd2：提交事务前先把该事务涉及的数据页写盘并等待完成，再写 commit record，所以 `fsync` 要等「数据 + 元数据」两段。验证：`mount | grep ' / '` 看 `data=ordered`；`tune2fs -l` 看 `has_journal`。

### 4.3 journal 提交与 checkpoint

**结论**：jbd2 的日志是**环形区域**，事务生命周期是「改元数据 → 写日志 → 写 commit record → checkpoint 到最终位置 → 回收日志空间」。**commit 让修改可恢复，checkpoint 才让日志空间可复用**，两者不是一回事。

```mermaid
sequenceDiagram
    participant APP as 应用线程
    participant J as jbd2 事务
    participant JRN as 日志区
    participant FS as 最终位置
    APP->>J: ext4_journal_start / 修改元数据（buffer 标 dirty）
    APP->>J: ext4_journal_stop（事务可能仍打开，等待合并）
    Note over APP: fsync() 到来
    APP->>J: ext4_sync_file → 等待目标事务提交
    J->>JRN: 写 descriptor block（列出要改的块）
    J->>JRN: 写元数据块（ordered 下数据已先写）
    J->>JRN: 写 commit record（带 checksum）
    J->>JRN: REQ_PREFLUSH / REQ_FUA 保证落盘顺序
    JRN-->>APP: 提交完成，fsync 返回
    J->>FS: checkpoint：日志块写回最终位置
    Note over J: checkpoint 完成后日志空间才能复用
```

源码：`fs/jbd2/commit.c#jbd2_journal_commit_transaction`（348 行）是提交主流程，`journal_submit_commit_record`（114 行）写 commit record 并等待；ext4 侧 `fs/ext4/fsync.c#ext4_sync_file`（129 行）的顺序是：

```c
ret = file_write_and_wait_range(file, start, end);          /* 1. 数据页回写并等待 */
if (ret) goto out;
ret = ext4_fsync_journal(inode, datasync, &needs_barrier);  /* 2. 等元数据事务提交 */
issue_flush:
if (needs_barrier)
	err = blkdev_issue_flush(inode->i_sb->s_bdev);          /* 3. 刷设备写缓存 */
```

**边界**：commit 成功不等于 checkpoint 完成；checkpoint 前掉电，恢复时重放日志即可。但日志区写满而 checkpoint 落后时，新写会被阻塞，表现为「磁盘不忙但写很慢」。`commit=N`（默认 5 秒）是定期提交间隔，不是 `fsync` 间隔——`fsync` 会立即触发提交。

### 4.4 fsync / fdatasync / syncfs：语义对照

| 调用 | 刷数据 | 刷元数据 | 等落盘 | 范围 | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| `write()` | 只到页缓存 | 标 inode 脏 | 否 | 文件 | 普通写 |
| `fsync(fd)` | 是 | 是（含 mtime/size） | 是 | 文件 | 配置文件、WAL |
| `fdatasync(fd)` | 是 | 只刷「取回数据所必需」的（size、extent） | 是 | 文件 | 日志追加 |
| `syncfs(fd)` | 是 | 是 | 是 | **整个文件系统** | 容器/卸载前 |
| `sync()` | 是 | 是 | 否（异步排队） | 全系统 | 关机脚本、调试 |
| `sync_file_range()` | 只触发回写 | 否 | 可选 | 文件区间 | 预刷大文件，**不保证持久** |
| `msync(MS_SYNC)` | 是 | 是 | 是 | mmap 区间 | mmap 写后持久化 |

源码：`fs/sync.c#vfs_fsync_range`（180 行）检查 `f_op->fsync` 并调用；`vfs_fsync`（200 行）是公共入口；`sync_filesystem`（30 行）是 `syncfs`/`umount` 的底层。**边界**：`fdatasync` 省掉的是不影响读回数据的元数据，但**文件大小变化时必须刷 size**，所以追加写并不能省掉所有元数据；man7 明确说 `sync_file_range` 不提供任何数据完整性保证——预刷可以，持久化不行。

### 4.5 barrier、FLUSH/FUA 与磁盘写缓存

**结论**：文件系统发出的顺序要传到设备才算数。块层用 **`REQ_PREFLUSH`**（写前先刷设备缓存）和 **`REQ_FUA`**（Force Unit Access，这笔写必须落到介质）表达 barrier 语义；`block/blk-flush.c#blk_insert_flush`（382 行）把它们翻译成设备命令。

| 概念 | 含义 | 失效后果 |
| --- | --- | --- |
| write barrier | 之前的写先落盘，之后的写才能开始 | 日志顺序打乱，重放出错 |
| `REQ_PREFLUSH` | 本条 bio 前先发 FLUSH | 设备缓存里的旧数据未刷 |
| `REQ_FUA` | 本条写绕过易失缓存直接落介质 | 写丢失/顺序错乱 |
| 磁盘写缓存 | 盘上 DRAM，写先落缓存再刷 NAND | 掉电丢缓存 |
| PLP | 掉电保护电容，断电时把 DRAM 刷 NAND | 无 PLP 时 `fsync` 也保不了 |

**边界**：`nobarrier`/`barrier=0` 会关掉 FLUSH，在「盘有易失缓存且无 PLP」时等于放弃 `fsync` 的持久性——虚拟化环境尤其危险，宿主机可能把 `fsync` 当 no-op。RAID 卡有 BBU 时缓存写可安全「先应答后落盘」，但 BBU 失效/老化时保证就没了。硬件细节见 [总线、IO 与性能度量 3.5](../computer-fundamentals/bus-io-and-performance-metrics.md)。

### 4.6 rename 原子性与「临时文件 + fsync + rename」

**结论**：POSIX 的 `rename()` 是**原子**的：目标要么是旧文件、要么是新文件。配合 journal，崩溃后也能保证「旧或新」之一。但**rename 原子 ≠ 内容持久**——必须先把数据 `fsync`，再 rename，最后 `fsync` 目录。

```c
/* durable_replace.c: 原子且持久地替换一个文件 */
int dfd = open("/etc/myapp", O_RDONLY | O_DIRECTORY);
int fd  = openat(dfd, ".config.tmp", O_WRONLY | O_CREAT | O_TRUNC, 0644);
write(fd, buf, len);                 /* 1. 数据进页缓存 */
if (fsync(fd) != 0) { /* 处理 ENOSPC/EIO */ }
close(fd);                           /* 2. 数据与 inode 元数据持久 */
renameat(dfd, ".config.tmp", dfd, "config");   /* 3. 原子替换目录项 */
fsync(dfd);                          /* 4. 目录项持久（关键，常被漏掉） */
```

```bash
$ strace -f -e trace=openat,write,fsync,renameat ./durable_replace
openat(AT_FDCWD, "/etc/myapp", O_RDONLY|O_DIRECTORY) = 3
openat(3, ".config.tmp", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 4
write(4, "port=8080\n", 10)              = 10
fsync(4)                                 = 0
renameat(3, ".config.tmp", 3, "config")  = 0
fsync(3)                                 = 0     # 目录 fd，漏掉这步崩溃可能丢名字
```

三个细节：**`fsync(dirfd)` 不能省**，rename 改的是目录项，目录本身也是「文件」；**`renameat2` 的扩展语义**——`RENAME_NOREPLACE`（目标存在则失败）、`RENAME_EXCHANGE`（原子交换）、`RENAME_WHITEOUT`（overlayfs 用），`rename()` 本身没有「不存在才替换」的原子版本；**ext4 的 `auto_da_alloc`**（默认开）在检测到「rename 覆盖已存在文件」时会在提交前把新文件数据写回，缓解「崩溃后看到 0 字节新文件」，但它是启发式，不能替代 `fsync`。另一种原子发布是 `O_TMPFILE` + `linkat(AT_EMPTY_PATH)`：先创建无名文件、写完 `fsync`，再 `linkat` 到目标名。**边界**：跨文件系统 `rename` 返回 `EXDEV`，只能「复制 + 删除」，此时没有原子性；NFS 的 `rename` 在客户端缓存下也不是严格原子的。

### 4.7 数据库 WAL 与 fsync

**结论**：数据库的「提交成功」= **WAL 记录 `fsync` 返回**，不是「数据页写回」。数据页可慢慢回写，只要 WAL 在，崩溃后就能重放。所以写路径通常是「WAL 顺序追加 + 每次提交 fsync + 组提交合并」，数据文件反而常用 `O_DIRECT` 或延迟回写。

| 系统 | 关键参数 | 语义 | 代价 |
| --- | --- | --- | --- |
| MySQL InnoDB | `innodb_flush_log_at_trx_commit=1` | 每次提交 `fsync` redo | 每次提交一次 fsync 延迟 |
| MySQL InnoDB | `=2` / `=0` | 每秒 fsync / 每秒写+fsync | 宕机丢 1 秒 |
| PostgreSQL | `synchronous_commit=on` / `off` | 提交等 WAL fsync / 不等 | 同上 / 丢最近事务 |
| Redis AOF | `appendfsync always/everysec/no` | 每条/每秒/交给 OS | 见 [Redis 总结](../redis/summary.md) 3.2 |
| Kafka | `acks=all` + ISR | 等副本，不逐条 fsync | 依赖副本而非单机 fsync |

**组提交**：多个事务把 WAL 追加到缓冲区，一个 leader 执行一次 `fsync`，其他事务等它完成。吞吐从 `1/fsync_time` 提升到 `batch/fsync_time`，代价是「等批次攒够」增加尾延迟，详见 [总线、IO 与性能度量 7.3](../computer-fundamentals/bus-io-and-performance-metrics.md)。**Redis 口径要与总结一致**：`everysec` 由后台线程每秒 `fsync`，最多丢 1 秒；`always` 每条命令 `fsync`，QPS 掉一个量级；磁盘慢时 `aof_delayed_fsync` 升高，表现为周期性卡顿。RDB/AOF 完整机制见 [Redis 持久化：RDB 与 AOF](../redis/persistence-rdb-and-aof.md)。

### 4.8 边界：fsync 不保证什么

| 你以为 | 实际 | 应对 |
| --- | --- | --- |
| `fsync` 后一定在 | 盘有易失缓存且无 PLP、RAID 卡缓存无电池、虚拟化层忽略 FLUSH、网络盘未多副本落盘 | 端到端确认；用有 PLP 的盘；检查 `fsync` 错误 |
| `fsync(file)` 保住文件名 | 目录项在目录里，需要 `fsync(dir)` | 4.6 的四步 |
| `fsync` 失败可忽略 | `ENOSPC`/`EIO` 后页可能已丢弃，重试未必成功 | 记录错误、切只读、告警 |
| `fsync` 很快 | 机械盘/无 PLP 盘可能 ms 级，GC 时更慢 | 组提交、批量写、监控 p99 |

---

## 5. 页缓存：读、写、回写与 mmap

### 5.1 页缓存是什么

**结论**：页缓存是内核用空闲内存缓存的文件页，以 `address_space` 为单位、以 page index 为键存在 XArray 里。它不是「应用的内存」，而是「文件的副本」；内存紧张时可回收（干净页直接丢，脏页先回写），所以它既加速 IO 又不算泄漏。

几个关键概念：4K 页是基本单位，folio 是「一个或多个连续页」的抽象（5.16+ 逐步 folio 化）；索引是 `offset >> PAGE_SHIFT`；每页有 `PG_locked`（IO 中）、`PG_dirty`、`PG_writeback`、`PG_uptodate`；记账看 `/proc/meminfo` 的 `Cached`/`Dirty`/`Writeback` 与 cgroup v2 `memory.stat` 的 `file`。回收时干净页直接释放，脏页回写后释放，`fadvise(DONTNEED)` 可主动丢。

### 5.2 read 路径：命中、未命中与预读

**结论**：`read()` 对普通文件走 `filemap_read()`：按页号在 `i_pages` 找，命中就 `copy_to_user`；未命中分配 folio、发起预读/单页读、等 IO 完成，再拷贝。**预读把多次小读变成一次大读**，但只对顺序访问有效。

| 步骤 | 函数 | 说明 |
| --- | --- | --- |
| 系统调用 | `ksys_read` → `vfs_read`（`fs/read_write.c:549/701`） | 检查 `FMODE_READ`，调 `f_op->read_iter` |
| 通用读 | `filemap_read`（`mm/filemap.c:2610`） | 循环取页、拷贝、推进 `f_pos` |
| 取页 | `filemap_get_pages`（2523） | 命中直接返回，未命中触发预读 |
| 预读 | `page_cache_sync_ra`（`mm/readahead.c:538`）→ `page_cache_ra_unbounded`（205） | 同步预读（首次）与异步预读（顺序流） |
| 缺页 | `filemap_fault`（`mm/filemap.c:3301`） | mmap 路径，走同一套页缓存 |

预读窗口：每个打开文件有 `file_ra_state`，初始约 128KB（32 页），连续命中后翻倍，最大受 `/sys/block/<dev>/queue/read_ahead_kb`（默认 128KB）限制。**随机读时预读是浪费**——读 4KB 却拉 128KB，带宽和缓存都被污染，所以数据库常用 `posix_fadvise(POSIX_FADV_RANDOM)` 关掉。**边界**：`read` 可能短读（信号中断、EOF、页未就绪）；`O_NONBLOCK` 对普通文件无效；读正在被 `truncate` 的文件可能读到 0 或短读。

### 5.3 write 路径：buffered write 与延迟分配

**结论**：`write()` 默认是 **buffered write**：把用户数据拷进页缓存、标记脏页、更新 `i_size`，然后**立刻返回**——数据既不在磁盘，也不一定在连续块上。真正的分配（ext4 delalloc）发生在回写时。

```mermaid
flowchart TD
    A["write(fd, buf, n)"] --> B["ksys_write → vfs_write"]
    B --> C["f_op->write_iter<br/>generic_file_write_iter"]
    C --> D["generic_perform_write<br/>mm/filemap.c:4015"]
    D --> E["a_ops->write_begin<br/>ext4_da_write_begin：找/建 folio"]
    E --> F["copy_from_user 到 folio"]
    F --> G["a_ops->write_end<br/>ext4_da_write_end：标脏、更新 i_size"]
    G --> H{"脏页超过阈值？"}
    H -->|是| I["balance_dirty_pages<br/>睡眠限流（write 变慢）"]
    H -->|否| J["返回用户态：数据只在页缓存"]
    I --> J
    J -.-> K["wb_workfn → do_writepages<br/>ext4_writepages：此时才分配块"]
    K --> L["submit_bio_noacct → blk_mq_submit_bio → 设备"]
```

源码：`mm/filemap.c#generic_perform_write`（4015 行）是通用 buffered 写循环；ext4 的 `write_begin`/`write_end` 是 `ext4_da_write_begin`（`fs/ext4/inode.c:2898`）与 `ext4_da_write_end`（3048），回写时 `ext4_writepages`（2797）通过 `ext4_map_blocks`（595）→ `ext4_ext_map_blocks` → `ext4_mb_new_blocks` 完成分配。**三个后果**：`write` 返回 ≠ 落盘，甚至 ≠ 分配了块，`ENOSPC` 可能延迟到回写/`fsync` 才出现；写入顺序 ≠ 落盘顺序，`data=ordered` 只保证「数据先于元数据提交」；`write` 可能被 `balance_dirty_pages` 限流，这就是「磁盘没满但写很慢」的常见原因。

### 5.4 回写：wb 线程、dirty ratio 与限流

**结论**：脏页由**每个 bdi 一个 writeback 工作队列**异步回写，触发条件有三：周期性唤醒（`dirty_writeback_centisecs`，默认 5 秒）、脏页超过后台阈值（`dirty_background_ratio`，默认 10%）、显式 `fsync`/`sync`。超过前台阈值（`dirty_ratio`，默认 20%）时写线程被限流。

| 参数 | 默认值 | 含义 | 调大 | 调小 |
| --- | --- | --- | --- | --- |
| `vm.dirty_background_ratio` | 10 | 超过可用内存 10% 就唤醒回写 | 突发吞吐高，脏页多 | 更早回写、尾延迟低 |
| `vm.dirty_ratio` | 20 | 超过 20% 写线程被阻塞 | 允许更大突发，卡顿更久 | 更平滑，吞吐降 |
| `vm.dirty_expire_centisecs` | 3000（30s） | 脏页超过 30s 必须回写 | 缓存更久 | 更早落盘 |
| `vm.dirty_writeback_centisecs` | 500（5s） | 回写线程唤醒间隔 | 减少唤醒开销 | 更及时 |

源码：`mm/page-writeback.c#balance_dirty_pages`（1830 行）做限流，`domain_dirty_limits`（377 行）算阈值，默认值在 `mm/page-writeback.c:74/91/102/109`。回写执行在 `fs/fs-writeback.c#wb_workfn`（2304）→ `wb_writeback`（2077）→ `writeback_inodes_wb`（2040），最终 `do_writepages`（`mm/page-writeback.c:2672`）调文件系统的 `writepages`。

```bash
grep -E "^(Dirty|Writeback|Cached|MemFree):" /proc/meminfo
grep -E "nr_dirty|nr_writeback" /proc/vmstat
cat /proc/pressure/io          # PSI：some/full 的 avg10
```

**边界**：`dirty_ratio` 的基数是**全局可脏页内存**（free + 可回收文件页，扣除 highmem 等，**不是 `MemAvailable`**），容器里看到的阈值可能与宿主机不同；`dirty_bytes` 一旦设置会覆盖 ratio。回写线程名字在新内核是 `kworker/*`（旧内核是 `flush-8:0`），不要按名字找进程。

### 5.5 mmap 与页缓存共享

**结论**：`mmap(MAP_SHARED)` 把文件页直接映射进地址空间，读写**不经过 `read`/`write` 拷贝**，而是直接改页缓存；缺页由 `filemap_fault` 把页读进来。`MAP_PRIVATE` 是 CoW：读共享，写时复制私有页，不回写文件。

| 模式 | 写是否回文件 | 缺页处理 | 典型用途 |
| --- | --- | --- | --- |
| `MAP_SHARED` | 是（脏页由回写线程写回） | `filemap_fault` → 页缓存 | 共享内存、大文件随机读、数据库 mmap |
| `MAP_PRIVATE` | 否（CoW 私有页） | 读共享，写时 `do_cow_fault` | 可执行文件、只读数据 |
| `MAP_SHARED\|MAP_ANONYMOUS` | 无文件 | 零页/匿名页 | 进程间共享内存（配合 `shm_open`） |

**边界**：文件被 `truncate` 后访问超出新 EOF 的页会 **`SIGBUS`**（不是 `SIGSEGV`），这是配置热更新最常见的线上事故；mmap 写不会自动持久，要 `msync(MS_SYNC)` 或等回写，而 `msync` 也不保证设备缓存落盘；mmap 的随机小写会产生脏页碎片，回写按页写，顺序性可能不如 `write`；32 位进程大文件 mmap 要分段。

### 5.6 Direct IO：语义、对齐与取舍

**结论**：`O_DIRECT` 让读写**绕过页缓存**，数据在用户缓冲区和设备之间直接 DMA，缓存策略交给应用。代价是**对齐要求、失去预读/合并、每次 IO 的固定开销**。

| 维度 | buffered | `O_DIRECT` |
| --- | --- | --- |
| 读命中 | 内存拷贝，纳秒~微秒 | 每次都要读设备（除非设备缓存） |
| 写 | 写页缓存、合并、异步回写 | 直接下发，应用控制顺序 |
| 内存 | 占 page cache，可回收 | 不占 page cache |
| 对齐 | 无 | 缓冲区地址、偏移、长度通常要求 512B/4K 对齐，否则 `EINVAL` |
| 预读 | 有 | 无（应用自己发大 IO） |
| 元数据 | 自动 | `O_DIRECT` 写不保证 size/extent 持久，仍需 `fsync` |
| 适用 | 通用应用、小文件、读多写少 | 数据库、自缓存系统、大块顺序 IO |

6.x 的 DIO 走 iomap：`fs/iomap/direct-io.c#iomap_dio_rw`（761 行）→ `__iomap_dio_rw`（559 行）；ext4 入口是 `ext4_dio_write_iter`，XFS 是 `xfs_file_dio_write`（`fs/xfs/xfs_file.c:713`）。

对齐要求可用 `blockdev --getss`（逻辑扇区，通常 512）与 `--getpbsz`（物理扇区，通常 4096）确认；`dd ... oflag=direct` 未对齐会报 `Invalid argument`。**边界**：`O_DIRECT` 是「尽力」语义——文件系统可以不支持（回退 buffered）、可以在扩展文件大小时回退、可以跨边界拆分。不要假设「用了就一定不经过页缓存」，也不要假设「一定更快」：小随机 IO 下可能更慢。

### 5.7 page cache 属于谁：RSS、PSS 与 cgroup

**结论**：页缓存**属于文件（inode/address_space），不属于进程**。只有被 `mmap` 映射的页才计入进程 RSS，而且计入 `RssFile`（可回收）；多进程映射同一文件时 RSS 各算一份（虚高），PSS 按映射者数量均摊。

| 指标 | 含义 | 页缓存是否计入 |
| --- | --- | --- |
| `free` 的 `buff/cache` | 页缓存 + 可回收 slab | 是 |
| `VmRSS` | 进程页表映射的常驻页 | 仅 mmap 的文件页（`RssFile`） |
| PSS（`smaps_rollup`） | 共享页按映射者均摊 | 仅映射部分，均摊 |
| cgroup v2 `memory.current` | 该 cgroup 计入的内存 | 是（`memory.stat` 的 `file`） |

例：两个进程各自 `mmap` 同一个 1GB 文件并读一遍：系统实际只占 1GB 页缓存；两个进程 RSS 各约 1GB（合计 2GB，虚高）；PSS 各约 512MB。容器里「内存用了 90%」往往大部分是 page cache，`memory.max` 逼近时内核回收 page cache 而不是 OOM，所以要看 `memory.stat` 的 `file` 与 `pgscan`。虚拟内存与页表机制见 [虚拟内存与分页](virtual-memory-and-paging.md)；cgroup 侧 `memory.max`/`memory.high` 与 OOM 选人的细节见 [内核机制与容器隔离](kernel-syscall-interrupt-and-containers.md) §6.9，排查视角见 [Linux 性能排查实战](linux-performance-troubleshooting.md) 3.6。

### 5.8 边界：页缓存的四个反直觉

1. **`write` 很快不代表磁盘快**：只是写进了内存，`fsync` 才是真实延迟。
2. **`read` 第二次快不代表文件系统快**：是缓存命中；测冷读要清缓存（生产慎用 `drop_caches`）。
3. **page cache 不是「浪费内存」**：它可回收，`free` 的 `available` 已考虑它；真正危险的是「匿名页 + 不可回收 slab」。
4. **`O_DIRECT` 不是「绕过内核」**：仍要经过 VFS、文件系统、块层，只是绕过了页缓存的数据拷贝。

---

## 6. 文件类型、链接与权限

### 6.1 文件类型

**结论**：`st_mode` 高 4 位的 `S_IFMT` 决定类型，`ls -l` 首字符即类型（普通 `-`、目录 `d`、字符设备 `c`、块设备 `b`、FIFO `p`、socket `s`、符号链接 `l`），逐项对照见 1.1 的表；`stat -c '%F %i %h %s %b' file` 一次拿到类型、inode、链接数、逻辑大小与占用块数。

### 6.2 硬链接 vs 软链接

**结论**：**硬链接是「同一个 inode 的另一个名字」**，软链接是「一个存着路径的特殊文件」。前者共享 inode 与数据，后者是独立 inode，解析时才跳转。

| 维度 | 硬链接 | 软链接 |
| --- | --- | --- |
| inode / `i_nlink` | 与目标相同 / 加一 | 独立 inode / 不变 |
| 跨文件系统 | 不允许（`EXDEV`） | 允许 |
| 指向目录 | 不允许（`EPERM`，除 `.`/`..`） | 允许 |
| 目标删除后 | 数据仍在（链接数减一） | 悬空，`readlink` 仍可读路径 |
| 大小 | 与目标相同 | 路径字符串长度 |

```bash
$ echo hello > a.txt; ln a.txt hard.txt; ln -s a.txt soft.txt
$ stat -c '%n ino=%i nlink=%h size=%s' a.txt hard.txt soft.txt
a.txt     ino=131074 nlink=2 size=6
hard.txt  ino=131074 nlink=2 size=6
soft.txt  ino=131075 nlink=1 size=5      # "a.txt" 5 字节
$ rm a.txt; cat hard.txt   # hello（数据还在）
$ cat soft.txt             # No such file or directory（悬空）
```

**边界**：ext4 硬链接上限是 65000（`EXT4_LINK_MAX`）；目录的 `i_nlink` 至少是 2（`.` 和父目录的项），所以「目录链接数 = 2 + 子目录数」是 `find` 优化的依据；软链接的 `i_size` 小于 60 字节时路径直接存在 `i_block` 里（快速符号链接），不占数据块。

### 6.3 unlink 之后仍打开

**结论**：`unlink` 只做两件事：从目录删掉名字（目录项）、`i_nlink--`。inode 和数据的释放条件是 `i_nlink == 0 && i_count == 0`。所以「删了文件但空间没释放」几乎总是「还有进程开着它」。

```bash
$ lsof +L1                  # link count < 1 的打开文件
java  1234 app 45w REG 259,1 40G 0 123456 /var/log/app.log (deleted)
$ : > /proc/1234/fd/45      # 不重启进程，原地截断（谨慎）
```

**边界**：用 `/proc/<pid>/fd/<n>` 截断是抢救磁盘的常用手段，但进程若用 `O_APPEND` 并维护自己的偏移，截断后可能产生空洞；更稳妥的是让应用重开日志（`SIGHUP` + reopen）。`unlink` 一个正在被 mmap 的文件，映射仍有效，直到最后一个映射消失。

### 6.4 稀疏文件

**结论**：稀疏文件用「元数据里的洞」表示「这一段全是零」，不占数据块。`st_size` 是逻辑大小，`st_blocks`（512B 单位）是实际占用；`du` 看占用，`ls -l` 看逻辑大小，所以可以差几个数量级。

```bash
$ truncate -s 1G sparse.img
$ ls -l sparse.img               # 1073741824 字节
$ du -h sparse.img               # 0
$ stat -c 'size=%s blocks=%b' sparse.img
$ dd if=/dev/zero of=sparse.img bs=1M count=1 seek=512 conv=notrunc
$ du -h sparse.img               # 1.0M（只占了中间 1MB）
$ filefrag -v sparse.img         # 显示 extent 与 hole
```

读洞用 `SEEK_HOLE`/`SEEK_DATA`。**边界**：`cp` 默认会「读洞写零」把稀疏文件变成实心（除非 `--sparse=always`）；`tar` 要 `--sparse`；备份工具不识别洞会放大存储。ext4/XFS 的 `fallocate` 预分配的是「未写入的 extent」，`du` 算占用但不写数据。

### 6.5 权限、umask、ACL、setuid 与 xattr

**结论**：传统权限是 9 个位（`rwx` × owner/group/other）+ 3 个特殊位；`umask` 在创建时**屏蔽**权限；ACL 在 9 位之外增加「按用户/组」的条目；setuid/setgid/sticky 改变「以谁的身份执行/删除」的语义。

| 机制 | 表示 | 作用 | 注意 |
| --- | --- | --- | --- |
| 基本权限 | `rwxrwxrwx` | 读/写/执行 | 目录的 `x` 是「可进入」，`r` 是「可列名」 |
| `umask` | 如 `022` | 新建权限 = `mode & ~umask` | 只影响创建 |
| setuid | `4755` | 执行时 euid = 文件 owner | 脚本上的 setuid 被忽略；`nosuid` 可禁用 |
| setgid（目录） | `2775` | 新建文件继承目录 group | 团队共享目录常用 |
| sticky | `1777` | 目录里只有 owner/root 能删自己的文件 | `/tmp` 标准配置 |
| ACL | `getfacl`/`setfacl` | 细粒度用户/组权限 | ext4/XFS 默认开 |
| xattr | `getfattr`/`setfattr` | `user.*`/`trusted.*`/`security.*`/`system.*` | SELinux label、overlay 白障、文件能力都用它 |

权限检查在 `fs/namei.c#generic_permission`（406 行）：先看 `CAP_DAC_OVERRIDE`/`CAP_DAC_READ_SEARCH`，再走 ACL（`posix_acl_permission`），最后回退 9 位。删除文件检查的是**父目录的写权限 + sticky 规则**（`may_delete`，3056 行），不是文件本身的权限——这解释「为什么只读文件也能被删」。**边界**：root 的执行仍要求至少一个 `x` 位；`noexec` 阻止执行但不禁读；`nosuid` 让 setuid 失效（容器安全基线常开）；ACL 的 mask 与 group 位联动，`chmod` 可能改掉 ACL mask。链接与权限的坑：软链接权限无意义（Linux 上总是 777）；`chmod` 跟随软链接；`open(O_NOFOLLOW)` 只对最后一段生效；硬链接让「删除」变成「减引用」，备份要按 inode 去重（`find -samefile`）。

---

## 7. 存储栈：bio、blk-mq、调度器与 RAID

### 7.1 从文件系统到设备

**结论**：文件系统把「一段文件偏移」翻译成「设备块号」，封装成 `struct bio`（一组页 + 偏移 + 操作），交给块层；块层用 **blk-mq** 把 bio 拆成 request，放进每 CPU 的软件队列，由调度器派发到硬件队列，最后驱动变成设备命令。

| 层 | 关键结构/函数 | 职责 | 可调参数 |
| --- | --- | --- | --- |
| 文件系统 | `writepages`/`read_folio` | 逻辑块 → 物理块映射 | 挂载选项 |
| bio | `struct bio`（`include/linux/blk_types.h`） | 一次 IO：`bi_opf`（读/写/FLUSH/FUA）、`bi_iter` | — |
| 块层 | `submit_bio_noacct`（`block/blk-core.c:751`）、`blk_mq_submit_bio`（`block/blk-mq.c:2940`） | 合并、拆分、限流、统计 | `nr_requests`、`max_sectors_kb` |
| 调度器 | `elevator` | 排序/合并/公平 | `/sys/block/<dev>/queue/scheduler` |
| 驱动 | NVMe/SATA/virtio | 队列、doorbell、中断/轮询 | 队列深度、中断合并 |

### 7.2 IO 调度器

| 调度器 | 适合 | 机制 | 代价 |
| --- | --- | --- | --- |
| `none`（noop） | NVMe/低延迟 SSD | 基本不排序，直接派发 | 依赖设备并行度 |
| `mq-deadline` | 通用、SATA SSD/HDD | 读优先 + 截止时间 | 排序开销 |
| `kyber` | 快速设备、有延迟目标 | 读/写/同步写 token 桶限流 | 调参依赖设备 |
| `bfq` | 桌面/交互、cgroup 公平 | 按权重/时间片调度 | CPU 开销大 |

```bash
cat /sys/block/nvme0n1/queue/scheduler   # [none] mq-deadline kyber bfq
echo mq-deadline > /sys/block/sda/queue/scheduler
```

**边界**：调度器只在「请求有竞争」时有意义；NVMe 多队列 + 深队列下 `none` 往往最好，因为设备自己会重排；容器里改调度器影响的是宿主机共享设备。

### 7.3 RAID 0/1/5/6/10

| 级别 | 最少盘 | 容量 | 冗余 | 随机写代价 | 适用 |
| --- | --- | --- | --- | --- | --- |
| RAID 0 | 2 | 100% | 无 | 1（并行） | 临时数据、可重建 |
| RAID 1 | 2 | 50% | 单盘 | 2（写两份） | 系统盘、小容量高可靠 |
| RAID 5 | 3 | (n-1)/n | 单盘 | 4（读旧数据+旧校验，写新数据+新校验） | 读多写少 |
| RAID 6 | 4 | (n-2)/n | 双盘 | 6 | 大容量、重建风险高 |
| RAID 10 | 4 | 50% | 每组单盘 | 2 | 数据库、高 IOPS |

**写惩罚**：RAID5 小随机写要「读旧数据、读旧校验、写新数据、写新校验」四次 IO，RAID6 六次；大块顺序写可「整条带写」，惩罚降到 1~2。**重建时间**：大容量 HDD 重建可能几十小时，期间再坏一块就丢数据——所以 RAID5 在大容量盘上已不推荐，优先 RAID6 或 RAID10。**边界**：RAID 不是备份；RAID 卡缓存 + BBU 能提升写性能，BBU 失效会退化；软 RAID 的 `chunk` 要与文件系统块大小匹配。`mdadm --detail /dev/md0` 看 `Chunk Size`。

### 7.4 LVM、TRIM 与 discard

| 机制 | 作用 | 命令/接口 | 注意 |
| --- | --- | --- | --- |
| LVM | PV→VG→LV，在线扩缩、快照、thin pool | `pvs`/`vgs`/`lvs`、`lvextend` | 快照是 CoW，写多会满 |
| device-mapper | LVM/加密/多路径的底座 | `dmsetup table` | — |
| dm-crypt | 块层加密 | `cryptsetup` | CPU 开销，AES-NI 可加速 |
| TRIM/discard | 告诉 SSD 哪些块无效，降低 GC 写放大 | `fstrim -av`、挂载 `discard` | 实时 `discard` 有开销，推荐定期 `fstrim` |
| thin provisioning | 按需分配、超配 | `lvcreate --thin` | 监控实际使用，避免打满 |

**结论**：SSD 上「删除文件」不会自动让 NAND 知道块无效，除非文件系统发 `discard`。不开 TRIM 会让 GC 搬更多有效页、写放大升高、寿命下降——机制见 [总线、IO 与性能度量 3.2](../computer-fundamentals/bus-io-and-performance-metrics.md)。

### 7.5 挂载选项速查

| 选项 | 作用 | 代价/风险 | 推荐 |
| --- | --- | --- | --- |
| `noatime` | 不更新访问时间 | 依赖 atime 的工具失效 | 大多数服务器 |
| `relatime`（默认） | atime 最多每天/每次修改后更新一次 | 折中 | 默认即可 |
| `strictatime` / `lazytime` | 每次访问都更新 / 只在内存更新 | 性能差 / 崩溃丢时间戳 | 几乎不用 |
| `data=ordered` | 数据先于元数据提交 | 略慢 | ext4 默认 |
| `data=journal` | 数据也进日志 | 写两遍，最慢 | 极小文件强一致 |
| `discard` | 删除时实时 TRIM | 每次删除多一次 IO | 用 `fstrim.timer` 替代 |
| `nobarrier` | 关闭 FLUSH | **掉电可能丢 fsync 数据** | 不要用 |
| `errors=remount-ro` | 出错时只读挂载 | 服务可能不可写 | 默认，配合告警 |
| `errors=panic` | 出错时 panic | 直接宕机 | 极少数场景 |
| `noexec,nosuid,nodev` | 禁止执行/setuid/设备文件 | 影响兼容性 | `/tmp`、容器 rootfs |
| `commit=N` | jbd2 定期提交间隔（秒） | 调大丢更多已提交事务 | 默认 5 |

---

## 8. 容器与文件系统：overlayfs 与 volume

### 8.1 overlayfs：分层联合挂载

**结论**：overlayfs 把**只读的 lowerdir**（镜像层）和**可写的 upperdir**（容器层）联合成 `merged` 视图。读时上层优先，写时触发 **copy-up**：把文件从 lower 复制到 upper 再改。删除 lower 文件时在上层写 **whiteout**（0/0 字符设备；`userxattr` 模式下为 whiteout xattr）；需要整体遮蔽下层同名目录的内容时，用 **opaque** 目录标记（`trusted.overlay.opaque` xattr）。

`upperdir` 必须与 `workdir` 同一文件系统；`lowerdir` 可以有多个（`:` 分隔，最左优先）。`merged` 里看到的是 `/app/main`（upper）、`/etc/nginx.conf`（lower 2）、`/bin/sh`（lower 1）的叠加。

| 操作 | overlayfs 行为 | 代价 |
| --- | --- | --- |
| 读未修改文件 | 直接读 lower | 一次路径解析（可能跨多层） |
| 写未修改文件 | **copy-up 整个文件**到 upper | 大文件首次写很慢 |
| 改元数据（chmod/chown） | `metacopy` 下只复制元数据 | 不开时仍 copy-up 数据 |
| 删除 | 上层写 whiteout | 小文件多时 whiteout 也占 inode |
| 重命名目录 | `redirect_dir` 下用 xattr 重定向 | 不开时可能 `EXDEV` |
| `df` | 报告 upper 所在文件系统 | 看不到 lower 占用 |

**边界**：overlayfs 的 inode 号不稳定（除非开 `xino`），`find -inum` 类工具会失效；`du` 在 merged 上统计「看到的文件」，不区分层；多层 overlay 让每次路径解析变慢——这是「镜像层数要少」的性能理由，不只是体积。容器侧的同一条链路（namespace → `pivot_root` → overlay）见 [内核机制与容器隔离](kernel-syscall-interrupt-and-containers.md) §6.11，本文只负责文件系统语义的展开。

### 8.2 镜像分层、volume 与 rootfs

| 概念 | 存储位置 | 性能 | 持久性 | 适用 |
| --- | --- | --- | --- | --- |
| 容器可写层 | overlay upperdir（节点盘） | 首次写 copy-up | 容器删除即丢 | 临时文件（不建议放日志） |
| named volume | `/var/lib/docker/volumes/...`（本地 ext4/XFS） | 原生，无 copy-up | 独立于容器 | 数据库、持久数据 |
| bind mount | 宿主机任意路径 | 原生 | 取决于宿主机 | 配置、代码、大文件 |
| tmpfs | 内存 | 最快 | 重启即丢 | 缓存、socket、敏感临时数据 |
| `emptyDir`（K8s） | 节点盘（默认）或 `medium: Memory` | 默认受节点 IO 争用 | Pod 删除即丢 | 同 Pod 容器共享临时数据 |

**rootfs**：容器启动时 `pivot_root` 到新 mount namespace，把镜像 merged 作为 `/`，再挂 `/proc`、`/sys`、`/dev`（tmpfs + device node）。只读 rootfs（`readOnlyRootFilesystem: true`）能防篡改，但应用需要可写目录时要用 volume/tmpfs 显式挂。

### 8.3 容器文件系统的性能边界

1. **首次写大文件要 copy-up**：在容器里改一个 1GB 的镜像内文件，要先复制 1GB 到 upper——这是「容器里跑数据库要挂 volume」的核心原因。
2. **大量小文件 + 多层 overlay**：dentry/inode 缓存压力大、`open` 路径变长，镜像层数建议控制在 5~10 层。
3. **`emptyDir` 默认不是 tmpfs**：不写 `medium: Memory` 时落在节点盘（通常就是 overlay upper 所在根盘），既占节点磁盘又受节点 IO 争用；需要高速临时空间时显式用 `medium: Memory`（受 Pod 内存 limit 约束）。

容器资源限制（cgroup 的 CPU/内存/IO）对文件系统的影响见 [计算机基础总结 8](../computer-fundamentals/summary.md#8-与操作系统的衔接)，控制器细节见 [内核机制与容器隔离](kernel-syscall-interrupt-and-containers.md) §6.9。

---

## 9. 排查手册：df/du、inode、只读挂载与 IO 卡顿

### 9.1 df 与 du 不一致

**结论**：`df` 看文件系统超级块的统计，`du` 看目录树里文件的实际占用。不一致有五个常见原因：

| 原因 | 现象 | 验证 | 处理 |
| --- | --- | --- | --- |
| 已删除但仍打开 | `df` 满，`du` 小 | `lsof +L1`、`lsof -p <pid> \| grep deleted` | 重启进程或截断 `/proc/<pid>/fd/<n>` |
| 保留块（root reserve） | `df` 显示 5% 不可用 | `tune2fs -m` | 调小保留比例（谨慎） |
| 稀疏文件 | `ls -l` 大、`du` 小 | `du --apparent-size` 对比 | 正常，不是泄漏 |
| 硬链接 | `du` 只算一次 | `find -samefile`、`stat -c %h` | 正常 |
| 挂载点嵌套 | `du` 默认跨挂载 | `du -x`、`findmnt` | 用 `du -x` 限定 |

```bash
$ df -h /var
/dev/nvme0n1p2  200G  190G   10G  95% /
$ du -xsh /var/* | sort -h | tail -2
1.2G    /var/lib
800M    /var/log
$ lsof +L1 | awk '$7 > 1000000 {print}'   # 大于 1GB 的已删除文件
java 1234 app 45w REG 259,1 150G 0 998877 /var/log/app.log (deleted)
```

**边界**：`lsof +L1` 只显示 link count < 1 的打开文件，某些内核/NFS 下 `NLINK` 列可能不准；容器里 `lsof` 看到的是容器命名空间的进程，宿主机的已删除文件要在宿主机查；`df` 的 `Use%` 在 ext4 上还受保留块影响。

### 9.2 inode 耗尽

**结论**：ext4 的 inode 数在 `mkfs` 时固定（默认每 16KB 一个），小文件多时**空间没满但 inode 先耗尽**，报 `No space left on device` 而 `df -h` 还有空间。XFS 动态分配，通常不会耗尽，但 `df -i` 的 `IUsed` 仍要监控。

```bash
$ df -i /var
/dev/nvme0n1p2 13107200 13107200 0 100% /
$ find /var -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head -3
812345 /var/lib/docker/overlay2/.../diff/tmp
120000 /var/spool/postfix/deferred
```

处理：删除无用小文件（先按目录统计）、合并小文件、迁移到 XFS/Btrfs；`mkfs.ext4 -i 8192` 或 `-N` 只在**新建**时生效。`debugfs -R "stats" /dev/sdX | grep -i inode` 看 inode 总数与空闲。

### 9.3 只读挂载（ext4 error）

**结论**：ext4 默认 `errors=remount-ro`：检测到元数据/IO 错误时把文件系统重新挂成只读，防止错误扩散。表现是「应用突然写失败 `EROFS`，但磁盘没满」。

```bash
$ dmesg -T | grep -iE "EXT4-fs error|Remounting filesystem read-only"
[Mon Nov 30 10:12:03 2026] EXT4-fs error (device nvme0n1p2): ext4_lookup:1830: inode #131074: deleted inode referenced: 131075
[Mon Nov 30 10:12:03 2026] EXT4-fs (nvme0n1p2): Remounting filesystem read-only
$ mount | grep ' / '
/dev/nvme0n1p2 on / type ext4 (ro,relatime,errors=remount-ro)
```

源码：`fs/ext4/super.c#ext4_handle_error`（692 行）按 `errors=` 决定 remount-ro/panic/continue。**处理顺序**：`dmesg` 看错误类型 → `smartctl -a` 看盘健康 → `fsck -n`（只检查）→ 备份数据 → 离线 `fsck -y` 或换盘。**不要**直接 `mount -o remount,rw` 继续写，可能把可恢复错误变成不可恢复。

### 9.4 IO 卡顿：D 状态与 iostat

**结论**：进程处于 `D`（uninterruptible sleep）说明卡在**内核 IO 等待**（页锁、回写、块层队列、NFS），`kill -9` 也杀不掉。定位顺序是「D 状态进程 → 内核栈 → 设备/文件系统」。

```bash
$ ps -eo pid,stat,wchan:28,comm | awk '$2 ~ /^D/'
 1234 D  wait_on_page_writeback   java
$ cat /proc/1234/stack           # root：看内核调用栈
[<0>] wait_on_page_writeback+0x...
[<0>] ext4_writepages+0x...
$ iostat -x 1
nvme0n1 1200 800 48000 32000 2.10 12.4 99.9
$ cat /proc/pressure/io
some avg10=45.20 avg60=38.10 avg300=20.00
full avg10=30.10 avg60=25.00 avg300=12.00
```

| 栈顶函数 | 含义 | 下一步 |
| --- | --- | --- |
| `wait_on_page_writeback` | 等脏页回写 | 看 `Dirty`/`Writeback`、回写带宽、`fsync` 频率 |
| `balance_dirty_pages` | 被脏页限流 | 调 `dirty_ratio`、减少突发写、加盘 |
| `io_schedule`/`blk_mq_*` | 等块层/设备 | 看 `iostat`、队列深度、设备健康 |
| `rpc_wait_bit_killable` | 等 NFS | 看网络、服务端、`nfsstat` |

**边界**：`%util` 100% 不代表饱和（多队列），看 `aqu-sz` 与 `await` 趋势；PSI 的 `full` 高说明所有任务都在等 IO，`some` 高只说明有任务在等；`iotop` 在容器里可能看不到全部。

### 9.5 fsync 延迟

```bash
$ strace -T -w -e trace=fsync,fdatasync,renameat2 -p <pid>
fsync(45)                                = 0 <0.012345>
fsync(45)                                = 0 <0.890123>   # p99 尖刺
# bpftrace 按进程统计（root）：入口记时间、出口算差值
bpftrace -e 'tracepoint:syscalls:sys_enter_fsync { @s[tid]=nsecs; }
             tracepoint:syscalls:sys_exit_fsync /@s[tid]/ {
               @us[comm]=hist((nsecs-@s[tid])/1000); delete(@s[tid]); }'
```

**结论**：`fsync` 延迟由「数据回写 + 日志提交 + 设备 FLUSH」三段组成。p99 尖刺与 `iostat await` 同步是设备/GC；与 jbd2 提交同步是日志；与 `dirty_ratio` 同步是限流。

### 9.6 命令表

| 目的 | 命令 | 说明 |
| --- | --- | --- |
| 看挂载与选项 | `findmnt -T /path`、`mount` | 确认 `data=`、`noatime`、`ro` |
| 看文件元数据 | `stat file`、`stat -c '%i %h %s %b %F'` | inode、链接数、大小、块数、类型 |
| 看 fd | `ls -l /proc/<pid>/fd`、`lsof -p <pid>` | 泄漏、已删除文件 |
| 找已删除但打开 | `lsof +L1` | df/du 不一致 |
| 看谁占着挂载点 | `fuser -vm /mnt`、`lsof +D /mnt` | 卸载失败 |
| 看 extent/碎片 | `filefrag -v file` | ext4/XFS 通用 |
| 看 ext4 内部 | `debugfs -R "stat <12>" /dev/sdX`、`dumpe2fs -h` | **离线/只读**，生产慎用 |
| 看 inode 使用 | `df -i`、`find / -xdev -printf '%h\n' \| sort \| uniq -c \| sort -rn \| head` | inode 耗尽 |
| 看 IO | `iostat -x 1`、`iotop -o`、`/proc/pressure/io` | 利用率、队列、D 状态 |
| 看内核错误 | `dmesg -T \| grep -iE "ext4\|xfs\|btrfs\|I/O error"` | 只读挂载、坏块 |

---

## 10. 工程判断：Direct IO、fsync 与写放大

### 10.1 什么时候用 Direct IO

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 数据库数据文件 | `O_DIRECT` + 自管 buffer pool | 避免双重缓存、控制回写顺序 |
| 数据库 WAL/redo | buffered + `fsync`（或 `O_DSYNC`） | 顺序追加，页缓存合并有利；组提交摊薄 fsync |
| 大文件顺序读写 | buffered 大块，或 `O_DIRECT` 大块 | 大块下固定开销可忽略；buffered 可利用预读 |
| 海量小文件 | buffered | `O_DIRECT` 固定开销高，且无合并 |
| 自建缓存系统 | `O_DIRECT` | 缓存策略自己控制，避免 page cache 污染 |
| 容器内临时大文件 | buffered + 及时删除 | copy-up 已够慢，DIO 收益有限 |

**判断口诀**：**「谁更懂访问模式，谁管缓存」**。应用能精确知道「哪些页还要用、什么时候刷」，就用 `O_DIRECT`；否则交给页缓存，它至少会做预读和合并。

### 10.2 什么时候必须 fsync

| 数据 | 必须 fsync？ | 说明 |
| --- | --- | --- |
| 用户提交的订单/支付 | 是（或等数据库 WAL fsync） | 丢了不可恢复 |
| 配置文件/证书发布 | 是（数据 + 目录） | 4.6 的四步 |
| 数据库 WAL | 是（按 `synchronous_commit`/`flush_log_at_trx_commit`） | 提交语义 |
| 日志采集/监控埋点 | 否 | 丢几秒可接受，fsync 会拖垮吞吐 |
| 缓存文件/临时文件 | 否 | 可重建 |
| 构建产物 | 否（除非要给下游立即用） | 失败可重跑 |

**边界**：`fsync` 是最坏情况延迟的来源，必须监控 p99；高频 `fsync` 要用组提交；`fsync` 失败（`ENOSPC`/`EIO`）不能静默忽略。

### 10.3 page cache 与内存的竞争

**结论**：page cache 是「用空闲内存换 IO 性能」，它和匿名页竞争物理内存。回收顺序是「干净页 → 脏页回写后 → 匿名页（swap）」，所以**page cache 大不一定坏，匿名页被 swap 才是灾难**。

| 现象 | 含义 | 处理 |
| --- | --- | --- |
| `Dirty` 持续很高 | 回写跟不上写入 | 调 `dirty_ratio`、加盘、减少突发 |
| `kswapd` CPU 高、`pgscan` 涨 | 内存压力大 | 加内存、限制缓存、查泄漏 |
| 容器 `memory.current` 接近 `memory.max` | page cache 被算入 | 看 `memory.stat` 的 `file`/`anon` |
| `si/so` 非零 | 在用 swap | 数据库应禁 swap 或 `vm.swappiness=1` |

**边界**：`drop_caches` 会清空 page cache，短期让 `free` 好看却让所有服务冷启动，**生产不要用**；`posix_fadvise(DONTNEED)` 只丢指定文件的缓存，更安全。cgroup 的 OOM 判定与 `memory.high` 节流见 [内核机制与容器隔离](kernel-syscall-interrupt-and-containers.md) §6.9。

### 10.4 日志文件系统的写放大

| 模式 | 数据写次数 | 元数据写次数 | 相对写放大 | 说明 |
| --- | --- | --- | --- | --- |
| `data=writeback` | 1 | 2（journal + 最终） | ~1.x | 元数据两遍 |
| `data=ordered` | 1 | 2 | ~1.x | 默认，数据一遍 |
| `data=journal` | 2（journal + 最终） | 2 | ~2x+ | 数据也走日志 |
| CoW（Btrfs/ZFS） | 新块 + 旧块失效 | 树路径重写 | 随机写可 >2x | 快照/校验的代价 |
| SSD 内部 WAF | — | — | 1.1~3（GC） | 见硬件篇 3.2 |

**优化**：批量写、顺序追加、避免小随机写、`noatime`、合适的 `commit` 间隔、SSD 上开 TRIM。**不要**为了省写放大关 journal（`nobarrier`/`data=writeback` 只省一点，风险很大）。

### 10.5 容器 emptyDir 的性能

| 配置 | 落盘位置 | 性能 | 风险 |
| --- | --- | --- | --- |
| `emptyDir: {}` | 节点盘（常为 overlay upper 所在根盘） | 与节点盘共享 IO，受其他 Pod 干扰 | 占节点磁盘，可能触发磁盘压力驱逐 |
| `emptyDir: {medium: Memory}` | tmpfs（内存） | 最快，无 IO | 计入 Pod 内存 limit，超限 OOM |
| `hostPath` | 宿主机指定路径 | 原生（若挂 SSD） | 安全/隔离风险，Pod 迁移数据不跟随 |
| PVC | 网络盘/云盘 | 取决于后端（ms 级） | 多副本/快照能力，但延迟高 |

**判断**：临时缓存/编译中间产物用 `emptyDir`（内存或节点盘）；需要持久/共享用 PVC；需要极致 IO 用 `hostPath` + 本地 SSD，但要接受调度约束。**不要把数据库放在 `emptyDir` 或 overlay 上**。

---

## 11. 高频追问集

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | `write()` 返回成功，数据在哪？ | 在页缓存（`address_space` 的 XArray）里且标记为脏；没落盘，甚至可能没分配块（delalloc）。掉电会丢，进程崩溃不会丢。 |
| 2 | `fsync` 和 `fdatasync` 的区别？ | `fsync` 刷数据 + 全部元数据；`fdatasync` 只刷数据 + 取回数据所必需的元数据（size、extent），不刷 mtime/atime。 |
| 3 | 为什么 `fsync` 之后还可能丢？ | `fsync` 只到「设备认账」的介质；盘无 PLP、RAID 卡无电池、虚拟化忽略 FLUSH、网络盘未多副本落盘都会丢。 |
| 4 | `fork` 之后父子 fd 偏移共享吗？ | 共享。`fork` 复制 fd 表，表项指向同一个 `struct file`，`f_pos` 在 `file` 上。两次独立 `open` 才不共享。 |
| 5 | 硬链接和软链接的区别？ | 硬链接是同一 inode 的另一个名字，`nlink++`，不能跨文件系统、不能指向目录；软链接是独立 inode，内容是路径。 |
| 6 | `unlink` 之后文件何时真正删除？ | `i_nlink` 减到 0 且 `i_count` 也为 0 时。还有进程开着（或 mmap 着）就保留，这是 `df` 满而 `du` 小的原因。 |
| 7 | `df` 和 `du` 为什么不一致？ | `df` 看超级块统计，`du` 看目录树占用。常见原因：已删除仍打开、保留块、稀疏文件、硬链接、挂载嵌套。 |
| 8 | ext4 三种 journal 模式怎么选？ | 默认 `data=ordered`；`data=journal` 最安全最慢（数据两遍）；`data=writeback` 最快但崩溃可能读到旧数据。 |
| 9 | rename 是原子的吗？为什么还要 fsync？ | POSIX 层面原子；但原子 ≠ 持久：数据先 `fsync`，rename 后 `fsync` 目录，否则可能丢名字或看到 0 字节文件。 |
| 10 | page cache 属于进程还是文件？ | 属于文件（inode 的 `address_space`），全局共享；只有 mmap 的页进 RSS（`RssFile`），PSS 均摊。 |
| 11 | buffered write 为什么会阻塞？ | 脏页超过 `dirty_ratio`（默认 20%）时 `balance_dirty_pages` 让写线程睡眠，等回写腾空间。 |
| 12 | `O_DIRECT` 一定更快吗？ | 不一定。省双拷贝，但失去预读/写合并，小随机 IO 固定开销高；未对齐 `EINVAL`；扩展文件时可能回退 buffered。 |
| 13 | ext4 和 XFS 怎么选？ | 通用/需缩容/工具多 ext4；大文件/大目录/高并发/在线扩容 XFS。XFS 不能缩容，ext4 inode 数固定。 |
| 14 | overlayfs 写文件为什么慢？ | 首次写触发 copy-up：整个文件从只读 lower 复制到 upper 再改，文件越大越慢。 |
| 15 | `%util` 100% 说明饱和吗？ | 不一定。它是「有 IO 在途的时间比例」，多队列 NVMe 可一直忙但仍有并行度；看 `aqu-sz`/`await` 趋势。 |
| 16 | inode 耗尽怎么办？ | `df -i` 确认；按目录统计小文件并删除/合并；新建时调 inode 密度（`mkfs.ext4 -i`/`-N`）或改用 XFS。 |
| 17 | 为什么 `read` 第二次快？ | 第一次未命中从设备读进 page cache，第二次命中只做 `copy_to_user`；文件大于内存会反复冷读。 |

---

## 参考资料

- Linux 6.12 源码（本文锚点均对照该版本）：`fs/open.c#do_dentry_open`/`vfs_open`；`fs/read_write.c#vfs_read`/`vfs_write`/`ksys_read`/`ksys_write`；`fs/namei.c#link_path_walk`/`lookup_fast`/`step_into`/`path_openat`/`generic_permission`/`may_delete`；`fs/file.c#alloc_fd`/`fd_install`/`dup_fd`/`expand_fdtable`；`mm/filemap.c#generic_perform_write`/`filemap_read`/`filemap_get_pages`/`filemap_fault`；`mm/readahead.c#page_cache_sync_ra`/`page_cache_ra_unbounded`；`mm/page-writeback.c#balance_dirty_pages`/`domain_dirty_limits`/`do_writepages`；`fs/fs-writeback.c#wb_workfn`/`wb_writeback`；`fs/sync.c#vfs_fsync_range`/`vfs_fsync`/`sync_filesystem`；`fs/jbd2/commit.c#jbd2_journal_commit_transaction`；`fs/ext4/*`（`ext4_map_blocks`/`ext4_da_write_begin`/`ext4_ext_map_blocks`/`ext4_mb_new_blocks`/`ext4_dx_find_entry`/`ext4_sync_file`/`ext4_handle_error`）；`fs/xfs/*`（`xfs_bmapi_write`/`xlog_cil_commit`/`xfs_file_fsync`/`xfs_file_dio_write`）；`block/blk-core.c#submit_bio_noacct`、`block/blk-mq.c#blk_mq_submit_bio`、`block/blk-flush.c#blk_insert_flush`；`fs/iomap/direct-io.c#iomap_dio_rw`
- 内核文档：<https://docs.kernel.org/filesystems/>（ext4、xfs、btrfs、overlayfs、fsverity、fscrypt）、`Documentation/filesystems/path-lookup.rst`、`Documentation/admin-guide/mm/concepts.rst`
- man7：`open(2)`、`write(2)`、`fsync(2)`、`fdatasync(2)`、`sync(2)`、`syncfs(2)`、`sync_file_range(2)`、`mmap(2)`、`rename(2)`、`link(2)`、`unlink(2)`、`stat(2)`、`fallocate(2)`
- ext4 wiki：<https://ext4.wiki.kernel.org/>（extent、delalloc、mballoc、htree、journal 选项）；XFS：<https://docs.kernel.org/filesystems/xfs/>；Btrfs：<https://btrfs.readthedocs.io/>
- POSIX.1-2024（IEEE Std 1003.1-2024）：`fsync`、`rename`、`unlink`、`mmap` 的语义
- 兄弟专题：[总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md)（SSD/FTL/写放大/PLP）、[虚拟内存与分页](virtual-memory-and-paging.md)（页表/缺页/mmap）、[Redis 常见面试题总结](../redis/summary.md)（AOF fsync 口径）、[Redis 持久化：RDB 与 AOF](../redis/persistence-rdb-and-aof.md)、[Kafka 为什么快](../kafka/high-performance-and-zero-copy.md)（页缓存与零拷贝）

---

## 附：一页速记

**抽象层**
1. fd 是每进程表的下标；`struct file` 是打开实例（`f_pos`/`f_flags`/`f_count`）；inode 是文件本身（`i_nlink`/`i_size`/`i_mapping`）。
2. `fork`/`dup` 复制 fd 表、共享 `struct file`，所以共享偏移；两次 `open` 不共享。
3. `unlink` 只减 `i_nlink`；`nlink==0 && count==0` 才释放。fd 上限三层：`RLIMIT_NOFILE`、`nr_open`、`file-max`。

**VFS**
4. 四个对象：superblock / inode / dentry / file；四张操作表，外加 `address_space_operations`。页缓存挂在 `inode->i_mapping` 上。
5. 路径解析逐分量：`lookup_fast`（RCU + dcache）→ `lookup_slow`（`i_op->lookup`）；负 dentry 缓存「不存在」。

**磁盘布局**
6. ext4：块组 + extent + htree + delalloc + mballoc；inode 数 mkfs 时固定；默认 `data=ordered`。
7. XFS：AG + B+ 树 + 延迟日志（CIL）；大文件/高并发强，不能缩容。
8. Btrfs/ZFS：CoW + 校验和 + 快照；随机写碎片/写放大，数据库要关 CoW。

**一致性**
9. 三种破坏：撕裂写、顺序颠倒、部分事务；journal 用「先写日志、commit record、再 checkpoint」对抗。
10. `fsync` = 数据 + 元数据 + 设备 FLUSH；`fdatasync` 省 mtime/atime；`syncfs` 整个文件系统；`sync_file_range` 不保证持久。
11. rename 原子 ≠ 持久：临时文件 → `fsync(file)` → rename → `fsync(dir)`，四步缺一不可。
12. 数据库提交 = WAL `fsync` 返回；组提交合并多次 fsync；Redis AOF `everysec` 由后台线程每秒 fsync。

**页缓存**
13. `read`：命中拷贝、未命中预读；`write`：进页缓存即返回，回写时才分配（delalloc）。
14. 回写：`dirty_background_ratio=10%` 唤醒、`dirty_ratio=20%` 限流、5s 唤醒、30s 过期；`wb_workfn` 执行。
15. mmap 共享页缓存；`MAP_PRIVATE` CoW；truncate 后访问越界 `SIGBUS`。
16. `O_DIRECT` 绕缓存但要对齐、失去预读/合并，且不保证元数据持久。
17. page cache 属于文件不属于进程；mmap 才进 RSS，PSS 均摊。

**存储与容器**
18. bio → blk-mq → 调度器（none/mq-deadline/kyber/bfq）→ 驱动；NVMe 多用 `none`。
19. RAID5 小随机写惩罚 4 次 IO，RAID6 6 次；RAID 不是备份。
20. overlayfs：lower 只读 + upper 可写 + copy-up + whiteout；容器写大文件慢在 copy-up；`emptyDir` 默认落节点盘。

**排查**
21. `df` 满 `du` 小 → `lsof +L1`；`df -h` 有空间但写失败 → `df -i` 或 `ro` 挂载。
22. D 状态 → `/proc/<pid>/stack` + `iostat -x` + `/proc/pressure/io`；`%util` 100% ≠ 饱和。

**一句话**
> 文件系统的所有问题，最后都能归到三句话：**名字和 inode 是两回事，缓存和磁盘是两回事，提交和落盘是两回事**。
