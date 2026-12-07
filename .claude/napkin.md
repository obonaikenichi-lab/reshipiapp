# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## User Directives (Highest Priority)
1. **[2026-12-07] ユーザーはプログラミング不可。判断はClaudeに一任**
   Do instead: 選択肢を並べて聞かず、自分で判断して最後まで実行し、結果と理由を短く伝える。
2. **[2026-12-07] 返答は短く、専門用語を使わない（日本語）**
   Do instead: 結論を先に、箇条書き少なめ。必要な操作はコピペ1回で済む形にまとめる。
3. **[2026-12-07] 頼まれたものを勝手に増やさない**
   Do instead: 自分が「不要」と判断したものは入れない／作らない。曖昧な指示は解釈を1行で確認してから大きな作業に入る。

## Environment Guardrails
1. **[2026-12-07] クラウドの作業場所はユーザーのPCに触れない**
   Do instead: PCでの作業はPowerShellに貼る1行にまとめて渡す。ユーザーのPCには git が無い前提で winget を使う。
2. **[2026-12-07] クラウドで ~/.claude に入れたものはセッション終了で消える**
   Do instead: 残したい設定やスキルはリポジトリの `.claude/` に入れてコミットする。

## Project Notes
1. **[2026-12-07] レシピ帳は index.html 1枚のWebアプリ。gh-pages ブランチで公開**
   Do instead: 変更後は gh-pages にも反映する。github.io はこの作業場所から開けないので、確認はローカルのPlaywrightで行う。
