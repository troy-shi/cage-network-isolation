# 来源与验证范围

[返回首页](../README.md)

本指南整理于 2026-12-01（纽约时间）。GitHub 和网页的显示日期可能使用 UTC 或读者时区；问题状态、版本与政策均可能变化。

## 来源分层

| 层次 | 内容 | 如何使用 |
| --- | --- | --- |
| 本机实际观察 | 安装、签名/校验、网络报告、Claude 执行、Mac 共享文件读回 | 只代表本次电脑、当时配置和测试范围 |
| 原项目文档 | 支持平台、界面操作、网络机制和已知边界 | 是项目的设计和使用说明，不等于独立安全审计 |
| GitHub 用户正文和评论 | 使用案例、故障、作者回复 | 保留版本、状态与不确定性，不计算成功率 |
| Anthropic 官方政策 | 账号、地区、权限和申诉 | 与项目宣传、个人评论分开核对 |

## 原项目与操作文档

- [GitHub 原仓库](https://github.com/Lee-xeo/Claude-Cage)
- [发行版](https://github.com/Lee-xeo/Claude-Cage/releases)；[本次版本 v0.2.3](https://github.com/Lee-xeo/Claude-Cage/releases/tag/v0.2.3)
- [安装](https://claude-cage.com/docs/installation/)
- [Debian 环境](https://claude-cage.com/docs/guest-systems/)
- [网络与代理](https://claude-cage.com/docs/network/)
- [项目、终端与文件](https://claude-cage.com/docs/workbench/)
- [Claude Desktop](https://claude-cage.com/docs/desktop/)
- [故障排查](https://claude-cage.com/docs/troubleshooting/)
- [Agent 配置接口](https://claude-cage.com/agent.md)

## 本次选读的 GitHub 讨论

以下均核对了正文与可取得的评论，详见[反馈整理](05-community-feedback.md)：

| 议题 | 链接 |
| --- | --- |
| 使用后仍封号及作者回复 | [#100](https://github.com/Lee-xeo/Claude-Cage/issues/100) |
| Google 地区与 IP 查询不同 | [#910](https://github.com/Lee-xeo/Claude-Cage/issues/910) |
| 插件可识别性疑问 | [#1257](https://github.com/Lee-xeo/Claude-Cage/issues/1257) |
| Mac Desktop 黑屏 | [#1083](https://github.com/Lee-xeo/Claude-Cage/issues/1083) |
| 间歇断网 | [#1117](https://github.com/Lee-xeo/Claude-Cage/issues/1117) |
| 桥接进程与连接耗尽报告 | [#1268](https://github.com/Lee-xeo/Claude-Cage/issues/1268) |
| 特定网络 DNS 不可达 | [#470](https://github.com/Lee-xeo/Claude-Cage/issues/470) |
| 旧版上游分流问题 | [#434](https://github.com/Lee-xeo/Claude-Cage/issues/434) |
| 高负载 Windows 故障分析 | [#1315](https://github.com/Lee-xeo/Claude-Cage/issues/1315) |
| 第三方 IP 信誉需求 | [#1069](https://github.com/Lee-xeo/Claude-Cage/issues/1069) |

正文与评论采用简要转述，没有把整段讨论或个人附件复制进仓库。提出问题、被关闭、标记完成、合入源码、发布修复、用户复测通过是不同证据阶段。

## Anthropic 官方来源

- [地区政策](https://www.anthropic.com/legal/supported-regions)：本次核对的页面注明 2026-11-12 生效。
- [封禁、警告与申诉](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)
- [身份验证](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)
- [公开安全与检测机制介绍](https://www.anthropic.com/news/building-safeguards-for-claude)
- [Claude Code 权限](https://code.claude.com/docs/en/permissions)

## Mac 网络设置

- [Apple：TCP/IP 设置与 IPv6 选项](https://support.apple.com/en-tm/guide/mac-help/mh14129/27/mac/27)。用于核对设置入口，以及“仅本地链路”不等于完全关闭 IPv6。
- 后续收到的 YouTube 截图只用于识别 Windows IPv6 设置界面，没有把未观看的完整视频当作验证依据。

## 用户最初提供的分享链接

[抖音短链接](https://v.douyin.com/dFICid9JSJ0/)，解析到视频编号 `7713851511607954715`。视频内容未能直接读取，不能确认视频中的仓库名称；保留该链接是为了记录最初入口。

## 已验证与尚未验证

已验证：一台 Apple Silicon Mac 安装 Cage v0.2.3，完成独立节点导入、环境初始化、Cage 网络检查、Claude 授权、Linux 命令测试、共享文件在 Mac 侧读回及额外共享项目接入。

同日本机后续还实际完成了固定出口规则保存、环境重启及联网复检。每个最终出口保存独立基准、动态城市／州省／国家范围等机制依据原项目网络文档；日本、韩国及多节点切换示例没有在本次实机逐一测试。

未验证：所有朋友的电脑、Windows/Intel/Linux 的本次实际安装、长期稳定性、完整网络安全审计、第三方 IP 信誉、防封效果、回大陆后账号可用性，以及未来版本兼容性。GitHub 提交和推送能力取决于用户各自的授权，本次 Cage 内没有代朋友测试 GitHub 登录。

本指南只包含新写的说明、公开链接和去个人化的步骤。没有上传个人截图、实际出口 IP、账号标识、主机密钥、节点配置或虚拟机数据。
