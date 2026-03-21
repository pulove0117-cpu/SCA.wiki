# Linux ユーザー・グループ管理 完全まとめ

---

## 1. ユーザーの種類

| 種類 | 説明 |
|---|---|
| root | 管理者ユーザー |
| regular user | 一般ユーザー |
| system user | システム用ユーザー |

### UID の範囲

| UID | 種類 |
|---|---|
| 0 | root |
| 1–499 | system |
| 500–999 | 予約（基本使用しない） |
| 1000– | regular |

---

## 2. グループ

- ユーザーは **1つ以上のグループ** に所属可能
- **Primary Group**：必ず1つ
- **Secondary Group**：複数可
- グループ化で権限付与が簡単になる

### GID の範囲

| GID | 種類 |
|---|---|
| 0 | root |
| 1–499 | system |
| 500–999 | 予約 |
| 1000– | regular |

---

## 3. 設定ファイル

| ファイル | 内容 |
|---|---|
| `/etc/passwd` | ユーザー名 / UID / GID / シェルなど（パスワードは含まれない） |
| `/etc/shadow` | パスワード（ハッシュ）・パスワード期限情報 |
| `/etc/group` | グループ情報 |

---

## 4. 確認コマンド

```bash
whoami              # 現在のユーザー名
id -un              # 現在のユーザー名
groups <username>   # グループ確認
id <username>       # UID/GID確認
```

---

## 5. rootへの切り替え（非推奨）

```bash
su -                  # rootとして切り替え
su - <username>       # 指定ユーザーとして切り替え
```

パスワードが分かっていれば可能だが推奨されない。

---

## 6. ユーザー管理（root権限必須）

### useradd（ユーザー追加）

```bash
useradd [options] <username>
```

| オプション | 説明 |
|---|---|
| `-m` | ホームディレクトリ作成（/home配下） |
| `-d <dir>` | ホームディレクトリ指定 |
| `-c "<comment>"` | コメント（氏名など） |
| `-u <UID>` | UID指定 |
| `-g <group>` | Primary Group指定 |
| `-G <group1,group2>` | Secondary Group指定 |
| `-p <encrypted_pw>` | 暗号化済みパスワード（平文不可） |

**デフォルト設定の優先順位**
```
/etc/default/useradd → useradd のオプション → 最終的なユーザー設定
```

---

### usermod（ユーザー編集）

```bash
usermod [options] <username>
```

| オプション | 説明 |
|---|---|
| `-g` | Primary Group変更 |
| `-G` | Secondary Group上書き（危険） |
| `-aG` | Secondary Group追加（重要） |
| `-l` | ログイン名変更 |
| `-L` | アカウントロック |
| `-U` | アンロック |

---

### userdel（ユーザー削除）

```bash
userdel [options] <username>
```

| オプション | 説明 |
|---|---|
| （なし） | アカウントのみ削除 |
| `-r` | ホーム & メールスプール削除 |
| `-f` | 強制削除（ログイン中でも） |

---

## 7. グループ管理

### groupadd

```bash
groupadd [options] <groupname>
```

| オプション | 説明 |
|---|---|
| `-g` | GID指定 |
| `-r` | システムグループ作成 |

### groupmod

```bash
groupmod [options] <groupname>
```

| オプション | 説明 |
|---|---|
| `-g` | GID変更 |
| `-n` | グループ名変更 |

### groupdel

```bash
groupdel <groupname>
```

---

## 8. passwd（パスワード管理）

```bash
passwd [options] <username>
```

| オプション | 説明 |
|---|---|
| `-d` | パスワード削除 |
| `-e` | 即期限切れ |
| `-l` | パスワード認証無効（SSHキー等は可）※lock |
| `-u` | ロック解除 |
| `-w <N>` | N日前から期限警告 |

**アカウント完全ロック（全ログイン方法を禁止）**
```bash
chage -E 0 <username>
```

---

## 9. Password Aging（有効期限管理）

- パスワードの有効期限管理
- 期限切れで変更強制
- 新規ユーザーの初期値：`/etc/login.defs`
- 既存ユーザーは `chage` で管理

### /etc/login.defs の主な項目

| 項目 | 説明 |
|---|---|
| `PASS_MAX_DAYS` | パスワード最大有効日数 |
| `PASS_MIN_DAYS` | パスワード最小変更間隔 |
| `PASS_WARN_AGE` | 期限切れ前の警告日数 |

---

## 10. chage（既存ユーザーの期限管理）
※ change age の略

```bash
chage [options] <username>
```

| オプション | 説明 |
|---|---|
| `-l` | 状態確認（list） |
| `-E` | アカウント期限（0で完全ロック） |
| `-I` | 期限切れ後の猶予日数（grace period） |
| `-m` | 最小変更日数 |
| `-M` | 最大有効日数 |
| `-d` | 最終変更日（0で次回変更強制） |
| `-W` | 警告日数 |

> `-d`（最終変更日）＝「**いつパスワードを最後に変更したことにするか**」

---

## 11. YaST

SUSE Linuxの統合管理ツール。ユーザー・グループ管理をGUIで実施可能。