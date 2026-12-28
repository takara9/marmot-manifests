一番簡単なのは、`glab auth login` を実行して対話形式で答える方法です。

## 対話形式

```bash
glab auth login
```

| 質問される項目 | 選び方 |
|---|---|
| 接続先 | GitLab.com、またはセルフマネージドのホスト名 |
| 認証方式 | Web（ブラウザ）かToken |
| Gitのプロトコル | SSHかHTTPS |

ブラウザのないサーバーでは、Tokenを選ぶのが簡単です。

## Personal Access Tokenの作成

1. GitLab画面の右上のアイコンから **Edit profile** → **Access tokens** を開く
2. スコープは `api` と `write_repository` を指定する
3. 有効期限を設定して作成し、表示されたトークンを控える（再表示できません）

## 非対話形式（スクリプトやサーバー向け）

標準入力で渡すと、トークンがコマンド履歴に残りません。

```bash
# ファイルから読み込む
glab auth login --hostname gitlab.com --stdin < token.txt

# 環境変数を使う（CIなど）
read -rs GITLAB_TOKEN && export GITLAB_TOKEN
export GITLAB_HOST=gitlab.example.com   # セルフマネージドの場合
```

## 確認とログアウト

```bash
glab auth status
glab auth logout --hostname gitlab.com
```

## 注意点

- **保存先:** 通常は `~/.config/glab-cli/config.yml` です。平文で保存される場合があるので、権限に注意してください。
- **プライベートCAを使うサーバー:** 証明書エラーが出るときは、CA証明書を指定します。
  ```bash
  glab config set ca_cert /path/to/ca.crt --host gitlab.example.com
  ```
- **SSHを使う場合:** 公開鍵をGitLabに登録し、`ssh -T git@gitlab.com` で接続を確認します。


---
# GitLab へ ssh 公開鍵を登録する方法

`https://gitlab.lab.internal/-/user_settings/ssh_keys` にアクセスする。


## WebGUIから登録

右上のアイコン → **Edit profile** → 左メニューの **SSH Keys** から登録します。

1. 手元の端末で公開鍵を表示し、1行すべてをコピーします。
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
2. **SSH Keys** の画面で **Add new key** を押します。
3. 次の項目を入力します。

   | 項目 | 入力内容 |
   |---|---|
   | Key | コピーした公開鍵（`ssh-ed25519` で始まる） |
   | Title | 端末名など |
   | Usage type | **Authentication & Signing**（通常はこのまま） |
   | Expiration date | 有効期限 |

4. **Add key** を押します。
5. 端末から接続を確認します。
   ```bash
   ssh -T git@gitlab.com
   ```
   `Welcome to GitLab` と表示されれば成功です。

**SSH Keys** がメニューに見当たらない場合は、URL `https://gitlab.com/-/user_settings/ssh_keys` を直接開いてください（セルフマネージドはホスト名を置き換えます）。GitLabのバージョンによって、メニュー名や配置が少し違うことがあります。

---
## コマンドラインからのログイン方法


| 環境 | 入力する値 |
|---|---|
| WebもSSHも `gitlab.lab.internal`（一般的） | そのまま Enter |
| SSHだけ別のホスト名 | そのホスト名（例: `ssh.gitlab.lab.internal`） |

SSHのポートが22以外の場合は、ここではなく `~/.ssh/config` で指定するのが確実です。

```
Host gitlab.lab.internal
  User git
  Port 2222
  IdentityFile ~/.ssh/id_ed25519
```

この後は、おおよそ次のように進みます（版によって順番や文言が違います）。

| 質問 | おすすめ |
|---|---|
| ログイン方法 | **Token**（Webログインはセルフマネージドだと追加設定が必要） |
| Gitのプロトコル | **SSH**（公開鍵を登録済みの場合） |
| APIのプロトコル | **HTTPS** |

証明書エラー（`x509: certificate signed by unknown authority`）が出たら、CA証明書を指定してからログインし直してください。

```bash
glab config set ca_cert /path/to/ca.crt --host gitlab.lab.internal
```


```bash
ubuntu@ws1:~/$ glab auth login --hostname gitlab.lab.internal
- Signing into gitlab.lab.internal

The minimum required scopes are 'api' and 'write_repository'.
Generate a personal access token at https://gitlab.lab.internal/-/user_settings/personal_access_tokens/legacy/new?scopes=api,write_repository
On GitLab 18.8 and earlier, use https://gitlab.lab.internal/-/user_settings/personal_access_tokens?scopes=api,write_repository instead.
- glab config set -h gitlab.lab.internal git_protocol ssh
✓ Configured Git protocol.
- glab config set -h gitlab.lab.internal api_protocol https
✓ Configured API protocol.
✓ Logged in as takara
✓ Stored your credentials in the operating system keyring.
✓ Configuration saved to /home/ubuntu/.config/glab-cli/config.yml
  - Host: gitlab.lab.internal
✓ Default host set to gitlab.lab.internal
```

```bash
ubuntu@ws1:~/$ glab auth status
gitlab.lab.internal
  ✓ Logged in to gitlab.lab.internal as takara (keyring)
  ✓ Git operations for gitlab.lab.internal configured to use ssh protocol.
  ✓ API calls for gitlab.lab.internal are made over https protocol.
  ✓ REST API Endpoint: https://gitlab.lab.internal/api/v4/
  ✓ GraphQL Endpoint: https://gitlab.lab.internal/api/graphql/
  ✓ Token found in operating system keyring: **************************
```

```bash
ubuntu@ws1:~/$ glab auth logout --hostname gitlab.lab.internal
```

