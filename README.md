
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

### 从远程仓库克隆（团队协作常用）

如果你是参与团队项目，通常需要先从远程仓库（如 GitHub、Gitee、GitLab）克隆项目到本地再开始开发。

步骤 1：获取远程仓库地址

首先在远程平台找到项目的“克隆地址”，选择 `HTTPS` 或 `SSH` 协议。`SSH` 需要提前配置密钥（参见上文 SSH 配置），`HTTPS` 每次提交可能需要输入账号密码，推荐使用 `SSH` 提升效率。

步骤 2：克隆远程仓库到本地

在本地选择存放项目的目录，执行：

```bash
# 以 Gitee 示例（请替换为实际仓库地址）
git clone https://gitee.com/your-username/my-git-project.git
```

执行完成后，本地会生成一个与远程仓库同名的目录（如 `my-git-project`），进入该目录即可看到项目代码，该目录已自动包含 Git 配置，无需再执行 `git init`。

步骤 3：本地开发与提交

克隆完成后可按常规流程开发：`git add`、`git commit`、`git push` 等操作与本地创建仓库时一致。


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

以下为更完整的分支概念与操作说明，便于团队并行开发。

### 常用分支概念

- 主分支（main/master）：存放稳定代码，用于发布版本，通常禁止直接在上面开发功能。
- 开发分支（develop）：用于日常开发与集成，新功能完成后合并到该分支。
- 功能分支（feature/xxx）：针对单个功能，从 `develop` 创建，完成后合并回 `develop` 并删除。
- 修复分支（hotfix/xxx）：从主分支创建以修复生产环境紧急问题，修复后合并到 `main` 与 `develop`。

### 核心分支操作命令

```bash
# 查看本地分支（当前分支前有 * 标记）
git branch

# 查看本地和远程所有分支
git branch -a

# 创建新分支（不切换）
git branch feature/login

# 切换分支（旧命令）
git checkout feature/login

# 切换分支（推荐，Git 2.23+）
git switch feature/login

# 创建并切换到新分支（快捷）
git checkout -b feature/login
git switch -c feature/login

# 合并分支（在目标分支上执行）
git switch develop
git merge feature/login

# 删除本地分支（已合并）
git branch -d feature/login

# 强制删除本地分支（未合并但确认删除）
git branch -D feature/login

# 删除远程分支
git push origin --delete feature/login
```

合并冲突时需手动解决冲突文件并执行 `git add` + `git commit` 完成合并。

---

## 版本管理：查看历史与回滚

开发过程中常需要查看提交历史或回滚到历史版本，下面是常用命令与示例。

### 查看提交历史

```bash
# 查看完整提交历史（按 q 退出）
git log

# 简洁历史（只显示 commit ID 前7位与说明）
git log --oneline

# 查看最近 n 次提交（例如最近 3 次）
git log -3
```

### 版本回滚（谨慎操作）

1. 确定回滚目标：使用 `git log --oneline` 获取目标提交的 commit ID（前7位通常足够）。

示例历史：

```
a1b2c3d (HEAD -> main) fix: 修复登录按钮样式
e4f5g6h add: 新增用户注册功能
789abc0 first commit: add README.md
```

2. 回滚命令：

```bash
# 硬回滚（危险，会丢弃工作区未提交修改）
git reset --hard e4f5g6h

# 软回滚（保留工作区和暂存区的修改，仅回退提交记录）
git reset --soft e4f5g6h
```

回滚后可用 `git log --oneline` 验证当前 HEAD 是否已回到目标提交。

注意：若错误版本已推送到远程，回滚后需使用 `git push -f` 强制推送以覆盖远程历史。强推会影响团队其他成员，务必提前沟通并谨慎使用。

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







