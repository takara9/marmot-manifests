# glabコマンドのインストール

公式リリースのパッケージを使うと、新しい版を入れられます（要 `curl` と `jq`、amd64 / arm64）。

## Linux（公式リリース版）

**1. 共通の準備**
```bash
VER=$(curl -fsSL "https://gitlab.com/api/v4/projects/gitlab-org%2Fcli/releases/permalink/latest" | jq -r .tag_name | sed 's/^v//')
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
BASE="https://gitlab.com/gitlab-org/cli/-/releases/v${VER}/downloads"
```

**2. ダウンロード、検証、インストール**

Ubuntu / Debian
```bash
PKG="glab_${VER}_linux_${ARCH}.deb"
curl -fLO "$BASE/$PKG" && curl -fLO "$BASE/checksums.txt"
grep " $PKG\$" checksums.txt | sha256sum -c - && sudo apt install "./$PKG"
```

AlmaLinux / RHEL
```bash
PKG="glab_${VER}_linux_${ARCH}.rpm"
curl -fLO "$BASE/$PKG" && curl -fLO "$BASE/checksums.txt"
grep " $PKG\$" checksums.txt | sha256sum -c - && sudo dnf install "./$PKG"
```

## パッケージマネージャー

| 環境 | コマンド | 備考 |
|---|---|---|
| macOS / Linux / WSL | `brew install glab` | 公式サポート |
| Windows | `winget install glab.glab` | |
| Alpine | `apk add glab` | communityリポジトリが必要 |
| Ubuntu | `sudo apt install glab` | 版が古いことがある |

## 確認と初期設定

```bash
glab --version
glab auth login    # セルフマネージドは --hostname <FQDN> を付ける
glab auth status
```

認証にPersonal Access Tokenを使う場合は、`api` と `write_repository` のスコープを付けてください。

公式のインストール手順ページは取得できなかったため、上のダウンロード手順は実機で未検証です。404になる場合は、[リリースページ](https://gitlab.com/gitlab-org/cli/-/releases)で実際のファイル名を確認してください。



