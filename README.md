# 国信数算控制台原型

基于国信数算控制台界面的本地 HTML/CSS 原型实现。

## 快速开始

```bash
# 启动本地服务器
python3 -m http.server 8080

# 访问页面
open http://localhost:8080/index.html
```

## 页面导航

- [控制台总览](http://localhost:8080/index.html) - 资源统计仪表盘
- [登录页面](http://localhost:8080/login.html) - 用户登录
- [算力市场](http://localhost:8080/market.html) - 昇腾NPU资源列表
- [大模型服务](http://localhost:8080/maas.html) - 30+AI模型展示

## 文档

| 文档 | 用途 |
|------|------|
| [CLAUDE.md](CLAUDE.md) | 项目概述和功能说明 |
| [PROJECT-DESIGN.md](PROJECT-DESIGN.md) | 详细设计规范 |
| [QUICK-REFERENCE.md](QUICK-REFERENCE.md) | 开发快速参考 |

## 技术栈

- HTML5
- CSS3 (CSS Variables, Flexbox, Grid)
- Font Awesome 6.4.0
- 原生 JavaScript

## 原网站参考

- https://console.coreshub.cn
