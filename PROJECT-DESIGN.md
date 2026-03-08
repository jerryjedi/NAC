# 国信数算控制台原型 - 项目设计文档

## 1. 项目结构

```
coreshub-prototype/
├── index.html              # 模型训练控制台总览页（主页面）
├── login.html              # 登录页面
├── market.html             # 算力市场页面
├── maas.html               # 大模型服务页面
├── styles.css              # 总览页样式（主样式库）
├── login-styles.css        # 登录页样式
├── market-styles.css       # 算力市场样式
├── maas-styles.css         # 大模型服务样式
├── CLAUDE.md               # 项目说明文档
└── PROJECT-DESIGN.md       # 本设计文档
```

## 2. 设计系统

### 2.1 颜色规范

| 名称 | 变量名 | 色值 | 用途 |
|------|--------|------|------|
| 主色 | `--primary-color` | #1890ff | 按钮、链接、高亮 |
| 主色悬停 | `--primary-hover` | #40a9ff | 按钮悬停状态 |
| 成功色 | `--success-color` | #52c41a | 成功状态、运行中标识 |
| 警告色 | `--warning-color` | #faad14 | 警告提示 |
| 错误色 | `--error-color` | #ff4d4f | 错误提示、HOT标签 |
| 文字主色 | `--text-primary` | #262626 | 标题、重要文字 |
| 文字次要 | `--text-secondary` | #595959 | 正文、描述 |
| 文字辅助 | `--text-muted` | #8c8c8c | 占位符、禁用文字 |
| 边框色 | `--border-color` | #e8e8e8 | 分割线、边框 |
| 背景主色 | `--bg-primary` | #f0f2f5 | 页面背景 |
| 背景白色 | `--bg-white` | #ffffff | 卡片、内容区背景 |
| 顶部导航渐变 | - | #001529 → #002140 | 顶部导航栏 |

### 2.2 布局规范

| 元素 | 尺寸 | 说明 |
|------|------|------|
| 顶部导航栏高度 | 56px | 固定定位 |
| 左侧边栏宽度 | 220px | 固定定位 |
| 右侧边栏宽度 | 320px | 固定定位（≥1400px显示） |
| 内容区域最大宽度 | 1400px | 响应式断点 |
| 卡片圆角 | 8px | 所有卡片统一 |
| 按钮圆角 | 4px | 按钮统一 |
| 标准间距 | 24px | 模块之间 |
| 紧凑间距 | 16px | 组件内部 |
| 元素间距 | 8px | 行内元素之间 |

### 2.3 响应式断点

| 断点 | 宽度 | 行为 |
|------|------|------|
| 大屏 | >1400px | 三栏布局（左中右） |
| 中屏 | 1024px-1400px | 隐藏右侧边栏 |
| 小屏 | <1024px | 隐藏左侧边栏，导航折叠 |

### 2.4 字体规范

```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
             'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
```

| 层级 | 字号 | 字重 | 用途 |
|------|------|------|------|
| 页面标题 | 18px | 600 | 顶部导航栏标题 |
| 区块标题 | 16px | 600 | 卡片标题、侧边栏标题 |
| 正文 | 14px | 400 | 普通文本 |
| 小字 | 13px | 400 | 辅助信息 |
| 标签 | 12px | 400 | 标签文字 |
| 微字 | 10px | 600 | HOT标签等 |

## 3. 组件库

### 3.1 顶部导航栏 (`.top-header`)

**结构：**
- 左侧：Logo + 主导航 + 区域选择器
- 右侧：文档/费用/工单链接 + 通知图标 + 用户菜单

**交互：**
- 导航项悬停：背景 rgba(255,255,255,0.1)
- 当前页面：`.active` 类
- HOT标签：红色背景，右上角定位

### 3.2 左侧边栏 (`.sidebar`)

**结构：**
- 区块标题 (`.section-title`)
- 区块标签 (`.section-label`)
- 菜单项 (`.menu-item`)

**交互：**
- 悬停：左侧蓝色边框 + 浅蓝背景
- 当前：蓝色文字 + 左侧蓝色边框

### 3.3 卡片组件 (`.dashboard-card`)

**变体：**
- 统计卡片：带多个统计项
- 简单卡片：单统计值
- 资源卡片：资源组信息

### 3.4 按钮组件

| 类名 | 样式 | 用途 |
|------|------|------|
| `.btn-login` | 蓝色填充，全宽 | 登录按钮 |
| `.btn-recharge` | 蓝色填充，全宽 | 充值按钮 |
| `.btn-create` | 蓝色填充 | 创建实例按钮 |
| `.btn-api` | 蓝色边框 | API密钥管理 |
| `.btn-guide` | 灰色边框 | 使用指南 |
| `.btn-next` | 蓝色填充 | 引导下一步 |

### 3.5 标签组件 (`.tag`)

| 变体 | 样式 | 用途 |
|------|------|------|
| `.capability` | 蓝色边框 | 模型能力标签 |
| `.context` | 绿色边框 | 上下文长度 |
| `.new` | 红色背景 | 上新标识 |
| `.upgrade` | 橙色背景 | 升级版标识 |
| `.params` | 灰色背景 | 参数量 |

### 3.6 表单组件

- 输入框：1px边框，圆角4px，聚焦时蓝色边框
- 单选按钮：自定义样式，选中时蓝色背景
- 复选框：标签式，选中时蓝色填充

### 3.7 悬浮工具栏 (`.floating-toolbar`)

- 位置：右侧固定，垂直居中
- 样式：白色背景，左侧圆角，阴影
- 图标 + 文字垂直排列

## 4. 功能模块与菜单结构（基于用户Console文档）

根据《用户Console.docx》定义，控制台包含5个核心功能模块：

### 4.1 功能模块概览

| 模块 | 菜单项 | 页面文件 |
|------|--------|----------|
| **算力资源管理** | 算力申请 | compute-apply.html |
| | 我的资源 | compute-resources.html |
| | 任务队列 | compute-tasks.html |
| **私有模型训练** | 训练任务 | training-jobs.html |
| | 训练配置 | training-configs.html |
| | 训练监控 | training-monitor.html |
| | 训练结果 | training-results.html |
| **模型仓库管理** | 模型仓库 | model-repository.html |
| | 版本管理 | model-versions.html |
| | 数据集管理 | model-datasets.html |
| **模型推理服务** | 推理服务 | inference-services.html |
| | API管理 | inference-api.html |
| | 服务监控 | inference-monitor.html |
| **团队协作与权限** | 团队成员 | team-members.html |
| | 角色权限 | team-roles.html |
| | 项目管理 | team-projects.html |

### 4.2 登录页 (login.html)

**布局：** 居中卡片，左右分栏（表单+二维码）

**功能模块：**
1. 顶部栏：Logo + 语言切换
2. 登录表单：
   - 密码/短信登录切换标签
   - 手机号/邮箱输入框
   - 密码输入框
   - 登录按钮
   - 注册/忘记密码链接
3. 右侧：微信扫码登录区域
4. 底部：其他账号登录（青云）

**技术要点：**
- Tab切换JavaScript
- 表单验证（可扩展）

### 4.3 控制台总览 (index.html)

**布局：** 三栏布局（左导航 + 中内容 + 右信息）

**更新后的左侧菜单：**
- AI开发平台
  - 总览
- 算力资源管理
  - 算力申请 ⭐
  - 我的资源
  - 任务队列
- 私有模型训练
  - 训练任务
  - 训练配置
  - 训练监控
  - 训练结果
- 模型仓库管理
  - 模型仓库
  - 版本管理
  - 数据集管理
- 模型推理服务
  - 推理服务
  - API管理
  - 服务监控
- 团队协作与权限
  - 团队成员
  - 角色权限
  - 项目管理

### 4.4 算力申请页面 (compute-apply.html) ⭐ 核心页面

**布局：** 单栏布局 + 步骤指示器

**功能模块（基于文档定义）：**

#### 步骤1：基础配置
1. **基础模型选择**
   - 公共模型/私有模型切换标签
   - 模型卡片网格（Qwen、GLM、Llama等）
   - 模型信息展示（参数规模、提供商）

2. **数据集配置**
   - 拖拽上传区域
   - 已上传数据集列表
   - Token数量估算

3. **算力偏好**
   - 效率优先：低负载高性能节点，价格标准，即时启动
   - 成本优先：闲置资源池，价格优惠30%，可能排队

#### 步骤2：训练策略
1. **训练方法**
   - LoRA（推荐）：低秩适应，训练速度快
   - QLoRA：4-bit量化+LoRA，极低显存占用
   - 全参数微调：完整模型训练，效果最佳
   - Prefix Tuning：前缀调优，冻结主模型

2. **超参数配置**
   - 学习率 (Learning Rate)
   - 批次大小 (Batch Size)
   - 训练轮数 (Epochs)
   - Warmup比例
   - 权重衰减 (Weight Decay)
   - 梯度累积步数

3. **终止条件**
   - 最大训练轮数
   - 目标Loss值
   - 早停耐心值

4. **高级选项**
   - 断点续训（默认开启）
   - 自动模型评测（每N轮）
   - 混合精度训练
   - 梯度检查点

#### 步骤3：算力匹配与确认
1. **算力规模估算**
   - 基于Token量、模型参数、训练方法自动计算
   - 标准算力单位：mTh

2. **资源配置方案**
   - 标准方案（推荐）
   - 增强方案

3. **费用确认**
   - 算力费用
   - 存储费用
   - 优惠抵扣
   - 账户余额检查

**技术要点：**
- 步骤指示器导航
- 模型/数据集选择交互
- 参数配置表单
- 动态费用计算
- 响应式布局

### 4.5 算力市场 (market.html)

**布局：** 单栏布局（无侧边栏）

**功能模块：**
1. Banner轮播区（可关闭）
2. 筛选区域：
   - 区域选择（单选）
   - 计费模式（单选）
   - 产品范围（单选）
   - 资源类型（单选）
3. 资源列表卡片：
   - 区域标识
   - 产品类型标签
   - 配置规格（名称、加速类型）
   - 价格（每小时）
   - 创建按钮
   - 可用数量

**技术要点：**
- 自定义单选按钮样式
- 筛选交互JavaScript
- Banner关闭功能

### 4.6 大模型服务 (maas.html)

**布局：** 双栏布局（左侧边栏 + 主内容区）

**功能模块：**
1. 左侧边栏菜单：
   - 在线推理服务
   - 体验中心 → 文本对话
   - 账户信息 → API密钥/用量统计/模型费率
2. 页面标题区：标题 + 描述 + 操作按钮
3. 统计卡片：
   - 可用模型数 (30)
   - 今日调用次数 (12,580)
   - 今日消费金额 (¥256.80)
   - 平均响应时间 (245ms)
4. 筛选栏：
   - 能力标签筛选（全部/文生文/文生图等9个）
   - 搜索框
   - 刷新按钮
5. 模型列表卡片（20个模型）

**技术要点：**
- 标签复选框交互
- 模型卡片网格布局
- 不同颜色渐变图标

## 5. 样式引用关系

```
styles.css (主样式)
  └── 被 index.html 引用

login-styles.css (独立)
  └── 被 login.html 引用

market-styles.css (独立)
  └── 被 market.html 引用

maas-styles.css (独立)
  └── 被 maas.html 引用
```

**公共依赖：**
- Font Awesome 6.4.0 (CDN)

## 6. JavaScript 功能

### 6.1 通用功能

```javascript
// Tab 切换
document.querySelectorAll('.tab').forEach(tab => {
    tab.addEventListener('click', function() {
        // 移除所有active，添加当前active
    });
});
```

### 6.2 页面特定功能

| 页面 | 功能 | 实现 |
|------|------|------|
| index.html | 引导弹窗关闭 | `closeGuide()` 函数 |
| index.html | 消息标签切换 | Tab点击事件 |
| login.html | 登录方式切换 | Tab点击事件 |
| market.html | 筛选器交互 | 单选按钮自定义样式 |
| market.html | Banner关闭 | 点击事件隐藏 |
| maas.html | 标签筛选 | 复选框点击切换 |

## 7. 扩展建议

### 7.1 新增页面模板

创建新页面时，复制以下基础结构：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>页面标题 - 国信数算控制台</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- 复制顶部导航栏代码 -->
    <header class="top-header">...</header>

    <div class="main-container">
        <!-- 可选：左侧边栏 -->
        <aside class="sidebar">...</aside>

        <!-- 主内容区 -->
        <main class="main-content">...</main>

        <!-- 可选：右侧边栏 -->
        <aside class="right-sidebar">...</aside>
    </div>

    <!-- 悬浮工具栏 -->
    <div class="floating-toolbar">...</div>
</body>
</html>
```

### 7.2 新增组件规范

1. **颜色**：使用CSS变量，确保一致性
2. **间距**：使用8px的倍数（8, 16, 24, 32, 48）
3. **圆角**：8px（卡片）或 4px（按钮/输入框）
4. **阴影**：`0 2px 8px rgba(0,0,0,0.06)` 或 `0 8px 24px rgba(0,0,0,0.15)`
5. **过渡动画**：`transition: all 0.3s`

### 7.3 图标使用

参考 Font Awesome 图标库，常用图标：
- 仪表盘：`
- 容器：`
- 网络：`
- 设置：`
- 用户：`
- 通知：`
- 搜索：`
- 关闭：`

---

*文档版本：1.0*
*最后更新：2026-03-08*
*原网站参考：https://console.coreshub.cn*
