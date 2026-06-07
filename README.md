# マイ課題 — ランディングページ

> Moodleの締切を、もう見逃さない。

iOSアプリ「マイ課題（MaiKadai）」の公式ランディングページ。

---

## 概要

このリポジトリは [マイ課題アプリ本体](https://github.com/Smilekun-byte/maikadai) の
公式紹介サイトです。Tesla公式サイトのミニマルな設計思想と、
Appleのタイポグラフィを参考にデザインしています。

---

## 構成

```
maikadai-website/
├── index.html              # トップページ（アプリ紹介・プライバシー）
├── usage.html              # 使い方（3ステップ + 詳細手順）
├── opensource.html         # オープンソース（MIT・技術スタック）
├── support.html            # サポート（FAQ・お問い合わせ）
├── screenshots/            # アプリのスクリーンショット
│   ├── app-icon.png        # アプリアイコン
│   ├── main.png            # 課題リスト画面
│   ├── calendar.png        # カレンダー画面
│   ├── detail.png          # 課題詳細画面
│   ├── courses.png         # 課程管理画面
│   ├── widget-small.png    # Small Widget
│   ├── widget-map.png      # 課題マップ Widget
│   └── widget-list.png     # 直近の課題 Widget
└── README.md
```

---

## ページ構成

### トップページ（index.html）

| セクション | 内容 |
|---|---|
| ヒーロー | アプリアイコン + タイトル + メイン画面スクショ |
| 問題提起（黒背景） | 「0:00締切トラップ」の物語 |
| カレンダー紹介 | 2カラム：説明文 × カレンダー画面 |
| メモ機能紹介（グレー背景） | 2カラム：詳細画面 × 説明文 |
| 課程カスタマイズ | 2カラム：説明文 × 課程管理画面 |
| ウィジェット紹介（グレー背景） | 3つのウィジェット（Small / Map / List） |
| プライバシー（黒背景） | 「01 / 02 / 03」3カラム |
| CTA | App Store / GitHub ボタン |
| フッター + 免責事項 | Instagramアイコン付き |

### サブページ

| ページ | 内容 |
|---|---|
| **使い方** | 3ステップ概要カード + 詳細手順（STEP 01-03）+ サポート誘導 |
| **オープンソース** | MITライセンスカード + 技術スタック4項目 + GitHub誘導 |
| **サポート** | よくある質問5項目 + GitHub Issues / Instagram / メール |

### 共通要素

- **ナビゲーションバー** — 固定ヘッダー、フロストガラス（スクロール時）
- **メニューオーバーレイ** — 白基調フロストガラス、6項目（マイ課題とは / 使い方 / サポート / オープンソース / 日本語 / プライバシー）
- **フッター** — Instagramアイコン付き（全ページ共通）
- **免責事項** — 全ページに掲載

---

## デザインシステム

### カラーパレット

| 用途 | カラー | HEX |
|---|---|---|
| 背景（メイン） | ホワイト | `#ffffff` |
| 背景（サブ） | ライトグレー | `#f4f4f4` |
| 背景（強調） | ブラック | `#171a20` |
| テキスト（メイン） | ダークグレー | `#171a20` |
| テキスト（サブ） | ミディアムグレー | `#5c5e62` |
| アクセント | テスラブルー | `#3e6ae1` |
| 警告（0:00トラップ） | オレンジ | `#e25a23` |

### タイポグラフィ

- フォント: **Noto Sans JP** (300, 400, 500, 600, 700)
- 見出し: 最大96px（`clamp(48px, 9vw, 96px)`）
- 本文: 17px
- letter-spacing: `-0.04em`（見出し）/ `-0.005em`（本文）

### 設計原則

1. **Apple風ミニマリズム** — 装飾を極力削ぎ落とす
2. **大胆なタイポグラフィ** — 文字そのものをビジュアルに
3. **大きな余白** — セクション間140px、コンテンツ間80px
4. **実画面スクショ** — モックではなく本物のUIを使用
5. **日本語コメント** — HTML内のコメントは日本語で記述（コードは英語）

---

## 技術スタック

- **HTML5** + **CSS3**（vanilla）
- **JavaScript**（素のJS、フレームワーク不使用）
- **Noto Sans JP**（Google Fonts）
- **Intersection Observer API**（スクロールアニメーション）

依存パッケージなし。すべての `.html` ファイルはブラウザで直接開けます。

---

## ローカルで確認する方法

### ローカルサーバーで開く（推奨）

```bash
# クローン
git clone https://github.com/Smilekun-byte/maikadai-website.git
cd maikadai-website

# Python 3
python3 -m http.server 8000

# Node.js
npx serve

# その後 http://localhost:8000 にアクセス
```

---

## スクリーンショットの更新

アプリのUIをアップデートしたら、`screenshots/` 内の画像を差し替えます。

### 撮影ガイドライン

- **デバイス**: iPhone 15 / 16 シリーズ推奨
- **時刻**: 9:41（Apple純正の慣例）
- **バッテリー**: 100%が理想
- **ステータスバー**: アンテナ・WiFi表示が綺麗な状態
- **解像度**: 元のスクショサイズのまま（リサイズ不要）

### 最適化スクリプト

画像サイズが大きすぎる場合は以下で圧縮：

```bash
python3 -c "
from PIL import Image
import os
for f in os.listdir('screenshots'):
    if f.endswith('.png'):
        img = Image.open(f'screenshots/{f}')
        if img.width > 1000:
            ratio = 1000 / img.width
            img = img.resize((1000, int(img.height * ratio)), Image.LANCZOS)
        img.save(f'screenshots/{f}', 'PNG', optimize=True)
"
```

---

## 関連リポジトリ

- **アプリ本体**: [github.com/Smilekun-byte/maikadai](https://github.com/Smilekun-byte/maikadai)
- **このサイト**: [github.com/Smilekun-byte/maikadai-website](https://github.com/Smilekun-byte/maikadai-website)

---

## 免責事項

本サイトで紹介しているマイ課題アプリは、Moodle公式とは無関係の非公式ツールです。
本アプリの利用により生じた学業上の損失について、開発者は一切の責任を負いません。
詳細は[アプリ本体のREADME](https://github.com/Smilekun-byte/maikadai/blob/main/README.md)を参照してください。

---

## ライセンス

## License

マイ課題 is licensed under [AGPL-3.0](LICENSE).

If you would like to use this code in a proprietary product,
please contact us for a commercial license.

📩 Instagram DM: [@maikadai](https://www.instagram.com/maikadai)
