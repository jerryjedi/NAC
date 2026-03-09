# 快速参考卡片

## 目录结构

```
NAC-prototype/
├── 📄 index.html                    ← 算力资源管理 - 资源概览
├── 📄 compute-apply.html            ← 算力资源管理 - 算力申请（容器实例创建）
├── 📄 compute-tasks.html            ← 算力资源管理 - 算力清单
├── 📄 storage.html                  ← 算力资源管理 - 存储资源
├── 📄 training.html                 ← 模型训练 - 训练概览
├── 📄 training-jobs.html            ← 模型训练 - 训练任务（5步向导）
├── 📄 training-monitor.html         ← 模型训练 - 训练监控
├── 📄 repository.html               ← 模型仓库管理 - 仓库概览
├── 📄 model-library.html            ← 模型仓库管理 - 公共模型库
├── 📄 model-repository.html         ← 模型仓库管理 - 模型仓库详情
├── 📄 inference.html                ← 模型推理服务 - 服务概览
├── 📄 inference-services.html       ← 模型推理服务 - 推理服务管理
├── 📄 inference-deploy.html         ← 模型推理服务 - 部署配置（4步向导）
├── 📄 inference-monitor.html        ← 模型推理服务 - 服务监控
├── 📄 inference-api.html            ← 模型推理服务 - API管理
├── 📄 inference-playground.html     ← 模型推理服务 - 在线体验
├── 📄 app-store.html                ← 应用商店
├── 📄 team.html                     ← 团队协作与权限
├── 📄 login.html                    ← 登录页面
├── 📄 market.html                   ← 算力市场
├── 📄 maas.html                     ← 大模型服务(MaaS)
├── 🎨 styles.css                    ← 全局样式
├── 🎨 login-styles.css              ← 登录页样式
├── 🎨 market-styles.css             ← 算力市场样式
├── 🎨 maas-styles.css               ← MaaS样式
├── 📖 CLAUDE.md                     ← 项目说明文档
├── 📖 PRODUCT-DESIGN-v2.md          ← 产品设计文档v2.1
└── 📖 QUICK-REFERENCE.md            ← 快速参考卡片（本文件）
```

## 颜色速查

```css
/* 主色调 */
#1890ff  /* 主色 - 按钮、链接、选中态 */
#40a9ff  /* 主色悬停 */
#52c41a  /* 成功色 - 运行中、在线、已启用 */
#faad14  /* 警告色 - 排队中、部署中、创建中 */
#ff4d4f  /* 错误色 - 失败、异常、已停止 */
#722ed1  /* 信息色 - 模型图标、vGPU */

/* 文字色 */
#262626  /* 主文字 */
#595959  /* 次要文字 */
#8c8c8c  /* 辅助文字 */
#bfbfbf  /* 禁用文字 */

/* 背景色 */
#f0f2f5  /* 页面背景 */
#ffffff  /* 卡片背景 */
#001529 → #002140  /* 顶部导航渐变 */
```

## 布局尺寸速查

```
顶部导航栏：56px 固定
左侧边栏：220px 固定
主内容区：自适应（margin-left: 220px）
表单底部操作栏：64px 固定（position: fixed）

卡片间距：20px
卡片内边距：20px 24px
卡片圆角：8px
按钮圆角：4px
表格行高：64px

断点：
  >1400px  → 完整布局
  1024-1400px → 紧凑布局
  <1024px  → 隐藏左侧边栏，汉堡菜单
```

## 常用类名速查

### 布局类
```
.top-header          顶部导航栏
.sidebar              左侧边栏
.main-content         主内容区
.main-container       主容器（含侧边栏）
.page-header          页面头部
.page-header-card     页面头部卡片（带图标）
```

### 组件类
```
.dashboard-card       仪表盘卡片
.form-card            表单卡片（带头部）
.section-card         区块卡片
.data-table           数据表格
.stat-value           统计数值
.status-badge         状态标签（running/pending/completed/failed）
.permission-badge     权限标签
.system-badge         系统内置标签
.btn-primary          主按钮（蓝色）
.btn-create           创建按钮
.btn-icon             图标按钮
.menu-item            侧边栏菜单项
.menu-item.active     当前选中菜单
.floating-toolbar     悬浮工具栏
```

### 表单类
```
.form-row             表单行
.form-label           表单标签（固定100px宽）
.form-content         表单内容区
.form-input           输入框
.form-select          选择框
.radio-group          单选按钮组
.radio-item           单选按钮项
.radio-item.active    选中态
```

## 页面间跳转链接

```html
<!-- 算力资源管理 -->
<a href="index.html">资源概览</a>
<a href="compute-apply.html">算力申请</a>
<a href="compute-tasks.html">算力清单</a>
<a href="storage.html">存储资源</a>

<!-- 模型训练 -->
<a href="training.html">训练概览</a>
<a href="training-jobs.html">训练任务</a>
<a href="training-monitor.html">训练监控</a>

<!-- 模型仓库管理 -->
<a href="repository.html">仓库概览</a>
<a href="model-repository.html">模型仓库</a>
<a href="model-library.html">公共模型库</a>

<!-- 模型推理服务 -->
<a href="inference.html">服务概览</a>
<a href="inference-services.html">推理服务</a>
<a href="inference-deploy.html">部署配置</a>
<a href="inference-monitor.html">服务监控</a>
<a href="inference-api.html">API管理</a>
<a href="inference-playground.html">在线体验</a>

<!-- 其他 -->
<a href="app-store.html">应用商店</a>
<a href="team.html">团队协作与权限</a>
<a href="login.html">登录</a>
```

## 图标速查（Font Awesome）

```
一级导航：
  fa-server           算力资源管理
  fa-dumbbell         模型训练
  fa-cube             模型仓库管理
  fa-rocket           模型推理服务
  fa-store            应用商店
  fa-users            团队协作与权限

算力资源：
  fa-chart-pie        资源概览
  fa-microchip        算力申请
  fa-tasks            算力清单
  fa-hdd              存储资源
  fa-chart-line       使用统计
  fa-bell             告警配置

模型训练：
  fa-dumbbell         训练任务
  fa-chart-line       训练监控
  fa-trophy           训练结果
  fa-file-alt         我的模板
  fa-star             推荐模板

模型仓库：
  fa-cube             模型仓库
  fa-book             公共模型库
  fa-code-branch      版本管理
  fa-database         数据集管理

推理服务：
  fa-rocket           推理服务
  fa-cloud-upload-alt 部署配置
  fa-heartbeat        服务监控
  fa-key              API管理
  fa-play-circle      在线体验

状态图标：
  fa-check-circle     成功/运行中
  fa-clock            等待/排队中
  fa-times-circle     失败/错误
  fa-pause-circle     已停止
  fa-sync-alt         刷新
  fa-spinner          加载中

操作图标：
  fa-eye              查看
  fa-play             启动
  fa-stop             停止
  fa-pause            暂停
  fa-redo             重启
  fa-trash            删除
  fa-cog              配置
  fa-terminal         终端
  fa-copy             复制

悬浮工具栏：
  fa-question-circle  帮助
  fa-book             文档
  fa-comment-dots     反馈
```

## 状态标签规范

```css
/* 运行中 */
.status-badge.running {
  background: rgba(82, 196, 26, 0.1);
  color: #52c41a;
}

/* 排队中/创建中 */
.status-badge.pending,
.status-badge.creating {
  background: rgba(250, 173, 20, 0.1);
  color: #faad14;
}

/* 已完成 */
.status-badge.completed {
  background: rgba(24, 144, 255, 0.1);
  color: #1890ff;
}

/* 失败 */
.status-badge.failed {
  background: rgba(255, 77, 79, 0.1);
  color: #ff4d4f;
}

/* 已停止 */
.status-badge.stopped {
  background: rgba(140, 140, 140, 0.1);
  color: #8c8c8c;
}
```

## 表格规范

```html
<!-- 标准表格结构 -->
<div class="data-table">
  <table>
    <thead>
      <tr>
        <th>名称 / ID</th>
        <th>状态</th>
        <th>配置</th>
        <th>操作</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <div class="instance-name-cell">
            <div class="instance-icon">
              <i class="fas fa-server"></i>
            </div>
            <div class="instance-info">
              <h4>实例名称</h4>
              <p>ID: xxxxx</p>
            </div>
          </div>
        </td>
        <td><span class="status-badge running">运行中</span></td>
        <td>配置信息</td>
        <td>
          <div class="action-btns">
            <button class="action-btn"><i class="fas fa-eye"></i></button>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

## 开发检查清单

新增页面时需要：
- [ ] 复制顶部导航栏HTML（保持统一）
- [ ] 复制左侧边栏HTML（添加active状态）
- [ ] 引用 styles.css 主样式
- [ ] 添加 Font Awesome 6.4.0 CDN
- [ ] 设置正确的页面标题
- [ ] 检查页面间跳转链接
- [ ] 添加悬浮工具栏
- [ ] 测试响应式布局
- [ ] 更新 CLAUDE.md 文档
- [ ] 更新 PRODUCT-DESIGN-v2.md 文档

## 本地预览

```bash
# 在项目目录下运行
cd NAC-prototype
python3 -m http.server 8080

# 然后访问
http://localhost:8080/index.html
http://localhost:8080/compute-apply.html
http://localhost:8080/storage.html
http://localhost:8080/training-jobs.html
http://localhost:8080/inference-deploy.html
```

## 常见问题

**Q: 如何添加新的侧边栏菜单项？**
A: 在对应页面的 sidebar 中复制 menu-item 结构，设置正确的 href 和 active 状态。

**Q: 如何修改主题色？**
A: 修改 styles.css 中的CSS变量，搜索 ":root" 找到变量定义。

**Q: 表单底部操作栏如何固定？**
A: 使用 `position: fixed; bottom: 0; left: 220px;` 并根据需要设置 z-index。

**Q: 如何创建多步骤向导页面？**
A: 参考 training-jobs.html 或 inference-deploy.html，使用 step-indicator 组件。

**Q: 如何添加带详情弹窗的表格？**
A: 参考 compute-tasks.html，添加 modal-overlay 和 modal-content 结构。

---

*文档版本: v2.1*
*最后更新: 2026-03-09*
*保存本卡片供快速参考*
