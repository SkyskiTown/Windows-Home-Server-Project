# TH67+ 全系统 MCE + Windows Home Server 部署手册

> 原始文本：[TXT 版本](TH67_01_Full_Guide.txt)。本版仅整理排版，保留原文资料及历史状态。

2026-11-24

**范围：** TH67+ / GTX960 / Sony eHome 遥控器. Vista SP2、7 SP1、8、8.1、10、11 六条影音主机路线; WHS v1 (2007) 和 WHS 2011 两条服务端路线. 六乘二种组合均有操作路线, 不表示所有组合的所有功能已被证明兼容.

**优先级：** 原生 MCE -> 解码器/内嵌插件 -> PowerDVD 官方集成 -> Kodi 备用. 每项只安装一套. 不装台标美化、MCEBuddy、EventGhost、Simple Radio、TMT、重复解码包、其他 CyberLink 套件. Virtual CloneDrive 仅 My Movies 自动挂载必需时安装. Win8.1 已全补丁, 不重复安装 KB2919442/KB2919355.

**说明：** 所有 TXT 为 UTF-16 LE BOM + CRLF, 可由 Vista 至 Win11 记事本打开. 文件名全 ASCII. Links.html 是 UTF-8 可点击离线索引. 外部安装包未随附, 旧链接可能失效; 明确区分官方直链、发布页、历史档案、案例、需要自备授权. 尚未取得的安装包仅保留下载线索.

**安装前：** 为当前系统做可恢复镜像, 保留有效密钥及原始安装介质, 一次只修改一个模块. 旧 Windows/WHS 只在隔离可信 LAN 使用, 不暴露公网. 所有实际功能以验收为准.

## 客户端与服务端组合 (6×2)

**说明：** 原生支持指厂商历史支持, 不表示当前联网安装/激活、所有补丁或新硬件保证成功. 任何备份必须完成恢复验收.

Vista SP2 + WHS v1: v1 PP3 正式Connector x86/x64; MCE联动有历史案例; MBR恢复

Vista SP2 + WHS 2011: 2011 UR4 正式Connector; MCE专用归档需实测; 备份/恢复按分区与驱动验证

Win7 SP1 + WHS v1: v1 PP3 正式Connector; MCE联动有历史案例; GPT/UEFI原生恢复不保证

Win7 SP1 + WHS 2011: 2011 UR4 正式Connector; MCE TV Archive优先测试; GPT/UEFI需KB2781272

Win8 + WHS v1: v1 PP3 非官方尝试; 历史用户报告可用, 备份与恢复单验

Win8 + WHS 2011: 2011 UR4 正式Connector; MCE插件需实测; GPT/UEFI需热修复

Win8.1 + WHS v1: v1 PP3 非官方尝试; 不将Win8案例等同8.1全兼容

Win8.1 + WHS 2011: 2011 UR4 正式Connector; MCE插件需实测

Win10 + WHS v1: v1 PP3 历史使用报告; SMB1隔离, 备份失败独立方案

Win10 + WHS 2011: 2011 UR4 RTM官方确认, 后续版本实测, SMB2.1优先; Win10升级后查任务目录/服务

Win11 + WHS v1: v1 PP3 2025案例仅控制台可用, 原生备份未证实; SMB1隔离网关+现代独立备份

Win11 + WHS 2011: 2011 UR4 非官方, 有失败案例; 原生Connector尝试后验收, 失败用独立备份

连接路线: v1 http://WHSV1:55000 或 \\\\WHSV1\\Software\\Home Server Connector Software; 2011 http://WHS2011/connect. 替换实际服务器名. 两个服务器不要使用相同机器名/IP, 不在同一客户端混装两代Connector. 普通共享可以与独立备份并存, 不重复运行原生与替代全机备份任务. 每个OS先看对应MCE文件, 再看目标WHS教程.

官方矩阵: https://techcommunity.microsoft.com/blog/SBS/client-connector-availability-with-windows-home-server-small-business-server-and/399033

v1 Win11案例: https://forum.home-server-blog.de/viewtopic.php?p=178413

v1 Win11失败案例: https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector

2011 Win11案例: https://forum.home-server-blog.de/viewtopic.php?t=25529

## 各系统专属安装与版本

### Windows Vista SP2 x64 (Home Premium/Ultimate)

**系统：** Windows Vista SP2 x64 (Home Premium/Ultimate)

**版本：** 6.0

**显卡：** 365.19

**Python：** 3.6.x (Vista x86 EXE preferred; Python optional)

**LAV：** 0.74.1 candidate

**PowerDVD：** PowerDVD 14 or compatible OEM

**My Movies：** My Movies 3.26

**Kodi：** Kodi 17.6 x86

**WMP：** WMP11

**运行库：** .NET 3.5 SP1 and 4.6 only if required

**MCE：** Original MCE; TV Pack optional

1. 安装带 MCE 的 Vista Home Premium/Ultimate SP2, 管理员运行 winver, 检查 %SystemRoot%\\ehome\\ehshell.exe. 无 MCE 的 Business/Home Basic 不是简单加功能可解决, 需正确授权版本. 若服务有异常, 先用 sfc /scannow 和原介质修复. TV Pack 2008 是 OEM 组件 (KB953272), 非必要不要装; 已装者可查 KB977864. 原版 MCE 可用代理的 legacy XML 导入, 不必为了 EPG 强装 TV Pack. Vista 旧软件优先隔离. 使用 365.19 驱动. 不安装 EPG123 或 Python3.12, 不用Win7+普通代理 EXE. Vista FFmpeg 若无法可靠获得, 使用现代机器运行 --vista 代理并在 Vista 本机映射节目指南. Kodi17.6备用.

### Windows 7 SP1 x64 (Home Premium/Professional/Ultimate)

**系统：** Windows 7 SP1 x64 (Home Premium/Professional/Ultimate)

**版本：** 6.1

**显卡：** 425.31 (3D) or 475.14

**Python：** 3.8.10

**LAV：** 0.74.1 or 0.79.2 candidate

**PowerDVD：** PowerDVD 15 Ultra/OEM

**My Movies：** My Movies 4.07

**Kodi：** Kodi 20.5 x64 candidate

**WMP：** WMP12

**运行库：** .NET 3.5.1 built-in, 4.8 if needed

**MCE：** Original MCE

1. 安装含 MCE 的 Win7 Home Premium/Professional/Ultimate SP1 (非N优先). 控制面板 -> 程序和功能 -> 打开或关闭 Windows 功能 -> Media Features -> Windows Media Center, 重启并运行 ehshell.exe. 若已启用不重复. 检查 SHA2/UCRT/运行库缺失, 不重复已集成更新. 3D Vision 与较新驱动二选一. EPG123使用Win7适配版本. Kodi20.5为候选, 如不能启动试19.x或更早且对应插件.

### Windows 8 Pro with Media Center x64 (non-N)

**系统：** Windows 8 Pro with Media Center x64 (non-N)

**版本：** 6.2

**显卡：** 425.31 (3D) or 475.14

**Python：** 3.8.10 conservative candidate

**LAV：** 0.79.2 candidate

**PowerDVD：** PowerDVD 15 Ultra/OEM

**My Movies：** My Movies 4.07

**Kodi：** Kodi 20.5 x64 candidate

**WMP：** WMP12

**运行库：** .NET 3.5 on demand, 4.6.1 maximum official

**MCE：** Original Media Center Pack

1. 安装非批量许可、非N Windows 8 Pro, 如已有 ProfessionalWMC 直接使用. 管理员 DISM /Online /Get-CurrentEdition. 控制面板 -> 向 Windows 8 添加功能 -> 已有产品密钥 -> 使用合法 Windows 8 Media Center Pack 密钥, 完成重启. 停售后在线添加/激活可能失败; 使用自有已授权原始 WMC 介质, 不把8.1社区MSI当作Win8包 (项目未声明支持8.0). 已拥有 MCE 才继续, 否则该分支不能完成合法原生安装. Win8.0 不装4.8或8.1 Update补丁. 若无法取得适配运行库/新版代理和EPG, 选择历史版或现代宿主代理. 8.0 的旧系统支持比8.1差.

### Windows 8.1 Pro with Media Center x64 (non-N, fully patched)

**系统：** Windows 8.1 Pro with Media Center x64 (non-N, fully patched)

**版本：** 6.3

**显卡：** 425.31 (3D) or 475.14

**Python：** 3.12.10

**LAV：** 0.79.2 candidate

**PowerDVD：** PowerDVD 15 Ultra/OEM

**My Movies：** My Movies 4.07

**Kodi：** Kodi 20.5 x64 candidate

**WMP：** WMP12

**运行库：** .NET 3.5 on demand; 4.8 if missing

**MCE：** Original Media Center Pack preferred

1. 你现有的 Windows 8.1 已全补丁. 管理员 DISM /Online /Get-CurrentEdition, ProfessionalWMC 直接运行 ehshell.exe. 零售 Pro 非N可按控制面板 -> 向 Windows 8.1 添加功能 -> 我已拥有产品密钥 -> 合法 Media Center Pack 密钥. 已停售且在线流程不保证; 需要准备原版安装介质. 若原生路径无法完成, 社区 wmcsetup 项目明确列8.1为目标, 可在系统备份后测试, 不覆盖已有原生 MCE. 两条路线二选一. KB2919442、KB2919355不重复下载. 其余按通用阶段.

### Windows 10 x64 (22H2 or existing compatible build)

**系统：** Windows 10 x64 (22H2 or existing compatible build)

**版本：** 10.0

**显卡：** NVIDIA Maxwell-compatible Win10 driver

**Python：** 3.12.10

**LAV：** 0.79.2 or supported newer release

**PowerDVD：** PowerDVD 15 for MCE test, newer authorized release only if needed

**My Movies：** My Movies 4.07 experimental

**Kodi：** Kodi supported x64 release

**WMP：** WMP12 legacy

**运行库：** .NET 3.5 and supported 4.x if required

**MCE：** Community WMC MSI

1. Win10 微软不再提供原生 MCE. 使用非N x64或已补齐必要媒体组件的系统. 备份系统及已有 MCE 配置, 如果之前安装过社区包, 先用其卸载程序卸载并重启. 从 https://github.com/garyan2/wmcsetup/releases 取得项目 MSI x64 (当前页面8.9.6; 可回退旧版, 不叠装). 选择普通安装, 初始不选额外 Mini-Mods/Tuner Aid; 8.9.3+ 可按发布说明自动处理 Microsoft DVD Player 依赖, 旧版按作者说明单装. 完成重启, 运行 ehshell.exe. 先测普通媒体、遥控器与DVD, 再电视. 若旧版已配置, 备份数据库和调谐器设置. 现代系统更新可能破坏WMC, 先验收后保留可恢复镜像. DRM CableCARD 不支持新版本系统 (与本 IPTV 无关). 项目明确测试10 1507至22H2, 不等于所有累积更新/插件兼容. Win10 非ESU系统也已停止普通安全支持.

### Windows 11 x64 (24H2 validated by WMC project; other builds test)

**系统：** Windows 11 x64 (24H2 validated by WMC project; other builds test)

**版本：** 10.0

**显卡：** NVIDIA Maxwell-compatible Win11 driver

**Python：** 3.12.10

**LAV：** 0.79.2 or supported newer release

**PowerDVD：** PowerDVD 15 MCE integration experimental; supported current release if necessary

**My Movies：** My Movies 4.07 experimental

**Kodi：** Kodi supported x64 release

**WMP：** WMP legacy optional feature

**运行库：** .NET 3.5 as required by actual build, built-in 4.x

**MCE：** Community WMC MSI

1. TH67+ Sandy/Ivy Bridge 平台不满足微软通常的Win11 CPU/TPM要求, 本分支仅针对你已经合法安装且能工作的Win11 x64, 不提供绕过硬件要求保证. Win11无原生MCE. 如有旧社区包先卸载并重启, 保留数据库和系统镜像. 下载 wmcsetup x64 MSI https://github.com/garyan2/wmcsetup/releases , 优先当前8.9.6候选, 或8.9.2及以后 (8.9.1明确在24H2存在AC3和HDHR扫描故障). 8.9.2项目记录验证24H2; 25H2/后续版本需实测, 不宣称已全部适配. 8.9.3+依发布说明处理DVD Player依赖; 初装不启用可选Mini-Mods. 启动ehshell.exe, 检查 AC3声音、HDHR 扫描、全屏和遥控, 逐步测试. 不使用 Win8.1 原生 Pack, 不重复注册解码器. 若硬件驱动、社区 MCE 或安全策略使某功能无法运行, 保留该功能未通过并使用备用路径. 参考 https://garyan2.github.io/win10.html 和 https://www.thegreenbutton.tv/wiki/index.php/Windows_Media_Center_in_Windows_10 .

## 通用阶段 1: 驱动与运行库

从对应版本的驱动页获取 GTX960 驱动, 仅装一套. 主板网卡、声卡、芯片组按 PCB 和设备管理器选择, 不强装其他系统驱动. eHome 遥控接收器首先用系统驱动; 测试方向键、OK、返回、绿色键、播放、音量和唤醒. 需要旧 DirectX 组件再装 June 2010, VC++ 按依赖装 x86/x64 (64位系统也可能有32位插件). .NET 3.5 和 4.x 可共存, 4.x 不叠装多个版本. Win8及以后 .NET3.5 按实际系统支持情况从相同版本介质 sources\\sxs 启用, 管理员 CMD 示例: DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:D:\\sources\\sxs (替换盘符; Win11 新版本可能需要单独安装程序). Win7 的3.5.1系统内置. Vista 不装 .NET4.8. 原生 DVD/音乐/照片/全屏测试通过后再装第三方.

## 通用阶段 2: IPTV

从 HDHRProxy 项目取同一版本源码及 dist, 解压 C:\\HDHRProxy. Vista 使用 HDHRProxyWMC-IPTV-vista-x86.exe 并指定 --vista; 其余可测试普通 x64 EXE, 若旧系统不运行则用对应 Python 源码方案 (Python --version, python main.py --help), 不同时启动两个实例. 在该目录放兼容 ffmpeg.exe、ffprobe.exe, 用 -version 检查, Vista 的具体构建必须实测, 不因 x86 就假定兼容. 若旧机器 TLS 或 FFmpeg 无法运行, 将代理移至 Win10/11 或现代宿主/VM, 保留旧 MCE 客户端, 使用与客户端相符的流编码; EPG仍在实际 MCE 客户端导入. 两种客户端编码需求不同可使用独立代理/设备ID, 不混同频道阵容.

先用项目自带 config.json/config.example.json, 备份后填写本人有权访问的 M3U URL 或本地文件, 保持原 guide number 和 device_id. 不将含鉴权信息的 M3U 公开. 附件 Tools/Start-Proxy.cmd 和 Import-Guide.cmd 采用命令行方式, 按说明填写 playlist.m3u 和 guide.xml. 若已有配置优先使用自己的配置, 不覆盖.

检查 HTTP 5004 (或实际配置端口) /discover.json /lineup.json, UDP 1900、UDP/TCP 65001, netstat -ano 检查冲突. 仅在可信 LAN 对实际需要的应用和端口放行, 不关闭防火墙. 必要时用支持本系统的 SiliconDust HDHomeRun 软件, 不重复安装电视服务器.

MCE 设置 -> 常规 -> Windows Media Center 设置 -> 设置 Internet 连接, 扫描前选择无始终在线连接, 避免访问已停用的微软节目指南. 设置 -> 电视 -> 电视信号 -> 设置电视信号, 按项目模拟 ATSC 数字天线选择相应地区 (如美国) 及当地向导要求, 先少量频道. 测试切台、声音、全屏、录像与实际 guide number; 保存 lineup.json 和扫描呼号. 项目 README 目前列出单阵容最多1024生成频道, 1959条候选不等于可全部扫描; 先选&lt;=1024, 若需分多个阵容要分别验证扫描、频率/频道号/设备ID冲突, 不承诺1959条同屏. 不改既有编号直至备份。

Vista 默认 MPEG-2, README 记载其轻量 profile 640x360; Win7+ 默认 H.264, 具体实际输出以日志及 ffprobe 为准. 不把转码降分辨率视为实现4K. 若高码率卡顿, 先检查原源、代理输出、硬件解码、CPU、丢帧和驱动, 对比 --copy-video auto/off (off 强制重编码, 可能改变画质); 先查选定版本 --help 再用参数. Vista 不强行使用 H.264 TV 输出. 4K/HEVC 电视直播 MCE 尚无通用保证, 先试原始画质兼容, 失败用 Kodi. 项目文档 https://github.com/jns630/HDHRProxyWMC-IPTV-Vista-7

## 通用阶段 3: EPG

epg.pw 下载实际 CN/HK/TW XMLTV (gzip 解压后为XML), 在现代电脑进行下载/匹配更稳定. 附件 EPG/TH67_epg_pw_1959.csv 保留用户之前确认的1959条名称候选; 网站ID不等于 XMLTV ID, 仅有名称匹配不表示存在节目. EPG/audit_epg.py 是只读核验脚本, 使用 --table 指定文件, --download 获取数据, 或事先下载至 data 目录. 检查 audit.csv 的唯一候选、实际节目数、地区、版本与时区, 人工处理歧义. 将实际XMLTV ID写入对应 M3U 的 tvg-id, 保留原频道号; 将确认的 XMLTV 数据合并成 guide.xml (同一ID冲突须人工消解, XML根为tv). 不凭空创建 ID 或 MXF. 无节目频道保留空指南时使用项目的 --include-unmatched-channels.

先扫描后导入: 停止代理(避免端口冲突), 关闭 MCE 且确认无录像, 备份 MCE 数据库/系统. Vista 使用项目 --vista --map-guide-wmc, 有 TV Pack 用 loadmxf, 无 TV Pack 用 ehepg XML fallback. Win7/8/8.1/10/11 使用兼容 EPG123 客户端 (先用已有1.8.4.3, 按实际依赖调整), 再执行 --map-guide-wmc. 无 EPG123 时项目可回退 loadmxf, 但自动绑定可能不同. EPG123 不必订购 Schedules Direct, 手工导入和自动匹配是不同功能. 检查实际频道、名称、时间、节目长度和日志. 若出现 H1402 XML/MXF 错误, 检查 XML 合法性、编码、非法控制字符和呼号是否为实际扫描值, 不盲目改为 ASCII 而丢中文; MXF 必须以实际导入通过为准. 成功后先在任务计划程序建立每天更新任务, 按所选工具的实际退出行为配置, 禁止与录像或代理冲突. 只有完整一次手动导入通过才自动化. 附件导入脚本不自动停止录像或执行任务.

EPG123: https://garyan2.github.io/download.html

导入: https://garyan2.github.io/import.html?server=none

XMLTV: https://epg.pw/xmltv.html?lang=zh-hans

## 通用阶段 4: MCE 音视频

先用系统原生解码器测试 MPEG2/DVD/电视; 安装一个兼容 LAV Filters (Splitter/Video/Audio, x86/x64 按进程), 先测试 MKV/FLAC/HEVC 本地文件. 用 Codec Tweak Tool 查优先级; 不全局禁用 Media Foundation, 不把电视链路当作普通 DirectShow. MediaInfo 查看编码/码率, GraphStudioNext 查 DirectShow 链路 (并不能直接证明 MCE 电视实际使用同样滤镜). LAV DXVA2 硬件解码实测 GTX960, 逐个测试 1080p/4K, 检查画质/掉帧. WMP Tag Plus 仅音乐标签识别有缺失时安装. ffdshow + Media Control 仅确需 MCE 内字幕/音轨且本系统插件可用时安装, 不和 LAV 抢默认格式. 不装 Haali/K-Lite/Shark007. MCE 菜单调整如需在 Vista/7 可研究 Media Center Studio; 8及以后先用原生入口, 不盲目替换系统资源. 无需台标美化.

## 通用阶段 5: PowerDVD 与电影库

用原厂光驱附赠 OEM 或已授权 PowerDVD, 先确认 Cinema Mode、BD、BD3D 权限; 不安装整个 CyberLink 套装. 在 MCE 电影/TV+Movies 中测试官方入口, 蓝光菜单、字幕、音轨和退出返回. Vista 后期旧版蓝光授权/解密支持存在限制; 7/8/8.1 推荐15版或 OEM; Win10/11 社区 WMC 可能无法注册/调用 Cinema Mode, 不保证. 如果 MCE 集成不能用, 先保留已选的同一 PowerDVD 独立启动, 必须升级才卸载旧版再换支持系统的新版本. 现代 PowerDVD 不具旧 MCE 集成和旧3D支持, 不承诺新盘/4K UHD BD. 不跨OEM/零售打补丁. PowerDVD不替换普通 DVD 默认 MCE. 3D 需显示器/驱动/接口配合; 不盲装取消3D的补丁.

**My Movies：** Vista 3.26, 7/8/8.1 4.07, 10/11 仅实验安装 (数据库依赖/系统版本检测/旧账户及数据服务可能失败, 失败就保留MCE原生电影库, 不改系统版本或装新版 My Movies 5 替代内嵌). 不重复安装 Collection Management. 建少量本地电影和 UNC 共享电影, 测试封面/影片信息与播放. UltraISO 用于创建/编辑/刻录镜像; Vista/7 可手工使用其虚拟光驱, Win8+ 可系统内置挂载. 只有 My Movies 确需自动挂载且原方式无法联动时, 使用 Virtual CloneDrive 并关闭/卸载其他第三方虚拟驱动. 测试 DVD ISO 与 BD ISO. 不重复部署 My Movies 服务端及 Media Browser.

## 通用阶段 6: WHS 联动 (选其一)

按 WHS_v1.txt 或 WHS_2011.txt 安装服务端, 按本系统的 ClientMatrix.txt 选择 Connector. 两代 Connector 不混装, 不用 Essentials 的包替代. 先验证有凭据的 UNC 共享及权限, 再在 MCE 任务 -> 设置 -> 媒体库添加 Music/Pictures/Videos. 录像先存本机; MCE 专用 Home Server/TV Archive 插件与普通 Connector 不同, Vista/7历史有案例; 8及以后需验证, 不可用时手工或受控定时复制已经录完的文件, 不动正在录制的文件. WHS v1 的 SMB1 对现代 Windows 有安全限制; 使用隔离兼容网关或受限的旧机文件中转, 不把主力 Win11 直接降级安全策略. WHS 2011 优先 SMB2.1.

## 通用阶段 7: Kodi (最后备用)

只装当前系统适配的一个版本. 用默认 eHome 按键, 不安装 EventGhost 或全局映射工具. Kodi 插件库安装与主版本匹配的 IPTV Simple Client, 填原始 M3U/XMLTV (不经代理降画质). 本地视频设置 DXVA2, 实测 HEVC/4K, 旧版 TLS/插件库可能失效, 不混装新版插件. Kodi 不抢绿色键、不作默认影音中心. 遥控退出后返回 MCE. 官方历史仓库 https://mirrors.kodi.tv/releases/windows/win64/ 和 https://mirrors.kodi.tv/releases/windows/win32/ .

## 通用阶段 8: 验收及开机自启

逐项验证: MCE启动、遥控、全屏、DVD/CD、IPTV直播/录像、EPG匹配及时间、音视频格式、PowerDVD集成、My Movies、ISO、WHS共享/备份/恢复、Kodi备用. 任务计划程序添加代理启动 (固定工作目录、实际账号、需要时提升权限, 避免重复启动), EPG更新按实测退出码配置. 恢复点不等于完整系统备份. 最终用 WHS 或独立镜像备份及恢复验证, 未通过的功能明确标为未支持.

## Windows Home Server v1 (2007) x86 + Power Pack 3 部署

### 1. 安装前

准备 WHS v1 安装光盘、客户端连接软件光盘（Connector CD）和计算机恢复光盘（PC Restore CD）; Lenovo D400、HP 和 Acer 等品牌家用服务器应优先使用对应型号的原厂恢复介质, 不把其他品牌恢复盘混用. 历史版本及哈希线索 https://www.betaarchive.com/forum/viewtopic.php?t=42187 . 目前尚未找到经过确认的完整 ISO 下载地址. WHS v1 基于 Server 2003 x86, 不是2011. 使用兼容32位存储/网卡驱动, 空白系统盘 (建议160GB以上), 数据盘先断开. 旧机使用Legacy BIOS/MBR, 不用GPT大盘或4Kn作系统盘. 数据盘优先单盘&lt;=2TB及512字节逻辑扇区, 512e兼容需验证. VM可用1-2 vCPU/2GB RAM、Legacy BIOS、IDE/SATA及兼容网卡, 桥接可信LAN. 不把同一物理盘同时交给飞牛OS与WHS写入. 虚拟机底层 RAID 不替代独立备份.

### 2. 安装

从 DVD 启动, 选择 New Installation (会清除安装选中的磁盘, 品牌家用服务器请按照原厂恢复向导操作). 不选 Server Reinstallation 作为新装. 输入产品密钥、服务器名(例 WHSV1)、管理员密码（建议使用强密码）、日期时间. 完成安装后检查系统盘、网卡及 Console, 路由器 DHCP 保留服务器 IP. 在安装完成并做快照后逐个添加空数据盘, 不将已有数据的磁盘直接加入池. 使用 Console -> Server Storage -> Add, 注意该操作可能格式化. Drive Extender 管理共享文件夹, 对重要共享开启 Folder Duplication (至少两块物理/独立虚拟磁盘, 不视为独立备份); 不手动搬运 DE tombstones 或 D:\\DE, 不把普通RAID教程直接用于DE. 共享 Music/Photos/Videos/Recorded TV/Software 建用户权限, 开启非空密码, 不开放来宾. 定期独立备份数据及备份数据库.

### 3. 服务端更新

先检查 Console -> Settings -> Resources 版本以及添加删除程序中显示的更新. 使用对应原厂语言包. 优先 PP3 已集成介质; PP1 (KB944289), PP2 (KB956587), PP3 (KB968349), Search 4.0 相关 KB969949 及适用的历史先决更新/累积更新. 如果从RTM起步, 根据KB适用性依次应用PP1、PP2、PP3并重启, 已含更新跳过; PP2时期 KB963032/KB972421 按原始依赖及已有包选择. PP3 后安装适用的 UR1 KB979453、UR2 KB981089 (后者不视为包含前者), 以及可取得的 Server 2003/WHS 安全更新. 不安装WHS2011补丁, 不将x64包安装到v1. 使用现代联网PC下载, 比对微软签名、文件名、原发布记录, 在服务器离线运行对应 EXE, 每阶段重启后查看版本. 不因为下载超时而选择不明修改包. PP3 简体中文和英文微软CDN历史地址均在 Links.html / 02_Downloads.txt, 当前抓取超时, 不能保证仍可下载. 参考 https://win2k.org/blog/2009/11/26/1021679/ 和 https://forum.home-server-blog.de/viewtopic.php?t=24087 . PP3增加Win7兼容和增强MCE联动; 历史更新清单 https://forums.wsusoffline.net/viewtopic.php?f=6&t=8190 .

### 4. 安装客户端 Connector

使用服务器更新后的 Connector (不要用RTM旧CD覆盖PP3). 在客户端访问 http://WHSV1:55000 或打开 \\\\WHSV1\\Software\\Home Server Connector Software , 将安装目录完整复制到本地并运行 Setup.exe, 使用本机管理员身份及服务器管理密码. x64客户机须使用正式支持的 x64 Connector (PP1起提供), 不要以早期Vista绕过方法代替. 每台系统单独命名; Console -> Computers & Backup 选择客户端, 配置备份磁盘及窗口. Vista SP2与Win7 SP1优先原生安装; Win8、8.1、10、11非官方, 单独按 ClientMatrix.txt 测试. v1 支持最多10台客户端; 旧版本可能存在限制, 不通过修改授权扩大.

### 5. 文件共享与现代系统

v1只有SMB1服务端. Vista/7/8/8.1通常保留SMB1客户端能力, 但不要在连接公网或主力现代PC上无条件启用. Win10/11默认可能无SMB1, 24H2/25H2签名要求更严格. 优先隔离v1与现代电脑, 例如在隔离旧Windows VM或独立网关上只连接v1 SMB1, 将经过权限限制的本地中转目录通过SMB2/3向现代客户端提供; 不将v1 SMB端口转发公网, 不共享凭据, 不假定普通网络桥接可以自动转换协议. 网关应有两个明确网络边界或访问控制, 仅开放需要的主机, 由受控复制任务将数据同步至v1, 完成后核对SHA256/文件数. 中转不是v1原生Connector, 不提供v1原生客户端备份功能. 如必须直接测试SMB1, 仅在隔离测试机, 明确风险并确认本地策略, 测试后禁用; 不降低主力系统签名/NTLM/TLS策略. 文件共享和Connector是两件事, 不能以映射盘成功推定备份可用.

### 6. Windows 8/8.1/10/11 非官方案例

Windows 8/10曾有长期使用WHS v1备份的用户报告, 升Win11后Connector消失且不能重装: https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector . 不是官方支持. Win8/8.1/10优先测试第4节PP3包, 不行再用兼容模式尝试, 不盲改系统服务/注册表. Win11 2025-03-16的Acer WHS v1案例: 将安装CD复制到USB, 将 setup.exe 与 WHSConnector_x64.msi 的兼容模式设为Vista, 执行setup.exe, 在开始菜单或托盘找到Windows Home Server Console. 原帖无法完整回忆过程, 远程桌面失败, 未报告备份/恢复成功, 所以仅作为实验路线. 原文 https://forum.home-server-blog.de/viewtopic.php?p=178413 . 实操优先使用已更新服务器的对应包, 备份系统, 本机管理员运行, 确认服务及日志, 不预先关闭现代安全功能. 若失败保留原备份、卸载失败客户端, 使用独立备份. Windows 11 的原生备份功能尚未得到验证.

### 7. 备份与恢复

Console -> Computers & Backup -> Configure Backup, 选择可支持的NTFS卷, 设置时间窗口, 手动 Backup Now. 验收包含两次备份和文件恢复: 创建测试文件, 哈希记录; 修改后再备份; 从两次备份分别恢复到其他目录并比对. v1不具WHS2011的UEFI/GPT热修复; 原生整机恢复主要适用于旧BIOS/MBR/兼容控制器, 不把UEFI、GPT、Secure Boot、NVMe、BitLocker、4Kn 当作已支持. 使用原版 PC Restore CD, 测试启动及网卡驱动, 在备用盘/隔离VM恢复并实际引导, 不在唯一系统盘做首次验证. 客户端备份库及共享另做独立备份. v1原生备份失败时, Vista/7/8/8.1选择与实际版本相符的离线镜像工具或受支持的旧备份工具; Win10/11 可选 Veeam Agent Free (适用性见厂商), 保存到现代SMB2/3中转或外部盘, 不强迫连接SMB1. 先在现代存储验证备份和恢复, 再将独立副本归档到v1. 不把Veeam当成WHS原生备份. https://www.veeam.com/products/free/microsoft-windows.html .

### 8. MCE 联动

Vista/Win7: PP2/PP3历史 MCE Connector/Home Server/TV Archive, 安装普通Connector后从服务器或已安装组件查找对应 Media Center Connector. 在MCE内核对Home Server入口、共享库和录像归档, 不从2011或其他品牌服务器混装插件. Win8/8.1/10/11均视为实验, 若不工作则在MCE添加可访问的UNC音乐/照片/视频, 已完成录像手动复制或使用受控计划任务, 不复制正在写入的录像. 不保证社区WMC内运行旧插件. 普通Connect成功不等于MCE插件正常.

### 9. 维护

服务器与旧客户端只在可信隔离LAN, 禁止公网RWA/SMB/RDP, 保留独立数据备份及恢复介质. 先完成服务器快照/备份和测试, 再长期使用. 如要从v1迁移到2011, 不是就地升级; 在不同系统盘安装2011, 从v1备份/共享复制数据并校验, v1客户端备份库不要直接导入2011. 原旧机/备份保留至验收完成.

## Windows Home Server 2011 x64 部署教程

**目标：** Vista SP2 / 7 SP1 / 8 / 8.1 / 10 / 11

**版本：** 2026-11-24

### 0. 兼容性与部署原则

Vista SP2 (x86/x64)、7、8、8.1: 原生 Connector。Windows 10 RTM: 微软曾明确验证安装、连接、备份和恢复均可用; 后续版本需测试。Windows 11 x64: SMB 2.1 共享可用, Connector 非官方, 不保证备份/裸机恢复; 不以安装成功作为验收。ARM64 不假定兼容旧 Connector。现代客户端无法使用 WHS 原生备份时, 改用 Veeam Agent Free 保存到独立 SMB 共享, 不重复运行两套备份任务。Veeam 不会进入 WHS Dashboard 的客户端备份列表。

微软官方兼容矩阵: https://techcommunity.microsoft.com/blog/SBS/client-connector-availability-with-windows-home-server-small-business-server-and/399033

Vista/7 原始兼容列表转录: https://satsumahomeserver.com/blog/620

生命周期: https://learn.microsoft.com/en-us/lifecycle/products/windows-home-server-2011

WHS 2011 最多 10 台 Connector 客户端。停止支持的系统限制在可信局域网, 不开放公网 RWA/RDP/SMB, 不关闭防火墙, 不为兼容性默认开启 SMB1、来宾登录或旧 TLS。

### 1. 准备安装介质

准备 WHS 2011 RTM x64 安装光盘或 ISO 镜像, 不是 WHS v1、SBS 2011 Essentials 或 Server 2012 Essentials。微软订阅历史下载入口 (能否获得取决于账号和库存): https://my.visualstudio.com/Downloads

**英文服务端 ISO：** en_server_install_disc_windows_home_server_2011_x64_dvd_658487.iso

**SHA1：** A01A33EB26DE2A3E91C9C0371B549977173725F3

**英文客户端恢复 ISO：** en_client_restore_disc_windows_home_server_2011_x86_x64_cd_658475.iso

**SHA1：** 86B6F394B232230D1F9A4097B24757F9A12C7FC4

镜像历史元数据 (非官方下载): https://thecollectionbook.info/windows/home-server-2011/278

<https://files.rg-adguard.net/file/6aad1214-b56d-3f6d-d495-d4dcf4edd9e1>

中文可选原版为香港或台湾繁体版本; 同一语言不同镜像须分别核对哈希。无已确认的简体中文版原版下载。

现代电脑用 PowerShell Get-FileHash -Algorithm SHA1 -LiteralPath '路径' 检查; 旧 Windows 可使用 certutil -hashfile 文件路径 SHA1。

光盘用 UltraISO 刻录 ISO; 虚拟机可直接挂载 ISO。准备兼容 Server 2008 R2 x64 的存储及网卡驱动 (按实际硬件取得), 不把现代 Win11 驱动直接装入 WHS。

### 2. 安装服务端

- **2.1** 物理机: 使用单独空白系统盘 (建议 >=160GB, 4GB RAM 或以上; 2GB 为最低要求), 先断开存有数据的硬盘。优先使用有兼容驱动的 SATA/AHCI 或虚拟 SATA 控制器。安装会清除目标盘数据。

- **2.2** 如果在飞牛 OS 的 i9 NAS 内运行 WHS 2011, 推荐 x86-64 虚拟机, 2-4 vCPU, 4-8GB RAM, 160-200GB 系统虚拟盘, 另加数据虚拟盘。用 BIOS/Legacy 虚拟固件作为保守起点, 虚拟网卡选有 Server 2008 R2 驱动的型号, 桥接到可信 LAN, 让客户机可直接访问服务器。不要把同一物理硬盘同时交给宿主与虚拟机写入。若 D400 作为服务器, 先验证 x64 驱动及不连接显示器时的系统安装方法, 2GB 内存仅适合轻负载。

- **2.3** 从 DVD 启动, 选择全新安装, 完成磁盘选择、地区、服务器名 (示例 WHS2011)、管理员密码、产品密钥和时间设置。保留工作组配置, 不使用域加入补丁。完成后用 DHCP 地址保留固定服务器 IP (示例 192.168.1.20)。确认网卡与本地 Dashboard 能正常工作。

- **2.4** 对数据盘使用 GPT + NTFS (大于 2TB 必须考虑 GPT)。Dashboard -> Server Folders and Hard Drives 中移动共享文件夹和 Client Computer Backups 到预定数据盘, 不直接搬动正在运行的备份数据库。不使用 WHS v1 的 Drive Extender。宿主 RAID/镜像不是备份; 原生 WHS 服务端备份有约 2TB 旧式限制, 大数据须另行分卷/独立备份并验证恢复。

安装图文: https://www.groovypost.com/howto/install-windows-home-server-2011-connect-client/

<https://www.pcworld.com/article/491760/windows_home_server_2011_what_it_is_and_how_to_use_it.html>

服务端备份限制案例: https://coupeville.nl/2011/07/23/server-backups-in-windows-home-server-2011/

### 3. 服务端补丁

在现代联网电脑上下载, 经签名和哈希检查后复制到 WHS。WHS2011/02_Downloads.csv 有已找到的原始地址和目录入口; 历史链接可失效, 不把其他产品的同名热修复安装到 WHS。WHS2011/03_Download-Patches.ps1 只尝试 Microsoft 更新 CDN 上有预期 SHA1 的文件, 不运行安装包。

先创建虚拟机快照或离线系统备份。管理员 CMD 使用 dism /online /get-packages 查看现有补丁。已安装/被取代的补丁跳过。MSU 双击或 wusa.exe "完整路径.msu" /norestart; CAB 用 dism /online /add-package /packagepath:"完整路径.cab" /norestart。检查退出状态和 CBS.log, 不强行绕过适用性。每个阶段重启, 再继续。

- **3.1** KB2757011 (UR4, 服务端) 必装。UR1/2/3 不重复安装。KB2757014 是 UR4 客户端更新, 通常由服务端自动分发, 不当作独立服务端补丁执行。

KB2757011: https://mskb.pkisolutions.com/kb/2757011

KB2757014: https://mskb.pkisolutions.com/kb/2757014

- **3.2** 为 UEFI/GPT 客户端准备 KB2781272 服务端热修复; 提取原始 Microsoft 自解压包里的 Windows6.1-KB2781272-x64.msu, 核对签名与适用产品后安装, 重启。它不包含在 UR4 中。KB2781278 是客户端对应更新, 核对 Connector 分发及必要时按 KB 原始指导处理。若无法获取经验证的 KB2781272, 不宣称已具备 GPT/UEFI 原生备份能力, 暂用独立备份。

KB2781272 说明: https://mskb.pkisolutions.com/kb/2781272

原始热修复存档线索: https://learn.microsoft.com/en-us/answers/questions/4070685/looking-for-this-kb2781272

历史论坛: https://forums.wsusoffline.net/viewtopic.php?f=6&t=9931

KB2781278: https://mskb.pkisolutions.com/kb/2781278

- **3.3** 已安装 KB2781272 的分支使用 KB2934953 修复某些 .NET 更新导致的客户端备份失败; 未安装 UEFI 热修复的分支使用 KB2934950。不要将两者作为必须连续安装的补丁。

<https://support.microsoft.com/en-gb/servicing/os/windows-server/2017/01/client-backup-fails-on-a-computer-that-is-connected-to-a-windows-based-server-that-has-a-uefi-hotfix>

<https://mskb.pkisolutions.com/kb/2934950>

- **3.4** 如需后期 Server 2008 R2 SP1 更新, 补齐适用的服务堆栈 KB4490628 和 SHA-2 KB4474419 v3 (先 SSU, 再 SHA-2, 重启; 若已有后续取代包则不降级)。继续补齐适用的历史安全更新, 不把这两个补丁视为全补丁。

<https://mskb.pkisolutions.com/kb/4490628>

<https://support.microsoft.com/zh-cn/topic/windows-server-2008-r2-windows-7-%E5%92%8C-windows-server-2008-%E7%9A%84-sha-2-%E4%BB%A3%E7%A0%81%E7%AD%BE%E5%90%8D%E6%94%AF%E6%8C%81%E6%9B%B4%E6%96%B0-2019-%E5%B9%B4-9-%E6%9C%88-23-%E6%97%A5-84a8aad5-d8d9-2d5c-6d78-34f9aa5f8339>

- **3.5** KB2885314 为 IE11 访问 RWA 的历史兼容修复, 不需要 RWA 则略过; 不开放公网。

<https://mskb.pkisolutions.com/kb/2885314>

### 4. 配置共享与 SMB

Dashboard -> Users 添加每个家庭用户, 使用非空密码。Server Folders and Hard Drives 创建/配置 Music, Pictures, Videos, Recorded TV, Software 和按需单独的 ModernBackup-PCNAME 共享, 为对应账户设置最小读写权限, 不启用 Guest。不要把 WHS 客户端备份数据库目录当通用共享使用。

Vista 使用 SMB2.0, WHS2011 可提供 SMB2.1, 7-11 可协商 SMB2.1。现代客户端资源管理器输入 \\\\WHS2011\\Videos, 通过 WHS2011\\用户名 登录。Win10/11 PowerShell Get-SmbConnection 查看 Dialect。24H2/25H2 签名要求下应首先让服务端支持签名并使用认证账户, 不关闭客户端签名。如果连不上先排查 445/TCP、防火墙本地子网范围、名称解析、账户权限、密码、服务端 SMB2 是否开启。

官方 SMB 版本与签名说明:

<https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/a64e55aa-1152-48e4-8206-edd96444e7f7>

<https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing>

<https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3>

### 5. 安装 Vista SP2 至 Windows 10 的 Connector

每台电脑独立命名, 多系统分别使用不同名称 (如 TH67-VISTA, TH67-W81), 不超过 10 台。检查时间同步、同一可信网络, 先验证共享, 再安装 Connector。

访问 http://WHS2011/connect (替换为实际服务器名), 下载服务器生成的 ComputerConnector 安装程序, 使用本地管理员权限运行; 输入服务器凭据, 按提示启用备份和 Launchpad。不要混用其他 WHS/Essentials 产品的 Connector 安装包, 不需要 SkipDomainJoin。若浏览器打不开, 先测试 http://服务器IP/connect 和名称解析, 正式安装优先用正确的服务器名称, 不绕过未知证书。保留原安装包和现有备份, 升级前卸载旧 Connector (如需要), 升级后从当前服务器重新安装并重启。

参考: https://www.groovypost.com/howto/install-windows-home-server-2011-connect-client/

视频: https://www.youtube.com/watch?v=jXvA6h5EC5E

### Windows 10 Anniversary 任务目录缺失导致重装失败的修复案例: https://forum.home-server-blog.de/viewtopic.php?start=15&t=23262

仅在卸载后确实有 Path not found 且任务计划程序残留 Windows Server 目录、磁盘上对应目录不存在时, 管理员 CMD 执行 mkdir "%SystemRoot%\\System32\\Tasks\\Microsoft\\Windows\\Windows Server", 然后重新安装。不要删除任务数据库或批量清除注册表。

### 6. Windows 11 x64 测试流程

先用与第5节相同的原生安装步骤, 不套用 Server 2012/2016 专用修复。不预先关闭安全功能。若失败, 运行 WHS2011/04_Diagnose.cmd 收集系统版本、网络、服务、VSS 和更新信息; 查看 %ProgramData%\\Microsoft\\Windows Server\\Logs 中安装及备份日志, 如无则记录实际位置。Win11 管理员 PowerShell: Test-NetConnection WHS2011 -Port 445; Test-NetConnection WHS2011 -Port 80; Test-NetConnection WHS2011 -Port 443 (未启用 HTTPS 时不必开放 443)。检查服务状态、事件查看器 Application/System 和 VSS writers。若证书错误, 在可信服务器本机核对有效期、名称、指纹、链及 IIS 绑定; 不盲目信任未知证书或关闭验证。若 TLS 错误, 先确认具体协议不匹配, 不全局重开 TLS1.0/1.1; 无法安全兼容则走独立备份。

升级前保留可恢复系统镜像和 Connector 服务配置快照 (WHS2011/05_Export-ConnectorServices.ps1, 仅导出, 不自动导入)。升级后先重新启动, 检查 Connector 服务是否消失/被禁用, 优先从服务器卸载重装 Connector (保留服务器上的历史备份记录)。如果旧任务路径故障, 按第5节处理。不要将其他设备或 Essentials 版本的服务注册表直接导入 WHS 客户端。

WHS 2011 真实案例: 2025-01 Win11 可以发起备份但失败: https://www.reddit.com/r/WindowsServer/comments/1ic9api/win11_on_whs_fail_backup_nas/

2025-11/12 Win11 更新及 25H2 导致 Connector 失效, 有重新安装建议, 原帖未确认解决: https://forum.home-server-blog.de/viewtopic.php?t=25529

2022 WHS 2011 Connector 安装失败及清理案例 (Lights-Out 恢复, 不等于 WHS 备份恢复): https://forum.home-server-blog.de/viewtopic.php?t=24687

2020 WHS 2011 证书错误案例: https://learn.microsoft.com/en-us/answers/questions/90989/whs-2011-clients-offline-certificate-issue-how-to

相邻产品参考, 不能直接用于 WHS: Windows Server Essentials 2016 Win11 服务注册项/证书修复案例 https://forum.home-server-blog.de/viewtopic.php?p=178398 ; 脚本原文 https://sbsland.me/2022/10/03/windows-10-update-1903-und-der-essentials-connector-fix/ ; 微软 Essentials 升级问题 https://techcommunity.microsoft.com/blog/sbs/windows-10-1903-feature-update-breaks-the-client-connector/726834/

TLS 说明: https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-10-11-deprecation-in-windows

### 7. Windows 10/11 独立备份备用方案 (仅在原生失败时使用)

在现代客户端安装与实际 Windows 版本相符的 Veeam Agent for Microsoft Windows Free, 不在 WHS 上安装 Veeam Server。下载: https://www.veeam.com/products/free/microsoft-windows.html

版本要求: https://helpcenter.veeam.com/docs/agentforwindows/userguide/system_requirements.html

在 WHS Dashboard 建 ModernBackup-PCNAME 独立共享及专用非管理员账号, 限制访问范围; 确认 SMB2.1 读写和空间。Veeam Configure backup -> Entire computer -> Shared folder -> 填 UNC 和专用账户 -> 设置每日备份及保留期 -> 执行首次备份。生成 Veeam Recovery Media USB/ISO, 保存当前网卡/NVMe/RAID 驱动, 在同一 UEFI 模式测试启动、访问共享、文件及整机恢复。Win11 BitLocker 恢复密钥独立保存; 不为兼容性盲目解密系统盘或关闭 Secure Boot。旧 WHS SMB 是否满足所选 Veeam 版本需实测; 不行则使用现代 NAS 共享或独立外接备份盘。

<https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_target.html>

<https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_share.html>

<https://helpcenter.veeam.com/docs/agentforwindows/userguide/baremetal_share.html>

### 8. WHS 原生备份与恢复验收

Dashboard -> Computers and Backup, 选择电脑, 配置备份范围, 勾选系统及必要启动分区; 设置备份窗口及保留期 (例如每日 14 份/每周 8 份/每月 6 份, 依空间调整)。运行 Start a backup; 确认任务成功, 无 VSS 错误。选一个包含已知内容的测试文件, 从历史备份恢复到其他目录, 用 certutil -hashfile 文件 SHA256 或 Get-FileHash 比对。再修改文件, 运行下一次备份, 验证两个版本均可恢复。

Dashboard -> Computers and Backup -> Additional client computer backup tasks -> Tools -> Create key (插入空白 U 盘, 会清空); 或使用原版 Client Restore Disc。UEFI 补丁支持备份不代表旧恢复介质支持所有纯 UEFI、Secure Boot、NVMe/USB3 控制器。先在备用空盘/隔离 VM 实测裸机恢复和启动, 不在唯一原盘进行首次试验。无可用恢复驱动、无法启动或找不到 GPT/EFI 分区时, 将该客户端标记为未通过, 使用独立备份方案。不同硬件恢复需额外验证驱动与启动方式。

恢复案例与说明: https://davescomputertips.com/the-windows-home-server-2011-dashboard-computers-and-backup-tab/

<https://learn.microsoft.com/en-us/answers/questions/2576535/backup-to-windows-home-server-2011-hotfix-kb278127?page=5>

视频: https://www.youtube.com/watch?v=5MNRMsjdzqI

另存 WHS 自身系统/配置/客户端数据库的独立备份, 与 NAS RAID 分开, 定期验证恢复。VM 快照不能替代独立备份。

### 9. MCE 联动 (Vista/7/8/8.1)

TH67+ 安装对应普通 WHS Connector 后, MCE 的音乐/图片/视频库添加服务器共享 UNC, 检查凭据及播放。Windows 7 可检查 WHS2011 自带 Windows Media Center Connector / TV Archive 入口; Vista/8.1 插件完整兼容性未确认, 不强行安装其他版本的组件。普通 Connector 与 MCE 专用归档组件不是一回事。不能用时保留原生共享库, 录像先写本地, 再手工复制至服务器。Win10/11 无微软原生 MCE, 不保证第三方移植版联动。Windows 8.1 已全补丁, 不重复下载 KB2919442/KB2919355。

### 10. 附件使用顺序

01_Deployment_CN.txt: 本教程。

WHS2011/02_Downloads.csv: 历史补丁下载清单, 包含直链/目录/说明。

WHS2011/03_Download-Patches.ps1: 在联网 Win10/11 PowerShell 执行, 下载官方 CDN 可核对 SHA1 的文件到 Packages, 失败保留错误记录, 不自动安装。

WHS2011/04_Diagnose.cmd: 客户端或 WHS 管理员 CMD 执行, 生成诊断日志, 不修改设置。旧版本不支持的命令会跳过或显示错误, 属正常。

WHS2011/05_Export-ConnectorServices.ps1: 在已正常安装 Connector 的 Win10/11 上用管理员 PowerShell 执行, 保存服务名、配置及注册表导出作为升级前参考, 不自动恢复, 可能含服务账户及本机信息, 不公开分享。

WHS2011/06_Acceptance.csv: 每台电脑记录版本、安装、备份、文件恢复、裸机恢复等结果。

Packages: 下载补丁目标目录, 原始二进制没有随压缩包提供 (当前环境无法下载验证), WHS 安装 ISO、客户端恢复介质及授权需自行获取; Connector 从自己的服务器获取。历史下载链接不保证有效, 不使用来历不明的激活/修复程序。脚本未在真实 WHS/Windows 客户端执行测试。

全部下载与案例见同目录 02_Downloads.txt 和 Links.html.
