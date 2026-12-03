# 2333 小游戏 / 2333 Games

一个仿老式小游戏门户的导航站，收录别人做的好玩网站：趣味测试、小游戏、没用的网站、画画和音乐玩具。点一下卡片直接打开对方的网站。中文和英文可以在右上角切换。

An old-school portal that lists fun websites made by other people: quizzes, browser games, useless sites, art and music toys. Click a card to open the site. Chinese and English, switchable in the top-right corner.

- 整个站是 `index.html` 加一个数据文件 `sites.json`，没有构建步骤，没有数据库。
- `sites.json` 是批量收录的网站：2025 和 2026 两届 Vibe Jam 的公开参赛游戏，以及 GitHub 上 leereilly/games 清单里能在浏览器里玩的开源游戏。只收了检查时能打开的链接。
- 收录新网站：在 `index.html` 的 `EXT` 里加一行 `X(短名, 分类, 网址, [中文名, 中文简介], [英文名, 英文简介], [标签], 抽象指数, 封面图地址)`。
- 封面图用的是对方网站自己的分享图地址，加载不出来会自动换成彩色字块。
- 「本站自制」分类是站长自己写的小玩意，本体在 `GAMES` 里。
- 网站从 `gh-pages` 分支发布，改动要推到这个分支才会上线。
