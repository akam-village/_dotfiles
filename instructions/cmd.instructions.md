---
applyTo: "**/*.cmd"
---

# CMD Instructions

適用先: Windows CMDファイル

- コメント（`::` 行）および表示メッセージ（`echo`）は英語にする。
  - 理由: cmd.exe は UTF-8 の日本語バイト列を Shift-JIS として誤解析し、コメント行をコマンドとして実行してしまうため。
  - global.instructions の「コードコメントは日本語」はソースコード（.py/.ts 等）を対象とし、.cmd ファイルはこのルールを上書きする。
- 絶対パスを直書きせず、`%~dp0` からプロジェクトルートを解決する。
- 環境変数 `LOG_VIEWER_PORT` が指定されている場合は尊重する。
- `setlocal` / `endlocal` を使い、呼び出し元の環境を汚さない。
