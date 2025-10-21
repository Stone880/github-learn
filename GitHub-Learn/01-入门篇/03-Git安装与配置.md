# Git安装与配置

在本章节中，我们将学习如何在不同操作系统上安装Git，并进行基本配置。

## 在Windows上安装Git

### 方法1：使用Git官方安装包

1. 访问Git官方网站：[https://git-scm.com/download/win](https://git-scm.com/download/win)
2. 下载适合你系统的安装包（32位或64位）
3. 运行安装程序，按照向导完成安装
   - 建议使用默认选项，除非你有特殊需求
   - 注意选择Git的默认编辑器、行结束符和终端模拟器
4. 安装完成后，可以通过以下方式验证安装是否成功：
   - 打开命令提示符（cmd）或PowerShell
   - 输入`git --version`命令
   - 如果显示Git版本信息，则说明安装成功

### 方法2：使用Chocolatey包管理器

如果你使用Chocolatey包管理器，可以通过以下命令安装Git：

```powershell
choco install git -y
```

## 在macOS上安装Git

### 方法1：使用Homebrew包管理器

如果你安装了Homebrew，可以通过以下命令安装Git：

```bash
brew install git
```

### 方法2：使用Git官方安装包

1. 访问Git官方网站：[https://git-scm.com/download/mac](https://git-scm.com/download/mac)
2. 下载并安装Git安装包

### 方法3：使用Xcode命令行工具

macOS用户还可以通过安装Xcode命令行工具来获取Git：

```bash
xcode-select --install
```

安装完成后，可以通过`git --version`命令验证安装是否成功。

## 在Linux上安装Git

### Ubuntu/Debian

```bash
sudo apt update
sudo apt install git -y
```

### Fedora

```bash
sudo dnf install git -y
```

### CentOS/RHEL

```bash
sudo yum install git -y
```

### Arch Linux

```bash
sudo pacman -S git
```

安装完成后，可以通过`git --version`命令验证安装是否成功。

## 基本Git配置

安装完成后，需要进行一些基本配置，包括设置用户名和邮箱地址。这些信息将被记录在你的Git提交中。

### 设置用户名和邮箱

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

### 设置默认编辑器

Git需要一个文本编辑器来编辑提交信息等。你可以设置你喜欢的编辑器：

```bash
# 使用VS Code作为默认编辑器
git config --global core.editor "code --wait"

# 使用Notepad++作为默认编辑器（Windows）
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"

# 使用Vim作为默认编辑器
git config --global core.editor "vim"
```

### 设置默认分支名称

从Git 2.28版本开始，你可以设置新仓库的默认分支名称。GitHub现在默认使用"main"作为默认分支名称：

```bash
git config --global init.defaultBranch main
```

### 配置换行符处理

在不同操作系统上，文本文件的换行符处理方式不同。你可以配置Git如何处理换行符：

```bash
# Windows用户建议使用以下设置
git config --global core.autocrlf true

# macOS/Linux用户建议使用以下设置
git config --global core.autocrlf input
```

### 查看当前配置

你可以使用以下命令查看当前的Git配置：

```bash
git config --list
```

## 配置Git别名

为了提高工作效率，你可以为常用的Git命令设置别名：

```bash
git config --global alias.st status
git config --global alias.ci commit
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.logg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

这样，你就可以使用`git st`代替`git status`，使用`git ci`代替`git commit`等。

## 练习任务

1. 根据你的操作系统，选择合适的方法安装Git
2. 设置你的Git用户名和邮箱
3. 配置你喜欢的默认编辑器
4. 设置默认分支名称为"main"
5. 根据你的操作系统配置换行符处理
6. 添加几个常用的Git命令别名
7. 使用`git config --list`命令查看你的配置

完成以上任务后，你就可以开始使用Git了！接下来我们将学习如何创建和管理你的第一个GitHub仓库。