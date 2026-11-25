# Windows Home Server v1 (2007) 部署指南

适用版本：WHS v1 x86 + Power Pack 3（PP3）。

[TXT 版本](WHS_v1.txt)

## 1. 安装准备

WHS v1 基于 Windows Server 2003 x86，与 WHS 2011 属于不同的系统。安装前，请准备 Windows Home Server 安装光盘、客户端连接软件光盘（Connector CD）和计算机恢复光盘（PC Restore CD）。Lenovo D400、HP 和 Acer 等品牌家用服务器应使用对应型号的原厂恢复介质，不要混用。

建议使用以下硬件配置：

| 项目 | 建议 |
| --- | --- |
| 系统盘 | 独立空白磁盘，160 GB 以上 |
| 启动方式 | Legacy BIOS / MBR |
| 数据盘 | 单盘不超过 2 TB，512 字节逻辑扇区；512e 需测试 |
| 虚拟机 | 1–2 vCPU、2 GB RAM、IDE/SATA 控制器及兼容网卡 |

安装前断开存有数据的硬盘，并准备兼容的 32 位存储及网卡驱动。不要使用 GPT 大盘或 4Kn 磁盘作为系统盘。

虚拟机应桥接到可信局域网。不要让飞牛 OS 与 WHS 同时写入同一物理磁盘。宿主机的 RAID 不能代替独立备份。

历史镜像版本及哈希参考：<https://www.betaarchive.com/forum/viewtopic.php?t=42187>。目前尚未找到经过确认的完整 ISO 下载地址。

## 2. 安装服务端

1. 从 DVD 启动，选择 **New Installation**。Lenovo D400 等品牌家用服务器请按照原厂恢复向导操作，不要将 Server Reinstallation 用于全新安装。
2. 输入产品密钥、服务器名称（例如 WHSV1）、管理员密码，并设置日期与时间。
3. 安装完成后检查系统盘、网卡及 Console。在路由器中为服务器保留 DHCP 地址。
4. 创建系统快照或备份，再逐个连接空白数据盘。

**注意：** 安装过程会清除选中的磁盘。通过 Console → Server Storage → Add 添加磁盘时也可能格式化磁盘。

### 数据与共享文件夹

WHS v1 使用 Drive Extender 管理共享文件夹。重要文件夹可以启用 Folder Duplication，至少需要两块独立磁盘，但这不能代替独立备份。

不要手动移动 DE tombstones 或 `D:\DE`，也不要将普通 RAID 的操作方法直接用于 Drive Extender。

为 Music、Photos、Videos、Recorded TV 和 Software 等共享文件夹设置用户权限。使用非空密码，不开放来宾访问，并定期独立备份共享数据及客户端备份数据库。

## 3. 安装服务端更新

在 Console → Settings → Resources 和添加或删除程序中检查当前版本。优先使用已集成 PP3 的安装介质，并确保补丁语言与系统一致。

| 更新 | 编号 |
| --- | --- |
| Power Pack 1 | KB944289 |
| Power Pack 2 | KB956587 |
| Power Pack 3 | KB968349 |
| Search 4.0 相关更新 | KB969949 |
| PP2 时期的更新 | KB963032、KB972421 |
| PP3 Update Rollup 1 | KB979453 |
| PP3 Update Rollup 2 | KB981089 |

从 RTM 安装时，根据补丁适用性依次安装 PP1、PP2、PP3，并在各阶段重启。已包含的更新无需重复安装。PP2 时期的其他补丁应根据原始依赖选择。

安装 PP3 后，再安装适用的 UR1、UR2 及能够取得的 Server 2003/WHS 安全更新。不要假定 UR2 包含 UR1，也不要安装 WHS 2011 或 x64 补丁。

建议在现代联网电脑上下载补丁，核对微软签名、文件名和发布记录，再复制到 WHS 离线安装。不要使用来源不明的修改包。

PP3 增加了 Windows 7 兼容性，并增强 MCE 联动。原归档包的 Links.html 和 02_Downloads.txt 保存了简体中文及英文 PP3 的历史 CDN 地址，但此前访问超时，下载可用性尚未确认。

参考资料：

- PP3 发布记录：<https://win2k.org/blog/2009/11/26/1021679/>
- 历史论坛：<https://forum.home-server-blog.de/viewtopic.php?t=24087>
- 历史更新清单：<https://forums.wsusoffline.net/viewtopic.php?f=6&t=8190>

## 4. 安装客户端 Connector

请使用服务器更新后的 Connector 安装程序，不要用 RTM 光盘中的旧版本覆盖 PP3。

1. 在客户端访问 <http://WHSV1:55000>，或者打开 `\\WHSV1\Software\Home Server Connector Software`（将 WHSV1 替换为实际服务器名称）。
2. 将完整安装目录复制到本地，以管理员身份运行 Setup.exe，并输入服务器管理密码。
3. 在 Console → Computers & Backup 中选择客户端，设置备份磁盘及时间窗口。

64 位客户端应使用 PP1 起提供的正式 x64 Connector，不采用早期 Vista 的非官方替代方法。

Vista SP2 和 Windows 7 SP1 优先使用原生安装方式。Windows 8、8.1、10、11 属于非官方兼容范围，请参照原归档包中的 ClientMatrix.txt 单独测试。

每个系统应使用独立计算机名称。WHS v1 最多支持 10 台客户端，旧版本可能另有限制，不应通过修改授权扩大数量。

## 5. 文件共享与现代 Windows

WHS v1 仅提供 SMB1 服务。Vista、7、8、8.1 通常具备 SMB1 客户端功能；Windows 10/11 可能默认不启用 SMB1，24H2/25H2 的签名要求也更严格。

建议通过隔离的旧 Windows 虚拟机或独立网关中转：网关使用 SMB1 访问 WHS，再通过 SMB2/3 将受权限控制的本地中转目录提供给现代电脑。

网关应有明确的网络边界或访问控制，仅允许必要主机访问。使用受控复制任务同步数据，并核对文件数量和 SHA-256。普通网络桥接不会自动转换 SMB 协议，不要共享凭据或将 SMB 端口转发至公网。

如必须直接测试 SMB1，请仅在隔离测试机中进行，测试结束后禁用。不要降低主力电脑的签名、NTLM 或 TLS 安全策略。

文件共享与 Connector 是不同功能。能够访问共享文件夹，并不意味着能够使用 WHS 原生客户端备份；中转方案也不提供该功能。

## 6. Windows 8、8.1、10、11 非官方兼容案例

曾有用户长期使用 WHS v1 备份 Windows 8/10，但升级 Windows 11 后 Connector 消失且无法重新安装。

案例：<https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector>

Windows 8、8.1、10 应优先测试第 4 节的 PP3 安装程序，必要时尝试兼容模式，不随意修改服务或注册表。

2025 年 3 月 16 日的 Acer WHS v1 用户报告称，将安装 CD 复制到 USB，把 setup.exe 和 WHSConnector_x64.msi 的兼容模式设置为 Vista，再运行 setup.exe，可在开始菜单或托盘找到 Console。不过，原帖未能完整回忆操作过程，远程桌面连接失败，也没有确认备份及恢复成功。

原帖：<https://forum.home-server-blog.de/viewtopic.php?p=178413>

这些案例仅供实验参考，不代表官方支持。实际操作前应备份系统，优先使用已更新服务器提供的安装包，并检查服务及日志。失败时保留服务器上的历史备份，卸载失败的客户端程序，改用独立备份工具。

## 7. 备份与恢复

### 客户端备份

1. 在 Console → Computers & Backup → Configure Backup 中选择受支持的 NTFS 卷并设置备份时间。
2. 创建测试文件，记录哈希值，运行 Backup Now。
3. 修改文件后再次备份。
4. 将两个版本分别恢复到其他目录，比较文件内容和哈希值。

### 裸机恢复

WHS v1 没有 WHS 2011 的 UEFI/GPT 热修复，原生整机恢复主要面向传统 BIOS、MBR 及兼容存储控制器。不要假定 UEFI、GPT、Secure Boot、NVMe、BitLocker 或 4Kn 已获得支持。

使用原版 PC Restore CD，在备用空盘或隔离虚拟机中测试启动、网卡驱动、完整恢复及系统引导。不要在唯一的原系统盘上首次尝试恢复。

### 原生备份失败时

Vista、7、8、8.1 可选择符合实际系统版本的离线镜像或旧版备份工具。Windows 10/11 可考虑 Veeam Agent Free，具体适用性以厂商要求为准。

下载：<https://www.veeam.com/products/free/microsoft-windows.html>

先在现代 SMB2/3 存储或外置磁盘中验证备份及恢复，再将独立副本归档至 WHS v1。不要强迫 Veeam 连接 SMB1，也不要把它视为 WHS 原生备份。

## 8. Windows Media Center 联动

Vista 和 Windows 7 可在安装普通 Connector 后，检查 PP2/PP3 提供的 Media Center Connector、Home Server 和 TV Archive 功能。

在 MCE 中检查 Home Server 入口、共享媒体库及录像归档功能。不要混装 WHS 2011 或其他品牌服务器的插件。

Windows 8、8.1、10、11 的旧插件联动均需实验验证。若插件无法工作，可以直接添加可访问的 UNC 音乐、照片及视频目录，并在录像完成后手动复制或通过受控任务归档。不要复制正在写入的录像。

普通 Connector 安装成功并不代表 MCE 插件可用，社区移植版 WMC 的兼容性同样没有保证。

## 9. 维护及迁移

服务器和旧客户端仅在可信、隔离的局域网中运行，不对公网开放 RWA、SMB 或 RDP。长期使用前应完成服务器备份及恢复测试，并保留独立数据备份和恢复介质。

从 WHS v1 迁移到 WHS 2011 不能进行就地升级。请在另一块系统盘上安装 WHS 2011，从原服务器或备份复制数据并校验。不要直接导入 v1 客户端备份数据库；原服务器及备份应保留至迁移验收完成。
