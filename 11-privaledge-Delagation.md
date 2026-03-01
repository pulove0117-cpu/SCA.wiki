

# 🔐 UID / GID と 権限管理まとめ（テスト用）

---

# 1️⃣ UID / GID

## ✅ Effective UID（実効UID）

* ユーザーは自分のUIDを別のUIDに変更・切り替えできる
* 切り替える理由：

  * 追加権限が必要なコマンドやアプリ実行のため
  * ログアウトせずに権限テストするため
* **ファイルやディレクトリへのアクセス時に、実際に権限チェックに使われるUID**

---

## ✅ Effective GID（実効GID）

* グループ権限チェックに使われるGID

---

# 2️⃣ su コマンド

## 🔹 概要

* 別ユーザーにログインする
* 主に root へ切り替えるために使用
* 指定しなければ root になる

## 🔹 構文

```bash
su [Options] [Username]
```

* 指定ユーザーにログイン
* パスワード必要

---

# 3️⃣ sudo コマンド

## 🔹 概要

* 別ユーザーとしてコマンドを実行する
* 基本的に sudoers に許可がなければ実行不可

## 🔹 主なオプション

* `-h` —-help
* `-l` —-list
* `-U` —-user
* `-i` ログインシェルとして実行

## 🔹 関連ファイル

* `/etc/sudo.conf`
* `/etc/sudoers`

---

# 4️⃣ /etc/sudoers の構成

## 🔹 主なセクション

### Defaults

基本設定

### Aliases
権限はかかず、まとめ定義を書く
* `Host_Alias`
* `User_Alias`
* `Cmnd_Alias`
* `Runas_Alias`

---

# 5️⃣ Privilege Definitions（特権定義）

## 🔹 定義形式

```bash
WHO  WHERE = (AS_USER:AS_GROUP)  WHAT
```

## 🔹 各要素

### WHO

* 対象ユーザー、グループ、User_Alias
* `%` で始まる場合は Linux のシステムグループ

### WHERE

* 実行可能なホストまたは Host_Alias

### AS_USER

* どのユーザーとして実行するか

### AS_GROUP

* どのグループとして実行するか

### WHAT

* 実行可能なコマンド（オプション・引数含む）

---

# 6️⃣ 特権定義の例

```bash
Host_Alias   WEBSERVERS = www1, www2, www3

User_Alias   ADMINS = millert, dowdy, mikef

Cmnd_Alias   PROCESSES = /usr/bin/nice, /bin/kill, \
                         /usr/bin/renice, /usr/bin/pkill, \
                         /usr/bin/top

root ALL=(ALL:ALL) ALL
ADMINS WEBSERVERS = PROCESSES

tux ALL = /sbin/lspci
```

---

## 🔹 内容

* `tux` はすべてのホストで `/sbin/lspci` を実行できる
* `ADMINS` は `WEBSERVERS` 上で `PROCESSES` を実行できる
* `root ALL=(ALL:ALL) ALL` は root に全権限を与える

---

# 7️⃣ sudo を su のように動作させる

## 🔹 設定内容（/etc/sudoers）

```bash
Defaults targetpw
ALL ALL=(ALL) ALL
```

## 🔹 意味

* `Defaults targetpw`

  * ターゲットユーザー（例：root）のパスワードを要求する
* `ALL ALL=(ALL) ALL`

  * 任意のユーザーが任意のホストで任意のコマンドを実行可能

→ root のパスワードが要求される

---

# 8️⃣ グループ切り替え関連

## 🔹 newgrp
現在のシェルセッションで一時的に別のグループに切り替えるコマンド。  

* 別グループにログインする
* `/etc/gshadow`
* 構文：

```bash
newgrp [Options] [Group]
```

---

## 🔹 sg

* 別グループのメンバーとしてコマンド実行

```bash
sg [Group] -c command
```

---

# 📌 超重要まとめ（試験向け）

* 実際の権限チェックは **Effective UID / GID**
* `su` = ユーザー切替（ログイン）
* `sudo` = 別ユーザーとしてコマンド実行
* sudoers は
  **WHO WHERE = (AS_USER:AS_GROUP) WHAT**
* `%` はグループ指定
* `Defaults targetpw` で root パスワード要求

---

必要なら
📝 「su / sudo / newgrp / sg の違い比較表」も作る？
