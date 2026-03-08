# 国信数算控制台 - 产品设计决策与遗留问题

*文档创建时间：2026-03-08*
*最后更新：2026-03-08*

---

## 一、已确定的设计决策

### 1. 导航系统架构

#### 1.1 顶层导航栏（已完成）
| 菜单项 | 对应页面 | 图标 | 说明 |
|--------|----------|------|------|
| 算力资源管理 | index.html | fa-server | 算力资源申请、监控、队列管理 |
| 模型训练 | training.html | fa-dumbbell | 训练任务、配置、监控、结果 |
| 模型仓库管理 | repository.html | fa-cube | 模型仓库、版本、数据集管理 |
| 模型推理服务 | inference.html | fa-rocket | 推理服务部署、API管理、监控 |
| 团队协作与权限 | team.html | fa-users | 成员、角色、项目管理 |

**设计决策：**
- 采用水平顶部导航栏，固定高度 56px
- 当前页面高亮显示：白色背景 + 字体加粗
- 悬停效果：半透明背景 rgba(255,255,255,0.1)
- 每个菜单项包含图标 + 文字，间距 6px

#### 1.2 二级侧边栏结构（已完成）
每个功能模块的侧边栏遵循统一结构：
```
功能模块名称（section-title）
├── 概览（概览卡片）
├── 核心功能区（section-label + menu-item）
├── 管理功能区（section-label + menu-item）
└── 扩展功能区（section-label + menu-item）
```

**设计决策：**
- 侧边栏宽度固定 220px
- 区块标签（section-label）使用灰色小字 + 全大写
- 菜单项（menu-item）使用 14px 字体，悬停左侧出现蓝色边框
- 当前菜单项：蓝色文字 + 左侧蓝色边框

### 2. 页面布局规范

#### 2.1 概览页面结构（标准模板）
所有概览页面（index.html, training.html, repository.html, inference.html, team.html）遵循以下结构：

```
主内容区（main-content）
├── 页面头部（page-header）
│   ├── 标题区（header-title）
│   │   ├── h2 页面主标题
│   │   └── p 页面副标题/描述
│   └── 操作区（header-actions）
│       └── 主要操作按钮（btn-primary）
├── 统计卡片区（dashboard-grid）
│   └── 4个 dashboard-card
│       ├── 卡片标题（card-header > h4）
│       └── 统计内容（simple-stat / card-stats）
└── 列表卡片区（section-card）⭐
    ├── 卡片头部（card-header）
    │   ├── h4 列表标题
    │   └── 查看全部链接（view-all）
    └── 卡片内容（card-body）
        └── 数据列表（表格形式）
```

#### 2.2 列表/表格设计规范（2026-03-08 更新）

**标准表格结构（参考 compute-tasks.html）：**
```html
<div class="section-card task-list-card">
    <!-- 筛选栏 -->
    <div class="filter-bar">
        <div class="filter-tabs">
            <button class="filter-tab active">全部</button>
            <button class="filter-tab">运行中</button>
            ...
        </div>
        <div class="filter-search">
            <input type="text" class="search-input" placeholder="搜索...">
        </div>
    </div>
    <!-- 表格 -->
    <div class="task-table">
        <table>
            <thead>
                <tr>
                    <th>名称</th>
                    <th>状态</th>
                    <th>配置</th>
                    <th>进度</th>
                    <th>时间</th>
                    <th>操作</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><!-- 名称 + 图标 + ID --></td>
                    <td><!-- 状态徽章 --></td>
                    <td><!-- 配置信息 --></td>
                    <td><!-- 进度条 + 百分比 --></td>
                    <td><!-- 时间 --></td>
                    <td><!-- 操作按钮 --></td>
                </tr>
            </tbody>
        </table>
    </div>
    <!-- 分页 -->
    <div class="pagination">...</div>
</div>
```

**关键样式规范：**
| 元素 | 类名 | 样式 |
|------|------|------|
| 状态徽章 | .status-badge | 圆角4px，padding 4px 12px，不同状态不同颜色 |
| 运行中 | .status-badge.running | 绿色背景 rgba(82,196,26,0.1) + 绿色文字 |
| 排队中 | .status-badge.pending | 橙色背景 rgba(250,173,20,0.1) + 橙色文字 |
| 已完成 | .status-badge.completed | 蓝色背景 rgba(24,144,255,0.1) + 蓝色文字 |
| 失败 | .status-badge.failed | 红色背景 rgba(255,77,79,0.1) + 红色文字 |
| 进度条 | .progress-bar | 高度6px，圆角3px，灰色背景 |
| 进度填充 | .progress-fill | 绿色填充，动态宽度 |
| 操作按钮 | .btn-icon | 透明背景，悬停蓝色 |

### 3. 颜色系统设计

#### 3.1 CSS 变量定义
```css
:root {
    --primary-color: #1890ff;      /* 主色 */
    --primary-hover: #40a9ff;      /* 主色悬停 */
    --success-color: #52c41a;      /* 成功 */
    --warning-color: #faad14;      /* 警告 */
    --error-color: #ff4d4f;        /* 错误 */
    --text-primary: #262626;       /* 主文字 */
    --text-secondary: #595959;     /* 次要文字 */
    --text-muted: #8c8c8c;         /* 辅助文字 */
    --border-color: #e8e8e8;       /* 边框 */
    --bg-primary: #f0f2f5;         /* 页面背景 */
    --bg-white: #ffffff;           /* 卡片背景 */
}
```

#### 3.2 顶部导航渐变
```css
background: linear-gradient(to right, #001529, #002140);
```

### 4. 组件设计决策

#### 4.1 统计卡片（dashboard-card）
- **4列网格布局**：grid-template-columns: repeat(4, 1fr)
- **卡片圆角**：8px
- **卡片阴影**：0 2px 8px rgba(0,0,0,0.06)
- **内边距**：20px
- **标题**：14px，灰色次要文字
- **数值**：24-32px，深色主文字，加粗

#### 4.2 按钮规范
| 按钮类型 | 类名 | 背景 | 文字 | 圆角 |
|----------|------|------|------|------|
| 主要按钮 | .btn-primary | #1890ff | 白色 | 4px |
| 图标按钮 | .btn-icon | 透明 | 灰色 | 4px |
| 分页按钮 | .page-btn | 白色 | 灰色 | 4px |

#### 4.3 表单组件
- **输入框**：边框1px，圆角4px，聚焦时蓝色边框
- **步骤指示器**：圆形数字 + 连接线，当前步骤蓝色高亮
- **单选卡片**：边框选择，选中时蓝色边框 + 蓝色背景

---

## 二、已完成的工作清单

### 2.1 页面完成情况

| 页面 | 文件名 | 状态 | 说明 |
|------|--------|------|------|
| 登录页 | login.html | ✅ 完成 | 独立页面，含短信/密码登录切换 |
| 算力资源-概览 | index.html | ✅ 完成 | 统计卡片 + 资源配额 |
| 算力资源-申请 | compute-apply.html | ✅ 完成 | 3步骤向导式表单 |
| 算力资源-任务队列 | compute-tasks.html | ✅ 完成 | 标准表格样式 |
| 模型训练-概览 | training.html | ✅ 基础完成 | 需优化表格样式 |
| 模型仓库-概览 | repository.html | ✅ 基础完成 | 卡片布局 |
| 模型推理-概览 | inference.html | ✅ 基础完成 | 需优化表格样式 |
| 团队协作-概览 | team.html | ✅ 基础完成 | 需优化表格样式 |

### 2.2 样式文件情况

| 样式文件 | 用途 | 状态 |
|----------|------|------|
| styles.css | 全局样式 + 首页样式 | ✅ 完成 |
| login-styles.css | 登录页样式 | ✅ 完成 |
| market-styles.css | 算力市场样式 | ⚠️ 旧页面，待重构 |
| maas-styles.css | 大模型服务样式 | ⚠️ 旧页面，待重构 |
| compute-apply.css | 算力申请页样式 | ✅ 完成 |

---

## 三、遗留问题与待办事项

### 3.1 高优先级 - 待修复

#### 问题1：列表样式不一致 ⭐⭐⭐
**描述：**
- training.html 的"活跃训练任务"使用卡片布局
- inference.html 的"在线推理服务"使用卡片布局
- team.html 的"活跃项目"使用卡片布局
- 而 compute-tasks.html 使用标准表格布局

**期望：**
所有列表应采用统一的表格样式，与 compute-tasks.html 保持一致。

**涉及文件：**
- training.html - "活跃训练任务"区域
- inference.html - "在线推理服务"区域
- team.html - "活跃项目"区域

**参考实现：**
compute-tasks.html 的表格结构（第89-310行）

#### 问题2：部分子页面尚未创建
**描述：**
以下二级菜单页面尚未创建，点击会404：

| 所属模块 | 缺失页面 | 文件名 |
|----------|----------|--------|
| 算力资源管理 | 使用统计 | compute-stats.html |
| 算力资源管理 | 告警配置 | compute-alerts.html |
| 模型训练 | 训练任务 | training-jobs.html |
| 模型训练 | 训练配置 | training-configs.html |
| 模型训练 | 训练监控 | training-monitor.html |
| 模型训练 | 训练结果 | training-results.html |
| 模型仓库管理 | 模型仓库 | model-repository.html |
| 模型仓库管理 | 版本管理 | model-versions.html |
| 模型仓库管理 | 数据集管理 | model-datasets.html |
| 模型推理服务 | 推理服务 | inference-services.html |
| 模型推理服务 | API管理 | inference-api.html |
| 模型推理服务 | 服务监控 | inference-monitor.html |
| 团队协作与权限 | 团队成员 | team-members.html |
| 团队协作与权限 | 角色权限 | team-roles.html |
| 团队协作与权限 | 项目列表 | team-projects.html |

### 3.2 中优先级 - 待完善

#### 问题3：响应式设计不完整
**描述：**
- 目前仅在大屏（>1400px）下测试
- 中屏（1024px-1400px）和小屏（<1024px）的适配需要验证
- 移动端侧边栏折叠逻辑需要实现

#### 问题4：旧页面需要重构
**描述：**
以下页面基于旧设计，需要更新：
- market.html - 算力市场（旧菜单结构）
- maas.html - 大模型服务（旧菜单结构）

**决策待定：**
是否需要保留这两个页面？还是整合到新功能模块中？

#### 问题5：交互功能尚未实现
**描述：**
目前所有交互仅为静态演示：
- 表单提交无实际处理
- 筛选器无实际筛选功能
- 分页器无实际分页功能
- 弹窗/模态框未实现

### 3.3 低优先级 - 待优化

#### 问题6：JavaScript 代码组织
**描述：**
- 当前所有JS内联在HTML中
- 需要提取公共JS到独立文件
- 需要添加表单验证逻辑

#### 问题7：图片资源使用占位符
**描述：**
- 模型图标使用 Font Awesome 图标代替
- 用户头像使用默认图标
- 需要替换为真实图片资源

#### 问题8：可访问性优化
**描述：**
- 需要添加 ARIA 标签
- 需要优化键盘导航
- 需要检查颜色对比度

---

## 四、技术债务

### 4.1 代码复用问题
**现状：**
- 每个HTML文件都包含完整的顶部导航代码
- 每个HTML文件都包含完整的侧边栏代码
- 相同组件的样式分散在不同文件中

**建议解决方案：**
1. 短期：使用模板注释标记可复用区域
2. 长期：迁移到 Vue/React 组件化架构

### 4.2 样式文件组织
**现状：**
- styles.css 同时包含全局样式和首页特有样式
- 部分页面内联样式过多

**建议：**
- 拆分 styles.css 为：
  - common.css（全局变量、布局、组件）
  - index.css（首页特有）
  - compute-apply.css（算力申请特有）

### 4.3 浏览器兼容性
**现状：**
- 仅测试 Chrome 浏览器
- 使用较新的 CSS 特性（Grid、CSS变量）

**待测试：**
- Safari
- Firefox
- Edge

---

## 五、后续迭代建议

### 5.1 第一阶段：完善现有功能（当前）
1. 修复列表样式不一致问题（training.html, inference.html, team.html）
2. 创建缺失的核心子页面
3. 验证响应式设计

### 5.2 第二阶段：功能增强
1. 添加 JavaScript 交互功能
2. 实现表单验证
3. 添加模态框组件

### 5.3 第三阶段：架构升级
1. 迁移到前端框架（Vue/React）
2. 接入 Mock API
3. 添加状态管理

### 5.4 第四阶段：部署与文档
1. 添加自动化部署
2. 完善技术文档
3. 用户操作手册

---

## 六、参考资源

### 6.1 已实现的标准页面（可复制）
| 页面 | 用途 | 可复制组件 |
|------|------|-----------|
| compute-tasks.html | 表格列表示范 | 筛选栏、表格、分页 |
| compute-apply.html | 表单向导示范 | 步骤指示器、表单卡片 |
| index.html | 概览页面布局 | 统计卡片、页面头部 |

### 6.2 样式变量参考
所有 CSS 变量定义在 styles.css 文件开头（第1-50行）

### 6.3 图标库
- Font Awesome 6.4.0（CDN引入）
- 常用图标参考 QUICK-REFERENCE.md

---

## 七、决策记录

| 日期 | 决策内容 | 原因 | 决策者 |
|------|----------|------|--------|
| 2026-03-08 | 顶层导航固定5个模块 | 根据《用户Console.docx》定义 | 用户 |
| 2026-03-08 | 删除"我的资源"菜单 | 用户需求，简化结构 | 用户 |
| 2026-03-08 | 列表统一使用表格样式 | 用户需求，提升一致性 | 用户 |
| 2026-03-08 | 状态徽章4种颜色 | 覆盖运行中/排队中/已完成/失败 | 设计 |
| 2026-03-08 | 统计卡片4列布局 | 视觉平衡，行业通用 | 设计 |

---

*本文档记录国信数算控制台原型项目的设计决策和遗留问题，供后续开发参考。*
