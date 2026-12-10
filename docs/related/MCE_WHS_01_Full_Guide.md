# MCE 与 Windows Home Server 跨版本部署手册

**资料整理日期：** 2026-11-24

[TXT 版本](MCE_WHS_01_Full_Guide.txt)

## 1. 部署范围与基本原则

本手册适用于具备相应系统驱动及媒体播放能力的影音主机，涵盖 Windows Vista SP2、7 SP1、8、8.1、10 和 11 六种客户端系统，以及 WHS v1（2007）和 WHS 2011 两种服务器系统。

建议优先使用 Windows Media Center（MCE）的原生功能。如果原生功能无法满足需求，再考虑兼容的解码器、内嵌插件及 PowerDVD 官方集成功能。只有当 MCE 无法完成相应任务时，才将 Kodi 作为备用播放器。

具有相同用途的软件无需重复安装。本方案不安排安装台标美化工具、MCEBuddy、EventGhost、Simple Radio、ArcSoft TotalMedia Theatre、重复的解码器套装或不需要的 CyberLink 组件。只有在 My Movies 确实需要自动挂载镜像时，才考虑 Virtual CloneDrive。

安装前应创建可恢复的系统镜像，并保留原始安装介质及产品密钥。建议每次只调整一项功能，确认其正常工作后，再继续部署其他组件。旧版 Windows 和 WHS 应在可信且隔离的局域网内使用。

原归档包中的 TXT 文件采用 UTF-16 LE BOM 和 CRLF 换行，并附有 UTF-8 编码的 Links.html 离线链接索引。GitHub 文档采用 UTF-8 编码。部分历史安装包尚未取得，因此下载清单中的地址不一定仍然有效。

## 2. 客户端与服务器的兼容性

以下表格概括了六种客户端系统与两种 WHS 服务器的组合。官方支持是指厂商曾经提供的支持，并不代表如今仍能正常在线安装、激活，或兼容所有后续更新及硬件。实际部署后，应分别测试备份和恢复功能。

| 客户端 | WHS v1 PP3 | WHS 2011 UR4 |
| --- | --- | --- |
| Vista SP2 | 支持正式 x86/x64 Connector；MCE 集成有历史案例；主要采用 MBR 恢复 | 支持正式 Connector；MCE 录像归档及恢复功能需按实际分区和驱动测试 |
| Windows 7 SP1 | 支持正式 Connector；MCE 集成有历史案例；UEFI/GPT 恢复尚未确认 | 支持正式 Connector；优先测试 TV Archive；UEFI/GPT 备份需要 KB2781272 |
| Windows 8 | 有非官方使用报告，仍需分别测试备份和恢复 | 支持正式 Connector；MCE 插件需测试；UEFI/GPT 需要相应热修复 |
| Windows 8.1 | 属于非官方兼容范围，不能直接套用 Windows 8 的测试结果 | 支持正式 Connector；MCE 插件需测试 |
| Windows 10 | 有历史使用报告；应隔离 SMB1，原生备份失败时采用独立方案 | RTM 版本曾获官方确认，后续版本需测试；优先采用 SMB 2.1；升级后应检查任务目录和服务 |
| Windows 11 | 2025 年案例仅确认控制台可用，未确认原生备份；建议通过隔离网关访问 SMB1，并采用独立备份 | 不属于官方支持范围，已有备份失败案例；应实际测试 Connector，失败时采用独立备份 |

### 2.1 连接服务器

WHS v1 的客户端安装地址为 `http://YOUR-SERVER-ADDRESS:55000`，也可以通过共享目录 `\\YOUR-SERVER-ADDRESS\Software\Home Server Connector Software` 获取安装程序。

WHS 2011 的客户端安装地址为 `http://YOUR-SERVER-ADDRESS/connect`。

请将 `YOUR-SERVER-ADDRESS` 替换为你的服务器名称或 IP 地址，两种地址分别对应你实际使用的 WHS 服务器。如果同时部署两代 WHS，应为它们设置不同的计算机名称和 IP 地址。同一客户端不宜混装两代 Connector。

普通文件共享可以与独立备份工具同时使用，但无需重复运行两套整机备份任务。建议先按照第 3 节部署对应系统的 MCE，再按照第 4 节完成通用配置及服务器联动。

### 2.2 参考资料

微软官方 Connector 兼容性说明：<https://techcommunity.microsoft.com/blog/SBS/client-connector-availability-with-windows-home-server-small-business-server-and/399033>

WHS v1 在 Windows 11 上的使用案例：<https://forum.home-server-blog.de/viewtopic.php?p=178413>

WHS v1 Connector 重装失败案例：<https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector>

WHS 2011 在 Windows 11 上的使用案例：<https://forum.home-server-blog.de/viewtopic.php?t=25529>

## 3. 各版本 Windows 的部署方法

### 3.1 软件版本对照

下表列出的版本包括原资料推荐的版本及待测试的候选版本。候选版本并不代表已完成实机验证。

| 组件 | Vista SP2 x64 | Windows 7 SP1 x64 | Windows 8 x64 |
| --- | --- | --- | --- |
| 系统版本 | 6.0，Home Premium / Ultimate | 6.1，Home Premium / Professional / Ultimate | 6.2，Pro with Media Center（非 N 版） |
| 显卡驱动 | 对应硬件及系统的兼容驱动 | 对应硬件及系统的兼容驱动 | 对应硬件及系统的兼容驱动 |
| Python | 3.6.8（测试目标） | 3.8.10 | 3.8.10（候选） |
| K-Lite Codec Pack | 16.7.6 Mega | 19.7.5 Mega（候选） | 19.7.5 Mega（候选） |
| PowerDVD | 14 或兼容的 OEM 版 | 15 Ultra 或 OEM 版 | 15 Ultra 或 OEM 版 |
| My Movies | 3.26 | 4.07 | 4.07 |
| Kodi（备用） | 17.6 x86 | 20.5 x64（候选） | 20.5 x64（候选） |
| Windows Media Player | 11 | 12 | 12 |
| .NET | 3.5 SP1、4.6，按需安装 | 内置 3.5.1，按需安装 4.8 | 按需启用 3.5；官方最高支持 4.6.1 |
| MCE | 原生 MCE，可选 TV Pack | 原生 MCE | 原版 Media Center Pack |

| 组件 | Windows 8.1 x64 | Windows 10 x64 | Windows 11 x64 |
| --- | --- | --- | --- |
| 系统版本 | 6.3，Pro with Media Center（非 N 版，已安装所需更新） | 10.0，22H2 或现有兼容版本 | 10.0，上游 WMC 项目曾验证 24H2，其他版本需测试 |
| 显卡驱动 | 对应硬件及系统的兼容驱动 | 对应硬件及系统的兼容驱动 | 对应硬件及系统的兼容驱动 |
| Python | 3.12.10 | 3.12.10 | 3.12.10 |
| K-Lite Codec Pack | 19.7.5 Mega（候选） | 19.7.5 Mega（候选） | 19.7.5 Mega（候选） |
| PowerDVD | 15 Ultra 或 OEM 版 | 15 用于测试 MCE 集成，必要时选择新版 | 15 的 MCE 集成需测试，必要时选择兼容新版 |
| My Movies | 4.07 | 4.07（实验性） | 4.07（实验性） |
| Kodi（备用） | 20.5 x64（候选） | 21.3 x64（候选） | 21.3 x64（候选） |
| Windows Media Player | 12 | 旧版 WMP 12 | 可选功能中的旧版 WMP |
| .NET | 按需启用 3.5；缺少 4.8 时再安装 | 按需启用 3.5 及兼容的 4.x | 根据系统版本启用 3.5，使用内置 4.x |
| MCE | 优先使用原版 Media Center Pack | 社区版 WMC MSI | 社区版 WMC MSI |

版本核查（2026-12-10）：EPG123 最新正式版为 1.8.4.4；K-Lite Mega 16.7.6 为 Vista 最后兼容版，19.7.5 为其余系统的功能保留优先候选，20.2.0 为新版升级候选；不将独立 LAV 作为默认安装项；Kodi 正式版为 21.3，22 RC2 尚非正式版；FFmpeg 最新稳定主分支为 9.1（9.0 分支为 9.0.3），旧系统需核对实际构建。Python 3.12.16 仅发布源码，3.12.10 仍是该分支最后提供官方二进制安装程序的版本。软件更新不等于旧版系统或 MCE 插件兼容，未实机验证的版本均为候选。

### 3.2 Windows Vista SP2

应安装自带 MCE 的 Home Premium 或 Ultimate SP2。安装完成后，可以运行 `winver` 核对系统版本，并确认 `%SystemRoot%\ehome\ehshell.exe` 存在。Business 和 Home Basic 本身不包含 MCE，不能通过简单启用组件获得完整功能。

如果系统服务出现异常，建议先运行 `sfc /scannow`，必要时使用原版介质修复系统。TV Pack 2008（KB953272）原本面向 OEM 设备提供，只有在确有需要时才考虑安装；已经安装该组件的系统可检查 KB977864。原版 MCE 可以利用代理提供的旧版 XML 节目指南导入功能，因此无需仅为了 EPG 而安装 TV Pack。

Vista 应使用与实际显卡及系统架构相匹配的驱动。不宜安装 EPG123、Python 3.12 或面向 Windows 7 及更高版本的普通代理程序。如果无法取得兼容 Vista 的 FFmpeg，可在现代电脑上运行带 `--vista` 参数的代理，并在 Vista 客户端导入节目指南。Kodi 17.6 仅作为备用播放器。

### 3.3 Windows 7 SP1

1. 安装包含 MCE 的 Home Premium、Professional 或 Ultimate SP1，优先选择非 N 版。
2. 打开控制面板 → 程序和功能 → 打开或关闭 Windows 功能 → Media Features → Windows Media Center。如果已经启用，无需重复操作。
3. 重启电脑并运行 `ehshell.exe`，确认 MCE 能够正常启动。
4. 检查 SHA-2、UCRT 及相关运行库是否齐全，只安装缺少的更新。

显卡驱动应根据实际硬件、系统版本和所需播放功能选择。EPG123 应采用兼容 Windows 7 的版本。如果 Kodi 20.5 无法正常启动，可以尝试 19.x 或更早的版本，并选择相应版本的插件。

### 3.4 Windows 8

应使用非批量许可、非 N 版的 Windows 8 Pro。如果系统已经是 ProfessionalWMC 版本，可以直接使用 MCE。

可通过管理员命令提示符执行以下命令检查当前系统版本：

```cmd
DISM /Online /Get-CurrentEdition
```

如果具备相应的 Media Center Pack 产品密钥，可以按照控制面板中“向 Windows 8 添加功能”的向导完成安装。由于该产品已经停售，在线添加及激活流程可能无法正常工作。Windows 8.1 的社区版 MSI 并未声明支持 Windows 8.0，不应混用。

Windows 8.0 不适用于 .NET Framework 4.8 或 Windows 8.1 Update 补丁。如果无法取得兼容的运行库、代理程序或 EPG 工具，可以尝试相应的历史版本，或将代理部署在现代电脑上。

### 3.5 Windows 8.1

对于已经安装所需更新的 Windows 8.1，无需重复下载 KB2919442 和 KB2919355。

首先，应通过管理员命令提示符运行 `DISM /Online /Get-CurrentEdition`。如果当前版本为 ProfessionalWMC，可以直接运行 `ehshell.exe`。

对于零售版 Windows 8.1 Pro（非 N 版），可以通过控制面板中的“向 Windows 8.1 添加功能”向导输入 Media Center Pack 产品密钥。由于产品已经停售，在线流程可能无法完成。

如果无法使用原版安装方式，可以在备份系统后尝试明确支持 Windows 8.1 的社区版 wmcsetup。两种安装方式只需选择一种，不应覆盖已经能够正常使用的原生 MCE。

### 3.6 Windows 10

微软已不再为 Windows 10 提供原生 MCE。建议使用非 N 版 x64 系统，或已经安装所需媒体组件的系统。

1. 备份系统以及现有的 MCE 数据库、配置和调谐器设置。如果安装过社区版 WMC，应先使用对应的卸载程序卸载，并重启电脑。
2. 从项目发布页下载 x64 MSI 安装程序：<https://github.com/garyan2/wmcsetup/releases>。截至 2026-12-10 的最新正式版为 8.9.6；如有兼容性问题，可考虑回退至旧版，但无需叠加安装。
3. 选择普通安装，暂不启用 Mini-Mods 或 Tuner Aid 等可选组件。8.9.3 及后续版本可按需自动安装 Microsoft DVD Player，旧版则应参照作者的安装说明。
4. 安装完成后重启电脑，运行 `ehshell.exe`。应先测试普通媒体播放、遥控器及 DVD 播放，再测试电视功能。

上游 WMC 项目曾测试 Windows 10 1507 至 22H2，但这并不意味着所有累积更新及插件均兼容。新版系统不支持 DRM CableCARD，这与本项目的 IPTV 用途无关。未加入 ESU 的普通 Windows 10 系统也已停止获得常规安全更新。

### 3.7 Windows 11

本节仅适用于已经安装并能够正常运行的 Windows 11 x64 系统。

由于 Windows 11 不包含原生 MCE，因此需要使用社区版 WMC。安装前应备份系统和 MCE 数据库；如果已有旧版社区安装包，应先卸载并重启。

项目发布页：<https://github.com/garyan2/wmcsetup/releases>

原资料建议尝试 8.9.6 或 8.9.2 及后续版本。8.9.1 曾在 Windows 11 24H2 上出现 AC3 音频及 HDHomeRun 扫描故障；项目记录显示 8.9.2 已验证 24H2，但 25H2 及后续版本仍需测试。对于 8.9.3 及后续版本，应按照发布说明处理 DVD Player 依赖，初次安装时无需启用可选 Mini-Mods。

启动 `ehshell.exe` 后，应分别检查 AC3 音频、HDHomeRun 扫描、全屏显示及遥控器操作。不要混用 Windows 8.1 的原版 Media Center Pack，也无需重复注册解码器。如果某项功能无法正常运行，应记录实际结果，并考虑相应的备用方案。

项目说明：<https://garyan2.github.io/win10.html>

社区参考：<https://www.thegreenbutton.tv/wiki/index.php/Windows_Media_Center_in_Windows_10>

## 4. 通用部署流程

### 4.1 驱动与运行库

应根据显卡型号、操作系统及架构选择厂商提供的兼容驱动。主板网卡、声卡及芯片组驱动应按实际型号、硬件修订版本及设备 ID 选择，不应混装其他型号的驱动。

兼容 eHome 的遥控接收器应优先使用系统自带驱动。安装后，应检查方向键、确认键、返回键、绿色 Media Center 键、播放控制、音量调节及唤醒功能。

如果软件需要旧版 DirectX 组件，可以安装 DirectX June 2010。VC++ 运行库应根据软件依赖选择 x86 或 x64 版本，64 位系统也可能需要 32 位运行库。

.NET Framework 3.5 可以与 4.x 共存，但无需重复安装多个 4.x 版本。Windows 7 已内置 3.5.1，而 Vista 不适用于 4.8。对于 Windows 8 及更高版本，可以根据系统支持情况，通过相同版本的安装介质启用 .NET 3.5：

```cmd
DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:D:\sources\sxs
```

请根据实际情况替换光驱盘符。较新的 Windows 11 版本可能需要单独的安装程序。

在安装第三方插件前，应先确认 MCE 的原生 DVD、音乐、照片及全屏播放功能正常。

### 4.2 IPTV

#### 安装代理

1. 从公开个人 Fork 下载 Python 源码部署包（v0.1.0-preview.4，2026-12-08；非原作者正式版）：<https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7/releases>
2. 解压至独立目录，安装兼容系统及位数的 Python、FFmpeg 和 FFprobe。Vista SP2 可测试 Python 3.6.8；Windows 7 SP1 和 Windows 8 可测试 3.8.10；Windows 8.1 可测试 3.8.10 或 3.12.10。旧系统仍需实机验证。
3. 运行 install.cmd 初始化配置，将合法 M3U 放入 playlists，并编辑 config.json，填写播放列表、设备标识及 FFmpeg/FFprobe 路径。已有配置不会被覆盖。
4. 双击 start.bat 启动；Vista 如需指定 Python 3.6，使用 run_proxy_vista_py36.bat。普通启动不会主动映射节目指南；需要时先备份 WMC 数据，再使用 run_proxy_wmc.bat。Windows 10/11 需另行验证所选 Python 及源码版本。
该 Fork 不提供编译后的代理 EXE，Vista 专用 EPG 辅助程序不属于代理 EXE。原作者未提供明确许可证，不应将公开 Fork 视为额外再分发授权。原作者文档：<https://github.com/jns630/HDHRProxyWMC-IPTV-Vista-7>

如果旧版系统无法正常使用 TLS 或 FFmpeg，可以将代理部署至 Windows 10/11 或现代宿主系统及虚拟机。应根据 MCE 客户端的兼容性选择流编码，并在实际使用 MCE 的电脑上导入 EPG。如果不同客户端需要不同编码，可以分别部署代理，设置独立的设备 ID 和频道列表。

#### 配置与网络检查

应优先使用项目自带的 config.json 或 config.example.json。如果已经配置过代理，应先备份并保留现有配置，再按需填写 M3U 地址或本地文件路径。原有 guide number 和 device_id 应予以保留，不应公开包含身份验证信息的 M3U 文件。

原归档包中的 Tools/Start-Proxy.cmd 和 Import-Guide.cmd（尚未随本仓库发布）采用命令行方式运行，需要按照配套说明设置 playlist.m3u 和 guide.xml。

启动代理后，应检查 HTTP 5004（或实际配置端口）、/discover.json、/lineup.json，以及 UDP 1900 和 UDP/TCP 65001。可以通过 `netstat -ano` 检查端口是否存在冲突。防火墙只需允许可信局域网内必要的应用和端口，无需整体关闭。

如果系统无法识别调谐器，可以考虑安装兼容当前系统的 SiliconDust HDHomeRun 软件，无需重复部署其他电视服务器。

#### 在 MCE 中扫描频道

1. 打开 MCE 设置 → 常规 → Windows Media Center 设置 → 设置 Internet 连接。扫描前可选择没有始终在线的连接，以避免访问已经停用的微软节目指南服务。
2. 打开设置 → 电视 → 电视信号 → 设置电视信号，根据代理模拟的 ATSC 数字天线选择相应地区（例如美国），并按照向导完成设置。
3. 建议先扫描少量频道，检查切台、音频、全屏播放及录像功能。
4. 核对实际频道号，并保存 lineup.json 和扫描得到的呼号。在调整原有频道编号前，应先备份现有配置。

原资料记载，项目 README 中单个频道阵容最多可生成 1024 个频道。因此，1959 条候选频道并不意味着能够一次扫描全部频道。应先选择不超过 1024 条进行测试；如果需要拆分为多个阵容，还应分别检查扫描结果及频率、频道号、设备 ID 是否存在冲突。

#### 画质与播放兼容性

原资料记载，Vista 默认采用 MPEG-2，轻量配置的分辨率为 640×360；Windows 7 及更高版本默认采用 H.264。实际输出格式应以代理日志及 ffprobe 检查结果为准。

如果高码率频道出现卡顿，应分别检查原始信号源、代理输出、硬件解码、CPU 占用率、掉帧情况及显卡驱动。可以在确认当前版本支持相应参数后，对比 `--copy-video auto` 与 `--copy-video off` 的播放效果。后者会强制重新编码视频，因此可能影响画质。Vista 的电视播放不宜强制使用 H.264 输出。

降低分辨率并不能实现原始 4K 画质。MCE 对 4K/HEVC 电视直播的兼容性仍需实际测试。如果无法保持原始画质并正常播放，可以考虑使用 Kodi 作为备用方案。

公开个人 Fork 文档：<https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7>
原作者文档：<https://github.com/jns630/HDHRProxyWMC-IPTV-Vista-7>

### 4.3 EPG 节目指南

#### 准备及核对数据

建议在现代电脑上从 epg.pw 下载中国大陆、香港及台湾地区的 XMLTV 数据，并将 gzip 文件解压为 XML。

原归档资料曾收录 1959 条候选频道名称，该频道表尚未随本仓库发布。如自行整理频道表，应按当前数据源更新，网站 ID 与 XMLTV ID 不一定相同，名称能够匹配也不代表该频道已有节目数据。

原归档资料中的 EPG/audit_epg.py（尚未随本仓库发布）是只读核验脚本，可以通过 `--table` 指定频道表，使用 `--download` 获取数据，也可以提前将数据下载至 data 目录。运行后，应检查 audit.csv 中的匹配结果、实际节目数量、地区、版本及时间设置，并处理存在多个匹配结果的频道。

确认后，应将实际 XMLTV ID 填入 M3U 对应频道的 tvg-id，同时保留原频道号。将已确认的 XMLTV 数据合并为 guide.xml，其 XML 根元素应为 tv。对于重复 ID，应先处理冲突。如果需要保留没有节目数据的频道，可以使用项目提供的 `--include-unmatched-channels` 参数。

#### 导入节目指南

应先完成频道扫描，再导入 EPG。

导入前，应确认 MCE 没有正在进行的录像，并备份 MCE 数据库或系统。按照所用代理版本的要求，关闭 MCE 及可能造成端口冲突的代理实例。

Vista 可使用项目的 `--vista --map-guide-wmc` 参数。已经安装 TV Pack 的系统可以使用 loadmxf；没有 TV Pack 的系统则可以尝试 ehepg XML 导入方式。

Windows 7、8、8.1、10 和 11 应使用兼容的 EPG123 客户端，优先测试 1.8.4.4（2026-11-22 正式版），旧系统或已有稳定安装可保留 1.8.4.3，并根据实际依赖进行调整。随后可执行项目的 `--map-guide-wmc` 功能。如果没有 EPG123，项目可能回退至 loadmxf，但自动绑定的结果可能有所不同。

手动导入 EPG 无需订购 Schedules Direct。手动导入与自动频道匹配属于不同功能，因此导入后应分别检查频道号、名称、节目时间、时长及日志。

如果出现 H1402 XML/MXF 错误，应检查 XML 格式、编码、非法控制字符及呼号是否与实际扫描结果一致。无需为了排查错误而直接转换成 ASCII 并丢失中文信息。最终应以 MCE 能否正常导入 MXF 为准。

#### 定时更新

应先确认完整的手动导入流程能够正常运行，再通过任务计划程序设置每日更新。定时任务的退出行为应根据所用工具的实际运行结果配置，并避免与录像及代理程序发生冲突。原归档包的导入脚本不会自动停止录像或自行建立定时任务。

EPG123 下载：<https://garyan2.github.io/download.html>

EPG123 导入说明：<https://garyan2.github.io/import.html?server=none>

XMLTV 数据：<https://epg.pw/xmltv.html?lang=zh-hans>

### 4.4 MCE 音视频播放

应先使用系统原生解码器测试 MPEG-2、DVD 及电视播放。为尽可能保留功能，优先安装 K-Lite Codec Pack Mega：Vista SP2 使用 16.7.6；Windows 7 SP1、8、8.1、10 和 11 优先测试 19.7.5。20.2.0 完整包及其更新仅在确有需求并通过功能回归时使用。

Mega 包含 LAV Video、LAV Audio、LAV Splitter、DirectVobSub、Codec Tweak Tool，并提供 MPC-HC、madVR、MPC Video Renderer、MediaInfo Lite、GraphStudioNext、可选 ffdshow 处理器及 VFW/ACM 编码器。无需重复安装已包含的组件；MCE 电视和 DVD 保留微软原生解码器。组件随版本变化，以对应安装包为准。

LAV 0.82 起取消 DVD 硬件解码支持。Mega 19.7.5 内含 LAV 0.81-23，作为 Windows 7/8.x/10/11 的功能保留优先候选；20.2.0 内含 LAV 0.83 系列，作为需要新版格式或修复时的升级候选，不自动升级。若仍不兼容，可卸载 K-Lite 后单独测试 LAV 0.81、0.79.2；Vista 独立 LAV 0.74.1 为历史候选。旧版软件也存在安全及格式兼容限制，须在可信环境测试。

官方下载：<https://codecguide.com/download_mega.htm>
Vista 历史版本：<https://codecguide.com/download_mega_old2.htm>
回退版本：<https://codecguide.com/download_mega_old.htm>
组件清单：<https://codecguide.com/features_mega.htm>

安装后，应先测试 MKV、FLAC 和 HEVC 等本地文件，再使用内置 Codec Tweak Tool 检查解码器设置。Mega 内置的 MediaInfo Lite 可以查看媒体编码及码率，GraphStudioNext 可以检查 DirectShow 播放链路，但不能据此认定 MCE 电视播放采用相同滤镜。不要全局关闭 Media Foundation 或替换微软电视、DVD 解码器。

显卡支持的 LAV DXVA2 硬件解码功能应分别使用 1080p 和 4K 视频进行测试，并检查画质及掉帧情况。如果音乐标签识别存在缺失，可以考虑 WMP Tag Plus。如果确实需要在 MCE 中控制字幕及音轨，可先测试 Media Control 与 Mega 内置的兼容 ffdshow 处理器；若需要旧版完整 ffdshow 解码器则另行测试，不叠加冲突滤镜。

安装 K-Lite 后，无需再安装 Haali、Shark007 或其他重复的解码器包。 对于 Vista 和 Windows 7，如果需要调整 MCE 菜单，可以研究 Media Center Studio；Windows 8 及更高版本应优先保留原生菜单入口，无需盲目替换系统资源或安装台标美化工具。

功能保留与自定义安装

安装 Mega 时，保留兼容的 LAV、字幕、缩略图、MPC-HC、渲染器与诊断工具；VFW/ACM 编码器及 ffdshow 处理器按实际用途选装。不要把 MPC-HC 设为 MCE 默认播放器，也不要更改绿色遥控键。新版组件在旧系统上的实际可用性须分别检查。

MCE 仍作为主界面：保留原生 TV/EPG/录像/时移、DVD 菜单、音乐及图片库、WHS 共享和归档；PowerDVD 保留原有 Cinema Mode、蓝光菜单及 BD3D 兼容方案。MPC-HC/madVR 作为 HDR、特殊格式和字幕等备用播放链路，不表示 MCE 自身支持这些功能。

LAV Splitter 可以预设首选音轨及字幕语言；MCE 播放中切换音轨可另行测试 Media Control。Mega 自带的 ffdshow 处理器按需启用，若插件需要特定完整旧版解码器，应在独立测试环境确认，不直接叠加冲突的滤镜。对 Media Foundation 播放的特定格式，按需测试 DirectShow 切换并记录还原方法，不全局禁用。

扩展验收：分别验证直播、切台、时移、计划录像、录像回放及 EPG；DVD 菜单、章节、字幕、音轨、硬件解码；蓝光菜单及 3D；MKV/MP4/HEVC/AV1、FLAC/APE/多声道及音频直通；外挂和内嵌字幕、缩略图、遥控器、全屏与退出返回 MCE；WHS 共享、录像归档、备份恢复。只有实际通过的功能才标注为可用。

官方组件对照：<https://codecguide.com/klcp_contents_comparison.htm>

音轨与字幕说明：<https://codecguide.com/faq_configuration.htm> <https://codecguide.com/faq_subtitles.htm>

### 4.5 PowerDVD 与电影库

#### PowerDVD

优先使用光驱随附的 OEM 版 PowerDVD 或现有安装包。安装前，应确认该版本是否包含 Cinema Mode、蓝光及 BD3D 播放功能，无需安装整套 CyberLink 软件。

安装后，可以在 MCE 的电影或 TV+Movies 菜单中测试官方 PowerDVD 入口，并检查蓝光菜单、字幕、音轨及退出后返回 MCE 的功能。Vista 兼容的旧版软件可能存在蓝光授权及解密支持限制；Windows 7、8 和 8.1 可以考虑 PowerDVD 15 或兼容的 OEM 版。Windows 10/11 社区版 WMC 能否注册及调用 Cinema Mode，仍需实际测试。

如果 MCE 集成无法使用，可以先保留现有 PowerDVD，尝试独立启动。只有确实需要升级时，才卸载旧版并更换兼容系统的版本。现代 PowerDVD 不再提供旧版 MCE 集成及部分 3D 功能，新发行的蓝光光盘及 4K UHD Blu-ray 的兼容性也需另行确认。

OEM 版与零售版的补丁不宜混用。普通 DVD 仍应优先使用 MCE 原生播放功能。3D 播放需要显示设备、显卡驱动和接口共同支持，因此在安装补丁前，应核对该补丁是否会取消相关功能。

#### My Movies 与镜像文件

Vista 可以考虑 My Movies 3.26，Windows 7、8 和 8.1 可以考虑 4.07。Windows 10/11 上的安装仍属于实验性方案，数据库依赖、系统版本检测、旧账户及数据服务均可能存在兼容性问题。

如果无法正常安装 My Movies，应保留 MCE 的原生电影库，而不是通过修改系统版本或安装 My Movies 5 来替代旧版内嵌功能。无需重复安装 Collection Management，也无需同时部署 My Movies 服务端和 Media Browser。

建议先添加少量本地电影及通过 UNC 路径访问的共享电影，测试封面、影片信息及播放功能。

UltraISO 主要用于创建、编辑和刻录镜像。Vista 和 Windows 7 可以手动使用 UltraISO 的虚拟光驱，Windows 8 及更高版本则可以使用系统自带的 ISO 挂载功能。只有 My Movies 确实需要自动挂载镜像，而现有方式无法实现时，才考虑 Virtual CloneDrive。安装前应停用或卸载其他重复的第三方虚拟光驱驱动。

最后，应分别测试 DVD ISO 和 BD ISO 的挂载及播放效果。

### 4.6 WHS 联动

应根据实际服务器版本选择下列部署指南。两代 Connector 不宜混装，也不应使用 Essentials 的安装程序替代 WHS Connector。

安装客户端软件后，应先通过账户凭据验证 UNC 共享目录及访问权限，再通过 MCE 的任务 → 设置 → 媒体库添加 Music、Pictures 和 Videos 等共享文件夹。

建议先将电视录像保存在本地。MCE 专用的 Home Server 或 TV Archive 插件与普通 Connector 具有不同用途。Vista 和 Windows 7 有历史集成案例，而 Windows 8 及更高版本仍需测试。如果插件无法正常使用，可以在录像完成后手动复制文件，或通过定时任务进行归档。正在录制的文件应等待录像结束后再复制。

对于 WHS v1，建议通过隔离的兼容网关或受限的旧电脑中转 SMB1 文件共享，而不是直接降低日常使用的 Windows 11 电脑的安全设置。WHS 2011 则应优先采用 SMB 2.1。

### 4.7 Kodi（备用方案）

只有当 MCE 无法满足实际播放需求时，才需要安装 Kodi。应根据系统选择一个兼容版本，并使用默认 eHome 遥控器按键，无需另外安装 EventGhost 或全局按键映射工具。

如果需要播放 IPTV，可以通过 Kodi 内置插件库安装与当前主版本匹配的 IPTV Simple Client，并填写原始 M3U 和 XMLTV 地址，以避免因代理转码而降低画质。

对于本地视频，可尝试启用 DXVA2，并测试 HEVC 和 4K 播放效果。旧版 Kodi 的 TLS 及插件库可能已经无法正常使用，因此应选择对应主版本的插件，避免混用新版插件。

Kodi 不应替代 MCE 成为默认影音中心，也不应占用遥控器的绿色 Media Center 键。退出 Kodi 后，应能够返回 MCE。

官方历史版本目录：

64 位：<https://mirrors.kodi.tv/releases/windows/win64/>

32 位：<https://mirrors.kodi.tv/releases/windows/win32/>

### 4.8 功能测试及开机启动

部署完成后，应检查以下功能是否正常。

| 类别 | 测试项目 |
| --- | --- |
| MCE 基础功能 | 启动、遥控器、全屏、DVD/CD 播放 |
| IPTV 与 EPG | 直播、录像、节目指南匹配及时间显示 |
| 音视频 | 本地媒体格式、PowerDVD 集成、My Movies、ISO 挂载及播放 |
| WHS | 文件共享、客户端备份及恢复 |
| 备用播放器 | Kodi 的播放、遥控器操作及返回 MCE |

可以通过任务计划程序设置代理开机启动。创建任务时，应指定实际工作目录、运行账户及必要权限，并避免重复启动实例。EPG 更新任务则应根据实际测试得到的退出状态配置。

系统还原点不能代替完整系统备份。最终应使用 WHS 或独立镜像工具完成备份及恢复测试，并如实记录未通过测试的功能。

## 5. Windows Home Server 部署指南

为避免同一份服务器教程在多个文件中重复维护，本手册采用独立的 WHS 部署指南作为正式参考。原手册中关于两代 WHS 的完整内容仍可通过 GitHub 历史版本查阅。

| 服务器 | Markdown | TXT |
| --- | --- | --- |
| WHS v1（2007） | [部署指南](../WHS_v1.md) | [文本版](../WHS_v1.txt) |
| WHS 2011 | [部署指南](../WHS_2011.md) | [文本版](../WHS_2011.txt) |

上述指南包含安装准备、服务端补丁、Connector、文件共享、客户端兼容性、备份与恢复，以及 MCE 集成等内容。原归档包中的 ClientMatrix.txt、配套脚本、下载清单及测试记录，也应结合对应服务器指南使用；这些原始附件并非全部已上传至仓库。

## 6. 下载资源与历史资料

软件下载地址、补丁及案例请参阅 [MCE 与 WHS 软件资源与参考资料](MCE_WHS_02_Downloads.md) 和 [完整下载及参考链接](02_完整下载及参考链接.md)。

原归档包的 02_Downloads.txt 与 Links.html 也可作为历史参考。部分地址及兼容性结论尚未重新验证，应以实际下载及测试结果为准。
