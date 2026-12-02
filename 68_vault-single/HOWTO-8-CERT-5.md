# メールサーバー (mail.labo.local) の TLS 証明書を Vault で発行する

[HOWTO-4-CA-2.md](HOWTO-4-CA-2.md) の中間CA（`pki_int`）から、メールサーバーのサーバー証明書を発行して設定する手順です。Grafana 版は [HOWTO-8-CERT-4.md](HOWTO-8-CERT-4.md)、GitLab 版は [HOWTO-8-CERT-1.md](HOWTO-8-CERT-1.md) を参照してください。

| 項目 | 値 |
|---|---|
| メールサーバー | `mail.labo.local`（192.168.1.12、[82_mail-server](../82_mail-server/README.md)、サーバー名 `mail`） |
| Vault | `vault.labo.local`（192.168.1.251） |
| 発行元 | `pki_int` のロール `labo-local` |
| 証明書 / 秘密鍵 | `/etc/mail-server/tls/server.crt` / `/etc/mail-server/tls/server.key` |
| CA 証明書 | `/etc/mail-server/tls/ca.crt`（Root CA。Roundcube が IMAPS / SMTP の証明書検証に使用） |

> 本書は手順書です。実環境での発行・設定は実施していません。本番に適用する前に動作を確認してください。

## 0. 構成について

メールサーバーの Postfix（SMTP 25 / 587 / 465）、Dovecot（IMAP 143 / 993）、Apache（Roundcube の HTTPS 443）は、**同じ証明書と秘密鍵のファイル**を参照します（[82_mail-server](../82_mail-server/README.md) の `mail_tls_dir`）。

```text
/etc/mail-server/tls/server.crt   ← Postfix / Dovecot / Apache が参照（証明書 + 中間CA）
/etc/mail-server/tls/server.key   ← 同上（root:root 0600）
/etc/mail-server/tls/ca.crt       ← Roundcube が参照（Root CA）
```

Playbook の既定（`mail_tls_mode: selfsigned`）は、メールサーバー上にプライベート CA を作って証明書を自動発行します。Vault の証明書を使うには `mail_tls_mode: provided` に切り替え、Playbook が証明書・秘密鍵・CA 証明書を配置します。手順 3 の方法で配置し、Playbook を再実行するときは、`selfsigned` のままだと証明書が上書きされるため、手順 4 の設定を必ず行ってください。

## 1. 前提

- `pki` / `pki_int` とロール `labo-local` が作成済みであること（[HOWTO-4-CA-2.md](HOWTO-4-CA-2.md)）。
- `mail.labo.local` が DNS で `192.168.1.12` に解決でき、[82_mail-server](../82_mail-server/README.md) の手順でメールサーバーが稼働していること。
- Vault CLI、`jq`、`openssl` が利用でき、`pki_int/issue/labo-local` に証明書を発行できる権限でログインできること。
- クライアントが Root CA を信頼していること（[HOWTO-4-CA-3.md](HOWTO-4-CA-3.md)）。本リポジトリでは [playbook/files/root_ca.crt](playbook/files/root_ca.crt) を使用します。CA を更新した場合は、現在の発行元に対応する Root CA を使用してください。

`labo-local` は `allowed_domains="labo.local"`、`allow_subdomains=true`、`max_ttl=720h` のため、`mail.labo.local` はそのまま発行できます。TTL は最大 30 日です。自動更新は設定しないため、期限前に必ず再発行してください。

## 2. Vault で証明書を発行する

Vault サーバー、または `VAULT_ADDR` を設定した ws1 などで実行します。JSON に秘密鍵が含まれるため、ファイル作成前に `umask 077` を設定します。リポジトリのディレクトリには作成せず、ホームディレクトリ配下に作成してください。

```bash
# Vault サーバー以外で実行する場合
export VAULT_ADDR="https://vault.labo.local:8200"
vault status

vault login

umask 077
mkdir -p ~/mail-tls
chmod 700 ~/mail-tls
cd ~/mail-tls

vault write -format=json pki_int/issue/labo-local \
  common_name="mail.labo.local" ip_sans="192.168.1.12" \
  ttl=720h private_key_format=pkcs8 > mail.json
```

`VAULT_CACERT` が必要な場合や、Snap 版 Vault CLI の注意点は、[HOWTO-8-CERT-4.md](HOWTO-8-CERT-4.md) の手順 2 を参照してください。発行に失敗した場合は、空の `mail.json` を使って抽出処理を続けないでください。

`ip_sans` は、IP アドレスで接続する場合にも検証できるようにする指定です。DNS 名だけで接続するなら省略できます。`private_key_format=pkcs8` で、パスフレーズなしの PEM 秘密鍵を取得します。

メールサーバーは証明書と中間CAをまとめた**フルチェーン**を提示する必要があります。証明書を先頭に、`ca_chain`（中間CA、Root CA）を連結して取り出します。

```bash
jq -er '.data.certificate, (.data.ca_chain[])' mail.json > mail.labo.local.crt
jq -er '.data.private_key' mail.json > mail.labo.local.key
chmod 600 mail.json mail.labo.local.key

openssl x509 -in mail.labo.local.crt -noout -subject -issuer -dates -ext subjectAltName
openssl pkey -in mail.labo.local.key -check -noout
```

SAN に `DNS:mail.labo.local` が含まれることを確認します。

> `ca_chain` に Root CA が含まれる場合も、そのまま連結して問題ありません。Postfix / Dovecot / Apache はクライアントへ証明書のチェーンを提示します。

## 3. 証明書をメールサーバーへ配置する

Playbook（手順 4）を使うため、Ansible を実行するマシン（リポジトリを持つマシン）に、証明書と秘密鍵をコピーします。Vault サーバーなど別のマシンで発行した場合は、権限を制限して転送します。

```bash
# Ansible を実行するマシンで実行
umask 077
mkdir -p ~/mail-tls
chmod 700 ~/mail-tls
scp ubuntu@vault.labo.local:mail-tls/mail.labo.local.crt \
    ubuntu@vault.labo.local:mail-tls/mail.labo.local.key ~/mail-tls/
chmod 600 ~/mail-tls/mail.labo.local.key
```

Root CA は、リポジトリの [playbook/files/root_ca.crt](playbook/files/root_ca.crt) を使います。Root CA の秘密鍵は転送しません。

Ansible を使わず、メールサーバー上で直接配置することもできます。この場合も、手順 4 の `provided` 設定をしておかないと、Playbook 再実行時に証明書が上書きされます。

```bash
scp ~/mail-tls/mail.labo.local.crt ~/mail-tls/mail.labo.local.key \
    68_vault-single/playbook/files/root_ca.crt ubuntu@mail.labo.local:

ssh ubuntu@mail.labo.local
sudo install -m 0644 -o root -g root mail.labo.local.crt /etc/mail-server/tls/server.crt
sudo install -m 0600 -o root -g root mail.labo.local.key /etc/mail-server/tls/server.key
sudo install -m 0644 -o root -g root root_ca.crt /etc/mail-server/tls/ca.crt
rm -f mail.labo.local.key

sudo postfix check
sudo doveconf -n > /dev/null
sudo apache2ctl configtest
sudo systemctl restart postfix dovecot apache2
```

## 4. Playbook を `provided` モードで実行する（推奨）

[82_mail-server](../82_mail-server/README.md) の Playbook は、`mail_tls_mode: provided` のとき、`mail_tls_cert_src` と `mail_tls_key_src`（Ansible 実行マシン上のファイル）を `server.crt` / `server.key` として配置し、`mail_tls_ca_src` を `ca.crt` として配置します。配置後に Postfix / Dovecot / Apache を再起動します。

秘密鍵のパスをリポジトリに書き込まないよう、コマンドラインの `-e` で渡します。`mail_tls_ca_src` に Root CA を指定すると、Roundcube が Dovecot / Postfix の証明書を検証するときの CA として使われます。

```bash
cd 82_mail-server
ansible-playbook -i playbook/hosts.yaml playbook/install.yaml \
  --ask-vault-pass -e @secrets.yaml \
  -e mail_tls_mode=provided \
  -e mail_tls_cert_src=$HOME/mail-tls/mail.labo.local.crt \
  -e mail_tls_key_src=$HOME/mail-tls/mail.labo.local.key \
  -e mail_tls_ca_src=$PWD/../68_vault-single/playbook/files/root_ca.crt
```

`--ask-vault-pass -e @secrets.yaml` は、SMTP リレー（Brevo）の SMTP key を渡すために必要です（[82_mail-server の README](../82_mail-server/README.md) の「SMTP key を Ansible Vault で保存する」を参照）。

毎回指定したくない場合は、`playbook/group_vars/all.yaml` に次を追記します。秘密鍵そのものはリポジトリに保存せず、パスだけを書いてください。

```yaml
mail_tls_mode: provided
mail_tls_cert_src: "{{ lookup('ansible.builtin.env', 'HOME') }}/mail-tls/mail.labo.local.crt"
mail_tls_key_src: "{{ lookup('ansible.builtin.env', 'HOME') }}/mail-tls/mail.labo.local.key"
mail_tls_ca_src: "{{ playbook_dir }}/../../68_vault-single/playbook/files/root_ca.crt"
```

## 5. 動作を確認する

リポジトリルートで、Root CA とホスト名を検証して接続します。`Verify return code: 0 (ok)` になれば成功です。

```bash
CA=68_vault-single/playbook/files/root_ca.crt

# SMTP submission (STARTTLS)
openssl s_client -connect mail.labo.local:587 -starttls smtp \
  -servername mail.labo.local -verify_hostname mail.labo.local \
  -verify_return_error -CAfile $CA </dev/null

# SMTPS (TLS)
openssl s_client -connect mail.labo.local:465 \
  -servername mail.labo.local -verify_hostname mail.labo.local \
  -verify_return_error -CAfile $CA </dev/null

# IMAP (STARTTLS) / IMAPS (TLS)
openssl s_client -connect mail.labo.local:143 -starttls imap \
  -servername mail.labo.local -verify_hostname mail.labo.local \
  -verify_return_error -CAfile $CA </dev/null
openssl s_client -connect mail.labo.local:993 \
  -servername mail.labo.local -verify_hostname mail.labo.local \
  -verify_return_error -CAfile $CA </dev/null

# Roundcube (HTTPS)
curl --fail --show-error --cacert $CA -o /dev/null -w '%{http_code}\n' https://mail.labo.local/
```

使用中の証明書が Vault の発行元になっているかは、次で確認できます。

```bash
openssl s_client -connect mail.labo.local:993 -servername mail.labo.local </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer -enddate
```

SMTP の送信確認は、証明書検証を有効にした状態で行います。

```bash
swaks --server mail.labo.local --port 587 --tls --tls-verify \
  --tls-ca-path $CA \
  --auth LOGIN --auth-user admin@labo.local --from admin@labo.local --to admin@labo.local
```

ブラウザーで `https://mail.labo.local/` を開き、警告が出る場合は、[HOWTO-4-CA-3.md](HOWTO-4-CA-3.md) に従ってクライアントへ Root CA を登録してください。メールクライアントも、Root CA を信頼するよう設定します。

配置と疎通確認に成功した後は、発行元の `~/mail-tls/mail.json` と、不要になった `mail.labo.local.key` のコピーを削除してください。秘密鍵をリポジトリに保存・コミットしないでください。メールサーバー上の `/etc/mail-server/tls/server.key` は、運用中のため削除しません。

## 6. 証明書を更新する

期限前に手順 2〜4 を繰り返します。証明書と秘密鍵は必ずセットで入れ替えます。Playbook は、ファイルが変わると Postfix / Dovecot / Apache を再起動します。手動で配置した場合は、手順 3 の `systemctl restart` を実行してください。

```bash
# メールサーバーで期限を確認
sudo openssl x509 -in /etc/mail-server/tls/server.crt -noout -enddate
```

再起動後に手順 5 で確認します。自動更新は本書では設定しません。ACME を利用する場合は [HOWTO-5-ACME-1.md](HOWTO-5-ACME-1.md) 以降を参照し、更新後の配置と各サービスの再起動も自動化してください。

## 7. トラブルシューティング

| 症状 | 原因と対処 |
|---|---|
| `common name ... not allowed by this role` | `labo-local` が `labo.local` のサブドメインを許可しているか確認する。 |
| `unable to get local issuer certificate` / `unknown authority` | 証明書に `ca_chain` を連結しているか、接続元が現在の Root CA を信頼しているか確認する。 |
| `certificate is not valid for ...` | SAN と接続先が一致していない。`mail.labo.local` で接続する。 |
| Playbook が `mail_tls_cert_src` 等のエラーで失敗する | `provided` モードでは、証明書と秘密鍵の両方のパスが必須。パスが Ansible 実行マシン上に存在するか確認する。 |
| Playbook 実行後に自己署名の証明書に戻る | `mail_tls_mode` が `selfsigned` のまま。手順 4 のとおり `provided` を指定する。 |
| Dovecot が起動しない | `sudo doveconf -n` と `sudo journalctl -u dovecot -n 100 --no-pager` で確認。証明書と秘密鍵が異なる発行の組み合わせでないか確認する。 |
| Postfix が TLS を開始できない | `sudo postfix check` と `sudo journalctl -u postfix -n 100 --no-pager` を確認する。 |
| Roundcube にログインできない（証明書エラー） | `/etc/mail-server/tls/ca.crt` が Root CA になっているか確認する。`mail_tls_ca_src` を指定せずに `provided` を使うと、Roundcube は CA ファイルを使用しない。 |
| `private key does not match public key` | 異なる発行時の証明書と秘密鍵を組み合わせている。JSON から同じ組を取り出して再配置する。 |

参考: [82_mail-server の TLS 証明書](../82_mail-server/README.md#tls-証明書)
