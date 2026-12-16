# 叶子🍃 SideStore 合并源

把下面这个源加到 SideStore / AltStore，就能一次看到全部应用：

https://raw.githubusercontent.com/ggjff/sidestore-source/main/apps.json

包含：微光、知简、足扑、简雅、抖多（iOS 18）、TiebaPure、TiebaArc。

每 6 小时自动同步各应用自己的源（见 `.github/workflows/sync.yml` 与 `scripts/sync.py`），单个源暂时拉取失败时会保留该应用上一次的条目，不会从合并源里消失。原来的单个源不受影响，照常可用。

Telegram 频道：[叶子🍃](https://t.me/shuyezit)
