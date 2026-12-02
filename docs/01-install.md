# 安装与第一次登录

[返回首页](../README.md) · 下一步：[共享文件夹与首次测试](02-shared-folder.md)

## 1. 选对安装包

从[原项目 Releases](https://github.com/Lee-xeo/Claude-Cage/releases)获取正式安装包，并查看同一版本的 `SHA256SUMS`。不要把 `Source code.zip` 当安装程序。

| 电脑 | 安装包类型 | 本次核对的要求 |
| --- | --- | --- |
| Mac：M1/M2/M3/M4/M5 等 Apple 芯片 | `macos-arm64.dmg` | macOS 14+ |
| Intel Mac | `macos-amd64.dmg` | macOS 14+，硬件虚拟化可用 |
| Windows x64 | `windows-amd64-setup.exe` | Windows 10 22H2 / 11，开启硬件虚拟化和“Windows 虚拟机监控程序平台” |
| Debian / Ubuntu x86-64 | `linux-amd64.deb` | 官方支持的发行版及 KVM 访问权限 |

Windows ARM64、Linux ARM64 不在本次核对的支持范围。朋友的系统是否满足要求，按[最新安装文档](https://claude-cage.com/docs/installation/)和[环境要求](https://claude-cage.com/docs/guest-systems/)确认。

Mac 打开 DMG，把 Cage 拖入“应用程序”后启动。本次 Mac 实际安装已核对 SHA-256、代码签名和 Apple 公证；这不代表对整个应用做过安全审计。不要通过关闭系统校验来绕过安装报错。

Windows 运行对应 `.exe` 安装程序；按系统要求开启“Windows 虚拟机监控程序平台”，需要时重启，再打开 Cage。不要把 Mac 的启动脚本复制到 Windows。Linux 在已下载安装包的目录使用发行版包管理器，例如：

```bash
sudo apt install ./Cage-<版本>-linux-amd64.deb
```

把 `<版本>` 换为实际文件名中的版本号，随后从应用菜单启动。Windows/Linux 的这些步骤依据项目文档，未在本次实机验证。

## 2. 创建 Cage 本地账户

首次打开时创建用户名和密码，保存恢复密钥。这个账户用于解锁本机 Cage，**不是**注册 Claude。密码、恢复密钥自己保管，不写进 GitHub 或截图。

## 3. 规划目录

可以先建下面的普通本机目录；这些名称只是示例：

```text
Cage工作区/
├── 虚拟机数据/       ← 在初始化“系统与存储”中选择，专用空目录
└── 共享文件夹/       ← 以后添加为项目，只放愿意交给 Claude 的资料
    ├── 首次测试/
    └── 我的项目/
```

虚拟机数据与共享项目分开。不要把账户配置、密钥或虚拟磁盘当成项目共享。虚拟磁盘初始上限为 24 GiB，实际占用逐渐增长，还需考虑安装下载和备份空间。

正常安装保留应用默认的私有配置目录即可。**不要把私有配置目录替换成软链接**：本次曾因此出现 `private storage must be a real directory`。需要集中存储时优先使用应用的“系统与存储”设置；进阶自定义配置见[常见问题](06-faq.md#配置目录必须是真实目录怎么办)。

## 4. 导入现有网络配置

进入网络代理页。如果已有 Clash Verge 等兼容软件：

1. 在“从已有代理软件导入节点”中选择需要的配置。
2. 点击“导入此配置”。先导入一项，不必把重复列表全导入。
3. 对于一条可以直接连接的远程节点，使用“单节点直连”。这里的直连指 **Cage 直接连接代理节点**，仍然经过代理。
4. 在“最终出口”选择节点，点击“应用代理”。
5. 核对出口与检查结果，再开始安装。

不需要在 Clash 中安装 Cage，也不一定需要另买服务。能否复用现有服务取决于它是否提供兼容节点配置；只有系统 VPN 按钮或出口 IP，不一定足够。完整区别见[网络指南](04-network.md)。

## 5. 安装环境

本次的软件源选择页里，Debian 官方源测速可用，因此选择了“Debian 官方源优先”，再点击“使用所选软件源并开始安装”。朋友应依据自己的实际测速决定，不要照抄他人的速度。

等待下载、系统安装和检查完成。显示“Cage 已准备就绪”后点“进入工作台”。中断时先看操作详情，按提示续装，不要随意删除数据目录或重建账号。

## 6. Claude Code 与 Claude Desktop 选一个先测试

| 入口 | 用途 |
| --- | --- |
| 项目下面的 Claude Code / 普通终端 | 命令行写代码、执行任务 |
| 左侧 Claude Desktop | 图形界面聊天和 Code 工作流；首次需另行下载安装 |

先添加“首次测试”文件夹。使用普通终端时，可在环境内运行：

```bash
claude --permission-mode manual
```

这是本次已核对可用的手动确认模式。若默认入口先显示 Bypass Permissions 警告，初次使用可选 `No, exit`，回到 `$` 提示符后再输入上述命令。它只退出这次 Claude 启动，不是删除虚拟机。

首次主题页可以保持 `Auto` 后回车。登录方式页中，已有 Claude 订阅的用户选择 `Claude account with subscription`；API Console 是另一种计费方式。按 Cage 内打开的官方授权页面完成登录。

看到授权完成页面后返回 Claude Code，等输入框出现。不要把授权链接、验证码或令牌转发到聊天或仓库。

Claude Desktop 则从左侧入口下载安装，再在 Cage 内登录。“选择环境”中的“本电脑”指这个运行于 Cage 的 Desktop 所在环境；先选择“首次测试”工作文件夹。初次本机测试不需要选云端、Remote Control 或 SSH。

下一步用[首次测试](02-shared-folder.md#首次测试)确认实际运行，而不是只根据“登录成功”判断一切完成。
