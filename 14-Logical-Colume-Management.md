## LVM 完全まとめ（SCAテスト対策）

---

### 1. LVM とは？
OSに提示するストレージを**物理デバイスから抽象化**する仕組み。SLESでの標準ツール。

| メリット | 内容 |
|---------|------|
| 大容量化 | 複数デバイスを1つのプールに集約 |
| 柔軟性 | オンラインリサイズ可能 |
| 保護 | スナップショット / RAID対応 |

---

### 2. LVM レイヤー構造

```
ファイルシステム層  │ Btrfs / Traditional FS / Cluster FS
論理ストレージ層   │ LVM ← Device Mapper のフロントエンド
ブロックデバイス層 │ Block Device Files
ディスクアクセス層 │ SATA / SCSI / FC / iSCSI / NVMe
物理ストレージ層   │ Disk
```

---

### 3. LVM 3大コンポーネント ⭐⭐超重要⭐⭐

```
① PV（Physical Volume）
　　物理ディスク / パーティション / ハードウェアRAID
　　　　↓ まとめる
② VG（Volume Group）
　　1つ以上のPVのプール ※PVは1つのVGにしか属せない
　　PV追加時 → PE（Physical Extent）に分割
　　　　↓ 切り出す
③ LV（Logical Volume）
　　LE（Logical Extent）から作成
　　ファイルシステムをマウントして使用
```

---

### 4. LE ↔ PE マッピング ⭐

| LVの種類 | 比率 | 説明 |
|---------|------|------|
| 通常LV | **1:1** | LE1つ → PE1つ |
| ミラーLV | **1:2** | LE1つ → PE2つ（冗長化） |

> LE と PE は**同じサイズ**

---

### 5. LVの種類 ⭐⭐

| タイプ | 仕組み | 目的 |
|--------|--------|------|
| **Linear** | 任意のPVからブロック割り当て（**デフォルト**） | シンプル・標準 |
| **Striped** | 複数PVに均等分散 | **高パフォーマンス** |
| **Mirrored** | 複数PVに重複書き込み | **冗長性・データ保護** |

---

### 6. 設定・起動・サービス

**設定ファイル：** `/etc/lvm/lvm.conf`（LVM初期化時に読み込み）

**ブート時フロー：**
```
ディスクスキャン → VG有効化 → LV有効化 → FSマウント
（/ もLVM上に配置可能）
```

**LVM サービス：**

| サービス | 役割 |
|---------|------|
| `lvm2-monitor.service` | ミラー・スナップショットLVを監視（`vgchange --monitor y`） |
| `lvm2-lvmetad.service` | メタデータキャッシュ / udev通知受信 |

---

### 7. LV作成手順 ⭐

```bash
# ① PV作成（ディスク全体使用時はパーティションテーブル削除が必要）
dd if=/dev/zero of=/dev/sdb bs=512 count=2
pvcreate /dev/sdb

# ② VG作成
vgcreate VG_NAME /dev/sdb [/dev/sdc ...]

# ③ LV作成
lvcreate -L SIZE -n NAME VG_NAME   # Linear（デフォルト）
lvcreate -L SIZE -i N VG_NAME      # Striped（N=ストライプ数）
lvcreate -L SIZE -m N VG_NAME      # Mirrored（N=ミラー数）

-L:Logical volume size  
-n:name
-i:interleave
-m:mirror
```

---

### 8. PV・VG・LV コマンド対応表 ⭐⭐

| 操作 | PV | VG | LV |
|------|----|----|-----|
| スキャン | `pvscan` | `vgscan` | `lvscan` |
| 簡易表示 | `pvs` | `vgs` | `lvs` |
| 詳細表示 | `pvdisplay` | `vgdisplay` | `lvdisplay` |
| 作成 | `pvcreate` | `vgcreate` | `lvcreate` |

> 表示列のカスタマイズ：`pvs/vgs/lvs_cols`（lvm.conf）または `-o` オプション

---

### 覚えるキーワード
`PV/VG/LV` / `PE/LE` / `1:1・1:2` / `Linear/Striped/Mirrored` / `Device Mapper` / `/etc/lvm/lvm.conf` / `lvm2-monitor` / `lvm2-lvmetad` / `pvcreate/vgcreate/lvcreate`

SCA（SUSE認定管理者）試験対策として、提供されたスライドの内容を要点に絞って整理した。

---

## 1. 論理ボリューム（LV）の特殊な作成方法

### ストライプ（Striped）

データを複数のディスクに分散して書き込む方式。

* **目的**: 読み書き速度（パフォーマンス）の向上。
* **コマンド**: `lvcreate -L [サイズ] -i [ストライプ数] -n [名] [VG名]`。
* `-i` オプションで分散先の物理ボリューム（PV）数を指定する。


* **注意点**: ストライプ数が多いほど速くなるが、1台のディスク故障で全データが失われるリスクがある。

### ミラーリング（Mirrored）

データを複数のディスクに複製して保持する方式。

* **目的**: 冗長性の確保（データ保護）。
* **コマンド**: `lvcreate -L [サイズ] -m [ミラー数] -n [名] [VG名]`。
* `-m 1` の場合、元データ＋コピー1つの計2つが別々のPVに作成される。


* **確認方法**: `lvs` コマンドで `Cpy%Sync` が100%なら同期完了。

---

## 2. LVMストレージ拡張の5ステップ

ストレージを拡張する際は、必ず以下の階層順に操作を行う必要がある。

### ① ストレージの特定

* 新しいディスクを接続し、`lsblk` でデバイス名（例: `/dev/sdd`）を確認する。

### ② 物理ボリューム（PV）の作成

* **コマンド**: `pvcreate /dev/sdd`。
* デバイスをLVM管理下に置くための初期化プロセス。

### ③ ボリュームグループ（VG）の拡張

* **コマンド**: `vgextend [VG名] [デバイス名]`。
* VGに新しいPVを追加して、全体の空き容量（Free PE）を増やす。

### ④ 論理ボリューム（LV）の拡張

* **コマンド**:
* PE数指定: `lvextend -l +[PE数] [LVパス]`。
* サイズ指定: `lvextend -L +[サイズ] [LVパス]`。


* **重要**: この段階ではOS上のファイルシステムサイズはまだ変わらない。

### ⑤ ファイルシステムの拡張

* OSに容量増加を認識させるための最終工程。ファイルシステムごとにコマンドが異なる。
* **XFS**: `xfs_growfs [マウントポイント]`。
* **Ext系**: `resize2fs [LVパス]`。
* **Btrfs**: `btrfs filesystem resize [サイズ] [パス]`。



---

## 💡 試験直前チェック

* **拡張の理由**: 「既存ファイルシステムの容量不足」だけでなく「スナップショット作成用の空き容量確保」も含まれる。
* **XFSの注意点**: `xfs_growfs` はデバイス名ではなく、**マウントポイント**を指定する点に注意。
* **順序の徹底**: PV → VG → LV → ファイルシステムの順序を入れ替えて回答しないこと。

## LVM スナップショットのCoWプロセス

---

## CoWの流れ

```
ソースLV（LV2）のデータを更新しようとする
  ↓
① 更新前のデータブロックを
  スナップショット領域にコピー
  ↓
② スナップショットのメタデータを更新
  「変更前データはここにある」と記録
  ↓
③ ソースLV（LV2）のデータを更新
```

---

## 図の説明

```
更新前
LV2：File A1, File B1
スナップショット：空

File B1 → File B2 に更新しようとする
  ↓
CoW発動
  ↓
更新後
LV2：File A1, File B2　← 更新済み
スナップショット：File B1　← 変更前を保持
```

---

## ポイント

| 項目 | 内容 |
|------|------|
| 変更されたデータ | スナップショット領域に保持 |
| 変更されていないデータ | ソースLV（LV2）にそのまま |
| CoW完了後 | ソースLVのデータが更新される |
| スナップショットのマウント | **不要**（CoWは自動で動作） |

---

## 重要なポイント

```
✅ スナップショットはマウントしなくても
　 CoWプロセスは自動で動作する

✅ 更新前データは必ずスナップショット領域に
　 退避してからソースLVを更新する

✅ スナップショット参照時は
　 変更前 → スナップショット領域
　 変更なし → ソースLVから読む
```
## スナップショットのマージ（ロールバック）

---

## 概要

```
スナップショットをソースLVにマージ
  ↓
ソースLVがスナップショット作成時点の状態に戻る
（ロールバック）
```

---

## コマンド

```bash
lvconvert --mergesnapshot -i 1 vg1/snap_lv
```

| オプション | 内容 |
|-----------|------|
| `--mergesnapshot` | スナップショットをマージ |
| `-i 1` | 進捗を1秒間隔で表示 |
| `vg1/snap_lv` | マージするスナップショットLV名 |

---

## マージの条件

```
✅ ソースLVとスナップショットLVの
　 両方にオープン中のファイルがないこと
  ↓
⚠️ ファイルがオープン中の場合
　 マージはフラグが立つだけで実行されない
  ↓
✅ 両方のLVをアンマウントしてから実行
```

---

## マージ後の動作

```
マージ完了
  ↓
スナップショットLVは自動的に削除される
  ↓
ソースLVがスナップショット作成時点の状態に戻る
```

---

## 注意点

```
⚠️ マージは元に戻せない
⚠️ マージ後のデータはスナップショット作成時点のもの
⚠️ マージ前に必ず両LVをアンマウントすること
```
## スナップショットマージの遅延と完了

---

## マージの即時実行 vs 遅延

| 状態 | 動作 |
|------|------|
| 両LVがアンマウント済み | **即時マージ実行** |
| どちらかがマウント中 | **マージ遅延** |

---

## 遅延時のメッセージ

```bash
# ソースLVがオープン中の場合
Delaying merge since origin is open.
Merging of snapshot vg1/snap_lv will occur on
next activation of vg1/linear_lv.

# スナップショットがオープン中の場合
Delaying merge since snapshot is open.
Merging of snapshot vg1/snap_lv will occur on
next activation of vg1/linear_lv.
```

---

## 遅延マージを完了させる手順

```bash
# 1. マウント状態を確認
mount | grep vg

# 2. 両LVをアンマウント
umount /dev/vg1/linear_lv

# 3. ソースLVを非アクティブ化
lvchange -a n vg1/linear_lv

# 4. ソースLVを再アクティブ化
lvchange -a y vg1/linear_lv
  ↓
この時点でマージが実行される

# 5. マージ確認
lvs
  ↓
snap_lvが消えていればマージ完了

# 6. ソースLVをマウントして確認
mount /dev/vg1/linear_lv /mnt
```

---

## マージ完了後

```
✅ スナップショットLVが自動削除される
✅ ソースLVがスナップショット作成時点の状態に戻る
✅ マウントしてロールバック成功を確認
```

## LVM YaST Partitioner

---

## YaST Partitionerとは

YaST（Yet another Setup Tool）に含まれるストレージ管理ツールです。GUIでLVMの構成・管理が可能です。

---

## 画面構成

```
左ペイン                右ペイン
─────────────────────────────────
Volume Group (VG)  │  LVM詳細情報
  └── VG名         │  Logical Volume一覧
                   │  デバイス情報
```

---

## Volume Group (VG) の作成

### 手順
1. 左ペインで **Add Volume Group** を選択
2. 以下を設定

| 項目 | 内容 |
|------|------|
| Name | VG名を入力（例：`vg_data`） |
| デバイス | PV（物理ボリューム）として使うデバイスを選択 |

3. **Add** をクリック
4. **Next** をクリック

---

## Logical Volume (LV) の作成

### 手順
1. 作成したVGを選択
2. **Add Logical Volume** をクリック
3. 以下を設定

| 項目 | 選択肢 | 内容 |
|------|--------|------|
| Name | 任意 | LV名（例：`lv_data`） |
| Type | Normal Volume | 通常のLV |
| | Thin Pool | シンプロビジョニング用プール |
| | Thin Volume | Thin Pool上に作成する仮想LV |
| Size | 任意 | LVのサイズを指定 |
| Stripes | Linear（1） | ストライピングなし（通常） |
| | Stripe（2〜） | 複数デバイスにまたがるストライピング |
| Role | 各種 | 下記参照 |

---

## ThinPool / ThinVolumeとは

```
Thin Pool
  ↓
実際のストレージプールを作成
例：100GBのThin Pool

Thin Volume
  ↓
Thin Pool上に仮想的なLVを作成
例：Thin Pool 100GBに対して
    200GBのThin Volumeを作成可能
    （実際の使用量に応じて消費）
```

---

## StripesのLinearとStripeの違い

```
Linear（1）
  ↓
1つのデバイスに順番に書き込む
  → シンプル・安全

Stripe（2〜）
  ↓
複数デバイスに分散して書き込む
  → 読み書き速度が向上
  → デバイス障害時のリスクあり
```

---

## Roleとは

**LVの用途をYaSTに伝えることで、最適なフォーマット・マウント設定を自動で提案してくれる機能です。**

### Role一覧

| Role | 用途 | 自動設定される内容 |
|------|------|-----------------|
| **Operating System** | OSのルートファイルシステム用 | ext4/Btrfsでフォーマット、`/`にマウント |
| **Data and ISV Applications** | データ・アプリケーション用 | ext4でフォーマット、任意のマウントポイント |
| **Swap** | スワップ領域用 | swap形式でフォーマット |
| **Raw Volume（未フォーマット）** | DBなど直接アクセス用 | フォーマットなし・マウントなし |

### ポイント

```
Roleはあくまで「提案」
  ↓
選択後も手動で変更可能
  ↓
迷ったら用途に合わせて選択
  ↓
テスト用途なら「Data and ISV Applications」が無難
```

### 選び方の目安

```
OSを入れる        → Operating System
データを保存する  → Data and ISV Applications
スワップが必要    → Swap
DBの生データ領域  → Raw Volume
```