# Azure VM 1 台に ONLYOFFICE、Nextcloud + Collabora、AppFlowy を構築する

Ubuntu Server に 3 製品を同居させ、Azure の DNS 名 1 個と HTTPS のポート番号で接続先を選ぶ。PC のブラウザーから直接利用する。AppFlowy は製品付属の Nginx を使い、VM 共通のリバースプロキシは設置しない。

| 用途 | ブラウザーの入口 | VM 側の受け口 |
|---|---|---|
| Nextcloud + Collabora | `https://<DNS名>/` | AIO 配下の Apache/Caddy、TCP 443 |
| AppFlowy | `https://<DNS名>:8443/app` | VM 8443 → AppFlowy の nginx:443 |
| ONLYOFFICE | `https://<DNS名>:8444/` | VM 8444 → onlyoffice-apps:443 |
| AIO 管理 | `https://<パブリックIP>:8080/` | VM 8080 → マスターコンテナ:8080（自己署名 HTTPS） |

### コマンドと入力例の読み方

`bash` のコマンドは SSH 接続した Ubuntu VM で実行する。ブラウザーの URL に出てくる `<DNS名>` と `<パブリックIP>` は、Azure ポータルに表示された自分の値に山括弧ごと置き換える。NSG 表の `203.0.113.10/32` と `198.51.100.20/32` は接続元端末のグローバル IP に置き換える。本文どおりの構成なら、ポート番号は記載値のまま使える。

「そのまま実行」は、その欄に記載した前提でコマンドを書き換えずに使えるという意味。対話入力やエディターを含む欄は説明に沿って 1 操作ずつ進める。

## 1. Azure の VM・ネットワーク・メール基盤を用意する

1. Azure ポータルで使用するサブスクリプションを選び、PoC 用のリソースグループを作る。検証時のリージョンは Japan East。
2. 「仮想マシン」から Ubuntu Server 24.04 LTS の VM を作る。検証機は 4 vCPU・16 GiB、OS ディスク 64 GiB。管理用の SSH 公開鍵を登録する。
3. 「ネットワーク」で仮想ネットワーク、サブネット、ネットワークインターフェース、NSG を選ぶ（新規作成も可）。静的な Standard パブリック IPv4 をインターフェースに関連付ける。
4. パブリック IP リソースの「構成」で DNS 名ラベルを保存し、「概要」の完全な DNS 名を控える。以下の `<DNS名>` はこの同じ値を指す。
5. VM のネットワーク設定で、対象のネットワークインターフェース（NIC）に関連付けた NSG 名を確認する。次の例を使って受信規則を設定する。

### Azure ポータルでの NSG 設定例

以下は、この PoC の最終構成を新規に作る場合の入力例。実際に適用されていた優先度や送信元範囲は未確認。対象 VM 専用の NIC に NSG を関連付ける想定とする。

1. Azure ポータルの検索で「ネットワーク セキュリティ グループ」を開き、対象 NSG →「設定」→「受信セキュリティ規則」→「追加」を選ぶ。
2. 各行に共通の値は **ソース ポート範囲** `*`、**宛先** `Any`、**サービス** `Custom`、**プロトコル** `TCP`、**アクション** `許可`。下表のポート番号は **宛先ポート範囲** に入力する。
3. 表の IP は文書用の例。管理者の `203.0.113.10/32` と参加者の `198.51.100.20/32` を、各端末がインターネットに出るときのグローバル IP に置き換える。複数の IP はカンマで区切る。

| 優先度（例） | 規則名（例） | ソースの種類 | ソースに指定する値 | 宛先ポート範囲 | 用途 |
|---:|---|---|---|---|---|
| 100 | Allow-SSH-Admin | IP Addresses | `203.0.113.10/32` | `22` | 管理者の SSH |
| 110 | Allow-AIO-Admin | IP Addresses | `203.0.113.10/32` | `8080` | AIO 管理画面 |
| 120 | Allow-HTTP-ACME | Service Tag | `Internet` | `80` | ONLYOFFICE の証明書発行・更新 |
| 130 | Allow-HTTPS | IP Addresses → Service Tag | 初期は `203.0.113.10/32`、第 4 章の直前に `Internet` に変更 | `443` | 初期は ONLYOFFICE 管理者登録、切替後は Nextcloud と証明書検証 |
| 140 | Allow-PoC-Apps | IP Addresses | `203.0.113.10/32,198.51.100.20/32` | `8443,8444` | 管理者・参加者の AppFlowy と ONLYOFFICE |

**既存規則の確認。** VM 作成時に `Any → 22` などの許可が作成されていたら、その規則のソースを絞る。制限付きの許可を足すだけでは、既存規則で許可された他の送信元も接続できる。優先度は空いている番号を使い、数値の小さい規則から評価されることを踏まえて既存の拒否規則も確認する。サブネットと NIC の両方に NSG がある場合は、両方で許可が必要。NIC の「有効なセキュリティ規則」で結果を確認する。

**メールの送信。** TCP 587 は VM から `smtp.azurecomm.net` への送信に使う。既定のインターネット送信許可が有効なら、587 用の規則追加は不要。送信を制限している環境では「送信セキュリティ規則」側で SMTP 宛ての TCP 587 を許可する。

[Microsoft Learn：NSG の規則を追加する](https://learn.microsoft.com/ja-jp/azure/virtual-network/manage-network-security-group) ／ [規則の優先度と既定の動作](https://learn.microsoft.com/ja-jp/azure/virtual-network/network-security-groups-overview)

### SMTP 資格情報を用意する

1. Azure で **Email Communication Services** を作り、ドメインのプロビジョニングで Azure 管理ドメインを追加する。送信元の一覧で **MailFrom アドレス**を控える。
2. **Communication Services** の「ドメイン」で上記ドメインを接続し、状態 `Connected` を確認する。
3. SMTP 用の Entra アプリを登録してクライアントシークレットを作成し、**値**を保管する。Communication Services の IAM でそのアプリに送信用の権限を付与する。公式手順の組み込みロールは `Communication and Email Service Owner`。送信先への TCP 587 が許可されていることを確認する。同リソースの「SMTP ユーザー名」でこのアプリを関連付ける。

## 2. Ubuntu と Docker を準備する

VM に SSH で接続する。検証時の環境は Ubuntu 24.04.5 LTS、スワップ 6 GiB、Docker Engine 29.10.1、Compose v5.8.1。OS ディスクとスワップの容量を確認し、[Docker 公式の Ubuntu 導入手順](https://docs.docker.com/engine/install/ubuntu/#install-using-the-apt-repository) に従って Docker Engine と Compose プラグインを導入する。

**そのまま実行（VM）**　Docker 導入後、一般ユーザーの Bash で実行する。`/` は OS ディスクの空き容量を確認する指定。

```bash
free -h
df -h /
sudo docker version
sudo docker compose version
```

以降のシェル操作は VM 上で行う。`<…>` は自身の環境の値に置き換える。

## 3. ONLYOFFICE を導入して 8444 に配置する

ONLYOFFICE は Community のインストーラーで Apps、Document Server、MySQL、OpenSearch の 4 コンテナを起動した。当日のインストーラー引数は確認できなかったため、次は同じ構成を新規に作るための公式コマンド例。DNS を VM に向け、80・443 を空けてから実行する。

**実行時に入力（VM）**　書き込み可能なディレクトリで、最初の `read` を実行して DNS 名だけを入力する（例 `poc.example.com`。実際には Azure の完全な DNS 名を使う）。次の `read` には証明書の連絡先メールを入力してから、残りの行を同じシェルで実行する。`$host` と `$cert_email` は入力値を参照するため、コマンド内の変数名はそのままでよい。

```bash
read -rp 'Azure の完全な DNS 名: ' host
read -rp '証明書の連絡先メール: ' cert_email
curl -fSLO https://download.onlyoffice.com/apps/apps-install.sh
sudo bash apps-install.sh docker --deployment-mode standalone \
  --letsencryptdomain "$host" --letsencryptmail "$cert_email"
sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

`https://<DNS名>/` を開き、初回画面で管理者を登録する。この段階では ONLYOFFICE が 443 を使用する。

`/app/onlyoffice/.env` の `EXTERNAL_PORT_HTTPS` を `8444` に変更する。行がなければ `EXTERNAL_PORT_HTTPS=8444` を追記する。設定を保存してから Apps コンテナだけを再作成する。

**1 操作ずつ実行（VM）**　`sudo -i` で root シェルに入り、Compose ファイルのあるディレクトリに移動する。標準配置なら `/app/onlyoffice` のままでよい。`nano .env` で上記の値を保存し、エディターを閉じてから `docker compose` を実行する。`exit` の後の確認は一般ユーザーで行う。

```bash
sudo -i
cd /app/onlyoffice
nano .env
docker compose config --quiet &&
  docker compose up -d --no-deps onlyoffice-apps
docker compose ps onlyoffice-apps
exit
sudo ss -lnt 'sport = :443'
```

`docker compose ps` で `8444->443/tcp` を確認し、`https://<DNS名>:8444/` でログインする。`ss` の 443 行が見出しだけになったら Nextcloud に進む。HTTP の 80 は ONLYOFFICE に残す。

## 4. Nextcloud AIO と Collabora を 443 に配置する

第 1 章の NSG 規則 `Allow-HTTPS` のソースを `Service Tag` → `Internet` に変更し、TCP 443 で証明書検証を受けられる状態にする。新規 VM でマスターコンテナを起動する。8080 を公開する前に、NSG の許可元が管理者 IP に限定されていることを確認する。

**そのまま実行（新規 AIO、VM）**　第 3 章を終え、443・8080 が空いており、同名のマスターコンテナが存在しない場合に使う。`0.0.0.0` は待受アドレスなので VM のパブリック IP に書き換える必要はない。コンテナ名とボリューム名もこのまま使用する。

```bash
sudo docker run -d \
  --init \
  --name nextcloud-aio-mastercontainer \
  --restart always \
  --publish 8080:8080 \
  --env APACHE_PORT=443 \
  --env APACHE_IP_BINDING=0.0.0.0 \
  --volume nextcloud_aio_mastercontainer:/mnt/docker-aio-config \
  --volume /var/run/docker.sock:/var/run/docker.sock:ro \
  ghcr.io/nextcloud-releases/all-in-one:latest
```

手元の PC で初期設定する。

1. `https://<パブリックIP>:8080/` を開く。AIO の初期画面に表示されたパスフレーズを控え、**Open Nextcloud AIO login** でログインする。
2. 更新を求められた場合はマスターコンテナを更新し、管理画面を開き直す。
3. ドメイン欄に Azure の DNS 名を入力する。Office Suite で **Nextcloud Office powered by Collabora Online** を選び、コンテナを起動する。起動中は **Starting** や **Running** が表示される。
4. AIO が案内する Nextcloud の初期管理者資格情報で、PC のブラウザーから Nextcloud にログインする。ここまでのログイン成功を確認した。

## 5. AppFlowy を 8443 に配置する

一般ユーザーのホームディレクトリで公式リポジトリを取得する。

**そのまま実行（VM）**　一般ユーザーのホームディレクトリで、新規クローン時に実行する。すでに取得済みならそのディレクトリに移動して次の設定へ進む。

```bash
git clone https://github.com/AppFlowy-IO/AppFlowy-SelfHost-Commercial.git
cd AppFlowy-SelfHost-Commercial
cp -n deploy.env .env
```

`.env` を開き、`FQDN=<AzureのDNS名>:8443`、`SCHEME=https`、`WS_SCHEME=wss` を設定する。`GOTRUE_ADMIN_EMAIL` と `GOTRUE_ADMIN_PASSWORD` に管理者情報を入力し、`GOTRUE_JWT_SECRET`、`POSTGRES_PASSWORD`、`AWS_ACCESS_KEY`、`AWS_SECRET` をそれぞれ固有の値に変更する。これらは新規導入時の設定。

**ファイルを手動編集（VM）**　AppFlowy のリポジトリ直下で、各行を 1 つずつ実行する。`.env` では `<AzureのDNS名>` を山括弧ごと自分の DNS 名に置き換え、管理者メール・パスワード・各秘密値を自分の環境用に設定する。保存して閉じたら、次のファイルを開く。

```bash
nano .env
nano docker-compose.yml
```

`docker-compose.yml` の `services.nginx.ports` で 80 の行を削除し、HTTPS の行を次の形にする。他のサービス定義はそのまま使う。

**YAML の編集例**　次の 2 行は `docker-compose.yml` の `services` → `nginx` 内にある既存の `ports` 欄を置き換える内容。シェルでの実行は不要。この構成では `8443:443` のまま使う。左側が VM で公開するポート、右側がコンテナ内のポート。

```yaml
    ports:
      - "8443:443"
```

ONLYOFFICE で取得した同じ DNS 名の証明書を配置する。VM の AppFlowy クローン内で実行する。公開リポジトリに載せるファイルはこの手順書だけとし、作業用クローン内の `.env` や上書きした秘密鍵をコミットしない。

**パス確認後に実行（VM）**　AppFlowy のリポジトリ直下で実行する。コピー元の `/app/onlyoffice/certs/letsencrypt/live/apps/` が実際の証明書配置先と異なる場合は、最初の 2 行のコピー元を修正する。コピー先はこの配布版の Nginx が参照するパス。2 件のコピーが両方成功してから `docker compose` に進む。

```bash
sudo install -m 644 /app/onlyoffice/certs/letsencrypt/live/apps/fullchain.pem docker/nginx/ssl/certificate.crt
sudo install -m 600 /app/onlyoffice/certs/letsencrypt/live/apps/privkey.pem docker/nginx/ssl/private_key.key
sudo docker compose config --quiet && sudo docker compose up -d
sudo docker compose ps
```

`https://<DNS名>:8443/app` を PC から開き、設定した管理者でログインする。無料 PoC の AppFlowy は通常ログインを使用する。

## 6. Nextcloud と ONLYOFFICE に Entra SSO を設定する

製品ごとにエンタープライズアプリを作成する。SP はログイン先の製品、IdP は本人確認を行う Entra を指す。SP メタデータは、製品自身が公開する識別子と SAML 応答の受信 URL（ACS）を記した XML。

### Nextcloud

1. ローカル管理者で「アプリ」から **SSO & SAML authentication** を有効化。「管理者設定 → SSO と SAML 認証」で組み込み SAML 認証を選ぶ。設定中は管理者セッションを残す。ローカルログイン入口は `https://<DNS名>/login?direct=1`。
2. Entra 管理センター → **エンタープライズ アプリケーション → 新しいアプリケーション → 独自のアプリケーションの作成**。名前を `Nextcloud PoC` とし、ギャラリーにないアプリを選んで作成。「シングル サインオン → SAML」を開く。
3. 「属性とクレーム」で新規クレーム `nextcloud_uid` を追加。名前空間は空、ソース属性は `user.objectid`。「ユーザーとグループ」でテストユーザーを割り当てる。
4. Nextcloud に下表を設定し保存する。初回ログインで新しいユーザーを作る場合は「既存ユーザーのみ」に限定する設定をオフにする。

| Nextcloud の設定項目 | Entra の値・入力内容 |
|---|---|
| UIDをマップする属性 | `nextcloud_uid` |
| IdPエンティティの識別子 | Microsoft Entra 識別子 |
| SPが認証要求メッセージを送信するIdPのURLターゲット | ログイン URL |
| IdPの公開X.509証明書 | このエンタープライズアプリのアクティブな「証明書（Base64）」の PEM 全文 |
| 署名と暗号化が必要 | 「このSPによって受信された`<saml:Assertion>`要素が署名されるための要件を示します」に該当するスイッチをオン。Entra の署名オプションでは SAML アサーションを署名対象に含める |

5. Nextcloud の「メタデータXMLをダウンロード」で SP メタデータを取得する。Entra の「基本的な SAML 構成」で `entityID` を **識別子**、`AssertionConsumerService` の `Location` を **応答 URL** に登録する。入力が先に必要な場合の典型例は `https://<DNS名>/apps/user_saml/saml/metadata` と `https://<DNS名>/apps/user_saml/saml/acs`。実際のメタデータと最終照合する。
6. プライベートウィンドウを開き Nextcloud から SSO を開始する。割り当てたアカウントのファイル一覧が開けば成功。

### ONLYOFFICE

`https://<DNS名>:8444/` のポータルに管理者で入り、「設定 → 統合 → シングルサインオン」を開く。Entra に ONLYOFFICE 用のアプリを作成し、ONLYOFFICE の SP メタデータにある識別子・ACS URL を登録する。公開 URL を含む項目では `:8444` が残っていることを確認する。Entra のフェデレーションメタデータ XML を ONLYOFFICE に読み込み、「名」「姓」「メールアドレス」に Entra の `givenname`、`surname`、`emailaddress` の各クレーム名を対応付ける。既定の名前空間を使う場合の接頭辞は `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/`。Entra のソース属性は順に `user.givenname`、`user.surname`、`user.mail`。実際に送るクレーム名に合わせて保存する。ユーザーを割り当てて別ウィンドウからログインを確認する。

## 7. SMTP を設定し、テストメールを受信する

Nextcloud の「個人設定」で管理者の受信メールアドレスを設定。「管理者設定 → 基本設定 → メールサーバー」に以下を保存し、「メールを送信」で受信を確認する。

| 項目 | 入力値 |
|---|---|
| 送信モード・ホスト | SMTP、`smtp.azurecomm.net`、ポート `587` |
| 暗号化 | STARTTLS。「なし/STARTTLS」と表示される版ではそれを選ぶ |
| 認証 | 有効。ユーザー名は Azure の「SMTP ユーザー名」、パスワードは関連付けた Entra アプリのクライアントシークレットの値 |
| 送信元アドレス | Azure の MailFrom と完全一致。欄が 2 つなら `@` の前後を分ける。例は `DoNotReply` と `<Azureが発行した値>.azurecomm.net` |

ONLYOFFICE のメール設定にも第 1 章で用意した同じ SMTP ホスト、ポート、ユーザー名、シークレットの値、MailFrom を入力する。今回、Nextcloud のテストメール受信と ONLYOFFICE からのメール到着を確認した。

## 補足：構築中に試したことと切り分け

- **接続方式の変更。** 初回は AIO に `APACHE_PORT=11000` を指定し、管理画面を `127.0.0.1:8080` に限定した。デスクトップや SSH トンネルを使う案も検討した。最終的には第 4 章の構成で PC から直接接続した。
- **Compose の実行場所。** ホームディレクトリでは `no configuration file provided: not found` が出た。ONLYOFFICE は `/app/onlyoffice` で、AppFlowy は取得したリポジトリ内で実行すると設定を読み込めた。
- **AppFlowy の起動確認。** `cp -n` の警告は非移植性に関するものだった。HTTPS の疎通確認では最初に 302 が返り、リダイレクト後は `/app` で 200 になった。

**実行時に入力（VM）**　最初の行を単独で実行し、AppFlowy に使う DNS 名だけを入力してから `curl` を実行する。`127.0.0.1` はこの VM 自身に接続するための指定。8443 は第 5 章の公開ポートに合わせる。

```bash
read -rp 'Azure の完全な DNS 名: ' host
curl --resolve "$host:8443:127.0.0.1" -sS -o /dev/null \
  -w 'HTTP %{http_code}\n' "https://$host:8443/"
curl --resolve "$host:8443:127.0.0.1" -sS -L --max-redirs 5 \
  -o /dev/null -w 'HTTP %{http_code} %{url_effective}\n' \
  "https://$host:8443/"
```

- **AppFlowy の SSO。** GoTrue の鍵形式を修正して `saml_enabled=true` を確認したが、設定 API はコード `1067`（有料セルフホストプランが必要）を返した。無料 PoC の起動手順にはこの鍵の生成・設定を含めていない。
- **Nextcloud の SSO。** `Signature validation failed` が出たときは対象アプリ、署名対象、アクティブな署名証明書を照合した。署名検証後も「プロビジョニングされていない」と表示される場合は、UID クレームの名前・値と既存ユーザー制限を確認する。
- **SMTP の送信元。** `501 5.1.7 The specified sender domain has not been linked` が出たときは TLS 接続には成功していた。Nextcloud の送信元を Azure に接続済みの MailFrom に合わせて解消した。TLS だけを確認したコマンドは以下。

**そのまま実行（VM）**　Nextcloud AIO が起動し、Azure Communication Services の SMTP を使っている場合の接続確認。`smtp.azurecomm.net` は SMTP サーバーのホスト名。送信元メールのドメインはここには入力しない。

```bash
sudo docker exec -i nextcloud-aio-nextcloud openssl s_client \
  -starttls smtp -connect smtp.azurecomm.net:587 \
  -servername smtp.azurecomm.net -brief </dev/null
```

**証明書更新時**は、AppFlowy にコピーした証明書と秘密鍵を第 5 章と同じパスに再配置し、AppFlowy のリポジトリ直下で、Compose のサービス名が `nginx` であることを確認し、`sudo docker compose up -d --no-deps --force-recreate nginx` を実行する。

## 公式資料

- [Docker Engine の Ubuntu 導入手順](https://docs.docker.com/engine/install/ubuntu/)
- [ONLYOFFICE インストーラーとエディション](https://github.com/ONLYOFFICE/DocSpace-buildtools/tree/master/install/OneClickInstall) / [SSO 設定](https://helpcenter.onlyoffice.com/docspace/configuration/configuring-workspace-settings/docspace-sso-settings)
- [Nextcloud AIO](https://github.com/nextcloud/all-in-one) / [AIO の Caddy 設定](https://github.com/nextcloud/all-in-one/blob/main/Containers/apache/Caddyfile) / [Nextcloud SAML](https://github.com/nextcloud/user_saml)
- [AppFlowy Compose 導入手順](https://github.com/AppFlowy-IO/AppFlowy-SelfHost-Commercial/blob/main/docs/docker-compose.md) / [環境変数テンプレート](https://github.com/AppFlowy-IO/AppFlowy-SelfHost-Commercial/blob/main/deploy.env)
- [Azure Communication Services の SMTP 認証](https://learn.microsoft.com/azure/communication-services/quickstarts/email/send-email-smtp/smtp-authentication) / [SMTP 送信](https://learn.microsoft.com/azure/communication-services/quickstarts/email/send-email-smtp/send-email-smtp)
