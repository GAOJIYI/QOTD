# 每日一个为什么（QOTD）

> 每天一个好问题，打开一种新思路。

《每日一个为什么》专栏的静态站点：每期用一个真实案例，拆解游戏运营 / 商业化 / 私域背后的逻辑，并配一组自测题。

- 在线阅读：<https://gaojiyi.github.io/QOTD/>
- 测验：<https://gaojiyi.github.io/QOTD/quiz.html>

## 内容一览

| 期数 | 日期 | 主题 | 问题 |
| :---: | --- | --- | --- |
| 第 1 期 | 2026-07-09 | 私域运营 | 为什么很多游戏在做私域的时候，加了几万好友、拉了几十个群，结果一分钱都赚不到？ |
| 第 2 期 | 2026-07-10 | 游戏运营 | 为什么游戏公司要把玩家分成「大 R、中 R、小 R、免费玩家」，而不是用同一套活动服务所有人？ |
| 第 3 期 | 2026-07-10 | 游戏运营 | 为什么很多游戏明明口碑很好、玩家评价很高，但就是赚不到钱，甚至最后关服了？ |
| 第 4 期 | 2026-07-11 | 游戏运营 | 为什么几乎所有游戏都在做「限时活动」，而不直接把折扣或奖励永久化？ |
| 第 5 期 | 2026-07-13 | 游戏运营 | 为什么手游都做了「战令（Battle Pass）」，而不直接把奖励打包放进商城卖？ |
| 第 6 期 | 2026-07-15 | 游戏运营 | 为什么几乎每个手游都有「首充」——首次充值双倍、还只要 6 块？游戏公司图的是这 6 块钱吗？ |

共 6 期、12 道自测题。正文在 `articles/`，索引在 `index.json`，题库在 `quiz.json`。

## 项目结构

```text
.
├── index.html            首页：读 index.json 渲染列表，支持关键词搜索 + 标签筛选
├── article.html          详情页：article.html?id=001，按 index.json 取对应 md 渲染
├── quiz.html             测验页：读 quiz.json 随机抽题、逐项解析，进度存 localStorage
├── standalone.html       早期导出的单文件合集（内联第 1–3 期正文，双击即可离线打开）
├── index.json            文章索引：meta + items[]（issue / date / question / summary / tags / prev / next）
├── quiz.json             题库：12 道单选，每题带选项解析
├── articles/             每期正文，Markdown + YAML frontmatter
├── css/style.css         全站样式
├── js/app.js             首页与详情页逻辑
├── js/quiz.js            测验页逻辑
├── vendor/marked.min.js  Markdown 渲染（本地引入，CDN 兜底）
├── cover.png             分享封面（og:image，1200×630）
└── .nojekyll             告诉 GitHub Pages 不走 Jekyll
```

## 本地预览

页面用 `fetch()` 读取 `index.json` 和 `articles/*.md`，直接双击 html 会被浏览器拦截，需要起一个静态服务器：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 新增一期

1. 在 `articles/` 新建 `NNN-标题.md`，正文前带 YAML frontmatter（`issue` / `date` / `tags` / `theme`）
2. 在 `index.json` 的 `items` 末尾追加一条，同步 `meta.total`、`meta.updated_at`、`meta.tags`，补上上一期的 `next` 和这一期的 `prev`
3. （可选）在 `quiz.json` 的 `items` 里加 1–2 道题，同步 `meta`
4. 提交并推送 `main`，GitHub Pages 自动发布

## 技术栈

原生 HTML / CSS / JS，零构建、零依赖；唯一第三方库是 `vendor/marked.min.js`，随仓库分发。

## 部署

GitHub Pages，直接发布 `main` 分支根目录。`.nojekyll` 已就位，无需其他配置。
