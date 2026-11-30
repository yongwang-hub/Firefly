---
title: SSH 密钥生成与多平台密钥配置
published: 2026-11-30
description: 记录 SSH 密钥的生成（cmd / PowerShell / Linux）、公钥配置到 GitHub，以及用 ~/.ssh/config 管理多把密钥的实际配置。
image: ./images/ssh-config-cover-v11.webp
tags: [SSH, Git, GitHub, 开发环境]
category: 开发环境
---

一台电脑要连 GitHub 和公司 GitLab，每套凭据都不一样。用 `~/.ssh/config` 统一管理，之后所有操作都不用记路径、不用选密钥。

## 一、生成密钥

同一个平台配一把密钥，文件名在 `-f` 里自己指定，后面 config 的 `IdentityFile` 写同一个路径就行，这样每个平台用哪把钥匙一目了然。

| 平台 | 文件名 | 备注（`-C`） |
| --- | --- | --- |
| GitHub | `github` | 办公电脑 |
| 公司 GitLab（45.211） | `gitlab_45_211` | 公司电脑 |
| 公司 GitLab（18.253） | `gitlab_18_253` | 公司电脑 |

**PowerShell**

```powershell
ssh-keygen -t ed25519 -C "办公电脑" -f "$env:USERPROFILE\.ssh\github"
ssh-keygen -t ed25519 -C "办公电脑" -f "$env:USERPROFILE\.ssh\gitlab_45_211"
ssh-keygen -t ed25519 -C "办公电脑" -f "$env:USERPROFILE\.ssh\gitlab_18_253"
```

**cmd**

```bat
ssh-keygen -t ed25519 -C "办公电脑" -f "%USERPROFILE%\.ssh\github"
ssh-keygen -t ed25519 -C "办公电脑" -f "%USERPROFILE%\.ssh\gitlab_45_211"
ssh-keygen -t ed25519 -C "办公电脑" -f "%USERPROFILE%\.ssh\gitlab_18_253"
```

**Linux / macOS**

```bash
ssh-keygen -t ed25519 -C "办公电脑" -f ~/.ssh/github
ssh-keygen -t ed25519 -C "办公电脑" -f ~/.ssh/gitlab_45_211
ssh-keygen -t ed25519 -C "办公电脑" -f ~/.ssh/gitlab_18_253
```

路径已经用 `-f` 指定，所以每执行一条只要连续回车（passphrase 可以留空）。每把密钥生成两个文件：

| 文件 | 用途 |
| --- | --- |
| `github` | 私钥，自己留着，**绝不能外传** |
| `github.pub` | 公钥，贴到对应平台 |

> [!TIP]
> `-C` 只是备注名，会显示在公钥末尾和平台的密钥列表里，纯粹方便你认出"这是哪台机器的钥匙"，不参与认证。
>
> `-f` 的文件名也可以随意改，只要 config 里的 `IdentityFile` 对得上。用「平台 + IP 后两段」命名（`github`、`gitlab_45_211`、`gitlab_18_253`），两台 GitLab 一眼就能分清。

## 二、把公钥贴到平台上

## 三、测试连接

```bash
ssh -T git@github.com
ssh -T git@192.168.45.211
```

GitHub 成功会显示 `Hi 用户名! You've successfully authenticated...`，GitLab 会显示 `Welcome to GitLab`。

失败时加 `-v` 看具体用了哪把密钥：

```bash
ssh -vT git@github.com
```

## 四、多平台密钥配置

位置：

| 系统 | 路径 |
| --- | --- |
| Windows | `C:\Users\admin\.ssh\config` |
| Linux / macOS | `~/.ssh/config` |

### 完整示例

```ini
# ========== GitHub ==========
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github
    IdentitiesOnly yes

# ========== 公司 GitLab ==========
Host 192.168.45.211
    HostName 192.168.45.211
    User git
    IdentityFile ~/.ssh/gitlab_45_211
    IdentitiesOnly yes

Host 192.168.18.253
    HostName 192.168.18.253
    User git
    IdentityFile ~/.ssh/gitlab_18_253
    IdentitiesOnly yes
```

### 每行在干什么

| 字段 | 作用 |
| --- | --- |
| `Host` | 你在命令里写的名字。写域名/IP 就是对该地址生效，也可以起别名 |
| `HostName` | 真实连接地址 |
| `User` | 登录用户名。GitHub/GitLab 固定是 `git` |
| `IdentityFile` | 用哪把私钥 |
| `IdentitiesOnly yes` | 只使用这里指定的私钥，避免 agent 里其他密钥抢先匹配 |

> [!TIP]
> 你原来的配置里没有 `IdentitiesOnly yes`。密钥一多，SSH 可能拿错钥匙，表现就是莫名其妙 `Permission denied`。建议每块都补上。

### 日常用法

配好之后，用法完全不变：

```bash
git clone git@github.com:用户名/仓库.git
git clone git@192.168.45.211:组名/仓库.git
```

不用写 `-i`，不用记私钥路径。

## 五、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `Permission denied (publickey)` | 公钥没贴、或用了错误的私钥 | `ssh -vT 地址` 看实际尝试的密钥 |
| 多个平台串钥匙 | 没写 `IdentitiesOnly yes` | 每个 Host 块补上 |
| `bad permissions` | 私钥权限太开放（Linux/WSL） | `chmod 600 ~/.ssh/私钥名` |
| config 不生效 | 存成了 `config.txt`，或目录不对 | 确认是 `C:\Users\当前用户\.ssh\config` |
| 改了配置没反应 | 参数写错或缩进混乱 | 参数用空格缩进即可，但每行只写一个 `键 值` |

## 六、两点提醒

1. **先脱敏再公开**：上面的 IP 和用户名是实际环境，写进公开博客前建议换成占位符（如 `192.168.1.10`），避免暴露内网结构。
2. **私钥不外传**：不提交仓库、不发聊天工具；换电脑就重新生成一对，旧的从平台删掉。
