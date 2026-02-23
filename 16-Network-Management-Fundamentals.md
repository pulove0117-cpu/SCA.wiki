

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

udev が識別情報を元に名前を割り当てているから  

識別情報

* MAC Address
* PCI Bus ID

設定

```
/etc/udev/rules.d/70-persistent-net.rules
```

例

```
#macアドレス：00:50:56:aa:bb:ccのnetworkデバイスには、「eno1」という名前をつける
SUBSYSTEM=="net", ATTR{address}=="00:50:56:aa:bb:cc", NAME="eno1"  
```

---

# 5. L2操作：ip link

NICの状態操作

## 確認
### 重要な状態

```
ip link
ip l
```

| 表示         | 意味     |
| ---------- | ------ |
| UP         | 有効     |
| LOWER_UP   | ケーブル接続 |
| NO-CARRIER | 物理断    |
| DOWN       | 無効     |


## ON/OFF

```
ip link set ens160 up
ip link set ens160 down
```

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
| 部分                | 意味             |
| ----------------- | -------------- |
| `ip`              | ネットワーク管理コマンド   |
| `addr`            | IPアドレス操作       |
| `add`             | 追加する           |
| `192.168.1.10/24` | IPアドレス（CIDR形式） |
| `dev ens160`      | 対象インターフェース     |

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

| 部分                | 意味                  |
| ----------------- | ------------------- |
| `ip`              | ネットワーク管理コマンド        |
| `route`           | ルーティング操作            |
| `add`             | 追加                  |
| `default`         | デフォルトルート（0.0.0.0/0） |
| `via 192.168.1.1` | 次ホップ（ゲートウェイ）        |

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
ZONE=public ※インターネットと繋ぐ時、ほぼ通さない
ZONE=internal ※社内ネットワークと繋ぐ時、業務通信は許可
ZONE=trusted ※管理ネットワークと繋ぐ時、全て許可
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

# 疎通確認コマンド チートシート（Linux）

---

# 1. ping（到達確認）

> 相手ホストに届くか確認（ICMP Echo）
ICMP：**Internet Control Message Protocol**  
 ⇒ネットワークのエラー通知や疎通確認のためのプロトコル(データ通信用ではない)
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
| `-D`  | 各ping出力行にタイムスタンプを付けるオプション    | 障害ログ取得  |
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

> どこまで届くか確認（TTL(ルータ通貨回数：Time to Live)を増やして経路表示）

## 基本

```bash
traceroute <destination>
```

---

## 重要オプション

| オプション | 意味     | 用途      |
| ----- | ------ | ------- |
| `-n`  | 名前解決なし | 高速・基本   |
| `-m`  |TTLの最大値を指定  | 遠距離制限   |
| `-4`  | IPv4固定 | 切り分け    |
| `-6`  | IPv6固定 | IPv6調査  |
| `-I`  | ICMP使用 | FW越え確認  |
| `-T`  | TCP使用  | Web通信確認 |

FWはプロトコル単位で止める
・tracerouteのオプションで検証できる
・-I = ICMP確認
・-T = TCP確認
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



# SLES ネットワーク管理「Wicked」総まとめ

---

## 1. Wickedとは

> **SUSE Linux のネットワーク設定を管理する仕組み（NetworkManagerの代替）**

| ディストリ        | ネットワーク管理       |
| ------------ | -------------- |
| RHEL / Rocky | NetworkManager |
| **SLES**     | **Wicked（標準）** |

---

## 2. 何を管理しているか

Linuxのネットワーク状態は全部ここが作る

| 対象     | 例           |
| ------ | ----------- |
| IP     | 静的 / DHCP   |
| NIC状態  | up / down   |
| VLAN   | ens160.100  |
| Bond   | bond0       |
| Bridge | br0         |
| ルート    | default GW  |
| DNS    | resolv.conf |

👉 `ip addr` の結果 = Wickedの生成物

---

## 3. 構造（重要）

Wickedは1つのプログラムではない
**systemdサービス群の集合**

| Service      | 役割        |
| ------------ | --------- |
| wickedd      | 司令塔       |
| wicked       | NIC設定実行   |
| wicked-dhcp4 | IPv4 DHCP |
| wicked-dhcp6 | IPv6 DHCP |
| wicked-nanny | 自動復旧監視    |

---

## network.service の正体

```
network.service → wickedd.service のエイリアス
```

つまり

```bash
systemctl restart network
= systemctl restart wickedd
```

---

## 起動フロー

```
OS起動
 ↓
wickedd
 ↓
ifcfg 読み込み
 ↓
wicked がNIC設定
 ↓
dhcp取得
 ↓
nanny監視開始
```

---

## nanny の役割

| 状況       | 動作   |
| -------- | ---- |
| ケーブル復旧   | 自動UP |
| vNIC再接続  | 自動復旧 |
| vMotion後 | 自動復旧 |

👉 ip link down しても戻る原因

---

# 4. 設定ファイル（最重要）

```
/etc/sysconfig/network/ifcfg-<interface>
```

例

```bash
IPADDR='192.168.1.10/24'
BOOTPROTO='static'
STARTMODE='auto'
```

---

## DHCP

```bash
BOOTPROTO='dhcp'
STARTMODE='auto'
```

---

## パラメータ

| 項目        | 意味          | 重要度 |
| --------- | ----------- | --- |
| IPADDR    | IP          | ★★★ |
| NETMASK   | マスク         | ★★  |
| BOOTPROTO | static/dhcp | ★★★ |
| STARTMODE | 自動起動        | ★★★ |

---

## 最重要ルール

> ifcfg が唯一の正解設定

```bash
ip addr add
```

しても再起動で戻る
＝正常動作

---

# 5. NIC操作（正規手順）

## 停止

```bash
ifdown eth0
```

### 起きること

* IP削除
* ルート削除
* ARP削除
* DHCP解放
* 論理DOWN

---

## 起動

```bash
ifup eth0
```

---

## 状態確認

```bash
ifstatus eth0
```

---

## 強制

```bash
ifdown eth0 --force
```

---

# 6. ipコマンドとの違い

| コマンド              | 性質   | 永続 |
| ----------------- | ---- | -- |
| ip link / ip addr | 一時変更 | ×  |
| ifup/ifdown       | 正規設定 | ○  |

👉 nanny が戻す

---

# 7. よくある障害

| 症状          | 原因            |
| ----------- | ------------- |
| NIC上がらない    | wicked-nanny死 |
| DHCP取れない    | dhcp4死        |
| restart効かない | wickedd不整合    |
| IP戻る        | 正常（ifcfg優先）   |

---

## 状態確認コマンド

```bash
systemctl status wickedd
systemctl status wicked
systemctl status wicked-dhcp4
systemctl status wicked-nanny
```

---

# 覚え方（超短縮）

* 設定の正義：ifcfg
* 管理：wickedd
* 設定：wicked
* IP取得：dhcp
* 自動復旧：nanny
* 停止：ifdown
* 一時変更：ip（戻る）

---

# Linux 名前解決の全体像

アプリが `ping server1` を実行すると
OSはこの順で名前を調べる

```text
① /etc/hosts
② DNS
```

順番はここで決まる ↓

```
/etc/nsswitch.conf
```

---

# 1. /etc/hosts（手動名前解決）

```bash
/etc/hosts
```

例

```bash
192.168.10.10  db01
192.168.10.11  web01
```

## 特徴

| 項目  | 内容                |
| --- | ----------------- |
| 範囲  | そのサーバだけ           |
| 優先度 | DNSより先            |
| 用途  | テスト / クラスタ / 障害回避 |

👉 DNS死んでも通信できる最終手段

---

# 2. /etc/nsswitch.conf（検索順序の司令塔）

```bash
/etc/nsswitch.conf
```

重要行

```bash
hosts: files dns
```

意味

| 設定        | 動作          |
| --------- | ----------- |
| files dns | hosts → DNS |
| dns files | DNS → hosts |

👉 名前解決のルールブック

---

# 3. /etc/resolv.conf（DNS設定）

```bash
/etc/resolv.conf
```

例

```bash
nameserver 192.168.1.1
nameserver 8.8.8.8
search example.local
```

## 内容

| 項目         | 意味        |
| ---------- | --------- |
| nameserver | DNSサーバ    |
| search     | ドメイン補完    |
| domain     | デフォルトドメイン |

---

### searchの動き

```bash
ping web01
↓
web01.example.local を問い合わせ
```

---

# ホスト名関連

## ホスト名確認

```bash
hostname
```

## IPから名前

```bash
hostname -I
```

## 名前からIP

```bash
getent hosts web01
```

👉 getentが最も正確（OSの解決順を使う）

---

# 名前解決コマンド比較

| コマンド         | 使う情報 | 特徴    |
| ------------ | ---- | ----- |
| ping         | OS設定 | 実運用確認 |
| getent hosts | OS設定 | 最重要   |
| host         | DNS  | シンプル  |
| nslookup     | DNS  | 古い    |
| dig          | DNS  | 詳細    |

---

## host

```bash
host google.com
```

→ 簡単確認

---

## nslookup

```bash
nslookup google.com
```

→ DNS疎通確認（対話型）

---

## dig（最強）
DNSサーバに直接問い合わせできる
レコードの詳細が見られる
TTLや権威情報まで確認できる

```bash
dig google.com
dig @8.8.8.8 google.com
```

確認できる

* TTL
* 権威DNS
* 応答時間
* 詳細レコード

---

# トラブルシュート手順（重要）

① OS設定確認

```bash
getent hosts server1
```

② DNSに直接確認

```bash
dig server1
```

③ DNSサーバ疎通

```bash
dig @DNSサーバIP server1
```

④ hosts競合確認

```bash
cat /etc/hosts
```

---

# 覚え方

* hosts = 手書き電話帳
* resolv.conf = DNSの場所
* nsswitch = 調べる順番
* getent = 実際の答え
* dig = DNSの中身


