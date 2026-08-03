# 个人网站设计实验 · 25 种独立风格

一套包含 **25 个设计上完全独立**的个人网站集合。每个站点都是单文件 `index.html`（CSS/JS 全部内嵌），零外部依赖、零构建步骤，可直接双击打开，也可独立部署。

## 快速开始

```bash
cd personal-sites
python -m http.server 8000
# 打开 http://localhost:8000
```

或直接打开 `personal-sites/index.html`，从目录页进入任意站点。

## 站点清单

| # | 站点 | 风格 |
|---|------|------|
| 01 | 林一 | 极简主义 |
| 02 | NEON_GHOST | 赛博朋克 |
| 03 | Evelyn Page | 复古打字机 |
| 04 | Sofia Ueno | 新拟态 |
| 05 | Aurora Chen | 玻璃拟态 |
| 06 | Studio Grid | 瑞士国际主义 |
| 07 | Andy Boom | 波普艺术 |
| 08 | 森山静 | 日式侘寂 |
| 09 | Doodle Di | 手绘涂鸦 |
| 10 | root@void | 科幻终端 |
| 11 | 陆远 | 杂志编辑 |
| 12 | Marco Memphis | 孟菲斯 |
| 13 | Adrien Noir | 暗黑奢华 |
| 14 | Willow Greene | 森系自然 |
| 15 | DATA·DEV | 数据仪表盘 |
| 16 | 墨白 | 东方水墨 |
| 17 | 8-BIT BOB | 像素游戏 |
| 18 | LENA FRAMES | 胶片摄影 |
| 19 | ARCH+ | 建筑蓝图 |
| 20 | RAW | 粗野主义 |
| 21 | 方宋 | 字体标本 / 思源宋体 |
| 22 | 陈伟 | 美国政府网站 / USWDS |
| 23 | 张伟 | 中国政府网站 |
| 24 | 王大为 | 苏联构成主义 |
| 25 | 李白 | 唐代风雅 / 诗仙 |

每个站点的详细设计说明见 [`personal-sites/README.md`](personal-sites/README.md)。

## 技术说明

- 零外部资源：字体使用系统字体栈，图形使用 CSS/SVG，音效使用 WebAudio。
- 每个站点内嵌独立的 CSS 设计系统与独立 JS 交互。
- 所有页面均为响应式布局。
