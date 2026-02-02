---

# Linux プロセス基礎まとめ（テスト用）

## PID / PPID

### PID（Process ID）

* プロセスごとに割り当てられる **一意の番号**

#### PID = 1

* OS 起動時に最初に起動するプロセス
* `systemd`

---

### PPID（Parent PID）

* 親プロセスの PID
* 親が終了した場合、**PID=1 が引き取る**

---

## プロセス状態一覧

### R（Running / Runnable）

* **Running**

  * CPU を確保して実行中
* **Runnable**

  * 実行可能だが CPU 待ち
* Linux では **どちらも `R` 表示**

---

### S（Sleeping – interruptible）

* 割り込み可能なスリープ状態
* シグナル受信で再開
* 通常の待ち状態（入力待ち、I/O 待ちなど）
* `kill` 可能

---

### D（Uninterruptible sleep）

* 割り込み不可スリープ状態
* 主にディスク・ネットワークなどの I/O 待ち
* `kill -9` でも終了不可
* I/O 完了後にのみ復帰

---

### T（Stopped）

* シグナルによる強制停止状態
* `SIGSTOP` / `SIGTSTP`（Ctrl+Z）
* 自動では再開しない
* `SIGCONT` で再開可能

---

### Z（Zombie）

* プロセス自体は終了済み
* 親プロセスが終了処理（`wait`）をしていない状態
* CPU・メモリはほぼ使用しない
* `kill` 不可（すでに死んでいる）
* 親が回収すると消える

---
