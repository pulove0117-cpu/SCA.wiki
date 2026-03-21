# UID / GID と権限管理 完全まとめ

---

## 1. UID / GID

### Effective UID（実効UID）
ファイルやディレクトリへのアクセス時に、**実際に権限チェックに使われるUID**。

切り替える理由：
- 追加権限が必要なコマンド・アプリ実行のため
- ログアウトせずに権限テストするため

### Effective GID（実効GID）
グループ権限チェックに使われるGID。

---

## 2. su コマンド

別ユーザーにログインする。主にrootへの切り替えに使用。ユーザー未指定の場合はrootになる。

```bash
su [Options] [Username]
```

- 指定ユーザーにログイン
- **パスワード必要**

---

## 3. sudo コマンド

別ユーザーとしてコマンドを実行する。sudoersに許可がなければ実行不可。

```bash
sudo [Options] [Command]
```

| オプション | 説明 |
|---|---|
| `-h` | ヘルプ表示 |
| `-l` | 実行可能なコマンド一覧表示 |
| `-U` | 対象ユーザー指定 |
| `-i` | ログインシェルとして実行 |

**関連ファイル**
- `/etc/sudo.conf`
- `/etc/sudoers`

---

## 4. /etc/sudoers の構成

### Defaults
基本設定を記述する。

### Aliases
権限は書かず、まとめ定義を行う。

| エイリアス | 説明 |
|---|---|
| `Host_Alias` | ホストのまとめ定義 |
| `User_Alias` | ユーザーのまとめ定義 |
| `Cmnd_Alias` | コマンドのまとめ定義 |
| `Runas_Alias` | 実行ユーザーのまとめ定義 |

---

## 5. Privilege Definitions（特権定義）

```bash
WHO  WHERE = (AS_USER:AS_GROUP)  WHAT
```

| 要素 | 説明 |
|---|---|
| `WHO` | 対象ユーザー・グループ・User_Alias（`%`で始まる場合はLinuxシステムグループ） |
| `WHERE` | 実行可能なホストまたはHost_Alias |
| `AS_USER` | どのユーザーとして実行するか |
| `AS_GROUP` | どのグループとして実行するか |
| `WHAT` | 実行可能なコマンド（オプション・引数含む） |

---

## 6. 特権定義の例

```bash
Host_Alias   WEBSERVERS = www1, www2, www3
User_Alias   ADMINS = millert, dowdy, mikef
Cmnd_Alias   PROCESSES = /usr/bin/nice, /bin/kill, \
                         /usr/bin/renice, /usr/bin/pkill, \
                         /usr/bin/top

root   ALL=(ALL:ALL) ALL
ADMINS WEBSERVERS = PROCESSES
tux    ALL = /sbin/lspci
```

| 定義 | 意味 |
|---|---|
| `root ALL=(ALL:ALL) ALL` | rootに全権限を付与 |
| `ADMINS WEBSERVERS = PROCESSES` | ADMINSはWEBSERVERS上でPROCESSESを実行可能 |
| `tux ALL = /sbin/lspci` | tuxは全ホストで`/sbin/lspci`を実行可能 |

---

## 7. sudo を su のように動作させる

```bash
Defaults targetpw
ALL ALL=(ALL) ALL
```

| 設定 | 意味 |
|---|---|
| `Defaults targetpw` | ターゲットユーザー（例：root）のパスワードを要求する |
| `ALL ALL=(ALL) ALL` | 任意のユーザーが任意のホストで任意のコマンドを実行可能 |

→ sudoコマンド実行時に**rootのパスワード**が要求される。

---

## 8. グループ切り替え

### newgrp
現在のシェルセッションで一時的に別グループに切り替える。

```bash
newgrp [Options] [Group]
```
- `/etc/gshadow` を参照

### sg
別グループのメンバーとしてコマンドを実行する。

```bash
sg [Group] -c command
```

---

## 超重要まとめ（試験向け）

| ポイント | 内容 |
|---|---|
| 権限チェック | **Effective UID / GID** が使われる |
| `su` | ユーザー切替（ログイン） |
| `sudo` | 別ユーザーとしてコマンド実行 |
| sudoers構文 | `WHO WHERE = (AS_USER:AS_GROUP) WHAT` |
| `%` | グループ指定 |
| `Defaults targetpw` | rootパスワードを要求する |