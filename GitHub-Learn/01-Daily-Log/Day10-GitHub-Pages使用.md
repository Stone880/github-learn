# Day10-GitHub Pages使用

## 任务清单
- [ ] ①了解GitHub Pages的基本概念
- [ ] ②学习如何配置GitHub Pages
- [ ] ③使用GitHub Pages部署静态网站

## 学习内容

### 1. GitHub Pages的基本概念

#### 什么是GitHub Pages？
GitHub Pages是GitHub提供的静态网站托管服务，允许用户直接从GitHub仓库托管个人、组织或项目的静态网站。

#### GitHub Pages的类型
- **个人/组织页面**：与用户或组织账号关联，使用格式 `username.github.io` 或 `organization.github.io`
- **项目页面**：与特定GitHub仓库关联，使用格式 `username.github.io/repository-name`

#### GitHub Pages的特点
- 免费托管静态网站
- 支持自定义域名
- 自动从仓库内容构建和发布
- 支持HTTPS
- 支持Jekyll（GitHub的静态站点生成器）

### 2. 配置GitHub Pages

#### 创建个人/组织页面
1. 创建一个名为 `username.github.io`（或 `organization.github.io`）的仓库
2. 将静态网站文件推送到该仓库的 `main` 分支
3. GitHub会自动部署网站到 `https://username.github.io`

#### 为项目配置GitHub Pages
1. 导航到仓库的Settings页面
2. 在左侧菜单中点击「Pages」
3. 在「Source」部分，选择要从中发布的分支（通常是 `main` 或 `gh-pages`）
4. 选择要发布的文件夹（通常是 `/(root)` 或 `/docs`）
5. 点击「Save」保存设置
6. GitHub会自动构建和部署网站

#### 配置自定义域名
1. 获取域名并设置DNS记录
2. 在GitHub Pages设置中添加自定义域名
3. 启用HTTPS（GitHub提供免费的SSL证书）

##### DNS记录设置
- **A记录**：指向GitHub的IP地址
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
- **CNAME记录**（对于子域名）：指向 `username.github.io`

### 3. 使用GitHub Pages部署静态网站

#### 部署简单HTML页面
1. 创建一个新仓库或使用现有仓库
2. 添加HTML、CSS和JavaScript文件
3. 配置GitHub Pages从适当的分支和文件夹发布

#### 使用Jekyll发布静态博客
GitHub Pages原生支持Jekyll，可以轻松创建和部署博客：

```bash
# 安装Jekyll（需要Ruby环境）
gem install bundler jekyll

# 创建新的Jekyll站点
jekyll new my-blog
cd my-blog

# 本地预览
bundle exec jekyll serve

# 将生成的_site目录内容推送到GitHub仓库
```

#### 使用静态站点生成器
GitHub Pages支持多种静态站点生成器：

- **Jekyll**（GitHub官方支持）
- **Hugo**（高性能Go语言编写）
- **Gatsby**（基于React）
- **Next.js**（支持静态导出）
- **VuePress**（基于Vue.js）

#### 使用GitHub Actions自动化部署
对于不直接支持的生成器，可以使用GitHub Actions自动化构建和部署过程：

1. 创建GitHub Actions工作流文件（`.github/workflows/deploy.yml`）
2. 配置工作流在代码推送时构建静态网站
3. 将构建产物部署到GitHub Pages

```yaml
# 简单的GitHub Actions部署示例
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      - name: Install dependencies
        run: npm install
      - name: Build
        run: npm run build
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## 实践练习
1. 创建一个简单的HTML页面并部署到GitHub Pages
2. 配置自定义域名（如果有域名的话）
3. 尝试使用静态站点生成器部署博客
4. 使用GitHub Actions实现自动部署

## 问题记录
- 问题描述 :: 解决方法
- [ ] 部署时遇到的问题
- [ ] 自定义域名配置时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将学习GitHub高级功能，包括GitHub Actions、Protected Branches等高级特性，帮助你更好地利用GitHub进行开发和协作。