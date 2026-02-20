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

良い流れなので、**ping と traceroute を1枚にまとまる最終チートシート版**に整形しました。
（重複削除＋実務順に並び替え）

---

# 疎通確認コマンド チートシート（Linux）

---

# 1. ping（到達確認）

> 相手ホストに届くか確認（ICMP Echo）

## 基本

```bash
ping <destination>
```

例

```bash
ping 192.168.1.1
ping google.com
```

---

## よく使うオプション

| オプション | 意味         | 用途      |
| ----- | ---------- | ------- |
| `-c`  | 回数指定       | 無限送信防止  |
| `-i`  | 送信間隔       | 負荷/品質調査 |
| `-D`  | タイムスタンプ    | 障害ログ取得  |
| `-I`  | 送信元IF/IP指定 | マルチNIC  |
| `-4`  | IPv4固定     | 名前解決切分け |
| `-6`  | IPv6固定     | IPv6調査  |

---

### 例

回数指定

```bash
ping -c 4 8.8.8.8
```

NIC指定

```bash
ping -I ens160 10.0.0.1
ping -I 192.168.1.10 10.0.0.1
```

ログ用途

```bash
ping -D 192.168.1.1
```

---

# 2. traceroute（経路確認）

> どこまで届くか確認（TTLを増やして経路表示）

## 基本

```bash
traceroute <destination>
```

---

## 重要オプション

| オプション | 意味     | 用途      |
| ----- | ------ | ------- |
| `-n`  | 名前解決なし | 高速・基本   |
| `-m`  | 最大ホップ  | 遠距離制限   |
| `-4`  | IPv4固定 | 切り分け    |
| `-6`  | IPv6固定 | IPv6調査  |
| `-I`  | ICMP使用 | FW越え確認  |
| `-T`  | TCP使用  | Web通信確認 |

---

## 実務での使い方

### 基本（まずこれ）

```bash
traceroute -n -I <IP>
```

### FW環境（HTTPS確認）

```bash
traceroute -n -T -p 443 <IP>
```

---

# ping と traceroute の違い

| コマンド       | 分かること |
| ---------- | ----- |
| ping       | 到達可否  |
| traceroute | 到達地点  |

---

# トラブル切り分け手順（重要）

```text
1. ping GW
2. ping 外部IP
3. traceroute
```

---

# 覚え方

> ping = 届くか
> traceroute = どこで止まるか

---

必要なら
この次に「mtr（実務で一番使う）」を追加すると現場完成形になります。
