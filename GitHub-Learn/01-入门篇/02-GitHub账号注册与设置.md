# GitHub账号注册与设置

在本章节中，我们将学习如何注册GitHub账号并进行基本的个人资料设置。

## 注册GitHub账号

### 步骤1：访问GitHub官网

打开浏览器，访问GitHub官网：[https://github.com](https://github.com)

### 步骤2：注册账号

1. 点击右上角的"Sign up"按钮
2. 填写以下信息：
   - **Username**：选择一个用户名（后续可以修改）
   - **Email**：输入你的邮箱地址
   - **Password**：设置一个安全的密码
3. 完成验证（通常是解决一个简单的拼图）
4. 点击"Create account"按钮

### 步骤3：验证邮箱

1. 登录你注册时使用的邮箱
2. 找到GitHub发送的验证邮件
3. 点击邮件中的验证链接完成邮箱验证

### 步骤4：选择计划

注册成功后，你需要选择一个计划：
- **Free**：免费计划，适合个人和小型项目
- **Pro**：专业计划，适合个人开发者（付费）
- **Team**：团队计划，适合团队协作（付费）

对于初学者，建议选择**Free**计划。

## 完善个人资料

注册完成后，建议完善你的个人资料：

### 设置头像

1. 点击右上角的头像图标
2. 选择"Settings"
3. 在左侧菜单中选择"Profile"
4. 点击"Upload new picture"上传你的头像

### 设置个人信息

1. 在"Profile"页面中，填写以下信息：
   - **Name**：你的真实姓名
   - **Bio**：简短的个人介绍
   - **Location**：你的位置
   - **Email**：公开显示的邮箱（可以选择不公开）
   - **Twitter username**：你的Twitter用户名
   - **GitHub Sponsors profile**：如果你希望接受赞助
2. 点击"Update profile"保存更改

## 设置SSH密钥

为了更安全、更方便地访问GitHub，建议设置SSH密钥：

### 检查是否已有SSH密钥

打开终端（Windows用户打开Git Bash），输入以下命令：

```bash
ls -al ~/.ssh
```

如果看到`id_rsa.pub`或`id_ed25519.pub`文件，说明你已经有SSH密钥。

### 生成新的SSH密钥

如果没有SSH密钥，输入以下命令生成：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

按照提示操作，可以使用默认设置（连续按Enter键）。

### 添加SSH密钥到SSH代理

输入以下命令：

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### 将SSH密钥添加到GitHub

1. 复制SSH公钥：
   - Windows：`clip < ~/.ssh/id_ed25519.pub`
   - macOS：`pbcopy < ~/.ssh/id_ed25519.pub`
   - Linux：`xclip -sel clip < ~/.ssh/id_ed25519.pub`
2. 登录GitHub，进入"Settings"
3. 在左侧菜单中选择"SSH and GPG keys"
4. 点击"New SSH key"按钮
5. 在"Title"字段中输入一个描述性名称
6. 在"Key"字段中粘贴你的SSH公钥
7. 点击"Add SSH key"按钮

## 设置GitHub通知

合理设置通知可以帮助你及时了解项目动态：

1. 进入"Settings" > "Notifications"
2. 根据你的需求设置通知方式和频率
3. 推荐开启重要通知，如提及（mentions）和评论（comments）

## 练习任务

1. 成功注册GitHub账号
2. 完善个人资料，上传头像
3. 生成并添加SSH密钥到GitHub
4. 配置GitHub通知设置

完成以上任务后，你就可以开始使用GitHub了！接下来我们将学习如何安装和配置Git。