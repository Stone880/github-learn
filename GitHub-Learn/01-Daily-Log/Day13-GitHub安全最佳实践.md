# Day13-GitHub安全最佳实践

## 任务清单
- [ ] ①了解GitHub安全扫描功能
- [ ] ②学习保护敏感信息的方法
- [ ] ③掌握安全漏洞响应流程

## 学习内容

### 1. GitHub安全扫描功能

#### 代码安全扫描
GitHub提供了自动化的安全扫描功能，可以检测代码中的安全漏洞：

- **代码扫描（Code scanning）**：使用静态应用程序安全测试（SAST）工具检测代码中的安全问题
- **依赖项审查（Dependency review）**：分析项目依赖，识别已知的安全漏洞
- **秘密扫描（Secret scanning）**：检测代码中意外提交的密钥和凭证

#### 启用代码扫描
1. 导航到仓库的「Settings」→「Code security and analysis」
2. 在「Code scanning」部分，点击「Set up code scanning」
3. 选择扫描工具（如CodeQL）
4. 配置扫描工作流
5. 提交配置文件以启动首次扫描

#### 使用CodeQL进行代码分析
CodeQL是GitHub的高级代码分析引擎：

- 支持多种编程语言
- 可以识别各种安全漏洞
- 提供详细的问题描述和修复建议

配置CodeQL工作流示例：
```yaml
name: "CodeQL"

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '30 1 * * 0'

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      actions: read

    strategy:
      fail-fast: false
      matrix:
        language: [ 'javascript' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v2

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
```

### 2. 保护敏感信息的方法

#### 敏感信息的类型
在代码和仓库中应该特别保护的敏感信息包括：

- API密钥和访问令牌
- 数据库凭证
- 密码和加密密钥
- 个人身份信息（PII）
- 支付卡信息（PCI数据）
- 内部网络配置

#### 使用GitHub Secrets存储敏感信息
GitHub Secrets提供了安全存储敏感信息的机制：

1. 导航到仓库的「Settings」→「Secrets and variables」→「Actions」
2. 点击「New repository secret」
3. 输入密钥名称和值
4. 在GitHub Actions工作流中使用 `${{ secrets.SECRET_NAME }}` 引用

#### 使用环境变量替代硬编码
- 在开发环境中使用 `.env` 文件存储配置（确保 `.env` 已添加到 `.gitignore`）
- 在生产环境中使用环境变量或密钥管理服务
- 为不同环境（开发、测试、生产）使用不同的配置

#### 配置.gitignore文件
确保敏感文件不会被意外提交到仓库：

```
# 环境变量文件
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# 日志文件
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

# 依赖目录
node_modules

# 构建输出
dist
build

# IDE文件
.vscode/
.idea/
*.swp
*.swo

# 操作系统文件
.DS_Store
Thumbs.db
```

#### 使用GitHub高级安全功能
- **Secret scanning alerts**：当检测到密钥时发送警报
- **Private vulnerability reporting**：允许安全研究人员私下报告漏洞
- **Security policy**：在仓库中设置安全漏洞披露政策

### 3. 安全漏洞响应流程

#### 创建安全策略
1. 导航到仓库的「Settings」→「Code security and analysis」
2. 在「Security policy」部分，点击「Set up a security policy」
3. 填写安全政策模板或自定义内容

安全策略应包含：
- 项目安全范围
- 如何报告漏洞
- 漏洞处理时间线
- 修复发布流程
- 漏洞披露政策

#### 接收和审查漏洞报告
1. 当收到漏洞报告时，立即确认收到
2. 评估漏洞的严重性和影响范围
3. 确定是否需要临时缓解措施
4. 制定修复计划和时间表

#### 修复和发布安全更新
1. 在私有分支上开发修复
2. 彻底测试修复，确保不会引入新问题
3. 准备发布说明，包括漏洞详情（适当情况下）
4. 发布修复版本
5. 通知受影响的用户

#### 披露安全漏洞
遵循透明但谨慎的披露原则：
1. 先向项目维护者报告
2. 给予合理的修复时间（通常90天）
3. 修复发布后再公开披露
4. 在公开披露中包含：
   - 漏洞描述
   - 影响范围
   - 如何修复
   - 修复版本信息
   - （可选）致谢安全研究人员

## 实践练习
1. 为仓库配置代码扫描和依赖项审查
2. 创建并正确使用GitHub Secrets
3. 完善.gitignore文件，确保敏感信息不会被提交
4. 制定安全政策文档
5. 模拟安全漏洞响应流程

## 问题记录
- 问题描述 :: 解决方法
- [ ] 配置安全扫描时遇到的问题
- [ ] 保护敏感信息时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将进行GitHub学习总结，回顾过去13天的学习内容，整理GitHub知识体系，并规划未来的学习方向。