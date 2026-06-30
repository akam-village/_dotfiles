---
applyTo: "backend/**/*.py"
---

# Backend Instructions

適用先: FastAPI バックエンド

- FastAPI + SQLite 構成を維持する。
- 本物の SQLite DB は `backend/data/logs.db`。ルート直下や `data/` に DB を作らない。
- SQL は `backend/app/repositories/` と `backend/app/db/` に閉じ込める。
- ログの意味付け、status 推定、metadata 生成、summary 生成は `backend/app/services/log_normalizer.py` に置く。
- ダッシュボードや分析用の集計は `backend/app/services/analytics.py` に置き、frontend 側へ再分散しない。
- HTTP ルーティングは `backend/app/api/routes/` に分ける。
- API パスは `/api/logs`, `/api/dashboard`, `/api/analytics` を維持する。
- コンソール出力は英語にする。
