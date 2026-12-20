<p align="center">
  <img src="docs/icons/computer.svg" width="72" alt="Computer">
</p>

<h1 align="center">情報処理・AI学習</h1>

<p align="center">
  応用情報技術者試験・G検定対策を、流れるカードで楽しく反復学習。
</p>

<p align="center">
  <strong>780項目</strong> ・ <strong>重複なし</strong> ・ <strong>端末に合わせた周回時間・残り時間</strong>
</p>

<p align="center">
  <strong>日本語</strong> ・ <a href="README_EN.md">English</a>
</p>

<p align="center">
  <a href="https://oouchi1234567890.github.io/matrix-learning/"><strong>▶ 情報処理・AI学習を開く</strong></a>
  &nbsp;|&nbsp;
  <a href="https://oouchi1234567890.github.io/matrix-learning/index_en.html">Open English App</a>
</p>

![情報処理・AI学習のメイン画面](docs/images/matrix-learning-overview.png)

## <img src="docs/icons/book-open.svg" width="24" alt="Book Open"> このアプリについて

応用情報技術者試験やG検定に関連する情報処理・AIの学習項目を、マトリックス風のカードとして表示するブラウザアプリです。全780項目を一度ずつ表示してから再シャッフルするため、同じ周回内では内容が重複しません。

英語UIと英語コンテンツで学ぶ場合は、[English app](index_en.html)を開いてください。

各カードは1用語ずつ収録し、タイトルは1行、解説は画面幅に合わせて最大3行で表示します。解説は100文字以内です。日本語版と英語版は同じ780件を収録しています。

参照資料は、[JDLAのG検定シラバス](https://www.jdla.org/certificate/general/)（2024 v1.4）と[IPAの試験要綱・シラバス](https://www.ipa.go.jp/shiken/syllabus/gaiyou.html)（試験要綱 Ver.5.6、応用情報技術者試験シラバス Ver.7.2）です。シラバスの全用語を網羅するものではありません。

## <img src="docs/icons/bot.svg" width="24" alt="Bot"> 学習分野

| アイコン | 分野 | 項目数 |
|:---:|---|---:|
| <img src="docs/icons/bot.svg" width="22" alt="Bot"> | AI・G検定 | 324 |
| <img src="docs/icons/computer.svg" width="22" alt="Computer"> | 応用情報・基礎技術 | 157 |
| <img src="docs/icons/shield-check.svg" width="22" alt="Shield Check"> | セキュリティ | 70 |
| <img src="docs/icons/database.svg" width="22" alt="Database"> | ネットワーク・DB・クラウド | 110 |
| <img src="docs/icons/scale.svg" width="22" alt="Scale"> | 法務・倫理・マネジメント | 119 |
|  | **合計** | **780** |

## <img src="docs/icons/gauge.svg" width="24" alt="Gauge"> 主な機能

| アイコン | 機能 | 内容 |
|:---:|---|---|
| <img src="docs/icons/shuffle.svg" width="22" alt="Shuffle"> | 重複防止 | 780項目を出し切ってから再シャッフル |
| <img src="docs/icons/gauge.svg" width="22" alt="Gauge"> | 速度調整 | 0.25倍〜3.0倍。1周の予想時間も自動表示 |
| <img src="docs/icons/gauge.svg" width="22" alt="Gauge"> | 周回進捗 | 現在の周回・表示済み件数・割合をバーで表示 |
| <img src="docs/icons/pause.svg" width="22" alt="Pause"> | 一時停止 | 読みたいカードを現在位置で停止・再開 |
| <img src="docs/icons/palette.svg" width="22" alt="Palette"> | 配色変更 | 用語・意味・枠・背景・カード内部を個別設定 |
| <img src="docs/icons/maximize.svg" width="22" alt="Maximize"> | 全画面表示 | 学習画面をクリックして全画面へ切り替え |
| <img src="docs/icons/computer.svg" width="22" alt="Computer"> | スマホ対応 | 320px幅から操作パネルとカードを画面内へ自動配置 |
| <img src="docs/icons/pause.svg" width="22" alt="Pause"> | 自動非表示 | 5秒間操作がなければ一時停止以外の操作UIを非表示 |

## <img src="docs/icons/computer.svg" width="24" alt="Computer"> クイックスタート

1. このリポジトリをダウンロードまたはcloneします。
2. `index.html`をブラウザで開きます。
3. 右上で速度を調整し、学習を始めます。

外部ライブラリのインストールやビルド作業は不要です。`index.html`と`knowledge.js`は同じフォルダに置いてください。

## <img src="docs/icons/book-open.svg" width="24" alt="Book Open"> ドキュメント

- 画像付きの詳しい使い方：[操作ガイド](USER_GUIDE.md)
- このアプリを作成する日本語プロンプト：[PROMPT.md](PROMPT.md)
- English creation prompt: [PROMPT_EN.md](PROMPT_EN.md)
- English project page: [README_EN.md](README_EN.md)
- English user guide: [USER_GUIDE_EN.md](USER_GUIDE_EN.md)
- Lucideアイコンのライセンス：[Third-Party Notices](THIRD_PARTY_NOTICES.md)

## ファイル構成

```text
matrix-learning/
├─ index.html                 # 日本語版アプリ
├─ index_en.html              # 英語版アプリ
├─ knowledge.js               # 日本語学習データ
├─ knowledge_en.js            # 英語学習データ
├─ README.md                  # 日本語プロジェクト紹介
├─ README_EN.md               # 英語プロジェクト紹介
├─ USER_GUIDE.md              # 日本語画像付きガイド
├─ USER_GUIDE_EN.md           # 英語画像付きガイド
├─ PROMPT.md                  # 日本語作成プロンプト
├─ PROMPT_EN.md               # 英語作成プロンプト
└─ docs/
   ├─ images/                # 操作画面
   └─ icons/                 # Lucide SVGアイコン
```
