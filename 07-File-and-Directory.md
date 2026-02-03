# Linux 権限まとめ（Permission / chmod / umask / 所有者変更 / 特殊権限 / ACL）

このメモは **Linuxの権限（permissions）** を試験・実務で迷わないように  
「何がどこに効くのか」を **順番とルール** で整理したもの。


# 1. Permission Categories（権限が設定される対象）

Linuxの基本権限は **3つの対象（カテゴリ）** に対して設定される。

- **User（u）**：所有者（owner）
- **Group（g）**：所有グループ（group owner）
- **Others（o）**：それ以外の全員（ownerでもなく、groupにも属さない人）

---

# 2. `ls -l` の読み方（権限表示）

## 2.1 先頭1文字＝ファイル種別
- `d`：ディレクトリ（directory）
- `-`：通常ファイル（regular file）

---

## 2.2 残り9文字＝権限（3文字×3セット）
例：
```

rwx r-x r--
u   g   o

````

- 1セット目：**User（u）**
- 2セット目：**Group（g）**
- 3セット目：**Others（o）**

---

# 3. rwx の意味（ファイルのとき）

- `r`：read（読む）
- `w`：write（書く/変更）  
  ※ **ファイル削除はファイルのwではなく、親ディレクトリの権限が関係**
- `x`：execute（実行）

---

# 4. rwx の意味（ディレクトリのとき）※重要

ディレクトリは、同じ `rwx` でも意味がちょっと違う。

- `r`：中身一覧を見れる（`ls`）
- `w`：作成/削除できる（`touch` / `mkdir` / `rm`）
- `x`：中に入れる＆中のファイルへアクセスできる（`cd`）

✅ **ディレクトリは `x` がないと入れない（cdできない）**

---

# 5. chmod（権限変更コマンド）

## 5.1 chmodの目的
ファイル/ディレクトリの **権限（permission）を変更する**

---

## 5.2 基本構文
```bash
chmod [option] 権限 対象
````

例：

```bash
chmod 644 file.txt
chmod 755 script.sh
```

---

## 5.3 数値表記（オクタル表記）

権限は足し算で表す。

* `r=4`
* `w=2`
* `x=1`

各桁の意味は固定：

* 1桁目：User
* 2桁目：Group
* 3桁目：Others

頻出：

* `7=rwx`
* `5=r-x`
* `4=r--`
* `0=---`

よく使う例：

* `755 = rwxr-xr-x`
* `644 = rw-r--r--`
* `600 = rw-------`
* `700 = rwx------`

---

## 5.4 記号表記（symbolic）

対象：

* `u`（user/所有者）
* `g`（group）
* `o`（others）
* `a`（all = u+g+o）

操作：

* `+` 付与
* `-` 削除
* `=` 上書き

例：

```bash
chmod u+x script.sh      # 所有者に実行権限追加
chmod g-w file.txt       # groupの書き込み権限削除
chmod o=r file.txt       # othersを読み取りのみ
chmod a+r file.txt       # 全員に読み取り追加
```

---

## 5.5 chmodのオプション（頻出）

### `-R`（再帰的 / recursive）

指定ディレクトリ配下の **全ファイル・全ディレクトリに反映**

```bash
chmod -R 755 /dir
```

### `-c`（変更があったものだけ表示 / changed only）

変更が発生した対象だけ表示する（変更なしは表示しない）

```bash
chmod -c 644 file
```

### `-v`（参考：全部表示 / verbose）

処理した対象を全部表示する

```bash
chmod -v 644 file
```

---

## 5.6 権限確認

```bash
ls -l
```

例：

```bash
-rw-r--r-- 1 user users ...
```

---

# 6. Permission Evaluation（権限判定の順番）※超重要

Linuxはアクセスするとき、**この順番でどの権限セットを使うか決める**。

1. **User（所有者）一致？（UIDが同じ？）**

   * YES → **User権限だけを見る（ここで終了）**
2. **Group（所有グループ）一致？（GIDが同じ？）**

   * YES → **Group権限だけを見る（ここで終了）**
3. **それ以外**

   * **Others権限を見る**

✅ 上に一致したら下の権限は見ない（User → Group → Others で確定）

---

# 7. デフォルト権限と umask

## 7.1 デフォルトの権限（素の状態）

Linuxでは「新規作成時に付く権限」の元になる値がある。

* **デフォルトのファイル権限**：`666`
* **デフォルトのディレクトリ権限**：`777`

※ 実際の権限は **umaskによって削られる**

---

## 7.2 umaskとは

umaskは「新規作成される権限から **差し引かれる（マスクされる）値**」

例：

* `umask 022`

---

## 7.3 umask表示

```bash
umask
```

### symbolic(記号)表示

```bash
umask -S
```

---

## 7.4 デフォルトumaskの記述場所

* `/etc/login.defs` にデフォルトumaskの記述がある

---

# 8. 所有者・グループの変更

## 8.1 chown（owner/group変更）

✅ 変更できるのは **root** または **ファイルの持ち主**

```bash
chown [options] <owner:group> <file/directory>
```

### オプション

* `-R`：配下のファイル・ディレクトリに反映
* `-c`：変更点を表示

---

## 8.2 chgrp（group変更）

✅ 変更できるのは **root** または **ファイルの持ち主**

```bash
chgrp [options] <group> <file/directory>
```

### オプション

* `-R`：配下のファイル・ディレクトリに反映
* `-c`：変更点を表示

---

# 9. Special File and Directory Permissions（特殊権限）

通常の `rwx` に加えて付けられる特別な権限は3つ。

* SUID
* SGID
* Sticky bit

---

## 9.1 SUID（Set User ID）

* **対象：ファイル（実行ファイル）**
* 実行した人が誰でも、**所有者の権限で実行される**

例：`/usr/bin/passwd`
→ 一般ユーザでもパスワード変更できる（root権限が必要な処理があるため）

### 表示（ls -l）

* userの `x` の位置が `s`
* 例：`-rwsr-xr-x`

### 数値

* `4000`

※メモ：`/etc/shadow` をSUIDにするのは危険（通常やらない）

---

## 9.2 SGID（Set Group ID）

* **対象：ファイル / ディレクトリ**

### ファイルの場合

* **所有グループの権限で実行される**

### ディレクトリの場合（超重要）

配下で作ったファイル/ディレクトリが
✅ **親ディレクトリのグループを引き継ぐ**

### 表示（ls -l）

* groupの `x` の位置が `s`
* 例：`-rwxr-sr-x`

### 数値

* `2000`

---

## 9.3 Sticky bit（スティッキービット）

* **対象：ディレクトリ**
* ✅ みんなが書き込める共有ディレクトリで、他人のファイル削除を防ぐ

### Sticky bitがあると「消せる人」が制限される

そのディレクトリ配下のファイルを消せるのは👇だけ

* ✅ ファイル所有者
* ✅ root
* ✅ ディレクトリ所有者

代表例：`/tmp`

### 表示（ls -l）

* othersの `x` の位置が `t`
* 例：`drwxrwxrwt`

### 数値

* `1000`

---

# 10. ACL（Extended ACLs / 拡張ACL）

## 10.1 ACLとは

通常の権限（User/Group/Others）だけだと
「特定のユーザだけ許可したい」みたいな細かい制御ができない。

ACLを使うと👇
✅ **オーナーではない個人ユーザ**
✅ **グループ単位**
で権限付与できる。

---

## 10.2 ACLが付いているか確認（ls）

`ls -l` で権限の後ろに `+` が付くと ACL あり。

---

## 10.3 ACL確認コマンド

```bash
getfacl <file|directory>
```

---

## 10.4 getfacl 出力の先頭（メタ情報）

* `# file:`  対象ファイル/dir
* `# owner:` 所有者
* `# group:` 所有グループ
* `# flags:` 特殊ビット（SUID/SGID/Sticky）

---

## 10.5 getfacl のオプション（メモ）

* `-a`：fileのみ
* `-d`：デフォルトのみ
* `-R`：再帰的に

---

## 10.6 setfacl（ACL設定）

基本形：

```bash
setfacl -m u:<user>:<perm> <file>
setfacl -m g:<group>:<perm> <file>
```

### setfacl オプション

* `-m`：追加、編集
* `-x`：特定のAC削除除
* `-d`：デフォルトACL（ディレクトリ配下へ継承させるACL）
* `-b`：すべての拡張ACLを削除し、標準のパーミッションのみに戻し
* `-R`：再帰的に適用
* `-n`：ユーザーを追加しても、上限（マスク）はそのまま。 その結果、追加したユーザーの権限が上限に引っかかって制限されることもある。
　※通常：ユーザーを追加すると、その人が動けるように上限（マスク）も勝手に広がる。


---

# 11. ACL mask（超重要）

## 11.1 maskとは

mask は ACLの中で **「最大許可権限（上限）」を決めるフタ**。

ACLに `rwx` を設定しても、maskが `r-x` なら
✅ **実際に効くのは r-x（w は無効）**

---

## 11.2 maskの影響を受ける対象

maskが適用されるのは👇

* ✅ named users（`user:xxx:...`）
* ✅ all groups（`group::...`, `group:xxx:...`）

---

## 11.3 maskの影響を受けない対象

maskが適用されないのは👇

* ❌ file owner（`user::...`）
* ❌ others（`other::...`）

---

## 11.4 実効権限（effective permission）

ACLの実際の権限はこう決まる：

```
effective = ACL指定権限 ∩ mask
（共通部分だけ残る）
```

例：

* 指定：`rwx`
* mask： `r-x`
* 実効：`r-x`

```