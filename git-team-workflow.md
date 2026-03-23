# チーム開発のGitフロー 完全解説

---

## PHASE 0: Issueで「何をやるか」を管理する

Issueとは「タスク・バグ・要望」を記録するチケットのこと。
**コードを書く前に必ずIssueを作る**のがチーム開発のルール。

**GitHub画面でIssueを作成する:**
```
1. GitHubリポジトリの「Issues」タブを開く
2. 「New issue」ボタンをクリック
3. タイトルと内容を書いて「Submit new issue」
   → Issue番号（例: #12）が自動で振られる
```

**コマンドで作成する:**
```bash
# Issueを作成する
gh issue create \
  --title "メールアドレスのバリデーションを追加する" \
  --body "## 背景
現在、不正なメールアドレスでも登録できてしまう。

## やること
- validateEmail()関数を実装する
- 既存のvalidateUser()に組み込む
- エラーメッセージを日本語にする"

# Issueの一覧を見る
gh issue list

# 特定のIssueの詳細を見る（番号を指定）
gh issue view 12
```

**Issueを使うメリット:**
```
・「誰が・何を・なぜやるか」がチーム全員に見える
・ブランチ名やPRにIssue番号を付けると自動でリンクされる
・マージ時に「Closes #12」と書くとIssueが自動でクローズされる
```

**Issue番号をブランチ名に入れる（推奨）:**
```bash
# Issue #12 の作業なら、ブランチ名に番号を入れる
git checkout -b feature/12-add-email-validation
#                     ↑ Issue番号を入れると追跡しやすい
```

---

## PHASE 1: リーダーが土台を作る

```bash
# 新しいフォルダを作成
mkdir my-project
cd my-project

# このフォルダをGitの管理下に置く
# （.gitという隠しフォルダが作られ、履歴管理が始まる）
git init

# CLAUDE.mdやsettings.jsonを作成する
# ...（ファイル作成）...

# 「どのファイルをコミットに含めるか」を選ぶ
# . は「全ファイル」という意味
git add .

# 選んだファイルを「確定」して履歴に保存する
# -m の後ろがコミットのタイトル（変更内容のメモ）
git commit -m "チーム開発の土台を作成"

# GitHubにリポジトリを先に作成しておく（GitHub画面で）
# 作成したリポジトリをリモート（origin）として登録する
git remote add origin https://github.com/チーム名/my-project.git

# ローカルの履歴をGitHubに送る
# -u は「次回からgit pushだけで済むようにする」設定
git push -u origin main
```

**この時点の状態:**
```
GitHub（クラウド）: main ブランチに土台ファイルがある
自分のPC:          同じ内容がある
メンバーのPC:      まだ何もない
```

---

## PHASE 2: メンバーが参加する

```bash
# GitHubからプロジェクト全体をダウンロードする
# （フォルダごとコピーされる）
git clone https://github.com/チーム名/my-project.git

# ダウンロードされたフォルダに入る
cd my-project
```

**この時点の状態:**
```
GitHub（クラウド）: main ブランチ
自分のPC:          main ブランチ（GitHubと同じ内容）
```

---

## PHASE 3: メンバーが機能を開発する

```bash
# 作業用の「ブランチ（枝）」を作って移動する
# mainブランチを直接触らないのがルール
# -b は「作成して移動」という意味
git checkout -b feature/add-email-validation
#                ↑ ブランチ名（何の作業かわかる名前にする）
```

**ブランチのイメージ:**
```
main    ●─────────────────────  ← 本番。触らない
              ↓ ここで枝分かれ
feature ●─●─●  ← ここで安心して作業できる
```

```bash
# ...コードを書く...

# 変更したファイルを確認する
git status
# → 赤字で「まだaddしていないファイル」が表示される

# 変更内容の詳細を確認する
git diff
# → 追加行は緑(+)、削除行は赤(-)で表示される

# コミットに含めるファイルを選ぶ
git add src/validators/user.ts
git add src/validators/user.test.ts
# または全部まとめて: git add .

# addした内容を確認する（緑字になっていればOK）
git status

# 確定して履歴に保存する
git commit -m "メールアドレスのバリデーション機能を追加"
```

**コミットのイメージ:**
```
feature ●─●─● ← 新しいコミットが積み重なっていく
         ↑ ↑ ↑
         │ │ └ "メールバリデーション追加"（今回）
         │ └── "テストを追加"
         └──── "バリデーター関数の骨組み作成"
```

---

## PHASE 4: GitHubにpushしてPRを作る

```bash
# ローカルのブランチをGitHubに送る
# origin = GitHub のこと
# feature/add-email-validation = 送るブランチ名
git push -u origin feature/add-email-validation
```

**この時点の状態:**
```
GitHub: main ブランチ（元のまま）
        feature/add-email-validation ブランチ（今pushしたもの）← NEW
自分のPC: feature/add-email-validation ブランチ
```

```bash
# PRを作成する（gh コマンド）
gh pr create \
  --title "メールアドレスのバリデーション機能を追加" \
  --body "## 変更内容
- validateEmail()関数を追加
- 既存のvalidateUser()に統合
- 日本語エラーメッセージ対応

## テスト
- 単体テスト12件追加、全件pass"
```

**PRのイメージ:**
```
「このfeatureブランチをmainに入れていいですか？」
という申請書をGitHubに出す
```

---

## PHASE 5: リーダーがレビューしてマージする

**GitHub画面でレビュー:**
```
・変更されたファイルと差分を確認
・気になる箇所にコメントを書く
・問題なければ「Approve（承認）」ボタンを押す
```

**コマンドでも確認できる:**
```bash
# PRの一覧を見る
gh pr list

# PRの内容を確認する（PR番号を指定）
gh pr view 42

# PRのコードをローカルで動かして確認する
gh pr checkout 42
```

**マージ:**
```bash
# PRをマージする（featureをmainに取り込む）
gh pr merge 42 --merge

# または GitHub画面の「Merge pull request」ボタンを押す
```

**マージ後の状態:**
```
main    ●──────────────────●  ← featureの変更が取り込まれた
              ↓             ↑
feature       ●─●─●─────────  ← mainに合流した
```

---

## PHASE 6: 全員がmainを最新にする

```bash
# mainブランチに戻る
git checkout main

# GitHubの最新状態をダウンロードして反映する
# （マージされた変更が手元に来る）
git pull origin main

# 作業が終わったfeatureブランチを削除する（任意）
git branch -d feature/add-email-validation
```

---

## 全体のまとめ

```
【起点】Issue作成:
  gh issue create               ← 「何をやるか」を登録

リーダー（初回のみ）:
  git init → git add → git commit → git push（main）

メンバー参加（初回のみ）:
  git clone

メンバー開発（毎回）:
  gh issue create               ← まずIssueを作る（#12 など）
  git checkout -b feature/12-xxx ← Issue番号をブランチ名に入れる
  （コードを書く）
  git add → git commit          ← 変更を記録
  git push                      ← GitHubに送る
  gh pr create（"Closes #12"を本文に書く） ← PR申請＆Issueと紐付け

リーダーレビュー:
  gh pr view → コメント → Approve

マージ:
  gh pr merge                   ← mainに取り込む＆Issue自動クローズ

全員更新:
  git checkout main
  git pull                      ← 最新を受け取る
```

---

**一番重要なルール:**
> `main` ブランチは直接触らない。
> 必ず `feature/xxx` ブランチで作業 → PR → マージ の流れを守る。
