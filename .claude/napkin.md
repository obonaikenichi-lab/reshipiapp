# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## User Directives (Highest Priority)
1. **[2026-12-07] お金がかかるものは勝手に進めない**
   Do instead: 有料プラン・お試し登録・従量課金・支払い方法の登録が絡むものは、金額と理由を伝えて必ず先に許可をもらう。無料で済む方法を優先する。
2. **[2026-12-07] カード情報・支払い情報には一切触れない**
   Do instead: カード番号や請求情報を見る・聞く・入力する操作はしない。必要な場面ではユーザー本人に操作してもらう。
3. **[2026-12-07] ユーザーはプログラミング不可。判断はClaudeに一任**
   Do instead: 選択肢を並べて聞かず、自分で判断して最後まで実行し、結果と理由を短く伝える。
4. **[2026-12-07] 返答は短く、専門用語を使わない（日本語）**
   Do instead: 結論を先に、箇条書き少なめ。必要な操作はコピペ1回で済む形にまとめる。
5. **[2026-12-07] 頼まれたものを勝手に増やさない**
   Do instead: 自分が「不要」と判断したものは入れない／作らない。曖昧な指示は解釈を1行で確認してから大きな作業に入る。

## Environment Guardrails
1. **[2026-12-07] クラウドの作業場所はユーザーのPCに触れない**
   Do instead: PCでの作業はPowerShellに貼る1行にまとめて渡す。手順は「どこに貼るか」「Enterを押す」まで書く。
2. **[2026-12-07] ユーザーのPCはWindowsのノートパソコン1台（PowerShell 5.1）**
   Do instead: git・Node.js・Claude Code・napkin/ponytail/context7/agent-skills は導入済み。キー操作よりマウス操作で案内する。winget はPowerShellを管理者で開いて使う（許可の窓が裏に隠れて止まるため）。
3. **[2026-12-07] Antigravity CLI（agy）はPCに導入済み。入れ先は %LOCALAPPDATA%\agy\bin**
   Do instead: 「agyが認識されない」と出たら、この場所をユーザーのPATHに足す1行を渡す。クラウド側は antigravity.google への接続が止められているので入れられない。
4. **[2026-12-07] クラウドで ~/.claude に入れたものはセッション終了で消える**
   Do instead: 残したい設定やスキルはリポジトリの `.claude/` に入れてコミットする。

## Project Notes
1. **[2026-12-07] レシピ帳は index.html 1枚のWebアプリ。gh-pages ブランチで公開**
   Do instead: 変更後は gh-pages にも反映する。github.io はこの作業場所から開けないので、確認はローカルのPlaywrightで行う。
