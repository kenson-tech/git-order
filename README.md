## git初始化与链接
配置用户名（建议与代码托管平台账号一致，如GitHub、Gitee）
git config --global user.name "Your Name"
配置邮箱（建议与代码托管平台绑定的邮箱一致）
git config --global user.email "your.email@example.com"
git config --list查看所有配置信息
生成 ED25519 格式密钥
ssh-keygen -t ed25519 -C "你的GitHub注册邮箱@example.com"
执行后终端会出现一系列交互提示，全部按回车默认即可
提示「Enter file in which to save the key」：默认存储路径（Windows 为 C:\Users\你的用户名\.ssh\，Mac/Linux 为 ~/.ssh/），无需修改；
提示「Enter passphrase」：密钥密码（留空则无需密码，后续操作无需输入，推荐新手留空）；
提示「Enter same passphrase again」：重复密钥密码，留空则直接回车。
私钥：id_ed25519（核心机密，切勿泄露、删除或修改）；
公钥：id_ed25519.pub（用于上传到 GitHub，可公开分享）。
复制 公钥
cat ~/.ssh/id_ed25519.pub
验证 SSH 连接是否成功
ssh -T git@github.com （Hi 你的GitHub用户名! You've successfully authenticated, but GitHub does not provide shell access.
）

## 从创建仓库到提交代码
创建项目目录并进入
# 创建项目目录（例如项目名为my-git-project）
mkdir my-git-project
# 进入项目目录
cd my-git-project
查看所有文件
git ls-files
初始化 Git 仓库
git init
添加到暂存区（暂存区是 Git 的 “临时存储区”，用于存放待提交的文件）
# 添加单个文件（将README.md添加到暂存区）
git add README.md
# 若有多个文件，可添加全部文件（.表示当前目录下所有文件）
git add .
# 若想添加指定类型的文件（如所有.js文件），可使用通配符
git add \*.js
提交暂存区文件到本地仓库
git commit -m "first commit: add README.md"

##远程仓库交互：推送与拉取
# 查看当前已关联的远程仓库（若未关联，不会显示任何信息）
git remote -v
# 关联远程仓库（origin是远程仓库的默认别名，可自定义）
git remote add origin https://gitee.com/your-username/my-git-project.git
# 验证是否关联成功（再次执行git remote -v，会显示远程仓库地址）
git remote -v
 推送本地代码到远程仓库
# 首次推送时，需要指定分支并关联（后续推送可直接使用git push）
git push -u origin main
# 后续推送（当前分支已关联远程分支）
git push
# 推送指定分支到远程（如推送develop分支）
git push origin develop
-u参数表示 “设置上游分支”，即把本地的main分支与远程的main分支关联，后续推送时无需再指定分支。
 拉取远程代码到本地
# 拉取当前分支对应的远程分支代码（保持本地与远程同步）
git pull
# 拉取指定远程分支的代码到本地（如拉取远程develop分支到本地develop分支）
git pull origin develop
# 若本地未创建对应分支，拉取远程分支并创建本地分支
git pull origin develop:develop

查看分支与分支修改
查看 git branch
重命名本地 master 为 main：
git branch -m master main
显示
创建分支
git branch feature/login
切换分支
git checkout master
删除本地分支：
Bash
git branch -d kenson
删除 GitHub 上的远程分支：
Bash
git push origin --delete kenson
注意：删除分支只是删掉了那个“标签”或“指针”，你曾经提交过的代码（Commit）依然在 Git 的历史记录里，只是不再有一个专门的分支名字指向它们了。



