# Day11-GitHub高级功能

## 任务清单
- [ ] ①学习GitHub Actions自动化工作流
- [ ] ②了解Protected Branches和Branch Protection Rules
- [ ] ③掌握GitHub Secrets和环境变量

## 学习内容

### 1. GitHub Actions自动化工作流

#### 什么是GitHub Actions？
GitHub Actions是GitHub提供的持续集成和持续部署（CI/CD）平台，可以自动化构建、测试和部署过程。

#### GitHub Actions的核心概念
- **工作流（Workflow）**：自动化的过程，由一个或多个作业组成
- **作业（Job）**：工作流中的一组步骤，在同一运行器上执行
- **步骤（Step）**：作业中的单个任务，可以是动作或shell命令
- **动作（Action）**：可重用的任务单元，简化工作流配置
- **运行器（Runner）**：执行工作流的服务器

#### 创建第一个工作流
1. 在仓库中创建 `.github/workflows` 目录
2. 创建YAML格式的工作流文件（如 `ci.yml`）

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '16'
    - name: Install dependencies
      run: npm ci
    - name: Run tests
      run: npm test
```

#### 常用工作流类型
- **CI工作流**：自动构建和测试代码
- **CD工作流**：自动部署应用程序
- **代码质量检查**：运行linting和代码分析
- **发布工作流**：自动创建和发布版本
- **计划任务**：定期运行维护任务

#### 使用市场上的动作
GitHub Marketplace提供了大量预构建的动作，可以在工作流中直接使用：

```yaml
steps:
  - uses: actions/checkout@v3
  - uses: actions/setup-node@v3
  - uses: actions/cache@v3
    with:
      path: ~/.npm
      key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### 2. Protected Branches和Branch Protection Rules

#### 什么是Protected Branches？
Protected Branches（受保护分支）功能允许您设置规则，防止重要分支（如 `main`）被意外删除或直接提交。

#### 设置分支保护规则
1. 导航到仓库的Settings页面
2. 在左侧菜单中点击「Branches」
3. 在「Branch protection rules」部分，点击「Add rule」
4. 配置保护规则：
   - 选择要保护的分支名称模式（如 `main` 或 `release/*`）
   - 启用「Require a pull request before merging」
   - 启用「Require approvals」
   - 启用「Require status checks to pass before merging」
   - 启用「Include administrators」

#### 常用的分支保护规则
- **Require pull request reviews before merging**：要求代码审查
- **Require status checks to pass before merging**：要求CI检查通过
- **Require branches to be up to date before merging**：要求分支是最新的
- **Restrict who can push to matching branches**：限制可以直接推送到分支的人员
- **Restrict who can delete matching branches**：限制可以删除分支的人员

### 3. GitHub Secrets和环境变量

#### 什么是GitHub Secrets？
GitHub Secrets是安全存储敏感信息（如API密钥、访问令牌等）的机制，这些信息可以在GitHub Actions工作流中使用，但不会显示在日志中。

#### 创建和使用Secrets
1. 导航到仓库的Settings页面
2. 在左侧菜单中点击「Secrets and variables」→「Actions」
3. 点击「New repository secret」
4. 输入密钥名称和值，然后点击「Add secret」

在工作流中使用secrets：

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to production
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: ./deploy.sh
```

#### 使用环境变量
GitHub Actions支持两种环境变量：

- **Repository Variables**：可在所有工作流中使用的非敏感变量
- **Environment Variables**：特定于环境的变量（如开发、测试、生产）

设置Repository Variables：
1. 导航到仓库的Settings页面
2. 在左侧菜单中点击「Secrets and variables」→「Actions」
3. 切换到「Variables」选项卡
4. 点击「New repository variable」

使用环境变量：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build application
        env:
          NODE_ENV: ${{ vars.NODE_ENV }}
        run: npm run build
```

#### 环境特定的Secrets和Variables
GitHub允许为不同环境（如开发、测试、生产）设置特定的secrets和variables：

1. 导航到仓库的Settings页面
2. 在左侧菜单中点击「Environments」
3. 创建或选择一个环境
4. 设置环境特定的secrets和variables
5. 配置部署保护规则（如必要的审查者）

在工作流中使用环境：

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to production
        run: ./deploy.sh
```

## 实践练习
1. 创建一个GitHub Actions工作流来自动测试代码
2. 为仓库的main分支设置分支保护规则
3. 创建和使用GitHub Secrets
4. 尝试使用环境特定的配置

## 问题记录
- 问题描述 :: 解决方法
- [ ] GitHub Actions配置时遇到的问题
- [ ] 分支保护设置时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将学习GitHub项目管理高级用法，了解如何更好地使用GitHub管理项目、组织工作和跟踪进度。