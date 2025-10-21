# Day07-GitHub项目管理功能

## 任务清单
- [ ] ①了解GitHub Projects看板
- [ ] ②学习使用Milestones管理里程碑
- [ ] ③配置自动化工作流

## 学习内容

### 1. GitHub Projects看板

#### 什么是Projects看板？
GitHub Projects是一个看板工具，允许你使用卡片来组织和跟踪工作，可以拖拽卡片在不同的状态列之间移动。

#### 创建Projects看板
1. 打开GitHub仓库页面
2. 点击顶部导航栏中的「Projects」标签
3. 点击绿色的「New project」按钮
4. 选择看板模板或从头开始
5. 填写项目名称和描述
6. 点击「Create」按钮

#### 自定义看板列
默认情况下，看板包含以下列：
- To do（待办）
- In progress（进行中）
- Done（已完成）

你可以根据需要：
- 添加新列
- 删除现有列
- 重命名列
- 调整列的顺序

#### 添加卡片到看板
1. 点击列中的「+ Add cards」按钮
2. 可以添加以下类型的卡片：
   - 现有Issue或Pull Request
   - 注释卡片（可以包含文本、清单等）
3. 填写卡片内容并添加

#### 卡片操作
- 拖拽卡片在列之间移动
- 点击卡片展开详情
- 在卡片中添加注释、任务清单
- 设置截止日期、指派人员

### 2. 使用Milestones管理里程碑

#### 什么是Milestones？
Milestones（里程碑）是用于将相关Issues和Pull Requests分组的功能，可以设置截止日期和进度跟踪。

#### 创建Milestone
1. 打开GitHub仓库页面
2. 点击「Issues」标签
3. 点击右侧的「Milestones」
4. 点击「New milestone」按钮
5. 填写标题、描述和截止日期
6. 点击「Create milestone」按钮

#### 为Issues和PR关联Milestone
1. 打开Issue或PR页面
2. 在右侧边栏中找到「Milestone」部分
3. 选择要关联的Milestone

#### 查看Milestone进度
Milestone页面会显示：
- 已完成的Issues和PR数量
- 总Issues和PR数量
- 完成百分比
- 截止日期
- 剩余天数

### 3. 配置自动化工作流

#### GitHub Actions简介
GitHub Actions是GitHub的CI/CD（持续集成/持续部署）服务，可以自动化构建、测试和部署流程。

#### 创建基本工作流
1. 打开GitHub仓库页面
2. 点击「Actions」标签
3. 浏览推荐的工作流模板或点击「set up a workflow yourself」创建自定义工作流
4. 编辑YAML配置文件，定义工作流
5. 提交配置文件到仓库

#### 基本工作流配置示例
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
    - uses: actions/checkout@v2
    - name: Run a one-line script
      run: echo Hello, world!
    - name: Run a multi-line script
      run: |
        echo Add other actions to build,
        echo test, and deploy your project.
```

#### 常见自动化场景
- 代码测试：每次提交时自动运行测试
- 代码检查：自动检查代码风格和质量
- 自动部署：合并PR后自动部署到服务器
- 发布管理：自动创建发布版本和标签

## 实践练习
1. 在测试仓库中创建一个Projects看板
2. 添加一些Issue卡片并移动它们的状态
3. 创建一个Milestone并关联几个Issues
4. 尝试创建一个简单的GitHub Actions工作流

## 问题记录
- 问题描述 :: 解决方法
- [ ] 使用Projects看板时遇到的问题
- [ ] 配置自动化工作流时遇到的问题

## 学习收获
> 完成今天的学习后，在这里记录你的学习收获和体会。

## 下一步学习
明天我们将学习Git的高级命令，包括变基、交互式变基、标签管理等，进一步提升你对Git的掌握。