了解 👍
**「1回で全部コピーできる」状態**にするね。
下の **`markdown ～ ` を丸ごとコピー**すればOK。

---

````markdown
# SUSE Linux ユーザー・グループ管理まとめ（試験＆実務）

## ユーザーの種類

### 3タイプのユーザー
- root
- regular user
- system user

### UID の範囲
| UID | 種類 |
|---|---|
| 0 | root |
| 1–499 | system |
| 500–999 | 予約（基本使用しない） |
| 1000– | regular |

---

## グループ

### 基本
- ユーザーは **1つ以上のグループ** に所属可能
- Primary Group：必ず1つ
- Secondary Group：複数可
- グループ化で権限付与が簡単になる

### GID の範囲
| GID | 種類 |
|---|---|
| 0 | root |
| 1–499 | system |
| 500–999 | 予約 |
| 1000– | regular |

---

## 設定ファイル

### ユーザー情報
- `/etc/passwd`
  - ユーザー名 / UID / GID / シェルなど
  - **パスワードは含まれない**
- `/etc/shadow`
  - パスワード（ハッシュ）
  - パスワード期限情報

### グループ情報
- `/etc/group`

---

## 確認コマンド

```bash
whoami
id -un
groups <username>
id <username>
````

---

## root ユーザーへの切り替え（非推奨）

```bash
su -
```

* `-` : root ユーザーとして
* `- <username>` : 指定ユーザーとして
* パスワードが分かっていれば可能だが推奨されない

---

## ユーザー管理（root権限必須）

### useradd（ユーザー追加）

```bash
useradd [options] <username>
```

* `-m` : ホームディレクトリ作成（/home 配下）
* `-d <dir>` : ホームディレクトリ指定
* `-c "<comment>"` : コメント（氏名など）
* `-u <UID>` : UID指定
* `-g <group>` : Primary Group
* `-G <group1,group2>` : Secondary Group
* `-p <encrypted_pw>` : 暗号化済みパスワード（平文不可・試験向け）

#### デフォルト設定

```
/etc/default/useradd
        ↓
useradd のオプション
        ↓
最終的なユーザー設定
```

---

## usermod（ユーザー編集）

```bash
usermod [options] <username>
```

* `-g` : Primary Group 変更
* `-G` : Secondary Group 上書き（危険）
* `-aG` : Secondary Group 追加（重要）
* `-l` : ログイン名変更
* `-L` : アカウントロック
* `-U` : アンロック

---

## userdel（ユーザー削除）

```bash
userdel [options] <username>
```

* （なし） : アカウントのみ削除
* `-r` : ホーム & メールスプール削除
* `-f` : 強制削除（ログイン中でも）

---

## グループ管理

### groupadd

```bash
groupadd [options] <groupname>
```

* `-g` : GID指定
* `-r` : システムグループ作成

### groupmod

```bash
groupmod [options] <groupname>
```

* `-g` : GID変更
* `-n` : グループ名変更

### groupdel

```bash
groupdel <groupname>
```

---

## passwd（パスワード管理）

```bash
passwd [options] <username>
```

* `-d` : パスワード削除
* `-e` : 即期限切れ
* `-l` : パスワード認証無効（SSH key 等は可）
* `-u` : ロック解除
* `-w <N>` : N日前から期限警告

---

## アカウント完全ロック

```bash
chage -E 0 <username>
```

* すべてのログイン方法を禁止

---

## Password Aging（有効期限管理）

* パスワードの有効期限管理
* 期限切れで変更強制
* 新規ユーザーの初期値：`/etc/login.defs`
* 既存ユーザーは `chage` で管理

### /etc/login.defs

* `PASS_MAX_DAYS`
* `PASS_MIN_DAYS`
* `PASS_WARN_AGE`

---

## chage（既存ユーザーの期限管理）

```bash
chage [options] <username>
```

* `-l` : 状態確認
* `-E` : アカウント期限（0で完全ロック）
* `-I` : grace period
* `-m` : 最小変更日数
* `-M` : 最大有効日数
* `-d` : 最終変更日（0で次回変更強制）
* `-W` : 警告日数

※ 最終変更日
→「**いつパスワードを最後に変更したことにするか**」

---

## YaST

* SUSE Linux の統合管理ツール
* ユーザー・グループ管理を GUI で実施可能


