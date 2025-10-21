# 基本Git命令

在本章节中，我们将学习最常用的Git命令，帮助你掌握基本的Git操作。

## 仓库相关命令

### 创建新仓库

```bash
git init
```

这个命令在当前目录初始化一个新的Git仓库。

### 克隆仓库

```bash
git clone <repository-url>
```

这个命令从远程服务器克隆一个仓库到本地。

### 查看仓库状态

```bash
git status
```

这个命令显示当前仓库的状态，包括已修改但未暂存的文件、已暂存但未提交的文件等。

## 文件操作命令

### 添加文件到暂存区

```bash
git add <file-name>
```

这个命令将指定文件添加到Git的暂存区。

### 添加所有文件到暂存区

```bash
git add .
```

这个命令将当前目录下的所有修改过的文件和新文件添加到暂存区。

### 提交更改

```bash
git commit -m "commit message"
```

这个命令将暂存区的更改提交到本地仓库，并添加提交信息。

### 跳过暂存直接提交

```bash
git commit -am "commit message"
```

这个命令将跳过暂存区，直接提交所有已跟踪文件的更改。

### 查看文件差异

```bash
git diff
```

这个命令显示工作目录与暂存区之间的差异。

```bash
git diff --staged
```

这个命令显示暂存区与最后一次提交之间的差异。

### 撤销工作目录中的更改

```bash
git checkout -- <file-name>
```

这个命令撤销工作目录中对指定文件的更改，恢复到上一次提交的状态。

### 撤销暂存区中的更改

```bash
git reset HEAD <file-name>
```

这个命令将指定文件从暂存区移除，但保留工作目录中的更改。

## 远程仓库命令

### 查看远程仓库

```bash
git remote -v
```

这个命令显示当前仓库配置的远程仓库。

### 添加远程仓库

```bash
git remote add <remote-name> <remote-url>
```

这个命令添加一个新的远程仓库。

### 从远程仓库拉取

```bash
git pull <remote-name> <branch-name>
```

这个命令从远程仓库拉取最新更改并合并到本地分支。

### 推送到远程仓库

```bash
git push <remote-name> <branch-name>
```

这个命令将本地分支的更改推送到远程仓库。

### 推送所有分支

```bash
git push --all <remote-name>
```

这个命令将所有本地分支推送到远程仓库。

### 推送标签

```bash
git push --tags <remote-name>
```

这个命令将所有本地标签推送到远程仓库。

## 分支相关命令

### 查看分支

```bash
git branch
```

这个命令显示本地所有分支，当前分支前会有一个星号。

```bash
git branch -r
```

这个命令显示远程所有分支。

```bash
git branch -a
```

这个命令显示本地和远程所有分支。

### 创建分支

```bash
git branch <branch-name>
```

这个命令创建一个新的分支。

### 切换分支

```bash
git checkout <branch-name>
```

这个命令切换到指定分支。

### 创建并切换分支

```bash
git checkout -b <branch-name>
```

这个命令创建一个新的分支并立即切换到该分支。

### 合并分支

```bash
git merge <branch-name>
```

这个命令将指定分支合并到当前分支。

### 删除分支

```bash
git branch -d <branch-name>
```

这个命令删除指定的本地分支（如果分支已合并）。

```bash
git branch -D <branch-name>
```

这个命令强制删除指定的本地分支（即使分支未合并）。

## 历史记录命令

### 查看提交历史

```bash
git log
```

这个命令显示当前分支的提交历史。

```bash
git log --oneline
```

这个命令以简洁的方式显示提交历史。

```bash
git log --graph --oneline --decorate
```

这个命令以图形化方式显示分支和合并历史。

### 查看某个文件的历史

```bash
git log --follow <file-name>
```

这个命令显示某个文件的详细历史记录，包括重命名。

## 标签命令

### 创建标签

```bash
git tag <tag-name>
```

这个命令创建一个轻量级标签。

```bash
git tag -a <tag-name> -m "tag message"
```

这个命令创建一个带注释的标签。

### 查看标签

```bash
git tag
```

这个命令显示所有标签。

```bash
git show <tag-name>
```

这个命令显示某个标签的详细信息。

### 删除标签

```bash
git tag -d <tag-name>
```

这个命令删除本地标签。

## 练习任务

1. 使用`git init`在本地创建一个新的Git仓库
2. 创建几个文件，使用`git add`将它们添加到暂存区
3. 使用`git commit`提交这些文件
4. 在GitHub上创建一个新的远程仓库
5. 使用`git remote add`将本地仓库与远程仓库关联
6. 使用`git push`将本地仓库的内容推送到远程仓库
7. 创建一个新分支，在新分支上修改一些文件
8. 切换回主分支，使用`git merge`将新分支的更改合并到主分支
9. 使用`git log`查看你的提交历史
10. 尝试使用其他Git命令，熟悉它们的功能

完成以上任务后，你已经掌握了基本的Git命令！这些命令将帮助你在日常开发中有效地管理代码。接下来，我们将在[02-进阶篇](../02-进阶篇)中学习更高级的Git和GitHub功能。