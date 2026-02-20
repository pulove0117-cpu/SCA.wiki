めちゃくちゃ良い下書き 👍
これを **1本の教材として読める最終版** に整形しました。
（章の重複を整理し「L2 → L3 → ルーティング → 構造理解」の順に再構成）

---

# Linux ネットワーク基礎（実務チートシート）

---

# 1. NIC（Network Interface）

## 種類

| 種別    | 内容               | 例                  |
| ----- | ---------------- | ------------------ |
| 物理NIC | 実際のネットワークポート     | eno1, ens160       |
| 論理NIC | 仮想的に作られたインターフェース | bond0, vlan10, br0 |

---

## 関係性

```
物理NIC → 論理NICを構成する材料
```

| 関係  | 説明              |
| --- | --------------- |
| 多対1 | 複数NIC → 1つのbond |
| 1対多 | 1つのNIC → 複数VLAN |

---

# 2. 論理インターフェース

## Bond（ボンディング）

物理NICを束ねる（冗長化・帯域向上）

```
eno1 \
      → bond0
eno2 /
```

| モード           | 意味       |
| ------------- | -------- |
| active-backup | 冗長化      |
| 802.3ad       | LACP負荷分散 |

---

## VLAN

1つのNICを複数ネットワークに分割

```
bond0.10
bond0.20
```

---

## Bridge

L2スイッチとして動作（VM接続）

```
        VM
         |
        br0
      /     \
   bond0    tap0
```

---

## 全体構造

```
物理NIC → Bond → VLAN → Bridge → VM
```

---

# 3. NIC名の仕組み

## Traditional（旧）

```
eth0, eth1
```

起動順 → 変わる → 障害原因

---

## Predictable（新）

```
eno1
ens160
enp3s0
```

| 名前     | 意味         |
| ------ | ---------- |
| eno1   | オンボード      |
| ens160 | PCIスロット    |
| enp3s0 | PCIバス/スロット |

👉 再起動しても変わらない

---

# 4. 名前が固定される理由（udev）

識別情報

* MAC Address
* PCI Bus ID

設定

```
/etc/udev/rules.d/70-persistent-net.rules
```

例

```
SUBSYSTEM=="net", ATTR{address}=="00:50:56:aa:bb:cc", NAME="eno1"
```

---

# 5. L2操作：ip link

NICの状態操作

## 確認

```
ip link
ip l
```

## ON/OFF

```
ip link set ens160 up
ip link set ens160 down
```

## 重要な状態

| 表示         | 意味     |
| ---------- | ------ |
| UP         | 有効     |
| LOWER_UP   | ケーブル接続 |
| NO-CARRIER | 物理断    |
| DOWN       | 無効     |

---

# 6. L3操作：ip addr

IPアドレス設定

## 確認

```
ip addr
ip a
```

## 追加

```
ip addr add 192.168.1.10/24 dev ens160
```

## 削除

```
ip addr del 192.168.1.10/24 dev ens160
```

※再起動で消える（重要）

---

# 7. 経路：ip route

通信の出口設定

## 確認

```
ip route
ip r
```

## デフォルトGW

```
ip route add default via 192.168.1.1
```

## 個別経路

```
ip route add 10.0.0.0/24 via 192.168.1.254
```

---

# 疎通確認の順番（超重要）

```
1. ip link   ← NIC UP?
2. ip addr   ← IPある?
3. ip route  ← GWある?
4. ping
```

---

# 最重要まとめ

* Bond = 回線を束ねる
* VLAN = ネットを分ける
* Bridge = ネットをつなぐ
* ip link = L2
* ip addr = L3
* ip route = 経路
* ensXXX = 安定したNIC名
* ethX = 危険な旧命名

---

ping
 icmp

いいところ来た 👍
これは **SUSE / RHEL系の “永続ネットワーク設定ファイル”** の話です。
（`ip addr` は一時、`ifcfg-*` は再起動後も残る設定）

---

# /etc/sysconfig/network/

インターフェースごとにファイルを持つ

```
/etc/sysconfig/network/ifcfg-eth0
/etc/sysconfig/network/ifcfg-ens160
/etc/sysconfig/network/ifcfg-bond0
```

👉 NIC1枚 = 設定ファイル1枚

---

# 主要パラメータ

## IPADDR

IPアドレス

```
IPADDR=192.168.10.10/24
```

（古い書き方）

```
IPADDR=192.168.10.10
PREFIXLEN=24
```

---

## BOOTPROTO

IP取得方法

| 値      | 意味           |
| ------ | ------------ |
| static | 固定IP         |
| dhcp   | DHCP取得       |
| none   | IP設定なし（L2のみ） |

例

```
BOOTPROTO=static
```

---

## STARTMODE

起動時の有効化

| 値      | 意味       |
| ------ | -------- |
| auto   | OS起動時にUP |
| manual | 手動UP     |
| off    | 無効       |

例

```
STARTMODE=auto
```

---

## ZONE（firewalld）

所属ファイアウォールゾーン

```
ZONE=public
ZONE=internal
ZONE=trusted
```

---

# 例：固定IP設定

```
/etc/sysconfig/network/ifcfg-ens160
```

```
BOOTPROTO=static
IPADDR=192.168.10.10/24
STARTMODE=auto
ZONE=internal
```

---

# 反映方法

SLES(wicked)

```
wicked ifreload all
```

RHEL(NetworkManager)

```
nmcli connection reload
nmcli connection up ens160
```

---

# 一時設定との関係

| 方法      | 永続性 |
| ------- | --- |
| ip addr | 一時  |
| ifcfg   | 永続  |

---

# 現場あるある

> ping通ったのに再起動したら落ちた

＝ ip addr だけ設定していた

---

