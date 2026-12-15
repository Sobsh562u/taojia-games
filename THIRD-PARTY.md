# 第三方代码与许可证

> 主许可证 AGPL-3.0 只覆盖自写部分（入口页 `index.html`、`snake/`）。下面这些第三方游戏仍是各自的 MIT，不受主许可证影响。

本仓库包含的游戏各自保留原许可证与版权声明，全文在 `licenses/` 目录。

## emoji-mines/ — 表情扫雷

- 来源：[muan/emoji-minesweeper](https://github.com/muan/emoji-minesweeper)
- 许可证：MIT
- 版权：Copyright (c) 2019 Mu-An Chiou
- 全文：`licenses/emoji-mines-LICENSE.txt`
- 本项目改动：默认改用系统 emoji（不再请求 twemoji.maxcdn）；移除 service worker 注册、Google Analytics、Google Fonts 外链；页面底部加了来源与许可证链接。

## emoji-mines/twemoji.js — Twemoji

- 来源：Twitter, Inc.（随 emoji-minesweeper 一起分发）
- 许可证：MIT（文件头自带声明）
- 注意：本项目已把默认选项改成系统 emoji，这个文件只在用户手动勾选 "Twemoji" 时才会用到，且该选项需要访问 twemoji.maxcdn 才能显示图片。

## 2048/

- 来源：[gabrielecirulli/2048](https://github.com/gabrielecirulli/2048)
- 许可证：MIT
- 版权：Copyright (c) 2014 Gabriele Cirulli
- 全文：`licenses/2048-LICENSE.txt`
- 本项目改动：无（原样搬运，去掉了构建用的 Rakefile 与 meta 目录）。

## snake/ — 贪吃蛇

- 自写，与本仓库同许可（MIT）。
