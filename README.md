# shell脚本：
codex重构
- 一键给PVE添加CPU频率和各种温度显示，NVME硬盘，机械硬盘，固态硬盘信息
<img width="584" height="293" alt="PixPin_2026-10-29_19-47-24" src="https://github.com/user-attachments/assets/10eaee67-7989-47b8-9d8d-1abe09e92b72" />

- 
# V20261029 支持pve9.2.24版本
###

# V20260918 支持pve9.2.20版本

为 Proxmox VE 9.2 节点的 **Summary（概要）** 页面增加硬件状态信息：

- CPU 温度
- CPU 实时频率、当前最低/最高频率、调速器
- NVMe 温度、健康度、0E（介质错误数）、通电时长、通电次数、累计读写量和 SMART 状态

## 工作方式

脚本不会在 PVE 网页每次刷新时直接运行 sensors 或 smartctl。

它会创建一个 systemd 定时任务，每 60 秒采集一次硬件状态并保存到：

~~~text
/run/pve-hwstatus.json
~~~

随后，PVE Summary 页面正常轮询节点状态时只读取这个 JSON 缓存。因此即使某块 NVMe 的 SMART 查询较慢，也不会阻塞或拖慢网页管理界面。

脚本会修改以下 PVE 文件：

~~~text
/usr/share/perl5/PVE/API2/Nodes.pm
/usr/share/pve-manager/js/pvemanagerlib.js
~~~

首次安装前的原文件会备份至：

~~~text
/root/pve-hwstatus-backup/
~~~

## 要求

- Proxmox VE 9.2
- 使用 root 用户执行
- PVE 主机能访问 APT 软件源（首次安装依赖时需要）

脚本会按需安装：

~~~text
lm-sensors
smartmontools
python3
~~~

## 安装

将脚本上传到 PVE 主机，例如上传到 /root：

~~~bash
scp showtempcpufreq.sh root@PVE_IP:/root/
~~~

登录 PVE 后执行：

~~~bash
cd /root
chmod +x showtempcpufreq.sh
./showtempcpufreq.sh install
~~~

完成后，浏览器使用 Ctrl+Shift+R 或 Shift+F5 硬刷新，再打开节点的 Summary 页面。

如果 CPU 温度为空，请先检测传感器：

~~~bash
sensors-detect
sensors
~~~

## 验证与排错

查看缓存内容：

~~~bash
./showtempcpufreq.sh status
~~~

查看定时采集服务：

~~~bash
systemctl status pve-hwstatus-cache.timer
systemctl status pve-hwstatus-cache.service
~~~

手动立刻采集一次：

~~~bash
systemctl start pve-hwstatus-cache.service
~~~

查看最近的采集日志：

~~~bash
journalctl -u pve-hwstatus-cache.service -n 50 --no-pager
~~~

## 升级 PVE 后

pve-manager 升级可能覆盖被修改的 API 和前端文件。升级后重新执行：

~~~bash
cd /root
./showtempcpufreq.sh install
~~~

若升级前已经运行旧版脚本，或需要更新此脚本到新版本，先执行还原再安装：

~~~bash
./showtempcpufreq.sh restore
./showtempcpufreq.sh install
~~~

## 卸载

执行：

~~~bash
cd /root
./showtempcpufreq.sh restore
~~~

该操作会移除 PVE API/UI 补丁、systemd 定时任务、采集器和运行时缓存；依赖软件包以及 /root/pve-hwstatus-backup/ 中的备份会保留。

## 注意事项

- 每台 PVE 节点都需要分别安装。
- NVMe 统计依赖设备及驱动提供的 SMART 数据；不支持的字段会显示为 - 或 SMART unavailable。
- 此项目通过修改 PVE 的已安装文件实现 UI 扩展，不属于 Proxmox 官方功能；升级 PVE 后请检查页面并按需重新应用补丁。
- 本脚本不采集 CPU 功耗，不安装 linux-cpupower，也不修改 msr 模块或 SUID 权限。

#####################################
#####################################
#####################################
#####################################
本说明书依据提供的 showtempcpufreq.sh 源码编写，区分实际执行行为、操作步骤、风险及恢复方法。
一、功能与执行原理
功能一：硬件状态监控
CPU 温度

通过 lm-sensors 读取 CPU 温度


CPU 频率与调速器

读取各 CPU 频率，计算平均值、最低值、最高值及 governor


NVMe SMART

读取温度、健康度、介质错误、通电时间、读写量等


功能二：屏蔽订阅提示

修改 Proxmox 前端 JavaScript，阻止无有效订阅弹窗。

工作流程
systemd Timer

每 60 秒触发一次

Python 硬件采集器

sensors + cpufreq + smartctl

缓存文件

/run/pve-hwstatus.json

PVE 节点状态 API

读取缓存，不直接执行硬件扫描

PVE Web Summary 页面

展示硬件状态信息


核心设计： 将硬件扫描与网页请求分离，避免每次网页刷新都执行 SMART 检测和传感器读取。
二、执行前准备
1. 环境要求
项目	要求
PVE 版本	目标为 PVE 9.2
执行账户	root
Shell	Bash
Python	Python 3
网络	安装缺失依赖时需要访问软件源
硬件	支持读取 CPU 温度及 NVMe SMART
Web 服务	PVE pveproxy
2. 确认当前环境
登录 PVE 宿主机 Shell，执行：
# 查看 PVE 版本
pveversion -v

# 查看当前用户
whoami

# 查看 Python
python3 --version

# 查看传感器工具
command -v sensors

# 查看 SMART 工具
command -v smartctl

# 查看 NVMe 设备
ls -l /dev/nvme*


注意：
- 如果没有 NVMe 设备，NVMe 状态会显示 No NVMe device，不代表脚本安装失败。
- CPU 温度采集依赖传感器驱动和 lm-sensors 配置。
- 部分虚拟化或特殊 CPU 平台可能无法提供完整的频率、温度数据。
3. 保存脚本
将提供的脚本保存为：
/root/showtempcpufreq.sh


设置执行权限：
chmod 700 /root/showtempcpufreq.sh


检查脚本语法：
bash -n /root/showtempcpufreq.sh


没有输出通常表示 Bash 语法检查通过。
三、安装执行
第一步：执行安装
/root/showtempcpufreq.sh install


脚本会依次完成：
1. 检查 root 权限及 PVE 文件。
2. 检查并安装缺失的 lm-sensors、smartmontools、python3。
3. 备份三个原始 PVE 文件。
4. 创建 Python 硬件采集器。
5. 创建 systemd service 和 timer。
6. 修改节点状态 API。
7. 修改 PVE Summary 前端。
8. 修改订阅弹窗逻辑。
9. 重启 pveproxy。
第二步：检查安装结果
查看 systemd 定时器：
systemctl status pve-hwstatus-cache.timer


查看采集服务：
systemctl status pve-hwstatus-cache.service


查看定时任务：
systemctl list-timers pve-hwstatus-cache.timer


查看缓存：
/root/showtempcpufreq.sh status


也可以直接执行：
cat /run/pve-hwstatus.json


第三步：检查 Web 页面
重新登录 PVE Web 管理界面，进入：

Datacenter → 对应节点 → Summary

使用浏览器强制刷新：
- Windows/Linux：Ctrl + F5
- macOS：Cmd + Shift + R
正常情况下，节点 Summary 页面会新增三项：
显示项目	主要内容
温度(°C)	CPU 温度
CPU频率(GHz)	平均频率、最低/最高频率、调速器
NVMe状态	温度、健康度、介质错误、通电时间、读写量、SMART 状态
四、运行状态与数据说明
1. NVMe 健康度计算
脚本使用 NVMe SMART 中的 percentage_used 计算：
\[
健康度=100\%-Percentage\ Used
\]

例如：
Percentage Used	显示健康度
0%	100%
5%	95%
20%	80%
50%	50%
100%	0%
注意：这是根据厂商提供的寿命消耗指标计算的估算值，不是硬盘故障概率，也不是所有厂商统一定义的剩余健康百分比。
2. 数据更新机制
项目	更新机制
CPU 温度	每 60 秒采集
CPU 频率	每 60 秒采集
CPU 调速器	每 60 秒采集
NVMe SMART	每 60 秒采集
Web 页面	读取最近一次缓存
缓存文件位于：
/run/pve-hwstatus.json


由于 /run 通常是内存文件系统，主机重启后缓存会消失。脚本通过 systemd Timer 在启动后约 45 秒启动第一次采集。
五、故障排查
问题	排查命令	处理方法
没有缓存文件	ls -l /run/pve-hwstatus.json	手动启动采集服务
CPU 温度为空	sensors	检查传感器驱动和配置
CPU 频率为空	ls /sys/devices/system/cpu/cpu0/cpufreq/	检查 CPUFreq 是否提供接口
NVMe 信息为空	smartctl -a /dev/nvme0	检查设备及 SMART 读取权限
定时器没有运行	systemctl status pve-hwstatus-cache.timer	检查 systemd 服务
Web 页面没有显示	浏览器强制刷新	检查前端补丁和 API
常用日志查看：
journalctl -u pve-hwstatus-cache.service -n 100


journalctl -u pve-hwstatus-cache.timer -n 50


手动重新采集：
systemctl start pve-hwstatus-cache.service


检查 API 是否包含硬件状态字段：
pvesh get /nodes/$(hostname)/status --output-format json-pretty


查看返回结果中是否存在 hwstatus 字段。
六、卸载与恢复
1. 执行卸载
/root/showtempcpufreq.sh restore


脚本将：
1. 删除 Nodes.pm 中的后端补丁。
2. 删除 pvemanagerlib.js 中的前端补丁。
3. 恢复前端 Summary 原始高度。
4. 删除订阅弹窗屏蔽代码。
5. 停止并禁用 systemd Timer。
6. 删除采集器、Service、Timer 和缓存文件。
7. 重启 pveproxy。
2. 检查卸载结果
systemctl status pve-hwstatus-cache.timer


ls -l /run/pve-hwstatus.json


重新登录 PVE，确认三项硬件信息已经消失。
3. 备份文件位置
安装时创建的备份目录：
/root/pve-hwstatus-backup/


包含：
Nodes.pm.original
pvemanagerlib.js.original
proxmoxlib.js.original


重要
 当前源码的 restore 并不使用这三份备份进行恢复，而是通过正则表达式删除标记代码。因此，备份文件是额外的人工恢复保障，不应将 restore 理解为完整的原文件回滚。
七、升级后的维护
PVE 升级可能覆盖以下文件：
/usr/share/perl5/PVE/API2/Nodes.pm

/usr/share/pve-manager/js/pvemanagerlib.js

/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js


升级后建议：
1. 先确认 PVE 系统正常。
2. 检查原补丁是否还存在。
3. 检查当前版本的 JavaScript 和 Perl 文件结构。
4. 确认源码中的匹配锚点仍然适用。
5. 再决定是否重新安装。
不要假设旧版脚本可以直接适配未来的 PVE 版本。
八、安全性与风险评估
这是对 PVE 系统文件进行直接修改的补丁，不属于纯粹的独立监控插件。
风险项目	风险等级	说明
系统文件修改	中高	直接修改 PVE 核心文件
PVE 升级兼容性	高	升级可能覆盖补丁
Web 页面兼容性	中高	依赖 JavaScript 代码结构
SMART 采集	低至中	超时设置为 15 秒
CPU 传感器采集	低至中	超时设置为 8 秒
订阅提示屏蔽	中	依赖 Proxmox 前端内部实现
特别需要注意的四个问题
1. 安装不是事务性操作。

如果执行到中途失败，前面已经完成的修改不会自动全部撤销。发生异常后不要盲目重复执行，应先检查修改状态和备份。

2. 订阅弹窗屏蔽不是订阅授权。

它只是修改前端提示逻辑，不会获得企业订阅权限，也不会提供企业仓库访问权。

3. SMART 采集存在设备覆盖范围限制。

当前脚本只扫描 /dev/nvme数字 形式的 NVMe 控制器，不负责 SATA 硬盘、USB 硬盘及其他存储设备的监控。

4. 恢复功能需要特别谨慎。

正则删除补丁与安装时的实际代码结构绑定。如果 PVE 文件经过其他修改，自动恢复可能无法完整还原。重要生产节点建议保留系统级备份，并在维护窗口操作。
