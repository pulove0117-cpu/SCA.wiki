## Btrfsとは

**B-tree file system**の略で、Linuxで使われるファイルシステムです。

---

## B-treeとは

- **B-tree = Binary tree（二分木）**の略
- データを効率よく整理・検索するためのデータ構造

---

## Btrfsの主な機能

| 機能 | 内容 |
|------|------|
| **最大ファイルサイズ** | 16EiB（エクサバイト）まで対応 |
| **スナップショット** | ファイルシステムを過去・未来の状態に戻せる |
| **サブボリューム** | ファイルシステム内を論理的に分割できる |
| **データ圧縮** | ストレージ使用量を削減できる |

---

## スナップショットの仕組み

**Copy on Write（CoW）技術**を使用しています。

```
データ変更時に元データをコピーしてから書き込む
  ↓
元データがそのまま残る
  ↓
スナップショットとして過去の状態に戻せる
```

---

## Copy-on-Write（CoW）の仕組み

---

## COWなしの書き込み

```
変更前          変更後
┌─────┐        ┌─────┐
│ Sun │        │ Sun │
├─────┤        ├─────┤
│ is  │   →   │ was │  ← 元のブロックを直接上書き
├─────┤        ├─────┤
│shining│      │shining│
└─────┘        └─────┘
```
既存のブロックをそのまま書き換えるため、**書き込み失敗時にデータが壊れるリスクがある**

---

## COWありの書き込み

```
変更前          変更後
┌─────┐        ┌─────┐
│ Sun │        │ Sun │  ← そのまま
├─────┤        ├─────┤
│ is  │        │ is  │  ← そのまま
├─────┤        ├─────┤
│shining│      │shining│← そのまま
└─────┘        ┌─────┐
               │ was │  ← 新しいブロックに書き込む
               └─────┘
```
変更データは**新しいブロックに書き込み**、最後に成功したらメタデータを更新して参照先を切り替える

---

## ポイント

| 比較 | COWなし | COWあり |
|------|---------|---------|
| 書き込み方法 | 既存ブロックを上書き | 新ブロックに書いてから切り替え |
| 障害時 | データが壊れる可能性あり | 元データが残るので安全 |
| スナップショット | 取れない | 取れる（古いブロックが残るため） |
| ストレージ効率 | 良い | 古いブロックが残る分消費する |

---
## Btrfs サブボリュームとは

---

## 基本概念

Btrfsファイルシステムを**論理的に分割する仕組み**です。

```
Btrfsファイルシステム
├── FS_TREE（ルートサブボリューム ID=5）
├── subvol_home
├── subvol_var
└── subvol_data
        ↑ すべて同じデータブロックプールを共有
```

---

## 重要なポイント

| 項目 | 内容 |
|------|------|
| 最小構成 | 必ず1つ以上のサブボリュームが存在する |
| ルートサブボリューム | **FS_TREE**（ID=5で固定） |
| 識別方法 | IDと名前が割り当てられる |
| データブロック | 全サブボリュームで**同じプールを共有** |
| マウント方法 | 通常のファイルシステムと同じようにマウントできる |

---

## 通常のパーティション分割との違い

```
通常のパーティション分割          Btrfsサブボリューム
┌──────┬──────┬──────┐        ┌─────────────────────┐
│ /    │ /home│ /var │        │ 共有データブロックプール│
│ 固定 │ 固定 │ 固定 │        ├──────┬──────┬──────┤
│容量  │ 容量 │ 容量 │        │ /    │/home │ /var │
└──────┴──────┴──────┘        │ 柔軟に容量を使い合える│
                               └──────┴──────┴──────┘
```

パーティションと違い、**容量を固定せず全体で柔軟に使える**のが大きなメリットです。

## Btrfs と Ext4 の比較

---

## Ext4の場合

```
デバイス：/dev/sda2（パーティション）
  ↓
mount /dev/sda2 /
  ↓
ファイルシステム全体が / にマウントされる
```

パーティションを切ってからその上にファイルシステムを作る**シンプルな構造**

---

## Btrfsの場合

```
デバイス：/dev/sda（パーティション不要）
  ↓
mount /dev/sda /    ← デフォルトサブボリュームがマウントされる
  ↓
サブボリュームを個別にマウント
  ├── /      デフォルトサブボリューム
  ├── /usr   サブボリュームをマウント
  └── /var   サブボリュームをマウント
```

---

## 比較まとめ

| 項目 | Ext4 | Btrfs |
|------|------|-------|
| デバイス | パーティション必須 | パーティション不要 |
| マウント単位 | ファイルシステム全体 | サブボリューム単位で個別マウント可 |
| 容量管理 | パーティションで固定 | 全体で柔軟に共有 |
| スナップショット | 別途ツールが必要 | 標準機能で対応 |
| 用途 | シンプルな構成向き | 柔軟な管理が必要な環境向き |

---

## ポイント

Btrfsは**パーティションを切らずにディスク全体をそのまま使える**ため、柔軟な構成が可能です。ただしExt4より歴史が浅く、**本番環境ではExt4の方が実績が多い**です。

## Btrfsファイルシステムのマウント

---

## 構造の全体像

```
/dev/sdc（Btrfsファイルシステム）
├── ID=5   FS_TREE（ツールルートサブボリューム）[default]
├── ID=257  /data
└── ID=256  /home
```

---

## マウントの仕組み

```
/dev/sdc をマウント
  ↓
ID=5（FS_TREE）がデフォルトで / にマウントされる
  ↓
Linux ファイルシステム上の見え方
/ （FS_TREE ID=5）
├── bin
├── boot
├── data （ID=257 サブボリューム）← ディレクトリとして見える
│   ├── newdir
│   └── file1
├── dev
├── etc
├── home （ID=256 サブボリューム）← ディレクトリとして見える
├── lib
└── ...
```

---

## 重要なポイント

| ポイント | 内容 |
|---------|------|
| デフォルトマウント | ブロックデバイスをマウントするとデフォルトサブボリュームが自動でマウントされる |
| サブボリュームの見え方 | デフォルトサブボリューム内のサブボリュームは**サブディレクトリとして見える** |
| FS_TREE（ID=5）の注意点 | LinuxのルートファイルシステムのルートとBtrfsのルート（ID=5）は**別物** |

---

## 混同しやすい点

```
❌ 間違い：/ = Btrfsのルートサブボリューム（ID=5）
✅ 正しい ：ID=5のFS_TREEが / にマウントされているだけ
           あくまでマウントポイントが / なだけ
```

## Btrfsファイルシステムの作成と管理

---

## 導入手順の流れ

```
① 未使用のディスク・パーティションを確認
  ↓
② Btrfsファイルシステムを作成
  ↓
③ 必要なサブボリュームを作成・設定
  ↓
④ 必要に応じてスナップショットを作成
  ↓
⑤ 継続的なメンテナンス
```

---

## 各手順の詳細

### ① ディスク確認
```bash
lsblk          # ディスク一覧確認
fdisk -l       # パーティション確認
```

### ② Btrfsファイルシステム作成
```bash
# 1つのデバイスに作成
mkfs.btrfs /dev/sdb

# 複数デバイスにまたがって作成も可能
mkfs.btrfs /dev/sdb /dev/sdc
```

### ③ サブボリューム作成
```bash
btrfs subvolume create /mnt/data
btrfs subvolume create /mnt/home
```

### ④ スナップショット作成
```bash
btrfs subvolume snapshot /mnt/data /mnt/data_snap
```

---

## メンテナンス作業

| 作業 | コマンド |
|------|---------|
| 不要なスナップショット削除 | `btrfs subvolume delete /mnt/data_snap` |
| 新しいスナップショット作成 | `btrfs subvolume snapshot ...` |
| サブボリューム追加 | `btrfs subvolume create ...` |
| サブボリューム削除 | `btrfs subvolume delete ...` |

---

## 特徴：複数デバイスにまたがれる

```
通常のExt4          Btrfs
┌────────┐         ┌────────┬────────┐
│/dev/sdb│         │/dev/sdb│/dev/sdc│
│ 1つのFS│         └────────┴────────┘
└────────┘              1つのBtrfs FS
                    （複数デバイスを統合可能）
```
## Btrfsファイルシステムの作成

---

## 実行コマンド

```bash
mkfs.btrfs /dev/sdd
```

---

## オプションの説明

| オプション | 内容 | 今回 |
|-----------|------|------|
| `-b <size>` | サイズ指定 | 未指定→デバイス全体を使用 |
| `-L <label>` | ラベル指定 | 未指定→null |

---

## 出力結果の読み方

```
Label:              (null)          ← ラベルなし
UUID:               36f6a87d-...    ← ファイルシステムの一意ID
Node size:          16384
Sector size:        4096
Filesystem size:    50.00GiB        ← FSサイズ

Block group profiles:
  Data:     single    8.00MiB       ← データ：冗長なし
  Metadata: DUP      256.00MiB      ← メタデータ：二重化
  System:   DUP        8.00MiB      ← システム：二重化

SSD detected:       no              ← SSDではない
Number of devices:  1               ← デバイス数

Devices:
  ID  SIZE      PATH
  1   50.00GiB  /dev/sdd            ← デバイス一覧
```

---

## ポイント

| 項目 | 内容 |
|------|------|
| メタデータがDUP | デフォルトでメタデータは**二重化**される（データ保護） |
| データはsingle | データ自体は冗長化なし（必要なら `-d raid1` 等で変更） |
| パーティション不要 | `/dev/sdd` を直接指定（パーティション分割不要） |

## btrfs コマンド

---

## 基本構文

```bash
btrfs <command> [<args>]
```

---

## 主なコマンド一覧

| コマンド | 用途 | 例 |
|---------|------|-----|
| `check` | FSの整合性チェック・修復 | `btrfs check /dev/sdd` |
| `filesystem` | FSレベルの操作（リサイズ等） | `btrfs filesystem show` |
| `quota` | クォータ管理 | `btrfs quota enable /data` |
| `rescue` | 破損したFSの復旧 | `btrfs rescue ...` |
| `subvolume` | サブボリューム・スナップショット操作 | `btrfs subvolume list /data4` |

---

## subvolume コマンドの実例

```bash
btrfs subvolume list /data4
```

```
ID 258 gen 17 top level 5   path subvol1
ID 259 gen 17 top level 258 path nestsv1   ← subvol1の中にネスト
ID 260 gen 13 top level 5   path subvol2
```

### 出力の読み方

| 項目 | 内容 |
|------|------|
| `ID` | サブボリュームのID |
| `gen` | 生成番号（更新回数） |
| `top level` | 親サブボリュームのID |
| `path` | サブボリュームのパス |

`nestsv1` は `top level 258`（subvol1）配下にあるため、**サブボリュームのネスト**（入れ子）になっています。

---

## よく使うサブコマンド

```bash
btrfs subvolume list /data4        # 一覧表示
btrfs subvolume create /data/new   # 作成
btrfs subvolume delete /data/old   # 削除
btrfs subvolume snapshot /data /data/snap  # スナップショット作成
```

## Btrfs ストレージ確認・チェック・修復

---

## ① ストレージ使用量の確認

```bash
# まずマウント
mount -t btrfs /dev/sdc /mnt

# 使用量確認
btrfs filesystem df /mnt
```

### 出力結果の読み方

```
Data,          single: total=8.00MiB,   used=64.00KiB   ← データ領域
System,        DUP:    total=8.00MiB,   used=16.00KiB   ← システム（二重化）
Metadata,      DUP:    total=256.00MiB, used=144.00KiB  ← メタデータ（二重化）
GlobalReserve, single: total=3.25MiB,   used=0.00B      ← 予約領域
```

| 項目 | 内容 |
|------|------|
| `single` | 冗長化なし |
| `DUP` | 二重化（同デバイス内でコピー） |
| `total` | 割り当て済み容量 |
| `used` | 実際に使用中の容量 |

---

## ② ファイルシステムのチェック・修復

```bash
# 構文
btrfs check [OPTIONS] DEVICE
```

| オプション | 内容 |
|-----------|------|
| `--readonly` | 読み取り専用でチェックのみ（**デフォルト**） |
| `--repair` | 問題があれば修復も実施 |

### 実行例

```bash
# チェックのみ（安全）
btrfs check /dev/sdc

# 修復あり（注意して使用）
btrfs check --repair /dev/sdc
```

### 出力結果の読み方

```
[1/7] checking root items
[2/7] checking extents
[3/7] checking free space cache
[4/7] checking fs roots
[5/7] checking only csums items
[6/7] checking root refs
[7/7] checking quota groups skipped  ← クォータ未有効のためスキップ

found 245760 bytes used, no error found  ← エラーなし✅
```

---

## ⚠️ 注意点

```
✅ チェックはアンマウント状態で実行推奨
⚠️ --repair はデータ破損のリスクがあるため
   バックアップ取得後に使用すること
```
## YaST Partitioner で Btrfs を管理する

---

## YaST Partitioner でできること

| 操作 | 内容 |
|------|------|
| Btrfs FSの作成 | GUIで簡単に作成 |
| 既存Btrfs FSの管理 | 編集・削除 |
| サブボリュームの作成・管理 | GUIで操作可能 |

---

## 新規Btrfs作成の手順

### ① YaST Partitioner を開く
```
左メニューから「Btrfs」を選択
→ 右側に既存のBtrfs FSとサブボリュームが表示される
→「Add Btrfs...」をクリック
```

### ② デバイスの選択（Add Btrfs画面）
```
未使用のディスク・パーティションが表示される
  ↓
「Add」     → 個別に選択して追加
「Add All」 → すべて追加
  ↓
Selected Devices に表示されたら「Next」
```

### ③ マウント・オプションの設定（2画面目）

| 設定項目 | 内容 |
|---------|------|
| Mount Point | マウントポイントを選択・入力（例：`/data4`） |
| Fstab Options | `/etc/fstab` に追加するオプションを設定 |
| Do not mount device | マウントしない場合に選択 |
| Enable Subvolume Quotas | サブボリュームのクォータを有効化 |

```
設定完了後「Next」をクリック
```

---

## コマンドとGUIの使い分け

| 場面 | 推奨 |
|------|------|
| サーバー管理・自動化 | コマンドライン（`btrfs`コマンド） |
| 初期構築・視覚的に確認したい | YaST Partitioner（GUI） |