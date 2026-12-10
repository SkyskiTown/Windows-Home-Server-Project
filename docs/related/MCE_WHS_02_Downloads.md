# MCE 与 WHS 软件资源与参考资料

[TXT 版本](MCE_WHS_02_Downloads.txt)

**资料整理日期：** 2026-11-24

本清单按照软件用途分类，并区分直接下载地址、官方发布页、更新目录、历史存档和使用案例。部分历史地址可能已经失效，尤其是微软早期发布的更新补丁。尚未取得安装包的项目仅提供下载线索。

软件版本核查日期：2026-12-10。最新正式版仅用于版本参考，不保证旧系统或 MCE 集成兼容。保留历史版本链接，按实际系统及功能测试选择。

## MCE

### 004. Win8/8.1 Media Center Pack 停售 [KB 存档]

资源地址：<https://mskb.pkisolutions.com/kb/3107057>

### 005. Win8 安装案例 [历史案例]

资源地址：<https://www.eightforums.com/threads/windows-media-center-add-to-windows-8.6559/>

### 006. Win10/11 社区安装说明 [项目文档]

资源地址：<https://garyan2.github.io/win10.html>

### 007. 社区版 WMC 发布 [项目发布]

资源地址：<https://github.com/garyan2/wmcsetup/releases>
原资料记录的发布版本为 8.9.6。
安装后应根据实际使用的版本进行测试。

### 008. 社区版 WMC MSI x64 [项目直链]

资源地址：<https://github.com/garyan2/wmcsetup/releases/latest/download/wmcsetup-x64.msi>
下载前应核对安装程序的版本。

### 009. The Green Button 安装及版本案例 [社区文档]

资源地址：<https://www.thegreenbutton.tv/wiki/index.php/Windows_Media_Center_in_Windows_10>

### 010. Windows 11 安装案例 [案例]

资源地址：<https://www.itechguides.com/how-to-install-windows-media-center-on-windows-11/>

### 011. Vista TV Pack 2008 KB953272 [目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB953272>
该组件原本面向 OEM 设备提供。
目前尚无法确认能否取得原版安装包。

### 012. Vista TV Pack 更新 KB977864 [目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB977864>
仅适用于已经安装 TV Pack 的系统。

## 驱动

### 013. 显卡驱动 [厂商官方]

资源获取：前往显卡或整机厂商的官方支持页面，根据实际硬件、系统版本及架构选择兼容驱动。对于旧版 Windows，应查找仍支持该系统的历史版本，不应直接安装最新驱动。

### 017. 主板及设备驱动 [厂商官方]

资源获取：前往实际主板或整机厂商的官方支持页面，按型号、硬件修订版本、系统版本及架构查找驱动。
如无法确定型号，请先核对设备管理器中的硬件 ID。

## 运行库

### 018. .NET 下载 [官方]

资源地址：<https://dotnet.microsoft.com/en-us/download/dotnet-framework>
请根据所使用的 Windows 版本选择安装程序。

### 019. .NET 系统要求 [官方]

资源地址：<https://learn.microsoft.com/zh-cn/dotnet/framework/get-started/system-requirements>

### 020. .NET 3.5 SP1 [官方]

资源地址：<https://www.microsoft.com/en-us/download/details.aspx?id=25150>
对于 Windows Vista 和 Windows Server 2003，可根据软件依赖决定是否安装。

### 021. VC++ 运行库 [官方]

资源地址：<https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist>
如果使用旧版 Windows，应选择与系统兼容的运行库版本。

### 022. DirectX June 2010 [官方]

资源地址：<https://www.microsoft.com/en-us/download/details.aspx?id=8109>

### 023. Win7 UCRT KB2999226 [目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB2999226>
如果系统尚未安装该更新，再进行安装。

### 024. Win7 SHA2 KB4474419 [目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB4474419>
如果系统尚未安装该更新，再进行安装。

### 025. Win7 SSU KB4490628 [目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB4490628>
如果系统尚未安装该更新，再进行安装。

### 165. Win8 .NET 4.6.1 离线安装 [官方]

资源地址：<https://support.microsoft.com/en-us/servicing/dotnetframework/2017/01/the-net-framework-4-6-1-offline-installer-for-windows>
Windows Vista 无需安装此组件。

## IPTV

### 026. HDHRProxy 公开个人 Fork [项目]
资源地址：<https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7>
非原作者正式版；仅供个人自用，不提供技术支持。
### 027. HDHRProxy Python 源码部署预发行版 [项目]
资源地址：<https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7/releases/tag/v0.1.0-preview.4>
最新预发行版 v0.1.0-preview.4（2026-12-08）；下载 HDHRProxyWMC-IPTV-Source.zip，运行 install.cmd 并配置 config.json 后使用 start.bat。旧系统及位数仍需实机验证，不提供编译后的代理 EXE。
### 028. HDHRProxy 原作者项目 [上游]
资源地址：<https://github.com/jns630/HDHRProxyWMC-IPTV-Vista-7>
原作者发行记录：<https://github.com/jns630/HDHRProxyWMC-IPTV-Vista-7/releases>
原作者未提供明确许可证；公开 Fork 不构成额外再分发授权。

### 029. Python 3.6.8 [官方]

资源地址：<https://www.python.org/downloads/release/python-368/>
Vista SP2 可测试 Python 3.6.8；实际兼容性需验证。

### 030. Python 3.8.10 [官方]

资源地址：<https://www.python.org/downloads/release/python-3810/>
适用于 Windows 7 SP1。

### 031. Python 3.12.10 [官方]

资源地址：<https://www.python.org/downloads/release/python-31210/>
3.12.10 是该分支最后提供官方二进制安装程序的版本；3.12.16 为后续源码发行。
适用于 Windows 8.1、10 和 11。

### 032. Python Vista 社区构建 [社区]

资源地址：<https://github.com/adang1345/PythonVista>
仅在确有需要时安装。
安装前应核对所需的依赖组件。

### 033. FFmpeg 官方下载索引（9.1） [官方]

资源地址：<https://ffmpeg.org/download.html>
9.1 为当前稳定主分支，9.0.3 为 9.0 分支更新；旧版 Windows 应选兼容构建，不应仅凭源码版本判断。

### 034. FFmpeg 旧版构建 [项目]

资源地址：<https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases>
可在 Windows 7 及更高版本中尝试使用，实际兼容性仍需测试。

### 035. FFmpeg 历史版本 [第三方历史入口]

资源地址：<https://www.videohelp.com/software/ffmpeg/old-versions>
可作为 Windows Vista 的候选版本。
不同构建版本的兼容性可能有所差异。

### 036. FFmpeg Windows 32位构建 [社区]

资源地址：<https://github.com/sudo-nautilus/FFmpeg-Builds-Win32/releases>
32 位版本不一定兼容 Windows Vista。

### 037. FFmpeg Win10/11 构建 [项目]

资源地址：<https://www.gyan.dev/ffmpeg/builds/>

### 038. HDHomeRun 下载 [官方]

资源地址：<https://www.silicondust.com/support/downloads/>
仅在系统无法识别调谐器时考虑安装；旧版 Windows 应选择兼容的历史版本。

### 163. Vista FFmpeg 旧版故障及厂商候选 [厂商案例]

资源地址：<https://www.jaksta.com/support/windows/kb/faq/ffmpegexe-entry-point-not-found-on-xpvista-24000084896>
FFmpeg 3.1.2 的 ffmpeg.exe 能够运行，并不意味着整个代理程序均能正常工作。
还应准备相应的 ffprobe，并实际测试代理功能。

### 164. FFmpeg 4.3.2 等历史构建 [历史候选]

资源地址：<https://sourceforge.net/projects/ffmpeg-windows-builds/files/release/>
该版本在 Windows Vista 上的实际兼容性仍需测试。

## EPG

### 039. EPG123 1.8.4.4 [项目]

资源地址：<https://garyan2.github.io/download.html>
最新正式版 1.8.4.4（2026-11-22）；1.8.4.3 可作为旧系统回退候选。
适用于 Windows 7 及更高版本。
Windows Vista 无需安装此组件。

### 040. EPG123 历史版本 [项目]

资源地址：<https://github.com/garyan2/epg123/releases>

### 041. EPG123 安装 [项目]

资源地址：<https://garyan2.github.io/install.html>

### 042. EPG123 导入 [项目]

资源地址：<https://garyan2.github.io/import.html?server=none>

### 043. EPG123 任务 [项目]

资源地址：<https://garyan2.github.io/task.html>

### 044. EPG123 Win8.1 案例 [案例]

资源地址：<https://github.com/garyan2/epg123/discussions/15>

### 045. epg.pw XMLTV 列表 [数据源]

资源地址：<https://epg.pw/xmltv.html?lang=zh-hans>

### 046. 中国大陆 [数据直链]

资源地址：<https://epg.pw/xmltv/epg_CN.xml.gz>

### 047. 香港 [数据直链]

资源地址：<https://epg.pw/xmltv/epg_HK.xml.gz>

### 048. 台湾 [数据直链]

资源地址：<https://epg.pw/xmltv/epg_TW.xml.gz>

## 影音

### 049. K-Lite Codec Pack Mega 16.7.6 [Vista 历史版]

资源地址：<https://codecguide.com/download_mega_old2.htm>

厂商明确标注为最后兼容 Windows Vista 的版本。

### 050. K-Lite Codec Pack Mega 19.7.5 [官方]

资源地址：<https://codecguide.com/download_mega_old.htm>
新版升级候选：<https://codecguide.com/download_mega.htm>

19.7.5 支持 Windows 7/8.x/10/11，内含 LAV 0.81-23。20.2.0 为新版升级候选；先验收完整功能，不自动应用更新。

更新包：<https://codecguide.com/klcp_update.htm>

### 051. K-Lite Mega 版本选择 及独立 LAV 回退方案

资源地址：<https://codecguide.com/download_mega_old.htm>

LAV 0.82 起取消 DVD 硬件解码支持。Mega 19.7.5 内含 LAV 0.81-23，作为 Windows 7/8.x/10/11 的功能保留优先候选；20.2.0 内含 LAV 0.83 系列，作为需要新版格式或修复时的升级候选，不自动升级。若仍不兼容，可卸载 K-Lite 后单独测试 LAV 0.81、0.79.2；Vista 独立 LAV 0.74.1 为历史候选。旧版软件也存在安全及格式兼容限制，须在可信环境测试。

LAV 历史发行记录：<https://github.com/Nevcairiel/LAVFilters/releases>

版本变更：<https://codecguide.com/changelogs_mega.htm>

### 052. K-Lite 内置组件及配置 [官方]

Mega 包含 LAV Video、LAV Audio、LAV Splitter、DirectVobSub、Codec Tweak Tool，并提供 MPC-HC、madVR、MPC Video Renderer、MediaInfo Lite、GraphStudioNext、可选 ffdshow 处理器及 VFW/ACM 编码器。无需重复安装已包含的组件；MCE 电视和 DVD 保留微软原生解码器。组件随版本变化，以对应安装包为准。

组件清单：<https://codecguide.com/features_mega.htm>

WMP / MCE 解码说明：<https://www.codecguide.com/faq_wmp.htm>

### 053. WMP Tag Plus [项目]

资源地址：<https://bmproductions.fixnum.org/wmptagplus/>
可根据实际需要决定是否安装。

### 054. ffdshow [旧版独立替代方案]

资源地址：<https://ffdshow-tryout.sourceforge.net/>
Mega 已包含可选 ffdshow 处理器；完整旧版解码器只在 Media Control 等插件明确需要时单独测试，避免冲突。

### 055. Media Control [按需旧版插件]

资源地址：<https://sourceforge.net/projects/mediacontrolmce/>
可根据实际需要决定是否安装。

### 056. MediaInfo 26.10 [项目] [Mega 内置 Lite 优先；完整版按需]

资源地址：<https://mediaarea.net/en/MediaInfo/Download/Windows>
旧版 Windows 应选择与系统兼容的历史版本。

### 057. GraphStudioNext (Mega 内置版本优先) [项目]

资源地址：<https://github.com/cplussharp/graph-studio-next/releases>
旧版 Windows 应选择与系统兼容的历史版本。

### 166. LAV 0.74.1 独立回退候选 [项目直链]

资源地址：<https://github.com/Nevcairiel/LAVFilters/releases/tag/0.74.1>

仅在不安装 K-Lite 的情况下测试，不作为常规安装步骤。

### 167. Media Center Studio Vista/7 历史案例 [案例]

资源地址：<https://www.askvg.com/customize-windows-vista-and-7-media-center-using-media-center-studio/>
无需默认安装该组件。
在 Windows 8 及更高版本上的兼容性尚未确认。

## 光盘

### 058. PowerDVD 14 系统要求 [官方]

资源地址：<https://support.cyberlink.com/faq/system-requirements-powerdvd-14>
可在 Windows Vista 上尝试使用，但应注意蓝光播放方面的限制。

### 059. PowerDVD 15 系统要求 [官方]

资源地址：<https://support.cyberlink.com/cn/faq/system-requirements-powerdvd-15>
适用于 Windows 7、8、8.1 和 10。

### 060. PowerDVD 15 原版说明书 [官方]

资源地址：<https://download.cyberlink.com/ftpdload/user_guide/powerdvd/15/PowerDVD_ENU.pdf>
如需与 MCE 集成，应检查 Cinema Mode 功能。

### 061. PowerDVD 补丁及支持 [官方]

资源地址：<https://www.cyberlink.com/prog/support/cs/>
旧版完整安装包可从原厂随附光盘或现有软件存档中查找。

### 062. PowerDVD 现行系统要求 [官方]

资源地址：<https://www.cyberlink.com/products/powerdvd-ultra/spec_en_US.html>
在 Windows 10 和 11 上可作为独立播放器使用。

### 063. PowerDVD 3D 停止支持 [官方]

资源地址：<https://support.cyberlink.com/faq/3d-playback-no-longer-supported-powerdvd>

### 067. UltraISO 9.7.6.3860 [官方]

资源地址：<https://ultraiso.com/download.html>

### 068. Virtual CloneDrive 5.5.3.0 [官方]

资源地址：<https://www.elby.ch/products/vcd.html>
仅在 My Movies 需要自动挂载镜像时安装。

## 电影库

### 064. My Movies Vista 3.26 [官方历史下载]

资源地址：<https://www.mymovies.dk/download/windows-vista-media-center.aspx>

### 065. My Movies 7/8/8.1 4.07 [官方历史下载]

资源地址：<https://www.mymovies.dk/download/windows-7-or-8-media-center.aspx>
在 Windows 10 和 11 上的兼容性尚未确认。

### 066. My Movies 新版 [官方]

资源地址：<https://www.mymovies.dk/download/windows>
该版本已经不再支持 MCE，因此无需安装。

## 备用

### 069. Kodi 17.6 x86 [官方历史直链]

资源地址：<https://mirrors.kodi.tv/releases/windows/win32/kodi-17.6-Krypton-x86.exe>
适用于 Windows Vista。

### 070. Kodi 20.5 x64 [官方历史直链]

资源地址：<https://mirrors.kodi.tv/releases/windows/win64/kodi-20.5-Nexus-x64.exe>
可在 Windows 7、8 和 8.1 上尝试使用。

### 071. Kodi Windows 32位历史 [官方]

资源地址：<https://mirrors.kodi.tv/releases/windows/win32/>

### 072. Kodi Windows 64位历史 [官方]

资源地址：<https://mirrors.kodi.tv/releases/windows/win64/>

### 073. Kodi 21.3 正式版 [官方]

资源地址：<https://kodi.tv/download/windows/>
Windows 10 和 11 可优先测试当前正式版，22 RC2 尚非正式版。

### 074. Kodi Windows 兼容 [官方]

资源地址：<https://kodi.wiki/view/Windows>

### 075. IPTV Simple Client [官方]

资源地址：<https://kodi.wiki/view/Add-on:IPTV_Simple_Client>
请通过 Kodi 的内置插件库选择与当前主版本兼容的插件。

### 076. MCE 遥控器 [官方]

资源地址：<https://kodi.wiki/view/MCE_remote_controls>

## WHS v1

### 077. 原版介质版本与哈希线索 [历史资料]

资源地址：<https://www.betaarchive.com/forum/viewtopic.php?t=42187>
该链接仅用于查阅历史镜像信息，并非官方授权下载渠道。

### 078. Power Pack 3 简体中文 [历史微软直链]

资源地址：<https://download.windowsupdate.com/msdownload/update/software/crup/2009/11/whs-kb968349-v1-x86-chs_54135b2d62781b3d944e5932e483470044ce0198.exe>
此前访问该地址时发生超时，尚未取得安装包并核对文件完整性。

### 079. Power Pack 3 英文 [历史微软直链]

资源地址：<https://download.windowsupdate.com/msdownload/update/software/crup/2009/11/whs-kb968349-v1-x86-enu_993cf5d8f2990374e9d077ea31098ff7917e781f.exe>
此前访问该地址时发生超时，尚未取得安装包并核对文件完整性。

### 080. PP3 多语言原始链接 [历史资料]

资源地址：<https://win2k.org/blog/2009/11/26/1021679/>

### 081. 补丁档案 [历史资料]

资源地址：<https://forums.wsusoffline.net/viewtopic.php?f=6&t=8190>

### 082. 补丁档案2 [历史资料]

资源地址：<https://forum.home-server-blog.de/viewtopic.php?t=24087>

### 083. UR1/UR2 说明 [历史资料]

资源地址：<https://www.betaarchive.com/forum/viewtopic.php?t=23709>

### 084. UR2 下载线索 [历史资料]

资源地址：<https://win2k.org/blog/2011/02/02/1378451/>

### 085. Vista x64早期安装案例 [案例]

资源地址：<https://mswhs.wordpress.com/2007/11/02/installing-the-connector-software-on-vista-x64/>
安装 PP3 后，应优先使用正式的 64 位 Connector，无需直接采用早期版本的非官方兼容方法。

### 086. Win8/10 使用及 Win11 升级失败案例 [案例]

资源地址：<https://learn.microsoft.com/en-us/answers/questions/4251673/windows-11-and-windows-home-server-connector>

### 087. Win11 Connector 部分成功 2025-03-16 [案例]

资源地址：<https://forum.home-server-blog.de/viewtopic.php?p=178413>
该案例仅确认控制台能够启动，尚未确认备份及恢复功能是否正常。

### 088. Toolkit 资料 [历史资料]

资源地址：<https://mswhs.wordpress.com/2007/10/08/windows-home-server-toolkit-v1-released/>

### 089. WHS 知识库历史 [历史资料]

资源地址：<https://mswhs.wordpress.com/knowledge-base/>

### 090. SMB1 已不默认安装 [官方]

资源地址：<https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/smbv1-not-installed-by-default-in-windows>
不建议在日常使用的 Windows 11 电脑上默认启用此功能。

### 091. SMB签名 [官方]

资源地址：<https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing>

### 093. 944289 PP1 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB944289>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 094. 956587 PP2 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB956587>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 095. 968349 PP3 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB968349>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 096. 969949 Windows Search 4.0相关更新 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB969949>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 097. 963032 PP2时期更新 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB963032>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 098. 972421 PP2时期更新 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB972421>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 099. 979453 PP3 UR1 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB979453>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 100. 981089 PP3 UR2 [微软目录]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB981089>
应根据系统语言及补丁适用条件进行查找；更新目录可能已经无法检索到该补丁。

### 160. Vista/7 PP2 MCE Connector 图文案例 [历史案例]

资源地址：<https://hatonotani.wordpress.com/category/windows-home-server-pp2/>
该组件用于 Windows Media Center 集成。

### 161. WHS 2007 Connector 安装书籍章节 [历史参考]

资源地址：<https://ptgmedia.pearsoncmg.com/images/9780672329630/samplechapter/0672329638_CH05.pdf>
此资料介绍原版客户端的安装流程。

## WHS 2011

### 092. 客户端官方矩阵 [官方]

资源地址：<https://techcommunity.microsoft.com/blog/SBS/client-connector-availability-with-windows-home-server-small-business-server-and/399033>

### 101. KB2757011 | 必需 | WHS2011 UR4 服务端 [历史直链/资料]

资源地址：<https://download.windowsupdate.com/msdownload/update/software/uprl/2012/12/windows6.1-kb2757011-x64_d01351ef77faa57aff72b862902b847155f7da52.cab>
原始下载地址的有效性尚未确认。

### 102. KB2757011 | 必需 | WHS2011 UR4 服务端 [目录/参考]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB2757011>

### 103. KB2934953 | UEFI 分支 | 安装 KB2781272 后的备份修复 [历史直链/资料]

资源地址：<https://download.windowsupdate.com/c/msdownload/update/software/updt/2014/05/windows6.1-kb2934953-x64_48c9d78170f88ac026d52ad88f9d0256198a5d93.cab>
原始下载地址的有效性尚未确认。

### 104. KB2934953 | UEFI 分支 | 安装 KB2781272 后的备份修复 [目录/参考]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB2934953>

### 105. KB2885314 | 可选 | IE11 RWA 404 修复 [历史直链/资料]

资源地址：<https://download.windowsupdate.com/d/msdownload/update/software/updt/2013/11/windows6.1-kb2885314-x64_68f199c804cd65410b9ffa9322fd2958939da433.cab>
原始下载地址的有效性尚未确认。

### 106. KB2885314 | 可选 | IE11 RWA 404 修复 [目录/参考]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB2885314>

### 107. KB4490628 | 按需 | Server 2008 R2 SP1 服务堆栈 [历史直链/资料]

资源地址：<https://download.windowsupdate.com/c/msdownload/update/software/secu/2019/03/windows6.1-kb4490628-x64_d3de52d6987f7c8bdc2c015dca69eac96047c76e.msu>
原始下载地址的有效性尚未确认。

### 108. KB4474419 | 按需 | SHA-2 签名支持 v3 [历史直链/资料]

资源地址：<https://download.windowsupdate.com/c/msdownload/update/software/secu/2019/09/windows6.1-kb4474419-v3-x64_b5614c6cea5cb4e198717789633dca16308ef79c.msu>
原始下载地址的有效性尚未确认。

### 109. KB2757014 | 客户端 | UR4 客户端组件 由服务端分发 [目录/参考]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB2757014>

### 110. KB2781272 | 必需-现代PC | 服务端 UEFI/GPT 热修复; 存档未验证 [历史直链/资料]

资源地址：<https://web.archive.org/web/20130910201028/http://hotfixv4.microsoft.com/WHS%202011/latest/KB2781272/6.1.8800.16402/free/459525_intl_x64_zip.exe>
原始下载地址的有效性尚未确认。

### 111. KB2781272 | 必需-现代PC | 服务端 UEFI/GPT 热修复; 存档未验证 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/answers/questions/4070685/looking-for-this-kb2781272>

### 112. KB2781278 | 客户端 | UEFI/GPT 客户端组件; 核对服务端分发 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/2781278>

### 113. KB2934950 | 非UEFI分支 | 未安装 KB2781272 时的备份修复 [目录/参考]

资源地址：<https://www.catalog.update.microsoft.com/Search.aspx?q=KB2934950>

### 114. WHS2011 案例及参考 [目录/参考]

资源地址：<https://satsumahomeserver.com/blog/620>

### 115. WHS2011 案例及参考 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/lifecycle/products/windows-home-server-2011>

### 116. WHS2011 案例及参考 [目录/参考]

资源地址：<https://thecollectionbook.info/windows/home-server-2011/278>

### 117. WHS2011 案例及参考 [目录/参考]

资源地址：<https://files.rg-adguard.net/file/6aad1214-b56d-3f6d-d495-d4dcf4edd9e1>

### 118. WHS2011 案例及参考 [目录/参考]

资源地址：<https://www.groovypost.com/howto/install-windows-home-server-2011-connect-client/>

### 119. WHS2011 案例及参考 [目录/参考]

资源地址：<https://www.pcworld.com/article/491760/windows_home_server_2011_what_it_is_and_how_to_use_it.html>

### 120. WHS2011 案例及参考 [目录/参考]

资源地址：<https://coupeville.nl/2011/07/23/server-backups-in-windows-home-server-2011/>

### 121. WHS2011 案例及参考 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/2757011>

### 122. WHS2011 案例及参考 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/2757014>

### 123. WHS2011 案例及参考 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/2781272>

### 124. WHS2011 案例及参考 [目录/参考]

资源地址：<https://forums.wsusoffline.net/viewtopic.php?f=6&t=9931>

### 125. WHS2011 案例及参考 [目录/参考]

资源地址：<https://support.microsoft.com/en-gb/servicing/os/windows-server/2017/01/client-backup-fails-on-a-computer-that-is-connected-to-a-windows-based-server-that-has-a-uefi-hotfix>

### 126. WHS2011 案例及参考 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/2934950>

### 127. WHS2011 案例及参考 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/4490628>

### 128. WHS2011 案例及参考 [目录/参考]

资源地址：<https://support.microsoft.com/zh-cn/topic/windows-server-2008-r2-windows-7-%E5%92%8C-windows-server-2008-%E7%9A%84-sha-2-%E4%BB%A3%E7%A0%81%E7%AD%BE%E5%90%8D%E6%94%AF%E6%8C%81%E6%9B%B4%E6%96%B0-2019-%E5%B9%B4-9-%E6%9C%88-23-%E6%97%A5-84a8aad5-d8d9-2d5c-6d78-34f9aa5f8339>

### 129. WHS2011 案例及参考 [目录/参考]

资源地址：<https://mskb.pkisolutions.com/kb/2885314>

### 130. WHS2011 案例及参考 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/a64e55aa-1152-48e4-8206-edd96444e7f7>

### 131. WHS2011 案例及参考 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3>

### 132. WHS2011 案例及参考 [目录/参考]

资源地址：<https://www.youtube.com/watch?v=jXvA6h5EC5E>

### 133. WHS2011 案例及参考 [目录/参考]

资源地址：<https://forum.home-server-blog.de/viewtopic.php?start=15&t=23262>

### 134. WHS2011 案例及参考 [目录/参考]

资源地址：<https://www.reddit.com/r/WindowsServer/comments/1ic9api/win11_on_whs_fail_backup_nas/>

### 135. WHS2011 案例及参考 [目录/参考]

资源地址：<https://forum.home-server-blog.de/viewtopic.php?t=25529>

### 136. WHS2011 案例及参考 [目录/参考]

资源地址：<https://forum.home-server-blog.de/viewtopic.php?t=24687>

### 137. WHS2011 案例及参考 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/answers/questions/90989/whs-2011-clients-offline-certificate-issue-how-to>

### 138. WHS2011 案例及参考 [目录/参考]

资源地址：<https://forum.home-server-blog.de/viewtopic.php?p=178398>

### 139. WHS2011 案例及参考 [目录/参考]

资源地址：<https://sbsland.me/2022/10/03/windows-10-update-1903-und-der-essentials-connector-fix/>

### 140. WHS2011 案例及参考 [目录/参考]

资源地址：<https://techcommunity.microsoft.com/blog/sbs/windows-10-1903-feature-update-breaks-the-client-connector/726834/>

### 141. WHS2011 案例及参考 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-10-11-deprecation-in-windows>

### 142. WHS2011 案例及参考 [目录/参考]

资源地址：<https://www.veeam.com/products/free/microsoft-windows.html>

### 143. WHS2011 案例及参考 [目录/参考]

资源地址：<https://helpcenter.veeam.com/docs/agentforwindows/userguide/system_requirements.html>

### 144. WHS2011 案例及参考 [目录/参考]

资源地址：<https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_target.html>

### 145. WHS2011 案例及参考 [目录/参考]

资源地址：<https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_share.html>

### 146. WHS2011 案例及参考 [目录/参考]

资源地址：<https://helpcenter.veeam.com/docs/agentforwindows/userguide/baremetal_share.html>

### 147. WHS2011 案例及参考 [目录/参考]

资源地址：<https://davescomputertips.com/the-windows-home-server-2011-dashboard-computers-and-backup-tab/>

### 148. WHS2011 案例及参考 [目录/参考]

资源地址：<https://learn.microsoft.com/en-us/answers/questions/2576535/backup-to-windows-home-server-2011-hotfix-kb278127?page=5>

### 149. WHS2011 案例及参考 [目录/参考]

资源地址：<https://www.youtube.com/watch?v=5MNRMsjdzqI>

## 补充参考

### 150. 原部署资源 [参考/下载入口]

资源地址：<https://learn.microsoft.com/en-us/answers/questions/3226586/windows-8-1-%28pro%29-win-update-add-features>
请根据所使用的操作系统选择对应版本。

### 151. 原部署资源 [参考/下载入口]

资源地址：<https://mskb.pkisolutions.com/kb/2793650>
请根据所使用的操作系统选择对应版本。

### 152. 原部署资源 [参考/下载入口]

资源地址：<https://support.microsoft.com/en-us/servicing/dotnetframework/2019/10/microsoft-net-framework-4-8-offline-installer-for-windows>
请根据所使用的操作系统选择对应版本。

### 153. 原部署资源 [参考/下载入口]

资源地址：<https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/>
请根据所使用的操作系统选择对应版本。

### 155. 原部署资源 [参考/下载入口]

资源地址：<https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7/releases>
请根据所使用的操作系统选择对应版本。

### 156. 原部署资源 [参考/下载入口]

资源地址：<https://github.com/FFmpeg-Builds/FFmpeg-Builds>
请根据所使用的操作系统选择对应版本。

### 157. 原部署资源 [参考/下载入口]

资源地址：<https://bmproductions.fixnum.org/wiki/FAQ_%28WMP_Tag_Plus%29>
请根据所使用的操作系统选择对应版本。

### 158. 原部署资源 [参考/下载入口]

资源地址：<https://www.mymovies.dk/how-to/written-documentation.aspx?Page=Frequently+Asked+Questions>
请根据所使用的操作系统选择对应版本。

### 159. 原部署资源 [参考/下载入口]

资源地址：<https://www.mymovies.dk/download/windows-7-or-8-media-center/changelog.aspx>
请根据所使用的操作系统选择对应版本。
