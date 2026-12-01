这次我把文档体系扩展为四份相互关联的技术文档，而不只是记录执行过程。

内容会覆盖本次问题的根因、解决方案、技术原理、配置实现、风险控制、故障排查，以及后续可以扩展的企业级内存保护架构。

四份文档分别是：

1. **技术解决方案报告**：为什么 VMware 会被杀、如何解决、实施效果与遗留问题。
2. **系统运维技术文档**：完整配置、目录结构、命令、服务管理、恢复和故障排查。
3. **技术扩展设计文档**：动态 Scope 保护、内存压力监控、自动告警、保护策略和未来架构。
4. **知识点学习文档**：Linux 内存管理、Swap、OOM、cgroup、systemd-oomd、PSI 等核心原理和实验。

以下直接提供可保存的完整 Markdown 文档内容。

## 文档一：技术解决方案与运维实施报告

# VMware Workstation 内存保护技术解决方案与实施报告

**版本：** 1.0  
**日期：** 2026-12-01  
**系统：** Ubuntu Linux  
**虚拟化平台：** VMware Workstation 26.0.1  
**实施状态：** 基础部署完成，完整验收待进行

---

# 1. 项目概述

## 1.1 项目背景

在 Ubuntu 主机上同时运行多台 VMware 虚拟机时，主机物理内存可能出现较高压力。

此前运行过程中，VMware Workstation 曾被 systemd-oomd 主动终止，造成虚拟机工作中断。

本项目的目标不是降低虚拟机资源配置，而是从 Linux 内存管理、Swap、systemd-oomd 和 cgroup 管理机制入手，建立一套更可靠的 VMware 内存保护方案。

## 1.2 核心目标

1. 减少 VMware 被 systemd-oomd 主动终止的概率。
2. 将 Swap 容量扩展至约 40GB。
3. 自动识别 VMware 动态生成的 systemd Scope。
4. 自动为 VMware Scope 设置 `ManagedOOMPreference=omit`。
5. 将脚本和 systemd 服务配置统一存放在 `/etc`。
6. 保留 systemd-oomd 原有功能。
7. 不降低 server1～server5 的 CPU 和内存配置。

## 1.3 虚拟机资源配置

| 虚拟机 | CPU | 内存 |
|---|---:|---:|
| server1 | 6 vCPU | 6112 MB |
| server2 | 4 vCPU | 4096 MB |
| server3 | 2 vCPU | 2048 MB |
| server4 | 2 vCPU | 2048 MB |
| server5 | 2 vCPU | 2048 MB |

以上配置作为本项目的固定约束，不通过减少虚拟机资源来解决内存问题。

---

# 2. 故障根因分析

## 2.1 systemd-oomd 主动终止 VMware

此前系统日志出现：

```text
Killed /user.slice/user-1000.slice/user@1000.service/app.slice/app-gnome-vmware-workstation-10745.scope
```

另一次记录显示：

```text
Current Memory Usage: 8G
```

并且用户级 cgroup 的内存压力超过 systemd-oomd 配置阈值。

这说明此前 VMware 被终止的直接原因是 systemd-oomd 的内存压力处理机制。

## 2.2 systemd-oomd 监控情况

此前检查到：

```text
Default Memory Pressure Limit: 60.00%
Default Memory Pressure Duration: 20s

Memory Pressure Monitored CGroup:
 /user.slice/user-1000.slice/user@1000.service

Memory Pressure Limit: 50.00%
Memory Pressure Duration: 20s
```

这表明用户级 cgroup 的内存压力超过相应阈值并持续一定时间后，systemd-oomd 可能选择其下属适合终止的 cgroup。

## 2.3 为什么 VMware 会被选中

VMware Workstation 的虚拟机进程通常占用较多内存。

当多个虚拟机同时运行时，VMware 所属 Scope 可能成为内存压力处理过程中被选择的对象。

需要注意：

- systemd-oomd 并不是简单按照进程内存大小决定一切。
- 它会结合 cgroup 层级、内存压力、Swap 使用情况和管理策略作出选择。
- VMware 被终止不代表 VMware 本身一定存在程序缺陷。
- 也不能仅凭单次内存使用量判断故障原因。

本次通过 systemd-oomd 日志确认了实际发生过主动终止。

---

# 3. 解决方案设计

本项目采用三层保护策略。

## 3.1 第一层：扩展 Swap

原有：

```text
/swap.img
```

容量：4GB。

新增：

```text
/swap-extra.img
```

容量：36GB。

最终容量：

```text
4GB + 36GB ≈ 40GB
```

Swap 的作用是为内存管理提供额外的后备空间，缓解部分物理内存压力。

它不是物理内存的替代品，也不能保证 VMware 不会被内核 OOM Killer 终止。

## 3.2 第二层：VMware Scope 保护

使用：

```ini
ManagedOOMPreference=omit
```

告诉 systemd-oomd 不要主动选择指定 VMware Scope 作为终止对象。

该设置针对当前 Scope 生效。

由于 VMware Scope 名称包含动态 PID，因此不能将名称写死在配置中。

## 3.3 第三层：自动检测与保护

创建自动保护脚本：

```text
/etc/vmware-oom-guard.sh
```

创建用户级 systemd 服务：

```text
/etc/systemd/user/vmware-oom-guard.service
```

脚本每隔 3 秒检查 VMware 主进程。

发现 VMware 后：

1. 读取进程 cgroup。
2. 提取动态 Scope 名称。
3. 检查 Scope 状态。
4. 查询 ManagedOOMPreference。
5. 必要时自动设置为 omit。

---

# 4. 实施结果

## 4.1 Swap 状态

当前记录：

```text
NAME            TYPE SIZE USED PRIO
/swap.img       file   4G 1.5G   -1
/swap-extra.img file  36G 1.1M    0
```

新增 Swap 优先级高于原 Swap。

## 4.2 fstab 配置

```fstab
/swap.img none swap sw 0 0
/swap-extra.img none swap sw,pri=0 0 0
```

新增 Swap 已配置开机自动启用。

## 4.3 自动保护服务

服务状态：

```text
Loaded: loaded
Active: active (running)
```

监控进程：

```text
175587 bash /etc/vmware-oom-guard.sh
```

## 4.4 VMware 保护状态

实际检查：

```text
Id=app-gnome-vmware\x2dworkstation-152366.scope
ActiveState=active
ManagedOOMPreference=omit
```

当前 VMware Scope 已经获得 systemd-oomd 保护。

## 4.5 配置检查

已完成：

- Bash 脚本语法检查。
- systemd 服务配置检查。
- systemd 用户级服务启动检查。
- 服务启动依赖检查。
- VMware 当前 Scope 保护状态检查。
- systemd-oomd 运行状态检查。

---

# 5. 风险分析

## 5.1 仍然存在内核 OOM 风险

`ManagedOOMPreference=omit` 只针对 systemd-oomd 的主动选择。

它不等于：

```text
OOM_DISABLE
```

也不代表内核永远不会终止 VMware。

## 5.2 Swap 过度使用风险

当物理内存不足时，Linux 可能将部分内存页交换到 Swap。

如果频繁进行 Swap 换入和换出，系统可能出现：

- VMware 响应变慢。
- 虚拟机磁盘操作变慢。
- 桌面卡顿。
- SSH 操作延迟。
- 整体系统性能下降。

## 5.3 自动保护存在轮询时间窗口

脚本每 3 秒检查一次 VMware。

因此从 VMware 启动到 Scope 获得保护之间，存在一定时间窗口。

如果 systemd-oomd 在保护设置之前触发，仍然存在风险。

后续可考虑使用事件驱动方式进一步缩短窗口。

## 5.4 用户会话生命周期

目前使用用户级 systemd 服务。

当前：

```text
Linger=no
```

因此用户注销后，用户管理器可能停止，自动保护服务也可能停止。

重新登录后应由 default.target 重新启动，但仍需实际验证。

---

# 6. 验收情况

| 项目 | 状态 |
|---|---|
| 40GB Swap 运行配置 | 已通过 |
| fstab 自动挂载配置 | 已配置，重启验收待完成 |
| 自动保护脚本 | 已通过语法检查 |
| systemd 服务配置 | 已通过检查 |
| 用户级服务启动 | 已通过 |
| 当前 VMware Scope 保护 | 已通过 |
| VMware 重新启动测试 | 待完成 |
| 新 Scope 自动保护测试 | 待完成 |
| 注销重新登录测试 | 待完成 |
| 五台虚拟机并行压力测试 | 待完成 |

---

# 7. 最终结论

本次部署完成了 VMware Workstation 的基础 OOM 自动保护体系。

已经实现：

- Swap 扩容。
- VMware Scope 保护。
- 自动检测 VMware 主进程。
- 自动识别动态 Scope。
- 自动设置 ManagedOOMPreference。
- 用户级 systemd 自动启动。
- `/etc` 集中管理配置。

目前不能宣称 VMware 已经完全不会被 OOM 终止。

最终验收仍需要完成 VMware 重启、新 Scope 自动保护、重新登录和五台服务器并行压力测试。

**项目结论：基础部署成功，完整稳定性验收进行中。**

## 文档二：系统运维与技术扩展设计

# VMware OOM 保护系统运维与技术扩展设计

**版本：** 1.0  
**文档类型：** 系统运维与架构设计  
**适用环境：** Ubuntu + VMware Workstation + systemd

---

# 1. 系统目录结构

当前部署文件：

```text
/etc/
├── fstab
├── fstab.backup-for-defend-OOM-to-add-36G-SWAP
├── swap.img
├── swap-extra.img
├── vmware-oom-guard.sh
└── systemd/
    └── user/
        ├── vmware-oom-guard.service
        └── default.target.wants/
            └── vmware-oom-guard.service
```

说明：

- `/etc/vmware-oom-guard.sh`：自动保护脚本。
- `/etc/systemd/user/vmware-oom-guard.service`：用户级 systemd 服务。
- `default.target.wants/`：默认启动目标依赖链接。
- `/etc/fstab`：Swap 开机自动启用配置。

---

# 2. 日常运维

## 2.1 检查服务

```bash
systemctl --user status vmware-oom-guard.service --no-pager
```

## 2.2 检查保护状态

```bash
PID=$(pgrep -n -f '^/usr/lib/vmware/bin/vmware$')

if [ -n "$PID" ]; then
    CGROUP=$(awk -F: '$1=="0"{print $3}' "/proc/$PID/cgroup")
    UNIT=$(basename "$CGROUP")

    systemctl --user show "$UNIT" \
        -p ActiveState \
        -p ManagedOOMPreference
fi
```

## 2.3 查看日志

```bash
journalctl -t vmware-oom-guard -n 100 --no-pager
```

```bash
journalctl --user -u vmware-oom-guard.service \
    -n 100 --no-pager
```

## 2.4 查看内存

```bash
free -h
```

## 2.5 查看 Swap

```bash
swapon --show
```

## 2.6 查看内存压力

```bash
cat /proc/pressure/memory
```

## 2.7 查看系统 OOM 日志

```bash
journalctl -u systemd-oomd -b --no-pager
```

---

# 3. 故障排查手册

## 3.1 自动保护服务没有运行

检查：

```bash
systemctl --user status vmware-oom-guard.service
```

如果服务停止：

```bash
systemctl --user restart vmware-oom-guard.service
```

查看错误：

```bash
journalctl --user -u vmware-oom-guard.service \
    -n 100 --no-pager
```

## 3.2 VMware 没有被检测到

检查：

```bash
pgrep -a -f '^/usr/lib/vmware/bin/vmware$'
```

如果没有输出：

1. 确认 VMware Workstation 是否启动。
2. 检查实际 VMware 主进程路径。
3. 检查是否更换了启动方式。
4. 根据新进程路径调整检测逻辑。

## 3.3 Scope 没有设置 omit

检查：

```bash
PID=$(pgrep -n -f '^/usr/lib/vmware/bin/vmware$')

cat "/proc/$PID/cgroup"
```

提取 Scope：

```bash
CGROUP=$(awk -F: '$1=="0"{print $3}' "/proc/$PID/cgroup")
UNIT=$(basename "$CGROUP")
```

查询：

```bash
systemctl --user show "$UNIT" \
    -p ActiveState \
    -p ManagedOOMPreference
```

如果不是 omit，检查：

```bash
journalctl --user -u vmware-oom-guard.service \
    -n 100 --no-pager
```

## 3.4 Swap 没有自动启用

检查：

```bash
sudo findmnt --verify --verbose

swapon --show

grep -n swap /etc/fstab
```

不要在系统内存紧张时贸然执行 swapoff。

## 3.5 systemd-oomd 再次杀死 VMware

检查：

```bash
journalctl -u systemd-oomd -b -o cat --no-pager
```

重点确认：

- 被杀 cgroup 路径。
- 被杀对象是否是 VMware Scope。
- 当时的内存压力。
- 当时 Swap 使用情况。
- VMware Scope 的 `ManagedOOMPreference`。

不要直接通过关闭 systemd-oomd 处理问题。

---

# 4. 自动保护系统的技术局限

当前方案使用轮询机制。

```text
VMware 启动
    |
    v
创建动态 Scope
    |
    v
保护脚本每 3 秒检查
    |
    v
读取 /proc/PID/cgroup
    |
    v
提取 Scope 名称
    |
    v
systemctl --user show
    |
    v
判断 ManagedOOMPreference
    |
    v
设置 omit
```

主要问题是：

**保护并非在 Scope 创建的同一瞬间发生。**

如果内存压力很高，3 秒轮询窗口可能产生风险。

后续应考虑事件驱动架构。

---

# 5. 技术扩展路线

## 阶段一：基础保护

当前已经完成：

- Swap 扩容。
- VMware Scope 自动检测。
- ManagedOOMPreference 自动设置。
- systemd 用户级服务。
- `/etc` 集中管理。

## 阶段二：事件驱动保护

目标：

减少轮询带来的时间窗口。

可研究：

- systemd D-Bus 事件。
- systemd unit 生命周期事件。
- cgroup 事件监控。
- VMware 进程启动事件。
- Scope 创建与启动事件。

建议设计：

```text
systemd / D-Bus 事件
        |
        v
检测 VMware Scope 创建
        |
        v
确认 Scope 已经可管理
        |
        v
设置 ManagedOOMPreference=omit
        |
        v
验证属性
        |
        v
记录审计日志
```

实现前必须验证事件订阅和 Scope 创建时序，不能只依赖理论设计。

## 阶段三：内存压力监控

增加独立监控模块：

```text
Memory Monitor
    |
    +-- MemAvailable
    |
    +-- Swap Used
    |
    +-- PSI Memory
    |
    +-- vmstat si/so
    |
    +-- systemd-oomd 状态
    |
    +-- VMware 进程状态
```

监控目标：

1. 识别物理内存不足。
2. 识别持续 Swap 换页。
3. 识别内存 PSI 压力。
4. 识别 VMware 异常退出。
5. 识别 systemd-oomd 终止事件。

## 阶段四：自动告警

可以扩展：

- 桌面通知。
- 系统日志。
- 邮件通知。
- Webhook 通知。
- Prometheus 指标。
- Grafana 仪表板。

告警内容：

```text
VMware Memory Warning

MemAvailable: 低于设定阈值
Swap Usage: 持续增长
Memory PSI: 出现持续压力
VMware Scope: active
ManagedOOMPreference: omit
```

告警不能只依据 Swap 使用百分比，因为 Swap 中可能存在暂时没有被访问的历史页面。

## 阶段五：资源管理和容量规划

未来可以增加：

- 虚拟机资源清单。
- 各虚拟机运行状态。
- VMware VMX 进程与虚拟机映射。
- 内存使用趋势。
- 同时运行虚拟机数量。
- 主机可用内存预测。

特别注意：

不能简单将五台虚拟机配置内存相加，然后认为主机必须拥有完全相同数量的物理内存。

实际使用情况还受到以下因素影响：

- Guest 实际内存使用。
- VMware 内存管理策略。
- 虚拟机内存预留。
- 内存共享。
- Ballooning。
- Swap。
- 主机文件缓存。
- 内存映射和共享内存。

需要根据实际监控数据进行容量规划。

---

# 6. 建议的最终架构

```text
                 Ubuntu Host
                      |
        +-------------+-------------+
        |             |             |
        v             v             v
   VMware        Memory Monitor   systemd-oomd
 Workstation          |             |
        |             |             |
        v             v             |
  Dynamic Scope   PSI / Swap        |
        |         / MemAvailable    |
        |             |             |
        +-------------+-------------+
                      |
                      v
             VMware Protection
                      |
                      v
           ManagedOOMPreference
                      |
                      v
                    omit
                      |
                      v
               Audit / Logging
                      |
                      v
                Alert System
```

---

# 7. 安全设计原则

1. 不关闭 systemd-oomd。
2. 不随意修改内核 OOM 策略。
3. 不轻易将 VMware 设置为 `oom_score_adj=-1000`。
4. 不随意设置整个 user.slice 为不可终止。
5. 不在虚拟机工作期间执行危险的 Swap 操作。
6. 不自动杀死虚拟机释放内存。
7. 不擅自修改 server1～server5 的 CPU 和内存。
8. 所有自动化操作必须有日志。
9. 所有配置变更必须有备份。
10. 重要变更必须经过验证。

---

# 8. 后续版本规划

| 版本 | 目标 |
|---|---|
| v1.0 | 基础 Swap 和 VMware Scope 自动保护 |
| v1.1 | 动态 Scope 重启验收 |
| v1.2 | 注销重新登录验收 |
| v2.0 | 事件驱动保护 |
| v2.1 | PSI 内存压力监控 |
| v2.2 | 自动告警 |
| v3.0 | VMware 资源监控平台 |
| v3.1 | 长期趋势分析 |
| v4.0 | 自动化容量规划 |

**最终方向：从单一 VMware OOM 保护脚本，发展为可审计、可监控、可扩展的 Linux 虚拟化主机内存保护系统。**

## 文档三：Linux 内存管理与 OOM 知识点学习手册

# Linux 内存管理、Swap、OOM、cgroup 与 systemd-oomd 知识点学习手册

**版本：** 1.0  
**学习方向：** Linux 系统管理、虚拟化、内存管理、systemd、性能分析

---

# 第一章：Linux 内存管理基础

## 1.1 什么是物理内存

物理内存（RAM）是计算机实际安装的内存硬件。

Linux 内核负责管理物理内存，并将其分配给：

- 用户进程。
- 内核本身。
- 文件缓存。
- 共享内存。
- 内存映射。
- 虚拟机进程。

查看：

```bash
free -h
```

查看详细信息：

```bash
cat /proc/meminfo
```

## 1.2 MemTotal

表示 Linux 可以管理的总内存。

```bash
grep MemTotal /proc/meminfo
```

硬件安装 16GB 内存，并不代表 Linux 的 `MemTotal` 一定显示完整的 16GiB。

硬件保留区域和单位换算都会影响显示。

## 1.3 MemFree

表示当前完全空闲的物理内存。

```bash
grep MemFree /proc/meminfo
```

注意：

MemFree 很低不一定代表系统内存不足。

Linux 会尽可能利用空闲内存进行文件缓存。

## 1.4 MemAvailable

表示内核估算的可供新程序使用的内存量。

```bash
grep MemAvailable /proc/meminfo
```

它通常比单独观察 MemFree 更有参考价值。

例如：

```text
MemFree:       500 MB
MemAvailable:  2.2 GB
```

这并不意味着系统只剩下 500MB 可用内存。

部分缓存可以在需要时回收。

## 1.5 Cached

文件缓存。

Linux 使用空闲内存缓存文件数据，以提高访问速度。

必要时可以回收其中一部分。

## 1.6 Shmem

共享内存相关统计。

```bash
grep Shmem /proc/meminfo
```

它可能涉及：

- tmpfs。
- 共享内存。
- 内存文件系统。
- 共享映射。

不能仅凭 Shmem 数值就断言所有共享内存都来自 VMware。

---

# 第二章：Swap 交换空间

## 2.1 什么是 Swap

Swap 是 Linux 用于存放部分内存页面的交换空间。

它可以是：

- 独立磁盘分区。
- Swap 文件。

本项目使用的是 Swap 文件。

## 2.2 创建 Swap 文件

示例：

```bash
sudo fallocate -l 4G /swap-example.img

sudo chmod 600 /swap-example.img

sudo mkswap /swap-example.img

sudo swapon /swap-example.img
```

## 2.3 查看 Swap

```bash
swapon --show
```

```bash
free -h
```

## 2.4 Swap 优先级

查看：

```bash
swapon --show --output=NAME,SIZE,USED,PRIO
```

优先级数值越高，通常越优先使用。

例如：

```text
/swap-extra.img 36G 0B - 0
/swap.img        4G 0B -1
```

这里 0 高于 -1。

## 2.5 Swappiness

查看：

```bash
sysctl vm.swappiness
```

`vm.swappiness` 影响内核在内存回收过程中对 Swap 的使用倾向。

它不是：

- Swap 使用百分比。
- Swap 容量。
- 内存不足阈值。
- 保证不使用 Swap 的开关。

不应只为了让 `free` 显示 Swap 使用量下降，就随意修改这个参数。

## 2.6 Swap Thrashing

当系统持续频繁地将内存页面换入和换出时，可能发生严重的 Swap 压力。

查看：

```bash
vmstat 1 10
```

重点观察：

| 字段 | 含义 |
|---|---|
| si | 每秒从 Swap 换入的内存量 |
| so | 每秒换出到 Swap 的内存量 |

如果 si、so 长时间持续较高，可能意味着系统正在经历严重的内存压力。

但需要结合实际负载判断。

---

# 第三章：Linux OOM 机制

## 3.1 什么是 OOM

OOM 是 Out Of Memory 的缩写。

表示系统或某个内存管理范围无法满足新的内存分配需求。

Linux 可能需要选择进程终止，以释放内存。

## 3.2 Kernel OOM Killer

Linux 内核自身拥有 OOM Killer。

当内核判断无法继续满足内存分配需求时，可能触发 OOM Killer。

查看：

```bash
journalctl -k -b | grep -i -E 'oom|out of memory|killed process'
```

## 3.3 oom_score

查看进程：

```bash
cat /proc/PID/oom_score
```

这个值用于反映进程在内核 OOM 选择中的相对倾向。

## 3.4 oom_score_adj

查看：

```bash
cat /proc/PID/oom_score_adj
```

它允许调整进程被内核 OOM Killer 选择的倾向。

需要谨慎使用。

将关键进程设置为极端保护，可能导致其他重要进程被选择。

因此不应该轻易设置：

```text
-1000
```

尤其不应未经评估就对整个桌面或虚拟化系统使用。

---

# 第四章：systemd-oomd

## 4.1 systemd-oomd 是什么

systemd-oomd 是 systemd 提供的用户空间内存压力管理服务。

它可以监控 cgroup 内存压力，并在满足配置条件时主动终止某些 cgroup。

它与 Linux 内核 OOM Killer 不是同一个机制。

## 4.2 查看服务状态

```bash
systemctl status systemd-oomd
```

## 4.3 查看配置

```bash
oomctl
```

```bash
systemd-analyze cat-config systemd/oomd.conf
```

## 4.4 查看日志

```bash
journalctl -u systemd-oomd -b --no-pager
```

## 4.5 ManagedOOMPreference

systemd 可以通过 cgroup 的管理属性影响 systemd-oomd 的选择。

本项目使用：

```ini
ManagedOOMPreference=omit
```

含义：

要求 systemd-oomd 在选择终止对象时忽略对应 cgroup。

注意：

这不是内核 OOM Killer 的绝对保护。

## 4.6 为什么不建议关闭 systemd-oomd

关闭 systemd-oomd 可能减少某一类主动终止行为，但也会失去原有的内存压力管理机制。

系统仍然可能触发内核 OOM。

更合理的方式通常是：

- 保留 systemd-oomd。
- 识别关键工作负载。
- 评估 cgroup 保护策略。
- 监控内存压力。
- 避免全局性关闭保护机制。

---

# 第五章：cgroup 和 systemd Scope

## 5.1 什么是 cgroup

cgroup 是 Linux Control Groups 的简称。

它用于对一组进程进行资源管理和统计。

主要涉及：

- CPU。
- 内存。
- IO。
- 进程数量。
- 资源限制。

## 5.2 cgroup v2

查看：

```bash
stat -fc %T /sys/fs/cgroup
```

如果显示：

```text
cgroup2fs
```

说明当前使用统一层级的 cgroup v2。

## 5.3 Scope 和 Service 的区别

systemd 中常见两种单元：

### Service

由 systemd 管理生命周期的服务。

例如：

```text
vmware-oom-guard.service
```

### Scope

通常用于管理由 systemd 之外的程序启动、但被 systemd 纳入管理的一组进程。

例如：

```text
app-gnome-vmware\x2dworkstation-152366.scope
```

VMware Workstation 从 GNOME 桌面启动时，可能被放入动态 Scope。

## 5.4 查看进程所属 cgroup

```bash
cat /proc/PID/cgroup
```

示例：

```text
0::/user.slice/user-1000.slice/user@1000.service/app.slice/app-gnome-vmware\x2dworkstation-152366.scope
```

通过这个路径可以识别 VMware 所属 Scope。

## 5.5 为什么不能写死 Scope 名称

VMware 每次启动时，Scope 名称可能包含不同 PID。

例如：

```text
app-gnome-vmware-workstation-10000.scope
```

下一次：

```text
app-gnome-vmware-workstation-20000.scope
```

所以应当动态读取 `/proc/PID/cgroup`，而不是固定写死某个 Scope。

---

# 第六章：Linux PSI 内存压力指标

## 6.1 什么是 PSI

PSI 是 Pressure Stall Information。

它用于描述任务因为资源不足而发生等待的情况。

Linux 支持：

- CPU PSI。
- Memory PSI。
- IO PSI。

## 6.2 查看内存 PSI

```bash
cat /proc/pressure/memory
```

示例：

```text
some avg10=0.00 avg60=0.45 avg300=4.29 total=...
full avg10=0.00 avg60=0.00 avg300=0.12 total=...
```

## 6.3 some 和 full

`some`：

表示至少有部分任务因为内存压力而停滞。

`full`：

表示所有非空闲任务都因该资源压力而停滞的时间统计。

## 6.4 avg10、avg60、avg300

分别表示不同时间窗口的压力平均值。

- avg10：最近约 10 秒。
- avg60：最近约 60 秒。
- avg300：最近约 300 秒。

PSI 比单纯查看内存使用率更能体现系统实际受到的压力。

---

# 第七章：systemd 用户级服务

## 7.1 用户级 systemd

每个用户通常有独立的 systemd 用户管理器。

查看：

```bash
systemctl --user
```

它与系统级 systemd 管理器不同。

## 7.2 用户级服务目录

系统全局用户服务配置可以放在：

```text
/etc/systemd/user/
```

当前用户自己的服务配置通常可以放在：

```text
~/.config/systemd/user/
```

本项目按照集中管理要求使用：

```text
/etc/systemd/user/
```

## 7.3 服务文件

典型结构：

```ini
[Unit]
Description=Example Service

[Service]
Type=simple
ExecStart=/usr/local/bin/example.sh
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```

## 7.4 daemon-reload

修改服务文件后执行：

```bash
systemctl --user daemon-reload
```

让用户级 systemd 重新读取配置。

## 7.5 enable 与 start

`enable`：

配置服务在相应启动目标到达时自动启动。

`start`：

立即启动服务。

`enable --now`：

同时执行启用和启动。

## 7.6 Linger

查看：

```bash
loginctl show-user "$USER" -p Linger
```

`Linger=yes` 通常允许用户管理器在没有登录会话时继续运行。

但启用 Linger 也会改变用户级服务的生命周期和后台资源使用行为。

不能为了一个保护脚本就不经评估地启用。

---

# 第八章：VMware 内存管理知识

## 8.1 Guest Memory

虚拟机配置的内存，是虚拟机操作系统可使用的虚拟硬件内存容量。

例如：

```text
server1: 6112 MB
```

不代表宿主机此刻必然为它实际使用了完全相同数量的物理内存。

## 8.2 Guest 内存与 Host 内存

需要区分：

- 虚拟机配置内存。
- 虚拟机实际使用内存。
- VMware 进程内存。
- 宿主机物理内存。
- Swap 使用量。

这些数据不能简单等同。

## 8.3 Ballooning

VMware 可以通过 Ballooning 机制协调 Guest 和 Host 之间的内存压力。

在支持相应驱动的 Guest 中，VMware Tools 可能参与内存回收协调。

## 8.4 内存共享

虚拟化平台可能通过共享机制减少重复数据占用。

但不能假定所有虚拟机内存都能够共享。

## 8.5 虚拟机并发容量

不能只通过：

```text
所有虚拟机配置内存之和
```

直接推算主机实际内存需求。

应结合：

- Guest 实际负载。
- VMware 内存开销。
- Host 系统开销。
- 内存缓存。
- Ballooning。
- Swap。
- PSI。
- 并行运行时间。

建立实际容量模型。

---

# 第九章：实验与学习命令

## 实验一：观察物理内存

```bash
free -h

cat /proc/meminfo
```

学习目标：

理解 MemFree、MemAvailable、Cached 和 Shmem。

## 实验二：观察 Swap

```bash
swapon --show

vmstat 1 10
```

学习目标：

理解 Swap 使用情况及换页活动。

## 实验三：观察 OOM 日志

```bash
journalctl -u systemd-oomd -b --no-pager
```

学习目标：

区分 systemd-oomd 和内核 OOM Killer。

## 实验四：观察 cgroup

```bash
PID=$(pgrep -n -f '^/usr/lib/vmware/bin/vmware$')

cat "/proc/$PID/cgroup"
```

学习目标：

理解进程和 cgroup 的关系。

## 实验五：观察 PSI

```bash
cat /proc/pressure/memory
```

学习目标：

理解内存压力和任务停滞之间的关系。

## 实验六：观察 systemd 用户级服务

```bash
systemctl --user status vmware-oom-guard.service

systemctl --user list-dependencies default.target
```

学习目标：

理解用户级 systemd 的服务生命周期。

---

# 第十章：知识点总结

| 知识点 | 核心作用 |
|---|---|
| RAM | 物理内存 |
| MemAvailable | 估算可用内存 |
| Cached | 文件缓存 |
| Shmem | 共享内存统计 |
| Swap | 交换空间 |
| Swappiness | 影响 Swap 使用倾向 |
| si / so | Swap 换入和换出活动 |
| OOM | 内存分配无法满足时的处理机制 |
| Kernel OOM Killer | 内核 OOM 处理机制 |
| systemd-oomd | 用户空间内存压力管理 |
| cgroup | 进程组资源管理 |
| cgroup v2 | 统一层级资源控制 |
| Scope | 一组由 systemd 管理的进程 |
| Service | systemd 管理的服务 |
| ManagedOOMPreference | systemd-oomd 选择偏好 |
| PSI | 资源压力停滞信息 |
| Linger | 用户管理器生命周期控制 |

---

# 第十一章：学习路线

建议按照以下顺序深入学习：

1. Linux 物理内存与虚拟内存。
2. Page Cache 与内存回收。
3. Swap 和 Swappiness。
4. Linux OOM Killer。
5. systemd-oomd。
6. cgroup v2。
7. systemd Service 和 Scope。
8. ManagedOOMPreference。
9. PSI 内存压力。
10. VMware Guest/Host 内存管理。
11. systemd D-Bus 和事件驱动自动化。
12. Linux 性能监控与容量规划。

最终学习目标：

不仅能够修复 VMware 被 OOM 杀死的问题，还能够理解 Linux 内存管理机制，并独立设计、部署和维护具有监控、告警和自动保护能力的虚拟化主机。

---

### 三份文档之间的关系

| 文档 | 主要用途 | 适用场景 |
|---|---|---|
| 技术解决方案与实施报告 | 记录问题、根因、解决过程和验收情况 | 项目归档、技术复盘 |
| 系统运维与技术扩展设计 | 日常管理、排障、升级和架构扩展 | 实际运维 |
| Linux 内存管理知识点手册 | 学习底层原理和实验 | 系统管理学习 |

### 后续建议

这套文档还可以继续发展成一个完整的 Linux 内存管理专题，下一阶段建议重点补充：

- **cgroup v2 深入实战**：`memory.min`、`memory.low`、`memory.high`、`memory.max`、`memory.events`。
- **systemd-oomd 深入实战**：压力阈值、监控范围、保护策略和决策过程。
- **PSI 自动化监控**：使用 Python 采集内存压力并实现分级告警。
- **D-Bus 事件驱动**：从每 3 秒轮询升级到事件驱动的 VMware Scope 保护。
- **VMware 内存容量规划**：针对五台服务器建立实际内存使用模型。

其中最值得优先做的是 **cgroup v2 与 systemd-oomd 深入实战**，因为它们直接决定了这套 VMware 保护系统下一阶段能达到的可靠性。
