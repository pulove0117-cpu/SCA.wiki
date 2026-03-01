整理して、最後の `scp` と `sftp` も含めてまとめます。

---

# リモート管理ツール

| ツール | 操作方法 | 主な用途          |
| --- | ---- | ------------- |
| SSH | CLI  | Linuxサーバ管理    |
| VNC | GUI  | 画面共有型リモート操作   |
| RDP | GUI  | Windowsリモート操作 |

---

# SSH（Secure Shell）

* 公開鍵・秘密鍵を使用した安全な認証
* すべての通信を暗号化
* サポート機能：

  * ポートフォワーディング
  * ネットワークトラフィックのトンネリング
* SLES 15 は OpenSSH を使用
* SLES の OpenSSH は SSH バージョン2を使用
* サーバーコンポーネント：`sshd`（デーモン）

---

## 基本構文

```
ssh [options] destination [command]
```

### 主なオプション

* `-C` : 通信データを圧縮(Compress)  
* `-E <logfile>` : デバッグログをファイルへ出力 (Error log / debug log)
* `-p <port>` : 接続ポート指定
* `-q` : メッセージ抑制
* `-v` : 詳細表示（デバッグ） ※-q と -v は真逆の関係  
* `-X` : X11フォワーディング有効化 (X11 forwarding)

---

## 接続に必要な情報

最低限必要なのは **接続先ホスト**

指定方法：

* IPアドレス
* ホスト名
* FQDN

---

# SSH V2 接続プロセス

1. TCPポート22で接続開始
2. サーバの公開鍵送信（相手確認）
3. 承認すると `~/.ssh/known_hosts` に保存
4. Diffie-Hellman で安全に共通鍵を生成
5. 共通鍵でセッションを暗号化

---

# 初回接続時の確認

* 警告メッセージが表示される
* 公開鍵フィンガープリントが表示される
* 本物であることを確認して承認

---

## フィンガープリントとは

* 公開鍵から計算された短いハッシュ値
* サーバ識別用
* 承認すると `~/.ssh/known_hosts` に保存

---

# フィンガープリント確認方法

```
ssh-keyscan HOST
```

安全に確認できた場合のみ承認する。

---

# 接続完了と終了

* パスワード入力で接続完了
* 次回以降はパスワードのみ必要
* 終了：

```
exit
```

---

# known_hosts に手動追加

```
ssh-keyscan -t ecdsa HOST >> ~/.ssh/known_hosts
```

---

# scp（Secure Copy）

* SSHを利用したファイル転送コマンド
* 暗号化通信
* コマンド例：

```
scp file.txt user@host:/tmp/
scp user@host:/tmp/file.txt .
```

---

# sftp（Secure FTP）

* SSHベースのファイル転送プロトコル
* 対話型操作が可能
* コマンド例：

```
sftp user@host
```

---



# 🎯 SSH鍵認証＋ssh-agent 完全整理版

---

# 🔟 ssh-agent（SCAで出る可能性あり）

## ① なぜ必要？

通常：

```
ssh user@server
→ Enter passphrase for key:
```

毎回パスフレーズ入力が必要。

---

## ② ssh-agent の役割

```
ssh-agent
```

は：

👉 秘密鍵をメモリに保持
👉 パスフレーズ入力を1回にする

つまり：

* セキュア（パスフレーズあり）
* 便利（毎回入力不要）

---

## ③ 動作確認方法（試験ポイント）

```
ps aux | grep ssh-agent
```

出力例：

```
/usr/bin/ssh-agent
```

👉 プロセスがあれば動作中

---

## ④ 起動方法

エージェントが動いていない場合：

```
eval $(ssh-agent -s)
```

出力例：

```
Agent pid 2693
```

---

## ⑤ 鍵をエージェントへ登録

（※スライドには出てないが試験対策として重要）

```
ssh-add
```

または：

```
ssh-add ~/.ssh/id_rsa
```

登録確認：

```
ssh-add -l
```

---

# 🔎 試験で狙われる理解ポイント

### Q. ssh-agent の役割は？

A. 公開鍵を作る
B. 鍵を転送する
C. 秘密鍵を保持してパスフレーズ入力を省略する
D. sshdを再起動する

👉 正解：C

---

### Q. ssh-agent が動いているか確認するには？

```
ps aux | grep ssh-agent
```

---

### Q. ssh-agent を起動するコマンドは？

```
eval $(ssh-agent -s)
```

---

# ⚠️ セキュリティ理解（重要）

スライドにもある：

> Do not create a key pair with a blank passphrase

つまり：

❌ パスフレーズなし鍵は危険
→ 鍵漏洩＝即侵入可能

SCAは「セキュリティの基本理解」を問う。

---

# 🔥 ここまでの最終まとめ（SCA視点）

SSHで覚えるべきもの：

### ファイル

* /etc/ssh/sshd_config
* ~/.ssh/authorized_keys
* ~/.ssh/id_rsa
* ~/.ssh/known_hosts

### コマンド

* ssh-keygen
* ssh-copy-id
* chmod 700 / 600
* systemctl restart sshd
* ssh-agent
* ssh-add

### 理解

* パスワード vs パスフレーズ
* 再起動が必要
* パーミッション厳格
* known_hosts の意味

---

# 🧠 SCAレベル判定質問（最終）

即答できる？

1. ssh-agent がないと何が起きる？
2. authorized_keys が 644 だと？
3. known_hosts は何のため？
4. PasswordAuthentication no の意味？

全部答えられたら SSH分野は合格レベル。


# SSH Tunneling（整理版・わかりやすく補足あり）

---

## ■ SSH Tunnelingとは？

* SSHは「安全な通信路（暗号化された通路）」を作れる
* その通路の中に、**他のTCP通信を通すことができる**
* これを **SSHトンネリング** という

👉 つまり
**暗号化されたトンネルの中に別の通信を流す仕組み**

---

# ① Local Forwarding（ローカルフォワーディング）

## ■ 基本の意味

* ローカル（自分のPC）のポートに届いた通信を
* SSHトンネル経由で
* リモートサーバのポートへ転送する

```
5901 ⇒ 5901
```

---

## Local Forwarding Using an SSH Tunnel（画像の内容＋補足）

* クライアント側の **TCPポート5901**
* SSHトンネルを通して
* リモートサーバの **TCPポート5901（VNCサービス）**
* に通信を転送する

### つまり

自分のPCのポートにアクセスすると
→ SSHで暗号化され
→ サーバ側のサービスへ届く

### イメージ

```
[自分のPC:5901]
        ↓
   SSHトンネル（暗号化）
        ↓
[サーバ:5901（VNC）]
```

---

## ■ コマンド構文

```bash
ssh -L LOCAL_PORT:LOCAL_HOST_OR_IP:REMOTE_PORT USER@SERVER
```

### 例

```bash
ssh -L 5901:localhost:5901 tux@server2
```

意味：

* 自分のPCの 5901番ポート
* → server2 の 5901番ポートへ転送

※ ローカルポートとリモートポートは同じである必要はない

例：

```
ssh -L 8080:localhost:80 user@server
```

→ 自分の 8080 にアクセスすると server の 80 に届く

---

# ② Remote Forwarding（リモートフォワーディング）

## ■ 基本の意味

* リモートサーバ側のポートに届いた通信を
* SSHトンネル経由で
* 自分のPCのポートへ転送する

---

## Remote Forwarding Using an SSH Tunnel（画像の内容＋補足）

* クライアントが SSH接続（例：TCPポート22）を開始
* リバーストンネル（逆方向トンネル）を確立
* リモート側の **TCPポート9000**
* → SSHトンネルを通して
* クライアント側の **TCPポート80**
* に転送される

### つまり

サーバ側から見ると：

```
[サーバ:9000]
        ↓
   SSHリバーストンネル
        ↓
[自分のPC:80]
```

---

## ■ コマンド構文

```bash
ssh -R REMOTE_PORT:LOCAL_HOST:LOCAL_PORT USER@SERVER
```

例：

```bash
ssh -R 9000:localhost:80 user@server
```

意味：

* server の 9000番ポート
* → 自分のPCの 80番ポートへ転送

---

# ■ Local と Remote の違い（試験向けまとめ）

| 種類 | 転送の向き    |
| -- | -------- |
| -L | 自分 → サーバ |
| -R | サーバ → 自分 |

覚え方：

* **L = Localにポートを作る**
* **R = Remoteにポートを作る**

---

# ■ SCA試験レベルで押さえるポイント

* SSHはTCP通信を暗号化して転送できる
* -L はローカル転送
* -R はリモート転送
* ポート番号は同じでなくてもよい
* 通信はSSH経由で暗号化される
いいね 👍
これも **SCA対策用に、わかりやすく整理＋少し補足してまとめるね（内容は削らない）**。

---

# SCP と SFTP（整理版）

---

# ■ scp（Secure Copy）

SSHを使ってファイルをコピーするコマンド
👉 通信は暗号化される

---

## ■ 基本構文

```bash
scp [options] source destination
```

---

## ■ 主なオプション

| オプション | 意味                  |
| ----- | ------------------- |
| -r    | ディレクトリごとコピー（再帰的コピー） |
| -v    | 詳細表示（verbose）       |
| -q    | 警告文・進捗表示を抑制（quiet）  |

---

## ■ 例

### ローカル → サーバ

```bash
scp file.txt user@server:/home/user/
```

### サーバ → ローカル

```bash
scp user@server:/home/user/file.txt .
```

### ディレクトリコピー

```bash
scp -r dir user@server:/home/user/
```

---

# ■ sftp（SSH File Transfer Protocol）

SSHを使ったファイル転送プロトコル
👉 scpと違い、対話的操作が可能

---

## ■ 基本構文

```bash
sftp [options] user@server
```

※ `source destination` 形式は通常使わない（対話型が基本）

---

## ■ 主なオプション

| オプション | 意味          |
| ----- | ----------- |
| -r    | ディレクトリごとコピー |
| -v    | 詳細表示        |
| -q    | 警告文・出力抑制    |

---

## ■ 接続後の操作例

```bash
sftp user@server
```

接続後：

```bash
put file.txt      # アップロード
get file.txt      # ダウンロード
ls                # 一覧表示
cd /path          # ディレクトリ移動
```

---

# ■ scp と sftp の違い（試験向け）

| 項目     | scp                | sftp   |
| ------ | ------------------ | ------ |
| 転送方式   | 一発コピー              | 対話型    |
| コマンド形式 | source destination | 接続後に操作 |
| 用途     | 単純コピー              | ファイル管理 |

---

了解 👍
**画像の内容だけを、わかりやすく整理してMarkdownでまとめます（勝手に削らない）。**

---

# Remote Administration using VNC（画像の内容整理）

---

## ■ SLESでのVNC利用

* SLESは **Virtual Network Computing（VNC）** を使った
  グラフィカルなリモート管理をサポートしている。

---

## ■ VNCの構成

VNCは2つのコンポーネントで構成される：

* **VNC Client**

  * VNC接続を開始する側
* **VNC Server**

  * 接続を受け取り、画面出力を提供する側

---

## ■ VNCの特徴

* オープンソース
* プラットフォーム非依存（OSに依存しない）

---

## ■ VNCの注意点

* VNCは **本質的に安全ではない（Inherently secureではない）**
* 通信は暗号化されない

そのため：

👉 **SSHトンネルを使って通信することが推奨される**

---

## ■ まとめ

* VNCはGUIリモート操作の仕組み
* Client と Server の2要素構成
* オープンソースでOS非依存
* 暗号化されないため、SSHトンネル利用が推奨される

---

了解 👍
**画像の内容のみを、わかりやすく整理してMarkdown形式でまとめます（削らない）。**

---

# VNC Server（画像の内容整理）

---

## ■ 設定方法

* VNCサーバは **YaST** を使用して設定する

  * YaST → Remote Administration（VNC）

---

## ■ セッションオプション

以下のセッション設定が利用可能：

* **Allow Remote Management With Session Management**

  * セッション管理ありでリモート管理を許可

* **Allow Remote Management Without Session Management**

  * セッション管理なしでリモート管理を許可

* **Do not allow Remote Administration**

  * リモート管理を許可しない

---

## ■ ファイアウォール設定

* ファイアウォールが有効な場合、

  * ファイアウォール設定オプションが利用可能

---

## ■ まとめ

* VNCサーバはYaSTから設定する
* リモート管理の許可／不許可を選択できる
* セッション管理の有無を選べる
* ファイアウォール有効時は設定オプションが表示される

---

了解 👍
**画像の内容のみを、削らずに整理してMarkdown形式でまとめます。**

---

# VNC Client Access（画像の内容整理）

---

## ■ VNCクライアントの利用

* 任意のVNCクライアントを使用できる
* VNCクライアントのデフォルトポートは **TCP 5901**

---

## ■ CLIからの接続方法

```bash
vncviewer IP | FQDN | HOST:1
```

* IPアドレス、FQDN、またはホスト名を指定する
* `:1` はディスプレイ番号を示す

---

# Access a System Using VNC in a Browser（画像の内容整理）

---

## ■ ブラウザでのVNCアクセス

* ブラウザからVNCでアクセスするには、

  * ブラウザで **Javaが有効化されている必要がある**

---

## ■ Webクライアントのデフォルトポート

* **TCP 5801**

---

## ■ URL入力例

```
https://192.168.201.11:5801
```

* IPアドレスとポート番号を指定してアクセスする

---

## ■ まとめ

■ 試験向けまとめ（暗記用）

5900番台 → VNCクライアント用

5800番台 → Webブラウザ用

ポート番号 ＝ 5900 + ディスプレイ番号

:1 は 5901
いい質問 👍
ここちゃんと理解すると一気に整理できる。

---

# 🎯 VNCクライアント用とは？

「VNCクライアント用ポート」とは：

👉 **VNC専用アプリ（vncviewerなど）が接続するためのポート**

のこと。

---

# 🔎 具体的にいうと

例えば：

```bash
vncviewer 192.168.1.10:1
```

このとき：

* `:1` → ディスプレイ番号1
* 実際には **TCP 5901** に接続している

つまり：

```
5901 = VNCクライアントアプリが使うポート
```

---

# 🖥 VNCクライアントって何？

VNCクライアントとは：

* vncviewer
* RealVNC
* TigerVNC
* Remmina など

👉 GUIで画面を表示するアプリ

---

# 🔌 接続の流れ

```
[あなたのPCのVNCアプリ]
          ↓ TCP 5901
[リモートVNCサーバ]
```

---

# 🔐 重要ポイント

* 5900番台は **専用VNCアプリ用**
* 5800番台は **Webブラウザ用**

---

# 🆚 違いまとめ

| ポート  | 接続方法              |
| ---- | ----------------- |
| 5901 | VNCアプリ（vncviewer） |
| 5801 | Webブラウザ           |

---

# 🎓 試験向け一言まとめ

* 「VNCクライアント用」とは
  👉 VNC専用アプリが接続するポートのこと
* `:1` は TCP 5901
* ポート番号は 5900 + ディスプレイ番号

---






