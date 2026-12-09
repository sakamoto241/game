# 🎮 sakamoto241 のゲーム集

ブラウザですぐ遊べる自作ゲーム集です。インストール不要で、スマホでも遊べます。

**▶ 一覧ページ：https://sakamoto241.github.io/game/**

## あそび

| | ゲーム | 内容 |
|---|---|---|
| <img src="screenshots/komugi.jpg" width="220"> | **[こむぎ堂](https://sakamoto241.github.io/game/komugi.html)** | パンを焼いて売って、屋台から町いちばんのパン屋を目指す放置ゲーム |
| <img src="screenshots/island.jpg" width="220"> | **[こもれび島ぐらし](https://sakamoto241.github.io/game/island.html)** | 本物の時間と季節で動く、どうぶつたちとの島ぐらしゲーム |
| <img src="screenshots/powa.jpg" width="220"> | **[ぽわぽわ探検隊](https://sakamoto241.github.io/game/powa.html)** | コンパスで探索して、属性バトルでぽわもんを捕まえて育てる絵本風モンスター収集RPG |
| <img src="screenshots/sukui.jpg" width="220"> | **[夜店すくい](https://sakamoto241.github.io/game/sukui.html)** | ポイが破れる前に金魚をすくってお椀へ。夏祭りの夜の金魚すくいゲーム |
| <img src="screenshots/fishing.jpg" width="220"> | **[潮騒フィッシング](https://sakamoto241.github.io/game/fishing.html)** | 防波堤から投げて、合わせて、やりとりする。リアルな手ごたえの釣りゲーム |
| <img src="screenshots/yumi.jpg" width="220"> | **[月下の忍](https://sakamoto241.github.io/game/yumi.html)** | 止まると手裏剣を投げる、和風の妖怪退治ローグライク |

## 勉強・SPI対策

| | ゲーム | 内容 |
|---|---|---|
| <img src="screenshots/goi.jpg" width="220"> | **[熟語ダンジョン](https://sakamoto241.github.io/game/goi.html)** | SPIの熟語を早押しで答えて、就活の魔物を倒すダンジョンRPG |
| <img src="screenshots/spi.jpg" width="220"> | **[公式スロット](https://sakamoto241.github.io/game/spi.html)** | SPIの公式を3秒で答えて覚える早押しゲーム |
| <img src="screenshots/tenp.jpg" width="220"> | **[点Pを捕まえろ](https://sakamoto241.github.io/game/tenp.html)** | 動く点Pを鉛筆で囲んで捕まえる、数学の小テスト風ゲーム |

## ファイル構成

```
index.html      ゲーム一覧ページ
komugi.html     こむぎ堂
island.html     こもれび島ぐらし
powa.html       ぽわぽわ探検隊
sukui.html      夜店すくい
fishing.html    潮騒フィッシング
yumi.html       月下の忍
goi.html        熟語ダンジョン
spi.html        公式スロット
tenp.html       点Pを捕まえろ
screenshots/    一覧と README 用のスクリーンショット
assets/sukui/   夜店すくいの画像
```

どのゲームも HTML ファイル1つで完結しています。ダウンロードしてブラウザで開くだけでも遊べます。

## ゲームを追加するとき

1. `新しいゲーム.html` を置く
2. `index.html` の `games` 配列に1行追加する
3. `screenshots/` に同じ名前の `.jpg` を置く
4. この README の表に1行追加する
