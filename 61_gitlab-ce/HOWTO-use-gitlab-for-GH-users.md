# GitHubユーザーのための GitLab 入門

GitHubの経験があれば、「Pull Request → Merge Request」などの用語の読み替えと、CI/CDの違いを押さえるだけで大半は使えます。

## 1. 用語の対応

| GitHub | GitLab | 補足 |
|---|---|---|
| Organization | Group | Subgroupで階層化できる |
| Repository | Project | Issue、CI、レジストリもまとめた単位 |
| Pull Request | Merge Request（MR） | 番号は `!12`（Issueは `#12`） |
| Actions | GitLab CI/CD | `.gitlab-ci.yml` に記述 |
| Self-hosted runner | GitLab Runner | |
| Secrets / Variables | CI/CD Variables | Masked、Protectedを指定できる |
| Gist | Snippets | |
| `gh` | `glab` | 公式CLI |

## 2. 基本の流れ

Git操作は同じです。HTTPSならPersonal Access Token、またはSSH鍵で認証します。

```bash
git clone git@gitlab.com:<group>/<project>.git
cd <project>
git switch -c feature/xxx
# 編集
git commit -am "Add xxx"
git push -u origin feature/xxx
```

MRは、push後に表示されるURLか画面から作成します。CLIなら次のとおりです。

```bash
glab auth login
glab mr create --fill
glab ci status
```

説明欄に `Closes #12` と書くと、デフォルトブランチへのマージ時にIssueが閉じます。

## 3. CI/CD（違いが一番大きい部分）

リポジトリ直下に `.gitlab-ci.yml` を置きます。

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

stages: [test, build]

test:
  stage: test
  image: alpine:latest
  script:
    - echo "run tests"

build:
  stage: build
  image: alpine:latest
  script:
    - echo "build"
```

| 観点 | GitHub Actions | GitLab CI/CD |
|---|---|---|
| 定義ファイル | `.github/workflows/` に複数 | `.gitlab-ci.yml` が起点（`include` で分割） |
| 実行順 | `needs` で指定 | `stages` の順（`needs` も可） |
| 実行条件 | `on`、`if` | `rules`、`workflow` |
| 再利用 | Marketplaceのaction | `include`、CI/CD Components |
| ジョブ間のファイル受け渡し | upload/download-artifact | `artifacts:` |

## 4. つまずきやすい点

- **mainへ直接pushできない:** デフォルトブランチは保護されていて、通常はMaintainer以上の権限が必要です。
- **CI変数が空になる:** Protected指定の変数は、保護されたブランチやタグのパイプラインにしか渡りません。
- **ジョブがpendingのまま:** 使えるRunnerがないか、`tags` が一致していない可能性があります。
- **機能が見当たらない:** プラン（Free / Premium / Ultimate）で使える機能が違います。

まずは試用プロジェクトで「ブランチ → MR → パイプライン → マージ」を一周するのがおすすめです。GitHub Actionsの既存ワークフローがあれば、`.gitlab-ci.yml` への書き換えもできます。