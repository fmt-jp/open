# CLAUDE.md

このリポジトリは、FMT の自作 Web アプリを GitHub Pages で公開するためのものです。
Claude と C3PO（Muse）が交互に作業することがあるため、重要な変更点や約束はこのファイルに残してください。

## 公開ページ

- トップページ: https://fmt-jp.github.io/open/
- トップページの実体はルートの `index.html` です。
- アプリ一覧は `index.html` 内の `APPS` 配列で管理しています。新しいアプリやヘルプを追加したら、ここにもカードを追加してください。

## 構成の目安

- ルート直下の単体 HTML: 計算機やシミュレーターなど
- `exif-overlay-pwa/`: EXIF Overlay
- `fx-tracker/`: FX 資産管理アプリ
- `hanabi/`: HANABI 本体と操作ヘルプ
- `photo-editor-app/`: PixelVeil
- `rougo-sim/`: 老後資金シミュレーター２
- `torikoto/`: トリコト

## 作業時の約束

- 小さな修正は、ブランチや Pull Request を作らず、`main` へ直接まとめて反映してよいです。GitHub への書き込み許可の回数を減らすためです。
- 大きな変更や、事前に差分を確認したい変更は、ブランチを切って Pull Request を作り、内容を確認してから `main` にマージしてください。
- GitHub Pages への反映には数分かかることがあります。マージ直後に公開ページが古く見えても、まず時間を置いて再読み込みしてください。
- アプリの URL を変更した場合は、`index.html` の `APPS` 配列も合わせて更新してください。
- 重要な変更をしたら、このファイルの「作業記録」に日付と内容を追記してください。

## 作業記録

### 2026-12-19

- `index.html` に表示カラー選択を追加しました。ミント／オーシャン／バイオレット／サンセット／モノクロから選べ、選択は `localStorage` の `fmt-open-color-theme` に保存されます。ダークモードにも対応しています。（PR #2）
- HANABI の操作ヘルプを `hanabi/help.html` として追加し、`index.html` のアプリ一覧に「HANABI 操作ヘルプ」カードを追加しました。公開 URL は https://fmt-jp.github.io/open/hanabi/help.html です。（PR #3）
- 引き継ぎ用のこの `CLAUDE.md` を作成しました。（PR #4）
- 小さな修正は `main` へ直接反映する運用を決めました。
