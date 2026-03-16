
# SUSE Linux Enterprise Server（SLES）まとめ

---

## ■ SLESとは

* エンタープライズ向けのオープンソースOS
* Linuxディストリビューションの一つ
* 特徴：

  * **信頼性（Reliability）**
  * **互換性（Interoperability：コンポーネント同士の連携）**
  * **セキュリティ（Security）**
* **SLEは最長13年間のサポートを提供**

  * ※製品ライフサイクルのどの段階で導入したかにより期間は異なる
* SLESで新しいService Packがリリースされた後、前のService Packは**6ヶ月間サポート**される

---

## ■ Linuxファミリー

### 1. SLE（SUSE Linux Enterprise）

* SUSE社がサポート
* 企業向け
* 安定性重視
* 長期サポート

### 2. openSUSE Leap

* コミュニティ（ボランティア）サポート　※動作はSLEとほぼ一緒だが責任の所在が違う
* SLEと同じ基盤で安定＝OSの構造がほぼ一緒
* 無料で利用可能

### 3. openSUSE Tumbleweed

* コミュニティサポート
* ローリングリリース
* 常に最新ソフトウェアを提供
* 開発者・上級者向け

### 4. Package Hub

* SLE向け追加ソフトウェア提供リポジトリ
* SUSE公式提供
* **サポート対象外（自己責任）**

---

## ■ SLESのプラットフォーム

### ● 物理ハードウェア（HW）

幅広いCPUアーキテクチャに対応：

* `x86_64`（Intel / AMD）
* `AArch64`（ARM）
* `PPC64le`（PowerPC）
* `s390x`（IBMメインフレーム）

---

### ● 仮想環境

* 各種ハイパーバイザー対応

---

### ● パブリッククラウド

* AWS
* Azure
* GCP など

※詳細は [https://print.suse.com/](https://print.suse.com) を参照

---

## ■ SLEのアーキテクチャ

* **モジュラー構造（Modular Architecture）** を採用
* **Unified Installer（統一インストーラ）**

  * インストール
  * 更新
  * 登録
  * を一元管理可能

---

## ■ SLEのモジュラー構造

### ＜基本の考え方＞

* SLEはモジュール（部品）の集合体
* 複数モジュールの組み合わせで製品が構成される

---

### ＜モジュールの役割＞

* 基本構成（コア部分）の一部
* 追加機能（Extension）として拡張可能

---

### ＜エクステンション（Extension）＞

* モジュールの一種
* 特定用途向け（有料）
* サブスクリプション契約が必要

#### 主な例：

* **HA（High Availability）**

  * 高可用性機能
* **Live Patching**

  * 再起動なしでパッチ適用可能

---

### ＜対応条件＞

* 各モジュールは

  * 特定CPUアーキテクチャ
  * 特定リリースバージョン
    に対応

---

## ■ ドキュメントサイト

🔗 [https://documentation.suse.com/](https://documentation.suse.com/)

### ● Product Documentation

各SUSE製品の操作手順・機能説明

### ● Release Notes

* バージョンごとの変更点
* 新機能
* 不具合修正情報

### ● SUSE Best Practices

* 推奨構成
* 設定例
* 運用上の注意点

### ● Technical Reference Documentation

* システム構成
* 設定パラメータ詳細

### ● Smart Docs

* インタラクティブ形式のドキュメント
* 目的別ナビゲーション可能

---

