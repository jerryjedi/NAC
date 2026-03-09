# NAC-prototype (NationAI Compute) 控制台原型项目

## 项目概述

本项目是**NationAI Compute (NAC)** 的本地 HTML/CSS 原型实现，参照AI智算管理平台的功能架构设计。通过静态页面原型展示AI算力管理平台的完整功能模块，支持离线查看和快速预览。

**项目名称**: NAC (NationAI Compute)
**版本**: v2.1
**最后更新**: 2026-03-09
**技术栈**: HTML5 + CSS3 + Font Awesome

## 核心功能模块

### 1. 算力资源管理
**入口页面**: `index.html`

#### 1.1 资源概览
- 容器实例统计（运行中/总数）
- 用户-项目总览（分布式训练/推理服务）
- 租户资源概览（CPU/Mem/共享GPU配额/独享GPU配额）
- 快速访问实例列表

#### 1.2 算力申请 (`compute-apply.html`)
参照容器实例创建页面设计：
- **基础信息**: 租户、项目、实例名称
- **实例规格**: 架构选择(x86/arm)、类型选择(独享GPU/共享GPU/CPU)、规格选择表格
- **实例镜像**: 基础镜像/自定义镜像/外部镜像、镜像标签筛选
- **存储配置**: 公共存储、自定义存储
- **高级选项**: 启动命令、环境变量
- 底部操作栏（实例数量调整、创建按钮）

#### 1.3 算力清单 (`compute-tasks.html`)
原"任务队列"，参照租户资源概览重新设计：
- 容器实例概览卡片
- 租户资源概览（CPU/Mem环形进度、GPU配额）
- 算力实例列表表格

#### 1.4 存储资源 (`storage.html`)
- **Tab切换**: 公共/租户
- **存储卷列表**: 别名/名称、引擎类型(NFS)、访问权限、存储服务、挂载路径、容量、分配模式、storageClass、启用状态、系统内置状态
- 关联实例/任务/推理服务统计

#### 1.5 资源监控
- 使用统计
- 告警配置

---

### 2. 模型训练
**入口页面**: `training.html`

#### 2.1 训练概览
- 训练任务统计（运行中/排队中/已完成）
- 训练效率（平均训练时长）
- 资源消耗（本月训练费用）
- 模型产出（本月产出模型）
- 活跃训练任务列表

#### 2.2 训练任务 (`training-jobs.html`)
- 5步训练任务创建向导：基础配置 → 训练策略 → 配置PS Server → 配置Group → 算力匹配
- PS Server配置（server数量、配置文件、mount路径）
- Group配置（自定义/自动模式、region/厂商/显卡选择）

#### 2.3 训练监控 (`training-monitor.html`)
- 训练任务列表
- 任务训练详情弹窗：
  - Master管理节点状态
  - PS Server存活情况
  - Group存活情况
  - Loss曲线展示
  - 容错率计算、模型训练速度

#### 2.4 训练结果
- 模型评估
- 模型下载

#### 2.5 训练模板
- 我的模板
- 推荐模板

---

### 3. 模型仓库管理
**入口页面**: `repository.html`

#### 3.1 仓库概览
- 模型总数、版本数量、存储占用、下载次数

#### 3.2 模型仓库 (`model-repository.html`)
- 模型卡片网格展示
- 模型详情弹窗（版本信息、大小、创建时间等）

#### 3.3 版本管理
- 模型版本控制

#### 3.4 数据集管理
- 数据集上传与版本控制

#### 3.5 公共模型库 (`model-library.html`)
- 多维度筛选：推理引擎、模型场景、模型大小、上下文长度、模型提供方、支持芯片
- 模型卡片展示：Qwen、GLM、Llama、DeepSeek等主流模型
- 支持一键部署到推理服务

---

### 4. 模型推理服务
**入口页面**: `inference.html`

#### 4.1 服务概览
- 在线服务统计（运行中/已停止/部署中）
- 总调用量、平均延迟、实例总数
- 快速访问服务列表

#### 4.2 推理服务 (`inference-services.html`)
- 服务列表表格：服务名称 | 状态 | 模型 | 实例数 | 性能指标 | 创建时间 | 操作
- 状态筛选：运行中、已停止、部署中、异常
- "部署新服务"按钮

#### 4.3 部署配置 (`inference-deploy.html`)
- 4步部署向导：选择模型 → 配置实例 → API设置 → 确认部署
- 模型选择（支持公共模型和自定义模型）
- 实例配置（GPU规格、实例数量）
- API设置（温度、最大Token等参数）

#### 4.4 服务监控 (`inference-monitor.html`)
- 服务监控概览（在线服务、总QPS、平均延迟、错误率）
- 服务列表及性能指标
- QPS趋势图、延迟分布图
- 服务日志

#### 4.5 API管理 (`inference-api.html`)
- **用量配额**: Token用量、API调用次数、配额上限
- **API密钥管理**: 创建/删除密钥、复制密钥
- **API文档**: Endpoint列表（chat/completions、completions、models）
- **SDK示例**: Python OpenAI SDK集成代码

#### 4.6 在线体验 (`inference-playground.html`)
- **模型选择**: Qwen2.5、GLM-4、DeepSeek、Llama3等
- **参数调节**: Temperature、Max Tokens、Top P
- **系统提示词**: 自定义System Prompt
- **对话界面**: 类ChatGPT的对话体验

---

### 5. 应用商店
**入口页面**: `app-store.html`

- **应用分类**: 全部、大模型开发、智能办公、机器学习开发、软件开发、专利写作、其他
- **应用列表**: BiSheng Platform、Dify、Studio、RAGFlow、n8n等
- **应用卡片信息**: 名称、标识、描述、提供方、发布日期、部署按钮

---

### 6. 团队协作与权限
**入口页面**: `team.html`

- **团队概览**: 成员统计、活跃项目、资源配额、本月活动
- **团队成员**: 成员列表、角色管理、在线状态
- **角色权限**: 所有者、管理员、成员
- **项目列表**: 项目进度、负责人、成员数
- **任务分配**: 任务分工与跟踪
- **工时统计**: 成员工作量统计
- **操作日志**: 安全审计
- **安全策略**: 访问控制策略

---

## 文件结构

```
NAC-prototype/
├── index.html                    # 算力资源管理 - 资源概览
├── compute-apply.html            # 算力资源管理 - 算力申请（容器实例创建）
├── compute-tasks.html            # 算力资源管理 - 算力清单
├── storage.html                  # 算力资源管理 - 存储资源
├── training.html                 # 模型训练 - 训练概览
├── training-jobs.html            # 模型训练 - 训练任务
├── training-monitor.html         # 模型训练 - 训练监控
├── repository.html               # 模型仓库管理 - 仓库概览
├── model-library.html            # 模型仓库管理 - 公共模型库
├── model-repository.html         # 模型仓库管理 - 模型仓库详情
├── inference.html                # 模型推理服务 - 服务概览
├── inference-services.html       # 模型推理服务 - 推理服务管理
├── inference-deploy.html         # 模型推理服务 - 部署配置
├── inference-monitor.html        # 模型推理服务 - 服务监控
├── inference-api.html            # 模型推理服务 - API管理
├── inference-playground.html     # 模型推理服务 - 在线体验
├── app-store.html                # 应用商店
├── team.html                     # 团队协作与权限
├── login.html                    # 登录页面
├── market.html                   # 算力市场
├── maas.html                     # 大模型服务(MaaS)
├── styles.css                    # 全局样式
├── login-styles.css              # 登录页样式
├── market-styles.css             # 算力市场样式
├── maas-styles.css               # MaaS样式
├── CLAUDE.md                     # 项目说明文档（本文件）
├── PRODUCT-DESIGN-v2.md          # 设计规范文档
└── QUICK-REFERENCE.md            # 快速参考卡片
```

---

## 顶部导航栏 (一级菜单)

```
[Logo] 国信数算
├── 算力资源管理 (fa-server)
├── 模型训练 (fa-dumbbell)
├── 模型仓库管理 (fa-cube)
├── 模型推理服务 (fa-rocket)
├── 应用商店 (fa-store)
└── 团队协作与权限 (fa-users)

右侧: 文档 | 费用 | 工单 | 通知 | [用户头像] 欢迎回来！
```

---

## 左侧边栏 (二级菜单)

### 算力资源管理
- 资源概览 → `index.html`
- 算力申请 → `compute-apply.html`
- 算力清单 → `compute-tasks.html`
- 存储资源 → `storage.html`
- 使用统计
- 告警配置

### 模型训练
- 训练概览 → `training.html`
- 训练任务 → `training-jobs.html`
- 训练监控 → `training-monitor.html`
- 训练结果
- 我的模板
- 推荐模板

### 模型仓库管理
- 仓库概览 → `repository.html`
- 模型仓库 → `model-repository.html`
- 公共模型库 → `model-library.html`
- 版本管理
- 数据集管理

### 模型推理服务
- 服务概览 → `inference.html`
- 推理服务 → `inference-services.html`
- 部署配置 → `inference-deploy.html`
- 服务监控 → `inference-monitor.html`
- API管理 → `inference-api.html`
- 在线体验 → `inference-playground.html`

---

## 设计规范

### 配色方案
- **主色**: #1890ff (蓝色)
- **成功色**: #52c41a (绿色) - 运行中、在线、已启用
- **警告色**: #faad14 (橙色) - 排队中、部署中、创建中
- **错误色**: #ff4d4f (红色) - 失败、异常、已停止
- **信息色**: #722ed1 (紫色) - 模型图标、vGPU
- **顶部导航**: 渐变色 #001529 -> #002140
- **背景色**: #f0f2f5 (浅灰)
- **卡片背景**: #ffffff (白色)

### 布局规范
- 顶部导航栏高度: 56px
- 左侧边栏宽度: 220px
- 主内容区: 自适应 (margin-left: 220px)
- 卡片圆角: 8px
- 按钮圆角: 4px
- 表格行高: 64px

### 表格统一风格
- 表头: 灰色背景 (#f0f2f5)，字体加粗
- 行hover: 浅蓝色背景
- 名称列: 图标 + 名称 + ID 的组合展示
- 状态列: 彩色标签徽章
- 操作列: 图标按钮组

### 表单规范
- 输入框: 高度36px，圆角4px，边框 #d9d9d9
- 单选按钮组: 胶囊样式，选中蓝色背景
- 选择框: 带下拉箭头，支持禁用状态

---

## 技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式设计 (Flexbox/Grid布局)
- **Font Awesome 6.4.0** - 图标库 (CDN引入)
- **原生 JavaScript** - 简单交互（Tab切换、弹窗、表单验证）

---

## 本地启动方法

### Python方式 (推荐开发测试)
```bash
cd NAC-prototype
python3 -m http.server 8080
# 访问: http://localhost:8080
```

### Nginx方式 (生产部署)
```bash
sudo apt install nginx
sudo cp -r NAC-prototype/* /var/www/html/
sudo systemctl start nginx
# 访问: http://服务器IP
```

---

## 参考设计

本项目参照 **AI智算管理平台** 的功能架构设计：

| 功能模块 | 参考来源 |
|---------|---------|
| 算力申请 | AI智算管理平台 - 容器实例创建 |
| 算力清单 | AI智算管理平台 - 工作台租户资源概览 |
| 存储资源 | AI智算管理平台 - 存储管理 |
| 公共模型库 | AI智算管理平台 - 大模型服务 - 模型广场 |
| 推理服务管理 | AI智算管理平台 - AI智算开发 - 推理服务 |
| 服务监控 | AI智算管理平台 - 推理服务监控 |
| API管理 | AI智算管理平台 - 大模型服务 - API密钥管理 |
| 在线体验 | AI智算管理平台 - 大模型服务 - 在线体验 |
| 应用商店 | AI智算管理平台 - 应用商店 |

---

## 更新历史

### v2.1 (2026-03-09)
- 重新设计算力申请页面，参照容器实例创建页面
- 任务队列更名为算力清单，参照租户资源概览重新设计
- 新增存储资源页面，支持公共/租户存储卷管理
- 新增训练任务详情页（5步训练配置向导）
- 新增训练监控详情页（含Loss曲线、节点状态）
- 新增推理服务部署配置页（4步部署向导）
- 新增推理服务监控页（QPS趋势、延迟分布）
- 新增模型仓库详情页（模型卡片网格）
- 更新所有侧边栏导航，添加新增页面入口

### v2.0 (2026-03-08)
- 新增应用商店模块
- 新增公共模型库页面，支持多维度筛选
- 新增推理服务管理、API管理、在线体验页面
- 顶部导航增加应用商店入口
- 统一所有表格风格
- 参考AI智算管理平台完善功能设计

### v1.0 (2026-03-05)
- 初始版本发布
- 实现基础功能模块：算力管理、模型训练、模型仓库、团队协作

---

## 文档索引

- **CLAUDE.md** - 项目概述和功能说明（本文件）
- **PRODUCT-DESIGN-v2.md** - 详细设计规范（颜色、布局、组件）
- **QUICK-REFERENCE.md** - 快速参考卡片（类名、图标、链接）

---

*文档版本: v2.1*
*最后更新: 2026-03-09*
*作者: Claude Code Assistant*
