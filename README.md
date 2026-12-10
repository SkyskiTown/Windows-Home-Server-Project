# Windows Home Server Project

Windows Home Server (WHS) 历史资源保存与部署研究项目。

本仓库集中归档 WHS v1 (2007) 与 WHS 2011 的部署教程、更新补丁、客户端兼容性、OEM 恢复资料、第三方 Add-in 及相关开发项目。

## 已归档文档

Markdown 版供 GitHub 在线阅读，TXT 版适合下载后使用文本编辑器阅读。两种格式采用相同的正文内容，仅排版及标点形式有所区别。文档中的历史下载地址及兼容性结论仍需根据实际情况验证。

| 文档 | Markdown 在线阅读 | TXT 文本版 |
| --- | --- | --- |
| WHS v1 部署教程 | [Markdown](docs/WHS_v1.md) | [TXT](docs/WHS_v1.txt) |
| WHS 2011 部署教程 | [Markdown](docs/WHS_2011.md) | [TXT](docs/WHS_2011.txt) |
| MCE 与 WHS 下载资源与参考链接 | [Markdown](docs/related/MCE_WHS_02_Downloads.md) | [TXT](docs/related/MCE_WHS_02_Downloads.txt) |
| 完整下载及参考链接 | [Markdown](docs/related/02_完整下载及参考链接.md) | [TXT](docs/related/02_完整下载及参考链接.txt) |
| MCE 与 WHS 完整部署手册 | [Markdown](docs/related/MCE_WHS_01_Full_Guide.md) | [TXT](docs/related/MCE_WHS_01_Full_Guide.txt) |

## 资源归档范围

- WHS v1：安装与恢复介质、Power Pack 1/2/3、Connector、PC Restore、Drive Extender。
- WHS 2011：安装介质、Update Rollup、Connector、UEFI/GPT 客户端备份与恢复、Dashboard。
- OEM 设备：Lenovo IdeaCentre D400 等品牌家用服务器的恢复介质、驱动及维护资料。
- Add-in：WHS RemoteApp 2011、WHS Office 2011 及相关历史资料。
- 自主开发：WHSRemoteAppCE 源代码、测试与调查记录。
- 联动部署：Windows Media Center、客户端备份及家庭网络存储。
- 相关公开项目：[HDHRProxyWMC-IPTV-Vista-7 个人 Fork](https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7)（[源码预发行版](https://github.com/SkyskiTown/HDHRProxyWMC-IPTV-Vista-7/releases)，非原作者官方版本，旧系统尚需实机验证）。

## 原始文件备份进度

以下历史资料尚未上传至本仓库；仅记录归档计划，不表示可公开下载：

- [ ] Windows_Home_Server_Archive_Organized.zip
- [ ] Windows_Home_Server_Archive.zip
- [ ] WHSRemoteApp2011.zip
- [ ] WHSRemoteAppCE-0.1.0-source.zip
- [ ] WHS-RemoteApp-Inventory.zip
- [ ] MCE 与 WHS 跨版本部署原始资料（归档前需整理文件名及审核授权）

下载链接存档不等于原始文件备份。后续归档应记录来源、文件大小、SHA-256、版本与授权状态，并明确标注缺失文件和失效链接。

## 文档编写规范

本项目以 [WHS v1 部署指南](docs/WHS_v1.md) 和 [WHS 2011 部署指南](docs/WHS_2011.md) 为排版及语言范本。后续新增或修订文档时，应遵循以下规范。

说明性内容采用自然、完整的中文短段落。应根据语境补足必要的主语、谓语及关联词，例如“安装前应断开存有数据的硬盘，以免误删数据”。避免生硬直译、电报式短句及不必要的自我声明。

连续操作采用编号步骤；硬件规格、版本及补丁对照适合使用表格；只有真正并列的项目才使用项目符号。命令应放入独立代码块，文件路径及参数应使用行内代码格式。参考链接应注明用途，不应将多个不相关的操作堆在同一段中。

Markdown 采用中文标点，TXT 采用英文半角标点及 Windows CRLF 换行。两种格式应保持技术内容一致。修订后应逐段检查语句是否通顺，并核对版本号、补丁编号、命令、路径及下载地址是否完整。

## 注意事项

WHS 已结束官方支持，建议在可信局域网或隔离环境运行，避免直接暴露于互联网。安装介质及第三方软件须遵守原授权条款。不归档产品密钥、账户凭据或私人备份数据。建议另行保留独立离线备份。
