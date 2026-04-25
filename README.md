# 宏策电缆 Hongce Cable — 官网前端 Demo

> 阶段一交付物：静态前端 Demo，用于客户确认页面结构、导航、内容布局及 SEO 框架。

🌐 **在线预览**：[GitHub Pages 链接待补充]

---

## 页面结构

| 页面 | 路径概念 | 状态 |
|------|----------|------|
| 首页 | `/` | ✅ |
| 产品中心（列表） | `/products` | ✅ |
| 产品详情页 | `/products/power-cable-yjv-0.6-1kv` | ✅ |
| 技术与服务 | `/tech-services` | ✅ |
| 市场营销 / 工程案例 | `/marketing` | ✅ |
| 宏策新闻（列表） | `/news` | ✅ |
| 新闻详情页 | `/news/hongce-completes-500kv-substation-uae-2025` | ✅ |
| 关于公司 + 资质证书 | `/about` | ✅ |
| 联系我们 | `/contact` | ✅ |

---

## 已实现功能

### 导航交互
- [x] 顶部主导航栏（固定，滚动后缩小）
- [x] 一级菜单 hover 展示二级下拉菜单（Products / Tech / Marketing / About）
- [x] 进入子页面后显示二级 Tab 栏
- [x] 详情页显示精简面包屑导航条（含返回上级链接）
- [x] EN / 中文 语言切换（前端 JS 切换文本）
- [x] 移动端汉堡菜单
- [x] 响应式布局（移动端优先）

### 首页模块
- [x] 全屏 Hero Banner（动态网格背景 + 几何装饰圆环动画）
- [x] 产品中心卡片组（4类）
- [x] 资质证书展示 Banner（3~5个核心证书）
- [x] 宏策新闻预览（3条）
- [x] Footer（社媒链接、导航、版权）

### 产品中心
- [x] 左侧筛选栏（电压等级 / 导体材质 / 芯数 / 认证，可点击切换）
- [x] 产品卡片列表（6个示例产品）
- [x] 二级 Tab 切换（Power / Control / Armored / Special）

### 产品详情页（方案 B：属性表 + 结构化解析）
- [x] 产品属性键值对表格（CMS 可配置标注）
- [x] `Product` JSON-LD Schema（基于属性表自动映射，页面内可视预览）
- [x] SEO 友好 URL Slug 展示 + CMS 可编辑说明

### 新闻详情页
- [x] `Article` JSON-LD Schema（含 author、publisher、datePublished）
- [x] URL Slug 展示 + CMS 说明

### 产品列表页
- [x] `ItemList` JSON-LD Schema

### SEO 基础框架
- [x] HTML5 语义化标签（header / nav / main / article / footer）
- [x] 每页独立 `<title>` 和 `<meta name="description">`（占位，标注从 CMS 读取）
- [x] 图片 `alt` 属性占位
- [x] JSON-LD 结构化数据：`Product` + `ItemList` + `Article`
- [x] SEO 友好 URL Slug 概念展示

### 设计风格
- [x] 亮色工业风（米白 + 正红 + 古铜金）
- [x] 宏策 Logo 原图嵌入（`mix-blend-mode: multiply` 融合白底）
- [x] CMS 可配置区域标注（⚙ 黄色徽章）

---

## 尚未实现（二期计划）

| 能力项 | 优先级 | 计划阶段 |
|--------|--------|----------|
| 多语言 SEO + hreflang 标签 | ⭐⭐⭐ | 首期必须规划 |
| 技术内容深度（白皮书 / 选型指南） | ⭐⭐⭐ | 上线后持续迭代 |
| AI Overview 优化（FAQPage Schema） | ⭐⭐ | 新闻/技术中心优先 |
| 主题权威内容集群（内链结构） | ⭐⭐ | 产品中心 + 技术中心 |
| 多媒体内容嵌入（真实图片/视频） | ⭐⭐ | 全站默认启用 |
| 实体 SEO（Organization Schema） | ⭐ | 关于页面 |
| 高级爬虫治理（robots.txt / sitemap） | ⭐ | 二期上线前完成 |

---

## 技术说明

- **技术栈**：纯静态 HTML / CSS / JavaScript，无框架依赖
- **字体**：Google Fonts（Bebas Neue + Cormorant Garamond + DM Sans）
- **Logo**：原图 base64 内嵌，单文件可独立运行
- **CMS 标注**：所有可后台配置的区域用 `⚙ CMS Configurable` 徽章标注
- **运行方式**：直接用浏览器打开 `index.html` 即可，无需服务器

---

## 本地运行

```bash
# 直接打开
open index.html

# 或用任意 HTTP 服务器
npx serve .
python3 -m http.server 8080
```

---

## 项目信息

- **客户**：宏策电缆有限公司 Hongce Cable Co., Ltd.
- **阶段**：Phase 1 — 前端 Demo
- **版本**：v1.0
- **最后更新**：2025-04
