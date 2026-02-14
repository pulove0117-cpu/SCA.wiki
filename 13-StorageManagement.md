# Linux Storage 基礎まとめ

Linux のストレージは「ディスク → 区切る → 仮想化 → ファイル保存 → 使う」という流れで構成される。

Disk → Partition → LVM/RAID → FileSystem → Mount

---

## 1. ストレージ階層（全体像）

| 層 | 何をしているか | 例 |
|---|---|---|
| Physical | 実物のディスク | HDD / SSD / SAN |
| Protocol | 接続方式 | SATA / FC / iSCSI / NVMe |
| Block Device | OSがデバイスとして認識 | /dev/sda |
| Logical | 柔軟に管理 | LVM / RAID / multipath |
| FileSystem | ファイル保存形式 | ext4 / XFS |
| Mount | ディレクトリとして使用 | /home /var |

上に行くほど「人が使う世界」に近づく。

---

## 2. デバイスファイルとは

ディスクがOSに認識されると `/dev` にファイルが作られる。  
これは「ディスクを操作するための窓口」。

取り外すと消える（udevが自動管理）

### 命名ルール

**SCSI / SATA / USB**
- /dev/sda
- /dev/sdb
- /dev/sdc

→ 接続順で変わる（固定ではない）

**NVMe**
- /dev/nvme0n1
- /dev/nvme1n1

→ nvme<コントローラ番号>n<領域番号>

---

## 3. NVMe の Controller と Namespace

NVMe は「1つのSSD = 1ディスク」ではない。

- Controller：装置本体
- Namespace：中の論理ディスク

つまり  
1台のSSDの中に複数ディスクを作れる仕組み

例
/dev/nvme0n1  
/dev/nvme0n2

※ SATA/SCSIには存在しない概念

---

## 4. パーティション（区画）

ディスクを分割して使う仕組み

例
/dev/sda      ← ディスク本体  
/dev/sda1     ← 区画1  
/dev/sda2     ← 区画2  

なぜ分ける？
- OSとデータを分離
- 障害範囲を小さく
- バックアップ単位を分ける

NVMeの場合
/dev/nvme0n1p1

---

## 5. パーティションテーブル

| 種類 | 特徴 |
|---|---|
| MBR | 古い・2TB制限 |
| GPT | 現在の標準 |

基本：GPTを使う

---

## 6. 永続デバイス名（重要）

/dev/sda は起動順で変わる  
→ 設定ファイルで使ってはいけない

代わりに使う

- /dev/disk/by-uuid/
- /dev/disk/by-id/

UUIDは再起動しても変わらない

---

## 7. parted（パーティション操作）

ディスク確認
```
parted -l
```

編集開始
```
parted /dev/sda
```

GPT作成
```
mklabel gpt
```

全領域パーティション
```
mkpart primary 1MiB 100%
```

※1MiB開始は管理領域を避けるため

削除
```
rm 1
```

---

## 8. パーティションテーブル初期化

```
dd if=/dev/zero of=/dev/sdX bs=512 count=1
```

ディスクの先頭情報を消す = 初期化  
（超危険コマンド）

---

## 9. 構造確認

```
lsblk
```

ディスク → LVM → マウント の関係が一目で分かる

---

## 覚えるポイント

- /dev/sdX は変わる
- UUID を使う
- GPT が標準
- NVMe は複数ディスクを持てる
- Linuxは層構造で管理している
