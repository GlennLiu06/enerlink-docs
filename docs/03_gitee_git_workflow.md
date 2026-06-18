# Gitee 与 Git 操作说明

本文档记录 EnerLink 项目在 Gitee 上常用的仓库管理与 Git 操作命令。

## 1. 安装 Git

下载并安装 Git for Windows：

```powershell
https://git-scm.com/download/win
```

验证安装：

```powershell
git --version
```

## 2. 配置提交身份

```powershell
git config --global user.name "Glenn Liu"
git config --global user.email "glennliu0607@gmail.com"
```

查看配置：

```powershell
git config --global --list
```

## 3. 拉取仓库

使用 HTTPS 拉取：

```powershell
cd D:\Project\Mine\EnerLink
git clone https://gitee.com/ener-link/enerlink-docs.git
```

使用 SSH 拉取：

```powershell
git clone git@gitee.com:ener-link/enerlink-docs.git
```

私有仓库需要确保当前 Gitee 账号拥有访问权限。

## 4. 查看状态

```powershell
git status
git status --short
git diff --stat
git diff
```

## 5. 创建与切换分支

创建并切换到新分支：

```powershell
git switch -c feature/update-docs
```

切换已有分支：

```powershell
git switch main
```

查看分支：

```powershell
git branch
```

拉取远端分支信息：

```powershell
git fetch --all
```

## 6. 提交与推送

添加全部改动：

```powershell
git add .
```

提交：

```powershell
git commit -m "docs: update repository documentation"
```

推送当前分支：

```powershell
git push
```

首次推送新分支：

```powershell
git push -u origin feature/update-docs
```

## 7. 拉取最新代码

```powershell
git pull
```

拉取前建议先检查本地是否有未提交改动：

```powershell
git status --short
```

## 8. 绑定已有 Gitee 远端仓库

```powershell
git remote add origin https://gitee.com/ener-link/enerlink-docs.git
git branch -M main
git push -u origin main
```

如果本地已经存在 `origin`，使用：

```powershell
git remote set-url origin https://gitee.com/ener-link/enerlink-docs.git
```

查看远端：

```powershell
git remote -v
```

## 9. 常见私有仓库问题

如果拉取或推送私有仓库失败，检查：

- 仓库地址是否正确。
- 当前 Gitee 账号是否有访问权限。
- HTTPS 用户名和密码或私人令牌是否正确。
- SSH 公钥是否已经添加到 Gitee 账号。
- 本地网络是否能访问 Gitee。

测试 Gitee 连通性：

```powershell
Test-NetConnection gitee.com -Port 443
```

## 10. 分支命名建议

- `feature/...`：新功能或新文档。
- `fix/...`：修复问题。
- `docs/...`：纯文档修改。
- `release/...`：版本发布准备。

示例：

```text
feature/sdk-license-check
fix/studio-serial-timeout
docs/gitee-git-workflow
release/v0.1.0
```

## 11. 提交信息建议

- `feat:` 新功能。
- `fix:` 问题修复。
- `docs:` 文档修改。
- `refactor:` 重构。
- `test:` 测试。
- `chore:` 维护类修改。

示例：

```text
docs: add Gitee workflow guide
feat: add Modbus TCP client demo
fix: handle serial reconnect timeout
```
