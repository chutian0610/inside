# inside

`inside` 是一个用于观察 Linux 内部状态的 Rust 工具集。项目目标是从 CPU、内存、NUMA、page 等基础资源数据开始，逐步深入到进程与进程内存分析，帮助回答“系统为什么处于当前状态”的问题。

## 定位

`inside` 不是另一个 `top`、`htop` 或通用 dashboard。它更关注 Linux 内核暴露的结构化事实和可解释的资源状态：

- CPU topology、cache、frequency 与运行统计
- 内存总量、使用分布、zone、page 类型、huge pages
- NUMA topology、node 内存、CPU 亲和性与 distance
- 进程调度位置、内存占用、映射和 page 相关行为
- JVM 等常驻服务的 RSS 构成、内存映射归类与 NUMA 物理页分布

项目名 `inside` 表示进入系统内部观察资源结构和运行机制。

## 当前阶段

项目仍处于设计阶段，尚未实现核心功能。

第一阶段目标是一个 Linux 上的只读监控工具：

```text
inside cpu      # CPU topology / cache / usage 基础视图
inside memory   # memory overview / zone / page / huge page 状态
inside numa     # NUMA node / cpulist / meminfo / distance
```

所有命令计划支持 `table` 和 `json` 输出，便于人和脚本消费。

## 路线图

### 1. 主机资源观察

优先实现只读数据获取和解析：

```text
/proc/cpuinfo
/proc/meminfo
/proc/vmstat
/proc/buddyinfo
/proc/pagetypeinfo
/proc/zoneinfo
/sys/devices/system/cpu
/sys/devices/system/node
```

这一阶段不改系统状态，只读取和解释内核已经暴露的数据。

### 2. 进程观察

在主机资源视图稳定后，逐步扩展到进程：

```text
/proc/<pid>/status
/proc/<pid>/stat
/proc/<pid>/statm
/proc/<pid>/maps
/proc/<pid>/smaps
/proc/<pid>/smaps_rollup
```

关注内容包括 CPU affinity、调度状态、RSS/PSS、匿名页、file-backed page 和 NUMA placement。

### 3. JVM 内存映射分析

JVM 的 RSS 不能只用一个总量解释。`inside` 计划解析单个 JVM 进程的 `/proc/<pid>/smaps`，把数千行内存映射聚合为可解释的分类：

```text
anonymous heap-like       疑似 JVM heap 或其他大型匿名分配
64 MiB glibc arenas       疑似 glibc malloc arena / 碎片化堆外内存
jar / so mappings         JVM 映射的 jar、native library、class files
other file-backed pages   MappedByteBuffer、mmap 数据文件、共享库等
thread stacks / metadata  线程栈、Metaspace、CodeCache 等可继续细分
```

聚合输出会保留每个分类的总量、RSS、PSS、匿名页、私有页和映射数量，并展示代表性地址区间，而不是把几千行 smaps 原样输出给用户。

这个场景可以回答的问题包括：

- JVM RSS 为什么远大于或远小于 `-Xmx`
- 堆外内存中有多少疑似来自 glibc arena
- 多个 64 MiB arena 是否存在明显的碎片化
- `.jar`、`.so` 或 MappedByteBuffer 占用了多少 RSS
- Metaspace、CodeCache、thread stack 是否还需要单独分析

这些分类默认是启发式归类，不会声称已经精确还原 JVM 内部结构。第一版应以稳定解析和可复核的分类为主；后续可以结合 JVM 参数、GC 日志、symbols 和 JVM TI 做更精确解释。

### 4. NUMA 物理页分布

对同一个进程，还可以读取 `/proc/<pid>/numa_maps`，统计匿名页和关键映射在各 NUMA node 上的物理页分布：

```text
address  policy  pages  N0  N1  N2  N3
```

聚合目标包括：

- 进程整体匿名页的 NUMA 分布
- 疑似 JVM heap 区域的 NUMA 分布
- 64 MiB arena 区域的 NUMA 分布
- file-backed 映射的 NUMA 分布
- local / remote 访问的潜在倾斜

这可以用于检查 JVM 是否出现 CPU 与内存跨 NUMA node 放置、heap 集中在一个 node、或匿名页在多个 node 间过度分散的问题。真实多 NUMA 验证需要在 x86_64 Linux 上进行。

### 5. 实验程序集

后续计划提供独立的实验程序集合，暂定名 `inside-lab`。

实验可以申请 CPU、内存等资源，用于观察 page fault、THP、NUMA locality 等行为，但边界是：

- 不修改 `/proc/sys`、`/sys` 或任何持久化系统配置
- 显式指定资源上限、线程数和运行时长
- 提供 `--dry-run`
- 进程结束后释放资源
- 默认使用保守的内存和时间上限

## 架构方向

计划使用 Rust workspace：

```text
crates/
  inside-core/   # Linux 数据源解析、稳定数据模型
  inside/        # 只读监控 CLI
  inside-lab/    # 可选实验程序集，后续实现
```

`inside-core` 负责把 Linux 接口解析成统一 snapshot 模型；CLI 只消费模型并渲染输出。

## 平台边界

Linux 是第一开发目标。

macOS 不会作为主要运行平台。macOS 没有 Linux 的 `/proc`、`/sys`、cgroup 和 NUMA 接口；其内存和 CPU 数据来自 `sysctl` 与 Mach API，语义也与 Linux 不同。未来如需 macOS 支持，应作为独立 provider 实现，而不是伪装成 Linux 数据源。

开发与验证环境分层如下：

```text
macOS / 编辑机
└── 代码编辑、workspace 管理、基于 Linux fixture 的解析测试

Linux 容器或 VM
└── Linux 编译、运行、只读接口验证

远程 x86_64 Linux
└── 真实 NUMA topology、生产形态和大内存场景验证
```

Apple Silicon 本地虚拟机通常只能看到单个 NUMA node，不能替代真实多 NUMA 机器的验证。

## 测试策略

解析器优先使用从真实 Linux 环境采集的 fixture 测试，而不是依赖运行在 macOS 上的模拟输出。

fixture 来源计划包括：

- 不同的内核版本
- 不同 CPU topology
- 有 NUMA 与无 NUMA 机器
- cgroup v2 环境
- 不同 huge page / THP 配置
- 典型 JVM 进程的 smaps / numa_maps 输出

fixture 应只保留必要文件，并避免包含敏感配置。

## 状态

当前仓库尚未建立实现，README 记录的是讨论后的初步设计方向。实现前还需要确定第一版数据范围、输出模型和 Linux 目标环境。
