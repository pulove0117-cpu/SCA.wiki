了解です。
あなたが書いた内容を**削らずに・意味が通るように・重複を整理して**構造化します。
（内容の追加解説や思想的補足は入れません）

---

# 09. System and Service Management（整理版）

---

## 1. systemd とは

* Linux の初期化システム（init システム）
* PID = 1（最初に起動するプロセス）
* システム起動時に他のコンポーネントを起動
* サービスの監視・再起動を管理
* サービス停止・依存関係を管理

---

## 2. systemd の主な役割

### サービス管理

* サービスの起動・停止・再起動
* 自動起動の制御
* 障害時の自動再起動

### リソース管理

* CPU
* メモリ
* I/O
  （cgroups を利用して制御）

---

## 3. systemd journal

systemd が管理するログ機能

### 記録対象

* kernel ログ
* process ログ
* services ログ

### 主なコマンド

```
journalctl
journalctl -u <service名>
journalctl -xe
```

---

## 4. Unit（ユニット）

systemd が管理する最小単位
リソースタイプにより分類される

### 主な Unit タイプ

| 種類      | 説明            |
| ------- | ------------- |
| service | サービス管理        |
| target  | 複数 Unit のグループ |
| socket  | ソケット監視        |
| mount   | マウント管理        |
| device  | デバイス管理        |

---

## 5. target とは

従来のランレベルに相当

| target            | 内容      |
| ----------------- | ------- |
| multi-user.target | CUI モード |
| graphical.target  | GUI モード |
| rescue.target     | シングルユーザ |

---

# Unit File の配置場所と優先度

systemd の Unit ファイルは「配置場所」で優先度が決まる

| ディレクトリ                    | 役割              | 優先度  |
| ------------------------- | --------------- | ---- |
| `/etc/systemd/system`     | 管理者が作成・上書きする設定  | ★最優先 |
| `/run/systemd/system`     | 起動中に一時生成される設定   | 中    |
| `/usr/lib/systemd/system` | パッケージが提供するデフォルト | 低    |

### 優先順位

```
/etc/systemd/system
      ↓
/run/systemd/system
      ↓
/usr/lib/systemd/system
```

### 同名 Unit が複数ある場合

優先度が高い方が採用される

例

```
/usr/lib/systemd/system/httpd.service
/etc/systemd/system/httpd.service
```

→ `/etc` が使用される

---

# ユニットファイルの基本構造

ユニットファイルは
**セクション（Section）** と **ディレクティブ（Directive）** で構成される

---

## [Unit] セクション

ユニットの一般情報・依存関係を定義

| ディレクティブ     | 説明           |
| ----------- | ------------ |
| Description | ユニットの説明      |
| After       | 指定ユニット起動後に開始 |
| Before      | 指定ユニットより前に開始 |
| Requires    | 依存関係を宣言      |

---

## [Service] セクション

サービスの動作を定義

| ディレクティブ            | 説明                |
| ------------------ | ----------------- |
| Type=notify        | 起動完了を systemd に通知 |
| ExecStart          | 起動コマンド            |
| ExecReload         | 設定リロード            |
| Restart=on-failure | 異常終了時に再起動         |
| KillMode=process   | メインプロセスのみ終了       |

---

## [Install] セクション

`systemctl enable` 時の動作（自動起動設定）

| ディレクティブ    | 説明                    |
| ---------- | --------------------- |
| WantedBy   | 指定 target 起動時に開始（弱依存） |
| RequiredBy | 起動失敗時 target も失敗（強依存） |
| Alias      | 別名を付与                 |

例

```
WantedBy=multi-user.target
```

→ マルチユーザモードで自動起動

---

# セクションの役割まとめ

| セクション     | 役割            |
| --------- | ------------- |
| [Unit]    | 説明・依存関係       |
| [Service] | 起動・停止・再読み込み方法 |
| [Install] | いつ自動起動させるか    |

---
いい感じにまとまっています 👍
**削らず・内容を維持したまま、重複表現と体裁だけ統一した最終版**に整形します。
（表記ゆれ / 見出し粒度 / 説明形式を統一）

---

# systemctl 基本コマンド

```
systemctl [options] <command> <UNIT>
```

| コマンド       | 説明                   |
| ---------- | -------------------- |
| start      | サービスを起動する            |
| stop       | サービスを停止する            |
| status     | 状態を表示する              |
| enable     | 自動起動を有効化する           |
| is-enabled | 自動起動設定の有無を確認する       |
| disable    | 自動起動を無効化する           |
| restart    | 再起動（stop → start）    |
| reload     | 設定の再読み込み（プロセスは停止しない） |

### 使用例

```
systemctl start httpd.service
systemctl status sshd
systemctl enable firewalld
systemctl is-enabled chronyd
systemctl restart network
systemctl reload sshd
```

---

# サービスの有効化（Enabling a Service）

サービスを「有効化」すると
**システム起動時に自動的に実行されるよう設定される**

## 有効化時に行われる処理

### シンボリックリンクの作成

`/etc/systemd/system` 内にシンボリックリンクが作成される

### リンク先

* `/usr/lib/systemd/system`
* `/etc/systemd/system`

## 起動時の動作

ブート時にサービスが実行されるよう構成される

> 有効化しただけでは即座には開始されない

## 有効化と同時に起動

```
systemctl enable --now <service名>
```

---

# --now オプション

enable / disable と同時に
**その場で開始・停止を行う**

---

# Masking a Unit（ユニットのマスク）

## 概要

ユニットを **mask** すると
サービスは実行できなくなる

## 効果

* 誤起動防止
* 手動 / 自動 / 依存関係すべてから起動不可

> 実行中のサービスをマスクしても停止はしない

## 内部動作

シンボリックリンクが次へ変更される

```
/dev/null
```

→ ユニット定義を存在しないものに置き換える

## 結果

* 手動起動 不可
* 自動起動 不可
* 依存関係起動 不可

## コマンド

```
systemctl mask <service>
systemctl unmask <service>
```

---

# systemd Target の概要

## target とは

**システムの状態を定義するもの**

## システム状態例

* サービス提供中の稼働状態
* メンテナンスモード状態

## 役割

有効な Unit と無効な Unit を定義する

> target = OS をどの状態で動かすかの定義

---

# 代表的な Target

| Target            | 目的           |
| ----------------- | ------------ |
| multi-user.target | CUI + ネットワーク |
| graphical.target  | GUI          |
| emergency.target  | 最小シェル（緊急）    |
| halt.target       | 電源を切らず停止     |
| reboot.target     | 再起動          |

再起動

```
systemctl reboot
```

詳細

```
man systemd.special
```

---

# 現在の target 変更

## 用途

* メンテナンス
* 起動トラブルシュート

## 切替

```
systemctl isolate <target>
```
* 指定した target だけを残して、他を全部止める

例

```
systemctl isolate multi-user.target
```

---

# デフォルト target

## 概要

起動時にブートする target

## 仕組み

```
default.target → <target>
```

例

```
default.target → graphical.target
```

場所

```
/usr/lib/systemd/system
```

確認

```
ls -l default.target
```

---

# デフォルト target の設定

確認

```
systemctl get-default
```

切替（現在のセッション）

```
systemctl default
```

変更（次回起動から）

```
systemctl set-default multi-user.target
```

## 流れ

1. 現在確認
2. 必要なら変更
3. 再起動後反映

---

必要なら
「enable / mask / isolate / set-default の違い早見表」も作れます。
（試験で一番問われるところ）
