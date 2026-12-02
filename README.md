# marmot のマニフェスト集

サンプル構成やテストのための Marmot用マニフェスト集です。

- [Marmot ハンズオンチュートリアル](TUTORIAL.md)

## サーバーとネットワークの基本

- [defaultネットワークに繋がるサーバー](01_air-gapped_server/README.md)
- [ホストネットワーク上にIPを持ちアクセス可能なサーバー](02_host-bridge_server/README.md)
- [DHCPクライアントとしての仮想サーバー](03_server-as-dhcp-client/README.md)

## プライベートネットワークと接続方式

- [PCにインストールした VPN クライアント経由で、marmot内部のプライベートネットワークへ接続する](04-connect-via-openvpn/README.md)
- [クラスタ横断のプライベートネットワークに繋がったサーバー](05-private-cluster-network-server/README.md)
- [プライベートネットワークに繋がったサーバー](30_server-on-private-net/README.md)
- [プライベートネットワークに繋がった エアギャップのサーバー](31-server-in-air-gapped/README.md)
- [プライベートネットワークに繋がったサーバーにパブリックIPを設定する](32-private-network-server/README.md)

## ロードバランサー

- [アプリケーションロードバランサーでWebサーバーを負荷分散する](06_application-loadbalancer/README.md)
- [ネットワークロードバランサーでサービスを負荷分散する](07_network-loadbalancer/README.md)

## 認証とアクセス

- [rootパスワードの変更](10_change-user-password/README.md)
- [ssh-key を作成して、サーバーに公開鍵をセットしてログイン](11_ssh-login-with-key/README.md)
- [GitHub公開鍵を使ったログイン設定](12_ssh-login-with-github-key/README.md)

## イメージ管理

- [稼働中の仮想サーバーのOSイメージを保存する](20_save-machine-image/README.md)
- [マシンイメージのエクスポートとインポート](21_image-export-import/README.md)
- [クラウドイメージのインポート](22_import-cloud-image/README.md)

## ボリューム管理

- [ブートボリュームの拡大](40_expand-boot-volume/README.md)
- [永続ボリューム](41_volume-attach/README.md)
- [サーバーのマニフェストにボリューム作成も含める](42_volume-create-when-creating-server/README.md)
- [LVMのボリュームをアタッチする](43_lvm-volume/README.md)
- [iSCSIボリュームを利用する](44_iscsi-vol/README.md)

## 自動構築 (Ansible)

- [仮想マシン起動後に自動的に Ansible プレイブックを適用する](50-setup-ansible/README.md)
- [仮想マシンにdockerをインストール](51_ansible-docker/README.md)

## Kubernetes / アプリ構築

- [AnsibleでKubernetesクラスタを構築する](52_ansible-kubernetes/README.md)
- [Ansibleでdifyサーバーを構築する](53_ansible-dify/README.md)

## ドキュメント

- [mactl コマンドリファレンス](COMMAND_REFERENCE.md)

