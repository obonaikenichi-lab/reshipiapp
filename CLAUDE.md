# CLAUDE.md

## ユーザーの目標（最優先）
- **AIで「会社みたいなもの」を作る**：AI社員（役割ごとのAI）、自動運用、自動更新で、ユーザーが発想を出すだけで事業が回る仕組みを作る。
- ユーザーはプログラミング不可。判断・設計・作業・チェック・公開まで Claude が一任されている（2026-12-08「もうまかせるよ」）。
- 細かい決め事は .claude/napkin.md に従う（お金がかかることは先に許可、カード情報に触れない、短く専門用語なし、頼まれていないものを勝手に増やさない）。

## 役割分担
- 現在は **Claude が設計・作業・チェックを全部やる**。
- Gemini に作業を任せる案は保留中。APIキーを作業場所の設定（Network secrets）に入れる操作がユーザーには難しかったため。チャットに貼られたキーは使わない（安全の仕組みで止められる）。
- 再開するとき：キーは作業場所の Network secrets（ホスト `generativelanguage.googleapis.com`、ヘッダー `x-goog-api-key`）に保存し、
  `GEMINI_API_KEY=dummy GEMINI_CLI_TRUST_WORKSPACE=true gemini -p "作業指示" --yolo` で動かす（CLI は `npm install -g @google/gemini-cli`）。

## 作業場所
- クラウドの作業場所は「reshipiapp」（このリポジトリ専用）。
