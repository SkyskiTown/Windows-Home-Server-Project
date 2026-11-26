# Windows Home Server v1 (2007) 部署指南

适用版本：WHS v1 x86 + Power Pack 3（PP3）。

[TXT 版本](WHS_v1.txt)

## 1. 安装准备

WHS v1 基于 32 位的 Windows Server 2003。它与 WHS 2011 的安装介质和更新补丁并不通用。

安装前，请准备 Windows Home Server 安装光盘、客户端连接软件光盘（Connector CD）和计算机恢复光盘（PC Restore CD）。如果使用 Lenovo D400 或惠普、宏碁生产的家用服务器，应优先使用该型号专用的原厂恢复介质。

建议使用以下硬件配置：

| 项目 | 建议 |
| --- | --- |
| 系统盘 | 独立空白磁盘，160 GB 以上 |
| 启动方式 | Legacy BIOS / MBR |
| 数据盘 | 单盘不超过 2 TB，512 字节逻辑扇区；512e 需测试 |
| 虚拟机 | 1–2 vCPU、2 GB RAM、IDE/SATA 控制器及兼容网卡 |

安装前应断开存有数据的硬盘，以免误删数据。此外，还应准备兼容系统的 32 位存储控制器及网卡驱动。系统盘不宜采用 GPT 分区格式的大容量磁盘或 4Kn 磁盘。

如果使用虚拟机，建议将虚拟网卡设置为桥接模式，使服务器能够接入可信的局域网。不要让飞牛 OS 与 WHS 同时写入同一物理磁盘。宿主机的 RAID 不能代替独立备份。

如需核对历史镜像的版本和哈希值，可参考：<https://www.betaarchive.com/forum/viewtopic.php?t=42187>。目前尚未找到经过确认的完整 ISO 下载地址。

## 2. 安装服务端

1. 从 DVD 启动，选择 **New Installation**。如果使用 Lenovo D400 等品牌家用服务器，请按照原厂恢复向导操作。全新安装时，不应选择 Server Reinstallation。
2. 输入产品密钥、服务器名称（例如 WHSV1）、管理员密码，并设置日期与时间。
3. 安装完成后，应检查系统盘、网卡及服务器控制台（Console）能否正常工作。随后，可在路由器中为服务器设置 DHCP 地址保留。
4. 完成系统备份或创建虚拟机快照后，再逐个连接空白数据盘。

**注意：** 安装过程会清除选中的磁盘。通过 Console → Server Storage → Add 添加磁盘时也可能格式化磁盘。

### 数据与共享文件夹

WHS v1 使用 Drive Extender 管理共享文件夹。如果需要为重要的共享文件夹启用文件夹复制（Folder Duplication），服务器至少应配备两块独立磁盘。不过，这项功能并不能代替独立备份。

Drive Extender 的存储机制与普通 RAID 不同，因此不应直接套用 RAID 的操作方法，也不应手动移动 DE tombstones 或 `D:\DE`。

应为 Music、Photos、Videos、Recorded TV 和 Software 等共享文件夹分别设置访问权限。用户账户应设置密码，并关闭来宾访问。此外，还应定期对共享数据及客户端备份数据库进行独立备份。

## 3. 安装服务端更新

安装补丁前，可在 Console → Settings → Resources 以及控制面板的“添加或删除程序”中查看当前版本和已安装的更新。建议优先使用已集成 PP3 的安装介质，并确保补丁与系统的语言版本一致。

| 更新 | 编号 |
| --- | --- |
| Power Pack 1 | KB944289 |
| Power Pack 2 | KB956587 |
| Power Pack 3 | KB968349 |
| Search 4.0 相关更新 | KB969949 |
| PP2 时期的更新 | KB963032、KB972421 |
| PP3 Update Rollup 1 | KB979453 |
| PP3 Update Rollup 2 | KB981089 |

如果安装的是 RTM 版本，应根据补丁的适用条件依次安装 PP1、PP2 和 PP3，并在每个阶段完成后重启服务器。系统中已包含的更新无需重复安装。至于 PP2 时期发布的其他补丁，则应根据各补丁的依赖关系选择安装。

安装 PP3 后，再安装适用的 UR1、UR2 及能够取得的 Server 2003/WHS 安全更新。目前不能确认 UR2 已包含 UR1 的全部更新，因此应分别核对其适用条件。WHS 2011 的补丁以及 x64 版补丁均不适用于 WHS v1。

建议在现代联网电脑上下载补丁，核对微软签名、文件名和发布记录，再复制到 WHS 离线安装。不要使用来源不明的修改包。

PP3 增加了对 Windows 7 的支持，并改善了与 Windows Media Center 的集成功能。原归档包的 Links.html 和 02_Downloads.txt 保存了简体中文及英文 PP3 的历史 CDN 地址，但此前访问超时，目前尚无法确认这些地址是否仍可用于下载。

参考资料：

- PP3 发布记录：<https://win2k.org/blog/2009/11/26/1021679/>
- 历史论坛：<https://forum.home-server-blog.de/viewtopic.php?t=24087>
- 历史更新清单：<https://forums.wsusoffline.net/viewtopic.php?f=6&t=8190>

## 4. 安装客户端 Connector

服务器完成更新后，应使用服务器提供的新版 Connector 安装程序，而不是使用 RTM 光盘中的旧版本。

1. 在客户端访问 `http://YOUR-SERVER-ADDRESS:55000`，或者打开 `\\YOUR-SERVER-ADDRESS\Software\Home Server Connector Software`（将 YOUR-SERVER-ADDRESS 替换为你的服务器名称或 IP 地址）。
2. 将完整安装目录复制到本地，以管理员身份运行 Setup.exe，并输入服务器管理密码。
3. 在 Console → Computers & Backup 中选择客户端，设置备份磁盘及时间窗口。

64 位客户端应使用 PP1 起提供的正式 x64 Connector，不采用早期 Vista 的非官方替代方法。

对于 Vista SP2 和 Windows 7 SP1，建议直接安装服务器提供的 Connector。Windows 8、8.1、10、11 属于非官方兼容范围，请参照原归档包中的 ClientMatrix.txt 单独测试。

如果同一台电脑安装了多个操作系统，应分别为它们设置不同的计算机名称。WHS v1 最多支持 10 台客户端，旧版本可能另有限制，不应通过修改授权扩大数量。

## 5. 文件共享与现代 Windows

WHS v1 的文件共享服务仅支持 SMB 1.0。Vista、7、8、8.1 通常具备 SMB1 客户端功能；Windows 10/11 可能默认不启用 SMB1，24H2/25H2 的签名要求也更严格。

建议通过隔离的旧 Windows 虚拟机或独立网关中转：网关使用 SMB1 访问 WHS，再通过 SMB2/3 将受权限控制的本地中转目录提供给现代电脑。

应通过网络隔离或访问控制限制能够连接网关的设备。同步数据后，应核对文件数量和 SHA-256 哈希值。普通的网络桥接并不会自动转换 SMB 协议，因此仍需配置相应的文件共享及同步服务。不同服务的账户凭据应分别管理，SMB 端口也不应转发至公网。

如果确实需要直接测试 SMB1，请在隔离的测试机上进行，并在测试结束后关闭该功能。不要降低主力电脑的签名、NTLM 或 TLS 安全策略。

文件共享与 Connector 是不同功能。能够访问共享文件夹，并不意味着能够使用 WHS 原生客户端备份；中转方案也不提供该功能。

## 6. Windows 8、8.1、10、11 非官方兼容案例

曾有用户长期使用 WHS v1 备份 Windows 8/10，但升级 Windows 11 后 Connector 消失且无法重新安装。

案例：<https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector>

对于 Windows 8、8.1 和 10，建议先尝试按照第 4 节的方法安装 PP3 版本的 Connector。如果安装失败，可以尝试兼容模式，但不宜直接修改系统服务或注册表。

2025 年 3 月 16 日，一位使用宏碁 WHS v1 服务器的用户报告称，将安装 CD 复制到 USB，把 setup.exe 和 WHSConnector_x64.msi 的兼容模式设置为 Vista，再运行 setup.exe，可在开始菜单或托盘找到 Console。不过，原帖未能完整回忆操作过程，远程桌面连接失败，也没有确认备份及恢复成功。

原帖：<https://forum.home-server-blog.de/viewtopic.php?p=178413>

这些案例仅供实验参考，不代表官方支持。在尝试安装前，应先备份客户端系统，并优先使用服务器更新后提供的安装程序。安装后，应检查相关服务及日志。如果无法正常使用 Connector，应保留服务器上的历史备份，并卸载未能正常安装的客户端程序，改用独立备份工具。

## 7. 备份与恢复

### 客户端备份

1. 在 Console → Computers & Backup → Configure Backup 中选择受支持的 NTFS 卷并设置备份时间。
2. 创建测试文件，记录哈希值，运行 Backup Now。
3. 修改文件后再次备份。
4. 将两个版本分别恢复到其他目录，比较文件内容和哈希值。

### 裸机恢复

WHS v1 不提供 WHS 2011 所使用的 UEFI/GPT 热修复。其整机恢复功能主要适用于采用传统 BIOS、MBR 分区及兼容存储控制器的电脑。不要假定 UEFI、GPT、Secure Boot、NVMe、BitLocker 或 4Kn 已获得支持。

建议使用原版 PC Restore CD，在备用空盘或隔离的虚拟机中进行恢复测试。测试时应确认恢复光盘能够启动、网卡能够正常工作，并且恢复后的系统能够正常引导。首次测试不应使用唯一的原系统盘。

### 原生备份失败时

Vista、7、8、8.1 可选择符合实际系统版本的离线镜像或旧版备份工具。Windows 10/11 可考虑 Veeam Agent Free，具体适用性以厂商要求为准。

下载：<https://www.veeam.com/products/free/microsoft-windows.html>

建议先将数据备份至支持 SMB2/3 的存储设备或外置磁盘，并验证恢复功能，再将备份副本归档至 WHS v1。如果 Veeam 无法连接 SMB1 共享，无需强行启用兼容功能。Veeam 的备份独立于 WHS 原生客户端备份。

## 8. Windows Media Center 联动

在 Vista 和 Windows 7 上安装普通 Connector 后，可以检查 PP2/PP3 提供的 Media Center Connector、Home Server 入口及 TV Archive（电视录像归档）功能。

在 MCE 中检查 Home Server 入口、共享媒体库及录像归档功能。不要混装 WHS 2011 或其他品牌服务器的插件。

这些旧版插件在 Windows 8、8.1、10 和 11 上能否正常工作，仍需分别进行测试。如果插件无法使用，可以在 MCE 中通过 UNC 网络路径添加服务器上的音乐、照片及视频文件夹。电视录像完成后，可手动复制至服务器，也可设置定时归档任务。正在录制的文件应等到录像结束后再复制。

普通 Connector 安装成功并不代表 MCE 插件可用，社区移植版 WMC 的兼容性同样没有保证。

## 9. 维护及迁移

建议将服务器和旧版客户端限制在可信且隔离的局域网内使用，并避免向公网开放 RWA、SMB 或 RDP 服务。长期使用前应完成服务器备份及恢复测试，并保留独立数据备份和恢复介质。

WHS v1 无法直接升级为 WHS 2011。如需迁移，应在另一块系统盘上安装 WHS 2011，再从原服务器或备份中复制数据，并检查复制后的文件是否完整。WHS v1 的客户端备份数据库不应直接导入 WHS 2011。在确认新服务器正常工作前，应保留原服务器及其备份。
