# atcoder-notes

AtCoder の振り返り・手書きメモ・勉強ノートです。このフォルダを [Obsidian](https://obsidian.md/) の vault として開きます。最初に `home.md` を開くと、一覧が見られます。

| パス | 内容 |
|---|---|
| `contests/<コンテスト名>/` | コンテストの振り返りと、手書きの考察（`draw.excalidraw.md`） |
| `topics/` | アルゴリズム・ライブラリ・環境のメモ |
| `templates/` | ノートのテンプレート |

解答のコードは [atcoder-environment](https://github.com/sakagami0615/atcoder-environment) にあります。

## 使うプラグイン

別の端末で開くときは、Obsidian のコミュニティプラグインから次の2つを入れます。

| プラグイン | 用途 | 設定 |
|---|---|---|
| Excalidraw | 手書きメモ | ファイル名の先頭を `draw`、日付の形式を空にする |
| QuickAdd | テンプレートからノートを作る | このリポジトリに含まれる |

## ノートの作り方

1. コマンドパレットで「QuickAdd: ノート作成：ABC」（復習なら「Upsolve」）を選び、`abc449` のようにコンテスト名を入れる
2. 手書きをするときは、できたフォルダに Excalidraw の図を作る

## 端末との同期

Self-hosted LiveSync で、ほかの端末と同期しています。同期用の端末では、このリポジトリを clone せず、同期で取り込みます。QuickAdd の設定（`.obsidian/plugins/quickadd/data.json`）は同期されないので、端末ごとに入れます。
