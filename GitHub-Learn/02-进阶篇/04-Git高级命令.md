# Git高级命令

在本章节中，我们将学习Git的一些高级命令和技巧，这些命令可以帮助你更有效地管理代码和处理复杂的版本控制场景。

## Git Rebase

`git rebase`是一个强大的命令，它可以改变提交的基准，使提交历史更加线性和清晰。

### 基本用法

```bash
git checkout feature-branch
git rebase main
```

这个命令将把feature-branch的所有提交变基到main分支的最新提交之上。

### 交互式Rebase

交互式Rebase允许你在变基过程中修改提交历史：

```bash
git checkout feature-branch
git rebase -i main
```

或者，如果你想修改最近的几个提交：

```bash
git rebase -i HEAD~3  # 修改最近3个提交
```

运行这个命令后，Git会打开一个编辑器，显示一个提交列表，你可以在每行前面指定操作：

```
pick a1b2c3d Commit message 1
pick d4e5f6g Commit message 2
pick g7h8i9j Commit message 3

# 变基操作说明
# p, pick = 使用提交
# r, reword = 使用提交，但修改提交信息
# e, edit = 使用提交，但暂停以便修改
# s, squash = 使用提交，但将其压缩到前一个提交
# f, fixup = 类似squash，但丢弃提交信息
# x, exec = 执行shell命令
# d, drop = 删除提交
```

### Rebase与Merge的区别

- **Merge**：保留所有提交历史，但可能导致分支图变得复杂
- **Rebase**：创建更线性的提交历史，但会改变提交的SHA-1哈希值

### 黄金法则：不要对已公开的分支使用Rebase

Rebase会改变提交历史，因此不要对已经推送到公共仓库的分支使用Rebase，这会导致其他协作者出现问题。

## Git Cherry-pick

`git cherry-pick`命令允许你选择一个或多个特定的提交，并将它们应用到当前分支。

### 基本用法

```bash
git checkout target-branch
git cherry-pick <commit-hash>
```

### 选择多个提交

```bash
git cherry-pick <commit-hash1> <commit-hash2> <commit-hash3>
```

### 处理冲突

如果cherry-pick过程中出现冲突，你需要：

1. 手动解决冲突
2. 使用`git add`标记冲突已解决
3. 运行`git cherry-pick --continue`继续cherry-pick过程
4. 或者运行`git cherry-pick --abort`取消整个cherry-pick操作

### 常见用例

- 从其他分支提取特定的修复或功能
- 恢复意外删除的提交
- 在不同分支之间共享代码

## Git Reset

`git reset`命令用于重置当前分支的HEAD指针，可以用来撤销提交或修改暂存区。

### 三种模式

1. **--soft**：只重置HEAD指针，不改变暂存区和工作目录

```bash
git reset --soft HEAD~1  # 撤销最近1个提交，但保留更改在暂存区
```

2. **--mixed**（默认）：重置HEAD指针和暂存区，不改变工作目录

```bash
git reset HEAD~1  # 撤销最近1个提交和暂存，保留更改在工作目录
```

3. **--hard**：重置HEAD指针、暂存区和工作目录，丢弃所有更改

```bash
git reset --hard HEAD~1  # 撤销最近1个提交，丢弃所有更改
```

**警告**：`git reset --hard`是一个危险的命令，它会永久丢弃未提交的更改，使用前请确保你真的不需要这些更改。

### 重置到特定提交

```bash
git reset --hard <commit-hash>
```

### 取消暂存的文件

```bash
git reset <file-name>
```

## Git Revert

`git revert`命令用于创建一个新的提交，以撤销先前的提交所做的更改。与`git reset`不同，`git revert`不会改变提交历史。

### 基本用法

```bash
git revert <commit-hash>
```

### 撤销多个提交

```bash
git revert <commit-hash1>..<commit-hash2>
```

这个命令将撤销从commit-hash1到commit-hash2的所有提交（不包括commit-hash1）。

### 撤销合并提交

```bash
git revert -m 1 <merge-commit-hash>
```

其中`-m 1`指定保留主线分支的更改。

## Git Reflog

`git reflog`命令用于查看HEAD和分支引用的变更历史，可以帮助你恢复意外丢失的提交。

### 基本用法

```bash
git reflog
```

输出示例：

```
a1b2c3d HEAD@{0}: commit: Add new feature
d4e5f6g HEAD@{1}: rebase: Update documentation
g7h8i9j HEAD@{2}: checkout: moving from main to feature-branch
...
```

### 恢复丢失的提交

如果你意外丢失了一个提交，可以使用`git reflog`找到它的哈希值，然后使用`git cherry-pick`或`git reset`恢复它：

```bash
git reflog  # 找到丢失的提交的哈希值
git cherry-pick <lost-commit-hash>
```

或者：

```bash
git checkout <branch-name>
git reset --hard <lost-commit-hash>
```

## Git Stash

`git stash`命令用于临时保存当前工作目录的更改，以便你可以切换到其他分支进行工作。

### 基本用法

```bash
git stash  # 保存当前工作目录的更改
git stash save "description"  # 保存更改并添加描述
```

### 查看stash列表

```bash
git stash list
```

输出示例：

```
stash@{0}: On feature-branch: Add new feature
stash@{1}: On main: Fix bug
...
```

### 应用stash

```bash
git stash apply  # 应用最近的stash，但不删除它
git stash apply stash@{1}  # 应用指定的stash
git stash pop  # 应用最近的stash并删除它
```

### 删除stash

```bash
git stash drop  # 删除最近的stash
git stash drop stash@{1}  # 删除指定的stash
git stash clear  # 删除所有stash
```

### 创建分支并应用stash

```bash
git stash branch <new-branch-name>  # 创建新分支并应用最近的stash
```

## Git Bisect

`git bisect`命令用于通过二分查找定位引入bug的提交，这在大型项目中特别有用。

### 基本用法

```bash
git bisect start  # 开始bisect会话
git bisect bad  # 标记当前提交为有bug
git bisect good <commit-hash>  # 标记一个已知没有bug的提交
```

Git会自动检出一个中间提交，你需要测试这个提交是否有bug：

```bash
git bisect good  # 如果当前提交没有bug
git bisect bad  # 如果当前提交有bug
```

重复这个过程，Git会逐渐缩小范围，最终找到引入bug的提交。

```bash
git bisect reset  # 结束bisect会话，回到原始分支
```

## 练习任务

1. 使用`git rebase`将一个功能分支的提交变基到主分支
2. 尝试使用交互式rebase修改、合并或删除一些提交
3. 使用`git cherry-pick`从其他分支提取特定的提交
4. 练习使用不同模式的`git reset`命令
5. 使用`git revert`创建一个新的提交来撤销先前的提交
6. 使用`git reflog`查看引用历史，并尝试恢复一个假设丢失的提交
7. 使用`git stash`临时保存工作目录的更改，然后在其他分支工作后再应用这些更改
8. 使用`git bisect`查找一个假设的bug引入点

完成以上任务后，你将掌握Git的高级命令和技巧！接下来我们将学习如何参与开源项目。