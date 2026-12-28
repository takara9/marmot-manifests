# テストユーザーの追加

場所はGitLabのバージョンで違います。18.5以降は画面の右上にあるので、前の回答の「左下」は古い画面の説明でした。

| バージョン | Adminの場所 |
|---|---|
| 18.5以降 | 右上の **Admin** |
| 17.3〜18.4 | 左サイドバーの一番下の **Admin**（新ナビゲーション有効時は右上） |

**URLを直接開くのが確実です。**

```
https://gitlab.lab.internal/admin/users       # ユーザー一覧
https://gitlab.lab.internal/admin/users/new   # ユーザー作成
```

## URLでも開けない（404になる）場合

ログイン中のアカウントに**管理者権限がありません**。次のどちらかで対応します。

- **`root` でログインする:** Linuxパッケージ版の初期パスワードは、サーバーの `/etc/gitlab/initial_root_password` にあります（インストールから24時間を過ぎると、自動で削除されることがあります）。
- **`root` のパスワードを再設定する:** GitLabサーバー上で実行します。
  ```bash
  sudo gitlab-rake "gitlab:password:reset[root]"
  ```

自分が管理者かどうかは、次のコマンドでも確認できます（管理者なら `true`）。

```bash
glab api user | jq '.is_admin'
```

