# Windows Home Server v1 (2007) x86 + Power Pack 3 部署

> 配套版本：[TXT](WHS_v1.txt)。按主题及操作步骤分行，原有历史资料不作更新。

## 1. 安装前

- 使用自有正版 WHS v1 安装 DVD、Connector CD 和 PC Restore CD；
- 原厂 D400/HP/Acer 无头服务器应优先用对应原厂恢复介质，不把其他品牌恢复盘混用。
- 历史版本及哈希线索
  <https://www.betaarchive.com/forum/viewtopic.php?t=42187>

- 无确认可公开获取的合法完整ISO直链，不编造。
- WHS v1 基于 Server 2003 x86，不是2011。
- 使用兼容32位存储/网卡驱动，空白系统盘 (建议160GB以上)，数据盘先断开。
- 旧机使用Legacy BIOS/MBR，不用GPT大盘或4Kn作系统盘。

- 数据盘优先单盘&lt;=2TB及512字节逻辑扇区，512e兼容需验证。
- VM可用1-2 vCPU/2GB RAM、Legacy BIOS、IDE/SATA及兼容网卡，桥接可信LAN。
- 不把同一物理盘同时交给飞牛OS与WHS写入。
- 虚拟机底层 RAID 不替代独立备份。

## 2. 安装

- 从 DVD 启动，选择 New Installation (会清除安装选中的磁盘，无头OEM按原厂向导)。
- 不选 Server Reinstallation 作为新装。
- 输入原授权密钥、服务器名(例 WHSV1)、强管理员密码、日期时间。
- 完成安装后检查系统盘、网卡及 Console，路由器 DHCP 保留服务器 IP。

- 在安装完成并做快照后逐个添加空数据盘，不将已有数据的磁盘直接加入池。
- 使用 Console -> Server Storage -> Add，注意该操作可能格式化。
- Drive Extender 管理共享文件夹，对重要共享开启 Folder Duplication (至少两块物理/独立虚拟磁盘，不视为独立备份)；
- 不手动搬运 DE tombstones 或 D:\\DE，不把普通RAID教程直接用于DE。

- 共享 Music/Photos/Videos/Recorded TV/Software 建用户权限，开启非空密码，不开放来宾。
- 定期独立备份数据及备份数据库。

## 3. 服务端更新

- 先检查 Console -> Settings -> Resources 版本以及添加删除程序中显示的更新。
- 使用对应原厂语言包。
- 优先 PP3 已集成介质；
- PP1 (KB944289)，PP2 (KB956587)，PP3 (KB968349)，Search 4.0 相关 KB969949 及适用的历史先决更新/累积更新。

- 如果从RTM起步，根据KB适用性依次应用PP1、PP2、PP3并重启，已含更新跳过；
- PP2时期 KB963032/KB972421 按原始依赖及已有包选择。
- PP3 后安装适用的 UR1 KB979453、UR2 KB981089 (后者不视为包含前者)，以及可取得的 Server 2003/WHS 安全更新。

- 不安装WHS2011补丁，不将x64包安装到v1。
- 使用现代联网PC下载，比对微软签名、文件名、原发布记录，在服务器离线运行对应 EXE，每阶段重启后查看版本。
- 不因为下载超时而选择不明修改包。
- PP3 简体中文和英文微软CDN历史地址均在 Links.html / 02_Downloads.txt，当前抓取超时，不能保证仍可下载。

- 参考
  <https://win2k.org/blog/2009/11/26/1021679/>

- 和
  <https://forum.home-server-blog.de/viewtopic.php?t=24087>

- PP3增加Win7兼容和增强MCE联动；
- 历史更新清单
  <https://forums.wsusoffline.net/viewtopic.php?f=6&t=8190>

## 4. 安装客户端 Connector

- 使用服务器更新后的 Connector (不要用RTM旧CD覆盖PP3)。
- 在客户端访问
  <http://WHSV1:55000>

- 或打开 \\\\WHSV1\\Software\\Home Server Connector Software ，将安装目录完整复制到本地并运行 Setup.exe，使用本机管理员身份及服务器管理密码。
- x64客户机须使用正式支持的 x64 Connector (PP1起提供)，不要以早期Vista绕过方法代替。

- 每台系统单独命名；
- Console -> Computers & Backup 选择客户端，配置备份磁盘及窗口。
- Vista SP2与Win7 SP1优先原生安装；
- Win8、8.1、10、11非官方，单独按 ClientMatrix.txt 测试。
- v1 支持最多10台客户端；
- 旧版本可能存在限制，不通过修改授权扩大。

## 5. 文件共享与现代系统

- v1只有SMB1服务端。
- Vista/7/8/8.1通常保留SMB1客户端能力，但不要在连接公网或主力现代PC上无条件启用。
- Win10/11默认可能无SMB1，24H2/25H2签名要求更严格。
- 优先隔离v1与现代电脑，例如在隔离旧Windows VM或独立网关上只连接v1 SMB1，将经过权限限制的本地中转目录通过SMB2/3向现代客户端提供；
- 不将v1 SMB端口转发公网，不共享凭据，不假定普通网络桥接可以自动转换协议。

- 网关应有两个明确网络边界或访问控制，仅开放需要的主机，由受控复制任务将数据同步至v1，完成后核对SHA256/文件数。
- 中转不是v1原生Connector，不提供v1原生客户端备份功能。
- 如必须直接测试SMB1，仅在隔离测试机，明确风险并确认本地策略，测试后禁用；
- 不降低主力系统签名/NTLM/TLS策略。

- 文件共享和Connector是两件事，不能以映射盘成功推定备份可用。

- 6. Windows 8/8.1/10/11 非官方案例

- Windows 8/10曾有长期使用WHS v1备份的用户报告，升Win11后Connector消失且不能重装：
  <https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector>

- 不是官方支持。
- Win8/8.1/10优先测试第4节PP3包，不行再用兼容模式尝试，不盲改系统服务/注册表。
- Win11 2025-03-16的Acer WHS v1案例：将安装CD复制到USB，将 setup.exe 与 WHSConnector_x64.msi 的兼容模式设为Vista，执行setup.exe，在开始菜单或托盘找到Windows Home Server Console。

- 原帖无法完整回忆过程，远程桌面失败，未报告备份/恢复成功，所以仅作为实验路线。
- 原文
  <https://forum.home-server-blog.de/viewtopic.php?p=178413>

- 实操优先使用已更新服务器的对应包，备份系统，本机管理员运行，确认服务及日志，不预先关闭现代安全功能。

- 若失败保留原备份、卸载失败客户端，使用独立备份。
- 不承诺Win11的原生备份。

## 7. 备份与恢复

- Console -> Computers & Backup -> Configure Backup，选择可支持的NTFS卷，设置时间窗口，手动 Backup Now。
- 验收包含两次备份和文件恢复：创建测试文件，哈希记录；
- 修改后再备份；
- 从两次备份分别恢复到其他目录并比对。
- v1不具WHS2011的UEFI/GPT热修复；
- 原生整机恢复主要适用于旧BIOS/MBR/兼容控制器，不把UEFI、GPT、Secure Boot、NVMe、BitLocker、4Kn 当作已支持。

- 使用原版 PC Restore CD，测试启动及网卡驱动，在备用盘/隔离VM恢复并实际引导，不在唯一系统盘做首次验证。
- 客户端备份库及共享另做独立备份。
- v1原生备份失败时，Vista/7/8/8.1选择与实际版本相符的离线镜像工具或受支持的旧备份工具；
- Win10/11 可选 Veeam Agent Free (适用性见厂商)，保存到现代SMB2/3中转或外部盘，不强迫连接SMB1。

- 先在现代存储验证备份和恢复，再将独立副本归档到v1。
- 不把Veeam当成WHS原生备份。
  <https://www.veeam.com/products/free/microsoft-windows.html>

## 8. MCE 联动

- Vista/Win7：PP2/PP3历史 MCE Connector/Home Server/TV Archive，安装普通Connector后从服务器或已安装组件查找对应 Media Center Connector。
- 在MCE内核对Home Server入口、共享库和录像归档，不从2011或其他品牌服务器混装插件。
- Win8/8.1/10/11均视为实验，若不工作则在MCE添加可访问的UNC音乐/照片/视频，已完成录像手动复制或使用受控计划任务，不复制正在写入的录像。

- 不保证社区WMC内运行旧插件。
- 普通Connect成功不等于MCE插件正常。

## 9. 维护

- 服务器与旧客户端只在可信隔离LAN，禁止公网RWA/SMB/RDP，保留独立数据备份及恢复介质。
- 先完成服务器快照/备份和测试，再长期使用。
- 如要从v1迁移到2011，不是就地升级；
- 在不同系统盘安装2011，从v1备份/共享复制数据并校验，v1客户端备份库不要直接导入2011。

- 原旧机/备份保留至验收完成。
