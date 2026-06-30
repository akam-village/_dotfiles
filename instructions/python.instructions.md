---
applyTo: "backend/**/*.py"
---

# Python Instructions

適用先: Python / FastAPI

- DB 接続は `backend/app/db/connection.py:get_connection()` を使う。
- 新しいログ取得や保存の入口は `backend/app/repositories/log_repository.py` に置く。
- ログ正規化は `backend/app/services/log_normalizer.py`、集計は `backend/app/services/analytics.py` に置く。
- API ルーティングは `backend/app/api/routes/` に追加する。
- コンソール出力は英語にする。
