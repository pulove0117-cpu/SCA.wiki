## リモート管理 完全まとめ（SCAテスト対策）

---

## 1. リモート管理ツール概要

| ツール | 操作方法 | 主な用途 |
|--------|---------|---------|
| SSH | CLI | Linuxサーバ管理 |
| VNC | GUI | 画面共有型リモート操作 |
| RDP | GUI | Windowsリモート操作 |

---

## 2. SSH（Secure Shell）

**基本特徴：**
- 公開鍵・秘密鍵を使用した安全な認証
- すべての通信を暗号化
- ポートフォワーディング・トンネリングをサポート
- SLES 15 は **OpenSSH バージョン2** を使用
- サーバーコンポーネント：`sshd`（デーモン）

**基本構文：**
```bash
ssh [options] destination [command]
```

**主なオプション：**

| オプション | 略語の意味 | 説明 |
|-----------|-----------|------|
| `-C` | **C**ompress | 通信データを圧縮 |
| `-E <logfile>` | **E**rror log | デバッグログをファイルへ出力 |
| `-p <port>` | **p**ort | 接続ポート指定 |
| `-q` | **q**uiet | メッセージ抑制 |
| `-v` | **v**erbose | 詳細表示（デバッグ） |
| `-X` | **X**11 forwarding | X11フォワーディング有効化 |

> `-q`（静か） ↔ `-v`（おしゃべり）は**真逆の関係**

---

## 3. SSH V2 接続プロセス ⭐

```
① TCPポート22で接続開始
② サーバの公開鍵を送信（相手確認）
③ 承認 → ~/.ssh/known_hosts に保存
④ Diffie-Hellman で安全に共通鍵を生成
⑤ 共通鍵でセッションを暗号化
```

**初回接続時：**
- 警告メッセージ＋公開鍵フィンガープリントが表示される
- 本物であることを確認して承認
- フィンガープリント = 公開鍵から計算された短いハッシュ値

---

## 4. 重要ファイル ⭐⭐

| ファイル | 用途 |
|---------|------|
| `/etc/ssh/sshd_config` | SSHサーバの設定ファイル |
| `~/.ssh/known_hosts` | 既知ホストの公開鍵を保存 |
| `~/.ssh/authorized_keys` | 公開鍵認証に使用 |
| `~/.ssh/id_rsa` | 秘密鍵 |

**known_hosts に手動追加：**
```bash
ssh-keyscan -t ecdsa HOST >> ~/.ssh/known_hosts
#              ↑           ↑↑    ↑
#          鍵タイプ指定   追記  保存先
```

---

## 5. SSH鍵認証 ＋ ssh-agent ⭐

**主なコマンド：**

| コマンド | 用途 |
|---------|------|
| `ssh-keygen` | 鍵ペアを生成 |
| `ssh-copy-id` | 公開鍵をサーバに登録 |
| `chmod 700 / 600` | パーミッション設定 |
| `systemctl restart sshd` | SSH再起動 |

**ssh-agent の役割：**
```
通常：
ssh user@server → 毎回パスフレーズ入力が必要

ssh-agent使用：
秘密鍵をメモリに保持 → パスフレーズ入力が1回だけでOK
✅ セキュア（パスフレーズあり）
✅ 便利（毎回入力不要）
```

**ssh-agent 操作：**
```bash
# 動作確認
ps aux | grep ssh-agent

# 起動（現在のシェルに環境変数を反映）
eval $(ssh-agent -s)
→ Agent pid 2693

# 鍵を登録
ssh-add ~/.ssh/id_rsa

# 登録確認
ssh-add -l
```

**⚠️ セキュリティ重要ポイント：**
> パスフレーズなしの鍵は危険！  
> 鍵漏洩 = 即侵入可能 ❌

---

## 6. SSH トンネリング ⭐⭐

SSHの暗号化通信を使って、**他のTCP通信を安全に転送する仕組み**。

### ① ローカルフォワーディング（`-L`）

自分のPC側のポートを入口にして転送：

```
[自分のPC:5901]
      ↓ SSHトンネル（暗号化）
[SSHサーバー] ──→ [DBサーバー:5901]
```

```bash
# 構文
ssh -L LOCAL_PORT:HOST:REMOTE_PORT user@SERVER

# 例
ssh -L 5901:localhost:5901 tux@server2
ssh -L 8080:localhost:80 user@server
# → 自分の8080にアクセスするとserverの80に届く
```

### ② リモートフォワーディング（`-R`）

リモート側のポートを入口にして転送：

```
[サーバ:9000]
      ↓ SSHリバーストンネル
[自分のPC:80]
```

```bash
# 構文
ssh -R REMOTE_PORT:LOCAL_HOST:LOCAL_PORT user@SERVER

# 例
ssh -R 9000:localhost:80 user@server
```

### ③ ダイナミックフォワーディング（`-D`）

```bash
ssh -D LOCAL_PORT user@SERVER
# SSHサーバをSOCKSプロキシとして使用（VPN的な使い方）
# SOCKS = より汎用的なプロキシ,全ポートに対応  
```

### Local vs Remote まとめ ⭐

| 種類 | オプション | ポートを作る場所 | 転送の向き |
|------|----------|--------------|---------|
| ローカル | `-L` | **自分のPC**側 | 自分 → サーバ |
| リモート | `-R` | **リモート**側 | サーバ → 自分 |
| ダイナミック | `-D` | 自分のPC側 | SOCKSプロキシ |

> **L = Local にポートを作る**  
> **R = Remote にポートを作る**

---

## 7. scp と sftp ⭐

### scp（Secure Copy）
SSHを使ったファイルコピーコマンド（暗号化通信）

```bash
# 構文
scp [options] source destination

# ローカル → サーバ
scp file.txt user@server:/home/user/

# サーバ → ローカル
scp user@server:/home/user/file.txt .

# ディレクトリコピー
scp -r dir user@server:/home/user/
```

### sftp（SSH File Transfer Protocol）
SSHベースの**対話型**ファイル転送

```bash
# 接続
sftp user@server

# 接続後の操作
put file.txt   # アップロード
get file.txt   # ダウンロード
ls             # 一覧表示
cd /path       # ディレクトリ移動
```

### scp vs sftp 比較

| 項目 | scp | sftp |
|------|-----|------|
| 転送方式 | 一発コピー | 対話型 |
| コマンド形式 | source destination | 接続後に操作 |
| 用途 | 単純コピー | ファイル管理 |

**共通オプション：**

| オプション | 意味 |
|-----------|------|
| `-r` | ディレクトリごとコピー（再帰的） |
| `-v` | 詳細表示（verbose） |
| `-q` | 警告文・進捗表示を抑制（quiet） |

---

## 8. VNC（Virtual Network Computing）

**基本特徴：**
- GUIリモート操作の仕組み
- オープンソース・プラットフォーム非依存
- **本質的に安全ではない（通信が暗号化されない）**
- → **SSHトンネル経由での使用を推奨** ⭐

**構成：**

| コンポーネント | 役割 |
|-------------|------|
| VNC Client | VNC接続を開始する側 |
| VNC Server | 接続を受け取り画面出力を提供する側 |

**VNCサーバ設定（YaST）：**
- YaST → Remote Administration（VNC）
- セッション管理あり / なし / 許可しない を選択可能
- ファイアウォール有効時は設定オプションが表示される

**接続方法とポート番号 ⭐⭐：**

| 接続方法 | ポート | コマンド例 |
|---------|--------|----------|
| VNCアプリ（vncviewer） | **TCP 5901** | `vncviewer HOST:1` |
| Webブラウザ（Java必要） | **TCP 5801** | `https://192.168.1.1:5801` |

> **ポート番号 = 5900 + ディスプレイ番号**  
> `:1` → 5901、`:2` → 5902

---

## 9. SCA試験 即答チェック ⭐⭐

| 質問 | 答え |
|------|------|
| ssh-agentがないと？ | 毎回パスフレーズ入力が必要 |
| authorized_keysが644だと？ | セキュリティ不足でSSH鍵認証が失敗する |
| known_hostsは何のため？ | 接続先サーバの公開鍵を記録・なりすまし防止 |
| PasswordAuthentication noの意味？ | パスワード認証を無効化・鍵認証のみ許可 |
| VNCが安全でない理由は？ | 通信が暗号化されないため |
| VNCを安全に使うには？ | SSHトンネル経由で使用する |

---

## 覚えるキーワード
`sshd` / `known_hosts` / `authorized_keys` / `ssh-agent` / `eval $(ssh-agent -s)` / `ssh-add` / `-L/-R/-D` / `5901/5801` / `SSHトンネル` / `Diffie-Hellman`