# Scheduling Tasks（タスクのスケジュール実行）

Linuxでは、決まった時間に処理を動かす仕組みが3つあります。

---

## 1. Cron Jobs（定期実行）

> **繰り返し実行したいときに使う**

* 毎日
* 毎時
* 毎週
* 毎月
* 5分ごと

などの「周期処理」に使う

例：

```
毎日2時にバックアップ
5分おきに監視
毎月1日にログ削除
```

特徴：

* システム全体 or ユーザー単位で設定可能
* 最も一般的なスケジューラ

---

## 2. at コマンド（1回だけ実行）

> **1回限りの予約実行**

例：

```
3時間後に再起動
明日の9:00にスクリプト実行
夜中に1回だけパッチ適用
```

特徴：

* 繰り返さない
* 単発タスク用

---

## 3. systemd timer（cronの新しい代替）

> **cronの上位互換のような存在**

特徴：

* サービス管理と連携
* ログがjournalに残る
* 失敗時の再実行制御可能
* サーバ用途で最近はこちらが推奨

---

# まとめ

| 仕組み           | 用途      | イメージ   |
| ------------- | ------- | ------ |
| cron          | 定期処理    | 昔からの標準 |
| at            | 一回だけ    | 予約実行   |
| systemd timer | 高機能定期処理 | 新しい方式  |

---

一言でいうと
👉 **cron＝繰り返し、at＝単発、timer＝高機能cron**


以下、**テスト用にそのまま使える Markdown 形式**で整理しました。

---

# Cron 関連まとめ

## 1. crontab の種類（保存場所）

| 種類           | パス                              | 説明            | 特徴                   |
| ------------ | ------------------------------- | ------------- | -------------------- |
| システム crontab | `/etc/crontab`                  | OS 全体の定期処理    | 実行ユーザーを書く必要あり        |
| ユーザー crontab | `/var/spool/cron/tabs/USERNAME` | 各ユーザー専用       | `crontab -e` で編集     |
| パッケージ用       | `/etc/cron.d/`                  | アプリが登録する cron | `/etc/crontab` と同じ書式 |

---

## 2. 自動実行ディレクトリ（run-parts）

| ディレクトリ              | 実行タイミング | 用途        |
| ------------------- | ------- | --------- |
| `/etc/cron.hourly`  | 1時間ごと   | 短周期メンテナンス |
| `/etc/cron.daily`   | 1日1回    | ログ整理・更新処理 |
| `/etc/cron.weekly`  | 週1回     | DB最適化など   |
| `/etc/cron.monthly` | 月1回     | 大きなメンテ処理  |

※ 実体は `/etc/crontab` → `run-parts` が呼び出している
## アプリごとに分割とは

---

## /etc/crontabの場合

```
1つのファイルにすべて書く
  ↓
/etc/crontab
─────────────────────────────
0 2 * * * root /usr/bin/backup.sh
0 3 * * * root /usr/bin/cleanup.sh
0 4 * * * root /usr/bin/sysstat.sh
0 5 * * * root /usr/bin/appA.sh
0 6 * * * root /usr/bin/appB.sh
─────────────────────────────
→ 全部混在して管理が大変
```

---

## /etc/cron.d/の場合

```
アプリごとにファイルを分けて置く
  ↓
/etc/cron.d/
  ├── backup    ← バックアップ用
  ├── sysstat   ← sysstatパッケージ用
  ├── appA      ← アプリA用
  └── appB      ← アプリB用

それぞれのファイルの中身
/etc/cron.d/backup
─────────────────
0 2 * * * root /usr/bin/backup.sh

/etc/cron.d/sysstat
─────────────────
0 4 * * * root /usr/bin/sysstat.sh
```

---

## メリット

```
✅ アプリAを削除したい
  ↓
/etc/cron.d/appA を削除するだけ
  ↓
他のcronに影響なし

✅ どのcronがどのアプリのものか一目瞭然
✅ パッケージインストール時に自動追加・削除が容易
```
---

## 3. crontab コマンド

| コマンド              | 意味                        |
| ----------------- | ------------------------- |
| `crontab -e`      | 編集する                      |
| `crontab -l`      | 内容表示                      |
| `crontab -r`      | 削除                        |
| `crontab -u USER` | 他ユーザーの crontab 操作（rootのみ） |
| `crontab -v`      | 最終編集日時表示                  |

---

## 4. 書式の違い

### /etc/crontab（ユーザーを書く）

```
分 時 日 月 曜日 ユーザー コマンド
0 3 * * * root /usr/local/bin/backup.sh
```

### ユーザー crontab（ユーザー不要）

```
分 時 日 月 曜日 コマンド
0 3 * * * /home/user/backup.sh
```
※,をつかえば2つ以上指定できる
※- で期間も指定できる

| 数字 | 曜日         |
| -: | ---------- |
|  0 | 日曜日        |
|  1 | 月曜日        |
|  2 | 火曜日        |
|  3 | 水曜日        |
|  4 | 木曜日        |
|  5 | 金曜日        |
|  6 | 土曜日        |
|  7 | 日曜日（※0と同じ） |




---

## 一言まとめ

* `/etc/crontab` → システム用（ユーザー指定あり）
* `crontab -e` → 個人用
* `cron.daily` → 置くだけ自動実行フォルダ

-/etc/cron.allow
-/etc/cron.deny


---

# at / atd（単発実行スケジューラ）

## 概要

> 指定した時刻に **一度だけコマンドを実行する**

### cronとの違い

| 種類   | 実行回数 |
| ---- | ---- |
| cron | 繰り返し |
| at   | 1回だけ |

👉 **at は「単発cron」**

---

## atd の動作

### 流れ

1. `at` コマンドで予約
2. atd が待機
3. 指定時刻に実行
4. 終了（再実行なし）

### 特徴

* atd が起動していないと使えない
* 1分ごとに実行対象をチェック
* SLESではデフォルト未インストール

### 起動とインストール

```
zypper install at
systemctl start atd
systemctl enable atd
```

---

# at コマンド

## 構文

```
at [OPTIONS] TIME
```

### 時刻指定例

```
at 03:00
at now + 5 minutes
at now + 1 hour
at 2026-03-20 02:00
```

### 実行内容入力

```
at 03:00
> reboot
> Ctrl+D
```

---

## 主なオプション

| オプション    | 意味            |
| -------- | ------------- |
| `-f`     | ファイルをジョブとして実行 |
| `-m`     | 実行後メール通知      |
| `-u`     | 指定ユーザーに通知     |
| `-q <x>` | キュー指定（優先度）    |

### 例

```
at -f backup.sh 02:00
at -m 01:00
at -q b 03:00
```

---

## キュー（優先度）

| キュー | 用途   |
| --- | ---- |
| a   | 通常   |
| b～z | 低優先度 |
| A～Z | 高優先度 |

---

# at ジョブ管理

## 一覧確認

```
atq
```

### 出力例

```
3  Tue Mar 19 03:00:00 2026 a user
5  Tue Mar 19 05:00:00 2026 b root
```

| 項目   | 意味     |
| ---- | ------ |
| 3    | ジョブ番号  |
| 時刻   | 実行時間   |
| a    | キュー    |
| user | 実行ユーザー |

### オプション

| オプション    | 意味      |
| -------- | ------- |
| `-V`     | 詳細表示    |
| `-q <x>` | キュー指定表示 |

---

## 削除

```
atrm JOB番号
```

例

```
atrm 3
```

---

# コマンドまとめ

| コマンド   | 役割 |
| ------ | -- |
| `at`   | 予約 |
| `atq`  | 一覧 |
| `atrm` | 削除 |

---

## 一言まとめ

👉 **at = 予約、atq = 確認、atrm = キャンセル**

---



了解 👍
いま書いてくれた内容を **1枚の理解ストーリーになるように** 再整理します。
（重複を削り、流れで理解できる形に統合）

---

# systemd timer まとめ（完全版）

---

## 1. systemd timer とは

**時間をトリガーに service を起動する仕組み**

* cron のような「定期実行」もできる
* at のような「○分後実行」もできる

> timer は「時間だけ担当」
> 実際の処理は service が行う

```
xxx.timer → xxx.service を起動
```

---

## 2. systemd の構造

systemd は「unit」を管理するマネージャ

### 主な unit

| unit種類  | 拡張子      | 役割      |
| ------- | -------- | ------- |
| service | .service | 処理内容    |
| timer   | .timer   | 実行タイミング |

配置場所

```
/etc/systemd/system/
```

---

## 3. 基本動作フロー

1. timer が時間を監視
2. 時刻到達
3. service を起動

---

## 4. timer の2種類

### ① カレンダー型（cron型）

人間の時間で動く

```
OnCalendar=Mon *-*-* 10:00:00
```

👉 毎週月曜10:00

用途：定期バッチ、ログローテート、バックアップ

---

### ② 経過時間型（イベント型）

あるイベントからの経過時間で動く

| 設定                | 起点         | 用途      |
| ----------------- | ---------- | ------- |
| OnBootSec         | OS起動後      | 起動処理    |
| OnStartupSec      | systemd起動後 | ユーザー環境  |
| OnActiveSec       | timer有効化後  | 手動開始処理  |
| OnUnitActiveSec   | 前回実行後      | 定期ポーリング |
| OnUnitInactiveSec | 前回終了後      | リトライ    |

用途：監視、遅延起動、疑似daemon

---

## 5. timer の作成例

毎週月曜10時に実行

```
/etc/systemd/system/hello.timer
```

```
[Unit]
Description=Run hello.service every Monday at 10AM

[Timer]
OnCalendar=Mon *-*-* 10:00:00
```

---

## 6. 操作コマンド

### 一時操作

```
systemctl start xxx.timer
systemctl stop xxx.timer
systemctl restart xxx.timer
```

### 自動起動設定

```
systemctl enable xxx.timer
systemctl disable xxx.timer
```

### 即時反映

```
systemctl enable --now xxx.timer
```

### 初回有効化（基本）

```
systemctl daemon-reload
systemctl enable --now xxx.timer
```

※ cronとの違い
登録しただけでは動かない → enableが必要

---

## 7. 状態確認（運用で重要）

### 設定確認

```
systemctl cat xxx.timer
```

### 状態確認

```
systemctl status xxx.timer
```

見るポイント

* active(waiting) → 待機中
* Trigger → 次回実行時刻
* Triggers → 呼ばれるservice

### 一覧確認

```
systemctl list-timers
```

→ cronの上位互換（次回・前回・遅延全部見える）

---

## 8. 重要オプション

```
Persistent=true
```

電源OFF中に逃した処理を起動後に実行
（cronには無い機能）

---

## 9. トラブルシュート

動かないとき

1. enableした？
2. list-timersに出る？
3. serviceが失敗してない？
4. statusがwaiting？

---

## まとめ

* timer = 時間
* service = 処理
* cron + at を統合した仕組み
* enableしないと動かない
* list-timers が最重要確認コマンド

---



