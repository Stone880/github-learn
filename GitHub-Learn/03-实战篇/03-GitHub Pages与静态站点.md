# GitHub Pages与静态站点

在本章节中，我们将学习如何使用GitHub Pages创建和部署静态网站。GitHub Pages是GitHub提供的一项免费静态网站托管服务，非常适合个人博客、项目文档、作品集等。

## GitHub Pages简介

### 什么是GitHub Pages？

GitHub Pages是一项静态网站托管服务，它直接从GitHub仓库托管HTML、CSS和JavaScript文件。GitHub Pages提供以下特点：

- **免费托管**：GitHub Pages是完全免费的，包括域名和带宽
- **简单配置**：只需要简单的设置，不需要复杂的服务器配置
- **自动构建**：支持从Markdown、Jekyll等自动生成网站
- **HTTPS支持**：所有GitHub Pages站点都支持HTTPS
- **自定义域名**：可以使用自己的域名而不是GitHub提供的子域名

### GitHub Pages类型

GitHub Pages有三种主要类型：

1. **用户站点**：与GitHub用户名关联，URL格式为`https://<username>.github.io`
2. **组织站点**：与GitHub组织关联，URL格式为`https://<organization>.github.io`
3. **项目站点**：与特定仓库关联，URL格式为`https://<username>.github.io/<repository>`

## 创建和配置GitHub Pages

### 创建用户或组织站点

用户站点和组织站点的创建方法类似：

1. 创建一个名为`<username>.github.io`（用户站点）或`<organization>.github.io`（组织站点）的仓库
   ```
   # 例如，用户名为"exampleuser"，则创建仓库名为"exampleuser.github.io"
   ```
2. 克隆仓库到本地
   ```bash
git clone https://github.com/<username>/<username>.github.io.git
cd <username>.github.io
   ```
3. 创建或添加HTML文件
   ```bash
   # 创建一个简单的index.html文件
   echo "<h1>Hello World!</h1>" > index.html
   ```
4. 提交并推送更改
   ```bash
git add .
git commit -m "Initial commit"
git push origin main
   ```
5. 等待几分钟，然后访问`https://<username>.github.io`查看你的站点

### 创建项目站点

项目站点与特定的项目仓库关联：

1. 进入你的项目仓库页面
2. 点击"Settings"选项卡
3. 在左侧菜单中点击"Pages"
4. 在"Build and deployment"部分，选择源分支（通常是main或gh-pages）和文件夹（通常是根目录或/docs）
5. 点击"Save"按钮
6. 等待几分钟，然后访问`https://<username>.github.io/<repository>`查看你的站点

## 使用Jekyll生成静态网站

Jekyll是一个简单的静态站点生成器，它可以将Markdown文件转换为静态网站。GitHub Pages原生支持Jekyll，无需额外配置。

### Jekyll的优势

- **简单易用**：使用Markdown编写内容，无需深入学习HTML/CSS
- **主题支持**：有丰富的免费主题可供选择
- **插件系统**：通过插件扩展功能
- **自动构建**：GitHub Pages会自动构建Jekyll站点
- **博客功能**：内置博客支持，包括分类、标签、分页等

### 安装Jekyll（可选）

如果你想在本地预览Jekyll站点，可以安装Jekyll：

#### Windows安装

1. 安装Ruby和DevKit：访问[RubyInstaller](https://rubyinstaller.org/downloads/)下载并安装
2. 打开命令提示符，安装Jekyll和bundler：
   ```bash
gem install jekyll bundler
   ```

#### macOS安装

1. 安装Homebrew（如果尚未安装）：
   ```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. 安装Ruby：
   ```bash
brew install ruby
   ```
3. 安装Jekyll和bundler：
   ```bash
gem install jekyll bundler
   ```

#### Linux安装

以Ubuntu为例：

1. 安装Ruby和其他依赖：
   ```bash
sudo apt-get update
sudo apt-get install ruby-full build-essential zlib1g-dev
   ```
2. 配置gem安装路径：
   ```bash
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
   ```
3. 安装Jekyll和bundler：
   ```bash
gem install jekyll bundler
   ```

### 使用Jekyll创建站点

1. 在本地创建一个新的Jekyll站点：
   ```bash
   # 替换my-site为你的站点名称
   jekyll new my-site
   cd my-site
   ```

2. 本地预览站点：
   ```bash
bundle exec jekyll serve
   ```
   然后访问`http://localhost:4000`查看站点

3. 推送到GitHub：
   ```bash
   # 如果是用户站点或组织站点，确保仓库名称为<username>.github.io
   git remote add origin https://github.com/<username>/<username>.github.io.git
git add .
git commit -m "Initial Jekyll site"
git push -u origin main
   ```

### 自定义Jekyll站点

#### 配置_config.yml

`_config.yml`是Jekyll的主要配置文件，可以设置站点的基本信息：

```yaml
title: My Awesome Site
eemail: your-email@example.com
description: >- # this means to ignore newlines until "baseurl:"  Write an awesome description for your new site here. You can edit this  line in _config.yml. It will appear in your document head meta (for  Google search results) and in your feed.xml site description.baseurl: "" # the subpath of your site, e.g. /blogurl: "" # the base hostname & protocol for your site, e.g. http://example.com
twitter_username: jekyllrb
github_username:  jekyll

# Build settings
theme: minima
plugins:  - jekyll-feed
```

#### 选择主题

GitHub Pages支持多种官方Jekyll主题，你可以在`_config.yml`中更改主题：

```yaml
theme: minima # 使用minima主题
# 或者使用其他支持的主题，如：
# theme: jekyll-theme-hacker
# theme: jekyll-theme-leap-day
# theme: jekyll-theme-merlot
# theme: jekyll-theme-midnight
# theme: jekyll-theme-minimal
# theme: jekyll-theme-modernist
# theme: jekyll-theme-primer
# theme: jekyll-theme-slate
# theme: jekyll-theme-tactile
# theme: jekyll-theme-time-machine
```

#### 创建内容

Jekyll使用Markdown文件创建内容：

1. **创建博客文章**：在`_posts`目录下创建文件，命名格式为`YYYY-MM-DD-title.md`
   ```markdown
---
layout: post
title: "Welcome to Jekyll!"
date: 2023-01-01 10:00:00 +0800
categories: jekyll update
tags: [jekyll, tutorial]
---

You’ll find this post in your `_posts` directory. Go ahead and edit it and re-build the site to see your changes. You can rebuild the site in many different ways, but the most common way is to run `jekyll serve`, which launches a web server and auto-regenerates your site when a file is updated.
   ```

2. **创建页面**：在根目录下创建Markdown文件，如`about.md`
   ```markdown
---
layout: page
title: About
permalink: /about/
---

This is the base Jekyll theme. You can find out more info about customizing your Jekyll theme, as well as basic Jekyll usage documentation at [jekyllrb.com](https://jekyllrb.com/)
   ```

## 使用Hugo生成静态网站

Hugo是另一个流行的静态站点生成器，它比Jekyll更快，也支持在GitHub Pages上部署。

### Hugo的优势

- **速度快**：Hugo的构建速度非常快，适合大型站点
- **灵活性高**：支持多种内容类型和布局
- **主题丰富**：有大量高质量的主题可供选择
- **多语言支持**：内置多语言支持
- **模块化设计**：通过模块扩展功能

### 安装Hugo

#### Windows安装

1. 访问[Hugo releases](https://github.com/gohugoio/hugo/releases)页面，下载最新的Windows版本
2. 解压文件，将`hugo.exe`添加到系统路径中
3. 打开命令提示符，验证安装：
   ```bash
hugo version
   ```

#### macOS安装

使用Homebrew安装：
```bash
brew install hugo
```

#### Linux安装

以Ubuntu为例：
```bash
sudo apt-get update
sudo apt-get install hugo
```

### 使用Hugo创建站点

1. 创建一个新的Hugo站点：
   ```bash
   # 替换my-hugo-site为你的站点名称
   hugo new site my-hugo-site
   cd my-hugo-site
   ```

2. 添加一个主题：
   ```bash
   # 以ananke主题为例
   git init
git submodule add https://github.com/theNewDynamic/gohugo-theme-ananke.git themes/ananke
   ```

3. 配置主题：在`config.toml`中添加主题配置
   ```toml
baseURL = 'http://example.org/'
languageCode = 'en-us'
title = 'My New Hugo Site'
theme = 'ananke'
   ```

4. 创建第一篇文章：
   ```bash
hugo new posts/my-first-post.md
   ```

5. 编辑文章内容，将`draft: true`改为`draft: false`，然后保存

6. 本地预览站点：
   ```bash
hugo server -D
   ```
   然后访问`http://localhost:1313`查看站点

7. 生成静态文件：
   ```bash
hugo
   ```
   生成的文件会保存在`public`目录中

8. 部署到GitHub Pages：
   ```bash
   # 创建一个新的仓库，或者使用现有的仓库
   cd public
git init
git add .
git commit -m "Deploy Hugo site to GitHub Pages"
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
   ```

## 自定义域名设置

GitHub Pages支持使用自定义域名，让你的站点看起来更专业。

### 购买域名

首先，你需要购买一个域名。你可以在以下平台购买域名：

- [阿里云](https://wanwang.aliyun.com/)
- [腾讯云](https://dnspod.cloud.tencent.com/)
- [GoDaddy](https://www.godaddy.com/)
- [Namecheap](https://www.namecheap.com/)
- 以及其他域名注册商

### 配置DNS记录

购买域名后，需要配置DNS记录：

1. 登录你的域名注册商的控制面板
2. 找到DNS管理或DNS设置
3. 添加以下记录：
   - **A记录**：指向GitHub Pages的IP地址（`185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`）
   - **CNAME记录**：如果使用项目站点，可以将子域名指向`<username>.github.io`

### 在GitHub上配置自定义域名

1. 进入你的GitHub仓库页面
2. 点击"Settings"选项卡
3. 在左侧菜单中点击"Pages"
4. 在"Custom domain"部分，输入你的自定义域名
5. 点击"Save"按钮
6. GitHub会自动为你的域名创建一个`CNAME`文件

### 启用HTTPS

1. 在GitHub Pages设置页面，确保"Enforce HTTPS"选项被勾选
2. 等待几分钟，GitHub会为你的自定义域名配置HTTPS

## 持续部署配置

为了简化部署过程，你可以配置持续部署，使GitHub在你推送更改时自动构建和部署站点。

### 使用GitHub Actions自动部署

GitHub Actions是GitHub提供的持续集成/持续部署服务，可以自动构建和部署你的站点。

1. 在你的仓库中创建`.github/workflows`目录
2. 在该目录下创建一个新的YAML文件，如`deploy.yml`
3. 添加以下内容：

```yaml
name: Deploy GitHub Pages

on:  push:    branches: [ main ]  # 当推送到main分支时触发

jobs:  build-and-deploy:    runs-on: ubuntu-latest    steps:      - name: Checkout        uses: actions/checkout@v3        with:          submodules: true  # 如果你使用了子模块          fetch-depth: 0  # 拉取所有历史记录

      - name: Setup Hugo        uses: peaceiris/actions-hugo@v2        with:          hugo-version: 'latest'          extended: true

      - name: Build        run: hugo --minify

      - name: Deploy        uses: peaceiris/actions-gh-pages@v3        with:          github_token: ${{ secrets.GITHUB_TOKEN }}          publish_dir: ./public          publish_branch: gh-pages  # 部署到gh-pages分支
```

4. 保存文件并推送到GitHub
5. 在仓库的"Settings" > "Pages"中，将源分支设置为`gh-pages`

这样，每当你推送到main分支时，GitHub Actions就会自动构建你的站点并部署到GitHub Pages。

## 实战练习任务

1. **创建用户站点**：创建一个名为`<username>.github.io`的仓库，并部署一个简单的静态网站

2. **使用Jekyll创建博客**：
   - 安装Jekyll
   - 创建一个Jekyll站点
   - 自定义站点配置
   - 写几篇博客文章
   - 部署到GitHub Pages

3. **使用Hugo创建站点**：
   - 安装Hugo
   - 创建一个Hugo站点
   - 添加一个主题
   - 创建内容
   - 部署到GitHub Pages

4. **配置自定义域名**：
   - 购买一个域名（如果没有）
   - 配置DNS记录
   - 在GitHub上设置自定义域名
   - 启用HTTPS

5. **设置持续部署**：
   - 配置GitHub Actions自动构建和部署你的站点
   - 测试持续部署流程

## GitHub Pages最佳实践

1. **使用主题**：利用现有的Jekyll或Hugo主题，快速创建美观的站点
2. **定期更新**：定期更新你的站点内容，保持活跃
3. **使用Markdown**：使用Markdown编写内容，提高效率
4. **优化加载速度**：压缩图片和CSS/JS文件，提高站点加载速度
5. **备份内容**：确保你的内容有备份，避免丢失
6. **使用版本控制**：通过Git管理你的站点源码，便于追踪更改
7. **添加CNAME文件**：确保CNAME文件存在，避免自定义域名失效
8. **启用HTTPS**：确保启用HTTPS，提高站点安全性

通过本章节的学习和练习，你已经掌握了如何使用GitHub Pages创建和部署静态网站。接下来，我们将在[04-自动化与CI-CD](04-自动化与CI-CD.md)中学习如何使用GitHub Actions实现自动化测试和部署。