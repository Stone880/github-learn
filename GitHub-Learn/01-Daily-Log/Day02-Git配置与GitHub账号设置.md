# Day02-Git配置与GitHub账号设置

## 任务清单
- [ ] ①配置Git全局用户信息
- [ ] ②设置SSH密钥
- [ ] ③完善GitHub个人资料

## 学习内容

### 1. 配置Git全局用户信息

#### 设置用户名和邮箱
安装完Git后，首先需要配置用户信息，这将作为你所有Git提交的作者信息：

```bash
# 设置全局用户名
git config --global user.name "你的用户名"

# 设置全局邮箱
git config --global user.email "你的邮箱"
```

#### 验证配置
可以通过以下命令查看当前的Git配置：

```bash
# 查看所有配置
git config --list

# 查看特定配置
git config user.name
git config user.email
```

#### 配置编辑器
默认情况下，Git使用系统默认编辑器。如果想使用其他编辑器，可以进行设置：

```bash
# 使用VS Code作为编辑器
git config --global core.editor "code --wait"

# 使用Notepad++作为编辑器（Windows）
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

### 2. 设置SSH密钥

#### 什么是SSH密钥？
SSH密钥是一种安全的认证方式，使用它可以避免每次与GitHub交互时都需要输入用户名和密码。

#### 生成SSH密钥

```bash
# 生成新的SSH密钥
ssh-keygen -t ed25519 -C "你的邮箱"
```

按照提示操作，可以使用默认的文件位置，也可以设置密码（passphrase）增加安全性。

#### 添加SSH密钥到GitHub

1. 复制SSH公钥内容：
   - Windows：`clip < ~/.ssh/id_ed25519.pub`
   - macOS：`pbcopy < ~/.ssh/id_ed25519.pub`
   - Linux：`cat ~/.ssh/id_ed25519.pub` 然后手动复制

2. 登录GitHub，点击右上角头像 → Settings → SSH and GPG keys → New SSH key
3. 粘贴公钥内容，设置一个标题，然后点击Add SSH key

#### 测试SSH连接

```bash
ssh -T git@github.com
```

如果看到类似 `Hi username! You've successfully authenticated...` 的消息，说明SSH连接成功。

### 3. 完善GitHub个人资料

#### 设置个人资料
1. 登录GitHub，点击右上角头像 → Settings → Profile
2. 上传头像图片
3. 填写全名、简介、位置等信息
4. 添加个人网站或社交媒体链接

#### 设置通知偏好
1. 点击 Settings → Notifications
2. 设置邮件通知偏好
3. 设置Web通知偏好
4. 配置通知订阅

## 实践练习
1. 配置Git全局用户信息并验证
2. 生成SSH密钥并添加到GitHub
3. 完善GitHub个人资料

## 问题记录
- 问题描述 :: 解决方法
- [ ] Git配置时遇到的问题
- [ ] SSH密钥设置时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将学习如何创建和管理第一个GitHub仓库，开始实际的代码托管实践。