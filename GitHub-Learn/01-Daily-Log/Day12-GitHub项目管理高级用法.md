# Day12-GitHub项目管理高级用法

## 任务清单
- [ ] ①深入学习GitHub Projects项目看板
- [ ] ②学习GitHub Discussions讨论功能
- [ ] ③掌握GitHub团队和组织管理

## 学习内容

### 1. 深入学习GitHub Projects项目看板

#### GitHub Projects的类型
- **Projects (classic)**：传统的看板视图
- **Projects (beta)**：增强版，支持更丰富的视图和自动化

#### 创建和自定义Projects
1. 导航到仓库或组织页面
2. 点击「Projects」选项卡
3. 点击「New project」
4. 选择项目模板或从头开始
5. 配置项目名称和描述

#### 项目视图类型
- **Board视图**：看板视图，按状态分组任务
- **Table视图**：表格视图，提供更详细的任务信息
- **Roadmap视图**：路线图视图，可视化项目时间线
- **Calendar视图**：日历视图，按日期查看任务

#### 使用自定义字段
1. 点击项目右上角的「+」图标
2. 选择「Add a custom field」
3. 设置字段名称和类型（文本、数字、日期、单选、多选等）
4. 为任务添加自定义字段值

#### 项目自动化
GitHub Projects支持自动化工作流，例如：
- 当Issue被关闭时，自动将其状态改为「Done」
- 当PR被合并时，自动更新关联任务
- 当任务被添加到项目时，自动设置默认值

配置自动化：
1. 点击项目右上角的「...」图标
2. 选择「Workflow」
3. 启用或禁用所需的自动化规则

#### 项目集成
- **GitHub Actions集成**：通过Actions自动更新项目
- **Issues和Pull Requests集成**：直接从Issue或PR添加到项目
- **第三方应用集成**：通过GitHub Apps集成其他工具

### 2. 学习GitHub Discussions讨论功能

#### 什么是GitHub Discussions？
GitHub Discussions是一个协作功能，允许用户在仓库内进行开放式讨论，而不需要创建Issue或PR。

#### 启用Discussions
1. 导航到仓库的Settings页面
2. 在「Features」部分，找到「Discussions」
3. 点击「Set up discussions」
4. 配置初始讨论分类和欢迎消息

#### Discussions的组成部分
- **分类（Categories）**：组织讨论的主题分类
- **主题（Topics）**：带有主题标签的讨论
- **投票（Polls）**：允许社区进行投票的特殊讨论类型

#### 创建和管理讨论
1. 导航到仓库的「Discussions」选项卡
2. 点击「New discussion」
3. 选择讨论分类
4. 输入标题和内容
5. 可选：添加标签或创建投票

#### 讨论最佳实践
- 使用清晰的标题和分类
- 提供足够的上下文和详细信息
- 尊重社区规范和行为准则
- 定期监控和回应讨论
- 标记有用的回应为「回答」

### 3. 掌握GitHub团队和组织管理

#### GitHub组织结构
- **组织（Organization）**：代表公司或团队的账户
- **团队（Team）**：组织内的分组，可以管理多个仓库的访问权限
- **成员（Member）**：组织内的用户

#### 创建和管理组织
1. 访问GitHub主页右上角的「+」图标
2. 选择「New organization」
3. 填写组织信息并邀请成员

#### 管理团队和权限
1. 导航到组织的页面
2. 点击「Teams」选项卡
3. 点击「New team」创建新团队
4. 配置团队名称、描述和父团队（如果有）
5. 添加团队成员
6. 授予团队对特定仓库的访问权限

#### 权限级别
- **Read**：只读访问，可以克隆和查看仓库
- **Triage**：可以管理Issues和Pull Requests
- **Write**：可以推送代码和管理Issues/Pull Requests
- **Maintain**：可以管理仓库设置（不包括敏感设置）
- **Admin**：完全访问权限，可以管理所有仓库设置

#### 管理仓库成员
除了团队权限外，也可以为单个成员授予特定仓库的权限：
1. 导航到仓库的「Settings」→「Collaborators and teams」
2. 点击「Add people」
3. 输入GitHub用户名并选择适当的权限级别

#### 安全管理
- **Two-factor authentication (2FA)**：可以要求组织成员启用2FA
- **Security overview**：查看组织的安全状态
- **Secret scanning**：检测仓库中的密钥和令牌
- **Code security alerts**：接收关于代码中安全漏洞的通知

## 实践练习
1. 创建一个GitHub Project来管理一个小型项目
2. 配置自定义字段和自动化工作流
3. 启用并使用GitHub Discussions功能
4. 练习组织和团队管理（如果有权限）

## 问题记录
- 问题描述 :: 解决方法
- [ ] 项目看板使用时遇到的问题
- [ ] 团队管理时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将学习GitHub安全最佳实践，了解如何在GitHub上保护代码和敏感信息，以及如何响应安全漏洞。