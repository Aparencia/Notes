%% Begin Waypoint %%
- **[[Git]]**
	- [[基本操作]]
	- [[基础概念：工作区、暂存区和版本库]]

%% End Waypoint %%
























































# 工作区（Working Directory）
实际修改代码的地方
+ 动作：在这里编写新功能或修复 bug
# 暂存区（Staging Area）
+ 关健指令： git add
+ 意义：告诉 Git，这些改动要提交先帮我记着
# 本地仓库（Local Repository）
+ 关键指令：git commit
+ 意义：改动正式成为了项目历史的一部分，可随时找回。
# 远程仓库（Remote）
+ 关键指令：git push
+ 意义：备份代码，团队共享
### 知识点说明

- **git stash (贮藏区)**：作业写了一半，突然要改另一个急活，但又不想把没写完的作业提交。这时可以先用 `stash` 把代码藏进抽屉，等忙完再拿出来继续写（`pop`）。
- **git pull (拉取)**：看看老师（远程仓库）那里有没有别人交的新作业，直接同步到你的书桌上。
- **git fetch & merge**：先看看远程有什么更新（`fetch`），确认没问题后再合并（`merge`）到自己的代码里。
**简单总结：**  
修改代码 → ** `add` ** (放进篮子) → ** `commit` ** (存入箱子) → ** `push` ** (寄给远方)。

## 命令说明

### 1、克隆仓库

如果你要参与一个已有的项目，首先需要将远程仓库克隆到本地：

git clone $https://github.com/username/example.git$

### 2、创建新分支

为了避免直接在 main 或 master 分支上进行开发，通常会创建一个新的分支：

git checkout -b new-feature

### 3、工作目录

在工作目录中进行代码编辑、添加新文件或删除不需要的文件。

### 4、暂存文件

将修改过的文件添加到暂存区，以便进行下一步的提交操作：

git add filename
或者添加所有修改的文件
git add .

### 5、提交更改

将暂存区的更改提交到本地仓库，并添加提交信息：

git commit -m "Add new feature"

### 6、拉取最新更改

在推送本地更改之前，最好从远程仓库拉取最新的更改，以避免冲突：

git pull origin main
或者如果在新的分支上工作
git pull origin new-feature

### 7、推送更改

将本地的提交推送到远程仓库：

git push origin new-feature

### 8、创建 Pull Request（PR）

在 GitHub 或其他托管平台上创建 Pull Request，邀请团队成员进行代码审查。PR 合并后，你的更改就会合并到主分支。

### 9、合并更改

在 PR 审核通过并合并后，可以将远程仓库的主分支合并到本地分支：

git checkout main
git pull origin main
git merge new-feature

### 10、删除分支

如果不再需要新功能分支，可以将其删除：

git branch -d new-feature

或者从远程仓库删除分支：

git push origin --delete new-feature