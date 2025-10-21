# Day04-Git基本命令

## 任务清单
- [ ] ①学习Git状态查看命令
- [ ] ②掌握提交历史查看命令
- [ ] ③学习文件修改和撤销操作

## 学习内容

### 1. Git状态查看命令

#### git status
`git status` 命令用于查看当前工作区和暂存区的状态，是最常用的Git命令之一：

```bash
git status
```

输出说明：
- **Untracked files**：未跟踪的文件，这些文件还没有被Git管理
- **Changes not staged for commit**：已修改但未暂存的文件
- **Changes to be committed**：已暂存但未提交的文件
- **nothing to commit, working tree clean**：工作区干净，没有未提交的更改

#### 简化输出格式
使用 `-s` 或 `--short` 参数可以获得简化的输出格式：

```bash
git status -s
```

### 2. 提交历史查看命令

#### git log
`git log` 命令用于查看提交历史：

```bash
git log
```

常用参数：
- `-n <数量>`：只显示最近的n个提交
- `--oneline`：以精简格式显示提交历史
- `--graph`：以图形化方式显示分支和合并历史
- `--author=<作者>`：只显示特定作者的提交
- `--since=<时间>`：显示指定时间之后的提交

示例：
```bash
# 显示最近3个提交的精简历史
git log -n 3 --oneline

# 显示图形化的提交历史
git log --graph --oneline
```

#### git show
`git show` 命令用于显示特定提交的详细信息：

```bash
# 显示最近的一次提交
git show

# 显示指定提交哈希值的详细信息
git show <commit-hash>
```

### 3. 文件修改和撤销操作

#### 修改文件后的操作
1. **查看文件修改内容**：

```bash
git diff
```

2. **查看暂存文件与上次提交的差异**：

```bash
git diff --staged
```

3. **撤销工作区的修改**（未暂存的修改）：

```bash
# 撤销单个文件的修改
git checkout -- <文件名>

# 撤销所有未暂存的修改
git checkout .
```

4. **撤销暂存区的修改**：

```bash
# 从暂存区移除但保留工作区的修改
git reset HEAD <文件名>

# 从暂存区移除所有文件
git reset HEAD
```

5. **撤销已提交的修改**：

```bash
# 撤销最近一次提交，但保留修改内容在工作区
git reset --soft HEAD^  # 或 HEAD~1

# 撤销最近一次提交，并清空工作区和暂存区
git reset --hard HEAD^  # 注意：此操作会丢弃所有未提交的修改，请谨慎使用！
```

## 实践练习
1. 创建一个测试文件并进行修改
2. 使用 `git status` 和 `git diff` 查看文件状态和修改内容
3. 将文件添加到暂存区并提交
4. 查看提交历史
5. 尝试撤销修改操作

## 问题记录
- 问题描述 :: 解决方法
- [ ] 使用Git命令时遇到的问题
- [ ] 撤销操作时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将学习Git分支的基本操作，包括创建分支、切换分支和合并分支，这是Git最强大的功能之一。