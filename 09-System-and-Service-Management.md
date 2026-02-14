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