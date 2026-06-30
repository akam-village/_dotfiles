---
applyTo: "frontend/**/*"
---

# Frontend Instructions

適用先: React フロントエンド

- フロントエンドは Vite + React + TypeScript として扱う。
- ログ検索、フィルタ、集計、分析データ作成は backend API へ寄せる。
- API 型は `frontend/src/types/`、API 呼び出しは `frontend/src/api/` または feature 配下へ置く。
- 共通 UI は `frontend/src/components/`、画面単位は `frontend/src/pages/`、機能単位は `frontend/src/features/` に置く。
- デザイン資産は `frontend/src/styles/design-system.css` と `frontend/DESIGN.md` を基準にする。
- UI 文言は日本語でよい。`console.*` の出力は英語にする。
