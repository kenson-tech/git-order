
# git-order

简明的 Git 操作速查与入门指引，涵盖本地初始化、SSH 配置、远程交互与常用分支操作。

## 目录

- 项目简介
- 快速开始
- 配置 Git 用户与 SSH 密钥
- 初始化仓库与提交
- 远程仓库：关联、推送与拉取
- 分支管理
- 常用命令速查
- 贡献
- 许可证

## 快速开始

1. 安装 Git：访问 https://git-scm.com 下载并安装（Windows 建议在安装时勾选 Git Bash）。
2. 在项目目录初始化仓库并提交第一个文件：

```bash
mkdir my-git-project
cd my-git-project
git init
echo "# my-git-project" > README.md
git add README.md
git commit -m "chore: initial commit"
```

## 配置 Git 用户与 SSH 密钥

配置用户名与邮箱（与远程代码托管平台一致）：

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --list
```

生成 ED25519 SSH 密钥（推荐）：

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```

按提示操作：默认路径通常为 `C:\Users\<yourname>\.ssh\`（Windows）或 `~/.ssh/`（macOS/Linux）。若不希望每次使用密钥时输入密码，可留空 passphrase（回车）。

查看并复制公钥，上传至 GitHub/Gitee/GitLab：

```bash
cat ~/.ssh/id_ed25519.pub
```

验证 SSH 连接：

```bash
ssh -T git@github.com
```

成功示例会返回类似 `Hi <username>! You've successfully authenticated` 的信息。

## 初始化仓库与提交代码

常见的本地操作：

```bash
# 查看当前目录下已被 Git 跟踪的文件
git ls-files

# 添加文件到暂存区
git add <file>        # 添加单个文件
git add .             # 添加当前目录的所有更改（包括新文件）

# 提交到本地仓库
git commit -m "feat: describe your change"
```

## 远程仓库：关联、推送与拉取

关联远程仓库并推送：

```bash
# 添加远程仓库（以 origin 为示例别名）
git remote add origin https://gitee.com/your-username/my-git-project.git

# 首次推送并设置上游分支（将本地 main 关联到远程 main）
git push -u origin main

# 后续推送只需
git push

# 从远程拉取并合并到当前分支
git pull

# 拉取远程指定分支到本地分支
git pull origin develop:develop
```

`-u` 参数的作用是设置上游（upstream），便于后续直接 `git push` 或 `git pull`。

## 分支管理

常用分支操作：

```bash
# 列出本地分支
git branch

# 创建并切换到新分支
git checkout -b feature/your-feature

# 切换分支
git checkout main

# 合并分支（在目标分支上执行）
git merge feature/your-feature

# 重命名本地分支（例如把 master 改为 main）
git branch -m master main
```

## 常用命令速查

- 查看状态：`git status`
- 查看提交历史：`git log --oneline --graph --decorate --all`
- 恢复文件到上次提交状态：`git checkout -- <file>`（慎用）
- 查看远程：`git remote -v`

## 贡献

欢迎贡献！常见流程：

1. Fork 本仓库
2. 创建特性分支 `git checkout -b feature/xxx`
3. 提交并推送你的分支
4. 发起 PR（请求合并）并填写变更说明







