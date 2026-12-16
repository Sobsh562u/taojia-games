# 逃家游戏厅

`taojia.icu/games/` 那套网页小游戏的源码仓库，纯静态、零依赖、不联网，clone 下来直接开 `index.html` 就能玩。

## 里面有什么

| 目录 | 游戏 | 许可 |
|---|---|---|
| `emoji-mines/` | 表情扫雷（表情当地雷和旗子，棋盘与雷数可自定义） | MIT · [muan/emoji-minesweeper](https://github.com/muan/emoji-minesweeper) |
| `2048/` | 2048 原版（键盘 + 触屏滑动） | MIT · [gabrielecirulli/2048](https://github.com/gabrielecirulli/2048) |
| `snake/` | 贪吃蛇（20×20，滑屏 / 方向键 / 屏幕按键） | 自写，AGPL-3.0 |
| `memory/` | 记忆翻牌（16 张配 8 对，记步数与时间，有最佳记录） | 自写，AGPL-3.0 |
| `breakout/` | 打砖块（拖挡板接球，四排砖，三条命） | 自写，AGPL-3.0 |
| `whack/` | 打地鼠（30 秒一场，点地鼠加分，最佳成绩存本地） | 自写，AGPL-3.0 |
| `puzzle/` | 数字华容道（3×3 八数码，合法走法打乱，保证可解） | 自写，AGPL-3.0 |
| `pong/` | 乒乓球（Canvas 挡板对打，触屏拖动，先到 7 分） | 自写，AGPL-3.0 |

线上还有一款扫雷（四档难度）不在这个仓库里：它是 [lingyicute/YiMines](https://gitlab.com/lingyicute/YiMines) 的 fork，许可证 AGPL-3.0，单独放在 [Sobsh562u/YiMines](https://github.com/Sobsh562u/YiMines)。

## 本地跑

```bash
git clone https://github.com/Sobsh562u/taojia-games.git
cd taojia-games
# 直接双击 index.html，或者
python3 -m http.server 8080   # 然后打开 http://localhost:8080
```

## 改过的地方

- 表情扫雷：默认改成 Native emoji（原来走 twemoji.maxcdn，国内加载不出图）；去掉了 service worker 注册、Google Analytics 和 Google Fonts 外链，现在完全离线可用。
- 2048：只搬文件，代码未改。
- 贪吃蛇：自己写的。

## 许可证

自写部分（入口页 + 贪吃蛇）**AGPL-3.0**，见 [LICENSE](LICENSE)。自 2026-12-15 起生效，此前版本按 MIT 分发，旧全文见 [LICENSE-MIT-old.txt](LICENSE-MIT-old.txt)。

第三方游戏（表情扫雷、2048）保留各自的 MIT，版权与全文见 [THIRD-PARTY.md](THIRD-PARTY.md) 与 `licenses/`，不受主许可证覆盖。

按 AGPL 第 13 条：凡通过网络提供这些页面（例如把 `index.html` 与 `snake/` 挂到站点），页面上都保留指向本仓库的源码入口。
