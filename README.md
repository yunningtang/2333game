# 2333 小游戏 / 2333 Games

能跑就行。一个仿老式小游戏门户的单页站，收录 vibe coding 出来的抽象小项目，点开就能直接玩。中文和英文可以在右上角切换。

If it runs, it ships. A single-page, old-school game portal for absurd vibe-coded projects that open and play in place. Switch between Chinese and English in the top-right corner.

- 整个站就是 `index.html` 一个文件，没有构建步骤，没有数据库。
- 加项目：在 `index.html` 脚本顶部的 `PROJECTS` 里加一行（`en` 填英文名和简介），再在 `GAMES` 里写本体，文字用 `L("中文", "English")`。
- 带「外链」角标的是别人的作品，点击跳转到原页面。
- 网站从 `gh-pages` 分支发布，改动要推到这个分支才会上线。
