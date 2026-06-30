---
applyTo: "**"
---

# Directory Structure Instructions

適用先: ディレクトリ構成に関わる変更

- `frontend/`: Vite + React + TypeScript の UI。
- `backend/`: FastAPI + SQLite の API。
- `backend/data/`: SQLite DB 置き場。`backend/data/logs.db` は実データであり、Git 管理対象にしない。
- `bin/`: Windows 向けローカル起動補助コマンド。
- `dev/spec/`: 設計判断や作業メモ。
- `.github/instructions/`: GitHub Copilot 向け指示。
- 既存の責務分離方針は `dev/spec/architecture.md` を優先して参照する。
- ルート直下には DB、一時ファイル、生成キャッシュ、旧実装ディレクトリを置かない。
