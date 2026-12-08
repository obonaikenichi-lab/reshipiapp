# CLAUDE.md

## 役割分担（ユーザーの指示・最優先）
- **Claude = 設計とチェック担当**：何を作るか・どう作るかを決め、Gemini への作業指示を書き、出来上がったものを確認して直させる。
- **Gemini = 実際の作業担当**：コードを書く・ファイルを作る・文章を作るなどの手を動かす作業は Gemini に任せる。
- Claude が自分で直接コードを書くのは、Gemini が動かないときや、ごく小さな修正だけにする。その場合はユーザーにそう伝える。

## Gemini の動かし方
- この作業場所には Gemini CLI（`gemini` コマンド）が入っている。入っていなければ `npm install -g @google/gemini-cli`。
- 合言葉（APIキー）は作業場所の設定に保存してあり、通信時に自動で付く。コマンド側にはダミー値を渡す：
  `GEMINI_API_KEY=dummy GEMINI_CLI_TRUST_WORKSPACE=true gemini -p "作業指示" --yolo`
- 指示は「目的・触るファイル・完成の条件」を具体的に書く。終わったら Claude が中身と動作（Playwright など）を確認し、問題があれば Gemini に直させる。
- 無料枠で使う。有料の設定や支払い登録には触れない（.claude/napkin.md の指示に従う）。
