# 快速参考卡片

## 目录结构

```
coreshub-prototype/
├── 📄 index.html          ← 控制台总览（主页面）
├── 📄 login.html          ← 登录页面
├── 📄 market.html         ← 算力市场
├── 📄 maas.html           ← 大模型服务
├── 🎨 styles.css          ← 主样式（被index引用）
├── 🎨 login-styles.css    ← 登录页样式
├── 🎨 market-styles.css   ← 算力市场样式
├── 🎨 maas-styles.css     ← 大模型服务样式
├── 📖 CLAUDE.md           ← 项目说明
└── 📖 PROJECT-DESIGN.md   ← 详细设计文档
```

## 颜色速查

```css
/* 主色调 */
#1890ff  /* 主色 - 按钮、链接 */
#40a9ff  /* 主色悬停 */
#52c41a  /* 成功色 - 运行中 */
#faad14  /* 警告色 */
#ff4d4f  /* 错误色 - HOT标签 */

/* 文字色 */
#262626  /* 主文字 */
#595959  /* 次要文字 */
#8c8c8c  /* 辅助文字 */

/* 背景色 */
#f0f2f5  /* 页面背景 */
#ffffff  /* 卡片背景 */
#001529 → #002140  /* 顶部导航渐变 */
```

## 布局尺寸速查

```
顶部导航栏：56px 固定
左侧边栏：220px 固定
右侧边栏：320px 固定（≥1400px显示）

断点：
  >1400px  → 三栏布局
  1024-1400px → 隐藏右侧边栏
  <1024px  → 隐藏左侧边栏
```

## 常用类名速查

### 布局类
```
.top-header      顶部导航栏
.sidebar         左侧边栏
.main-content    主内容区
.right-sidebar   右侧边栏
.main-container  主容器
```

### 组件类
```
.dashboard-card   仪表盘卡片
.stat-value       统计数值（绿色）
.btn-create      创建按钮（蓝色）
.menu-item       侧边栏菜单项
.menu-item.active 当前选中菜单
.tag             标签基础类
.tag.new         上新标签（红色）
.floating-toolbar 悬浮工具栏
```

## 页面间跳转链接

```html
<!-- 从任意页面跳转到其他页面 -->
<a href="index.html">模型训练</a>
<a href="market.html">算力市场</a>
<a href="maas.html">大模型服务</a>
<a href="login.html">登录</a>
```

## 图标速查（Font Awesome）

```
用户相关：
  fa-user-circle    用户头像
  fa-bell           通知
  fa-key            API密钥

导航相关：
  fa-cube           Logo图标
  fa-brain          模型训练
  fa-chart-bar      算力市场
  fa-robot          大模型服务
  fa-code           开发平台

资源相关：
  fa-box            容器实例
  fa-network-wired  分布式任务
  fa-server         模型部署
  fa-database       存储
  fa-microchip      GPU/NPU

操作相关：
  fa-search         搜索
  fa-times          关闭
  fa-chevron-down   下拉箭头
  fa-external-link-alt 外部链接

悬浮工具栏：
  fa-question-circle 帮助
  fa-comments       咨询
  fa-comment-dots   反馈
```

## 开发检查清单

新增页面时需要：
- [ ] 复制顶部导航栏HTML（保持统一）
- [ ] 引用正确的CSS文件
- [ ] 添加Font Awesome CDN
- [ ] 检查响应式断点
- [ ] 测试页面间跳转链接
- [ ] 更新PROJECT-DESIGN.md文档

## 本地预览

```bash
# 在项目目录下运行
python3 -m http.server 8080

# 然后访问
http://localhost:8080/index.html
http://localhost:8080/login.html
http://localhost:8080/market.html
http://localhost:8080/maas.html
```

## 常见问题

**Q: 为什么页面在某些屏幕尺寸下显示不正常？**
A: 检查CSS媒体查询，确保响应式断点正确。

**Q: 如何添加新的统计卡片？**
A: 复制 `.dashboard-card` 结构，修改内容即可。

**Q: 如何修改主题色？**
A: 修改 `styles.css` 中的CSS变量，同步更新其他CSS文件。

**Q: 模型数据在哪里？**
A: 在 `maas.html` 中，搜索 `.model-list` 区域。

---
*保存本卡片供快速参考*
