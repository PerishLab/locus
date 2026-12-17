# Locus

开工与交付或关闭 Issue 前须阅读 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、pull request、验收、版本与发布政策；本文件仅保留本封域章程与硬约束，不复写组织法源。

## Question

纯 `.sx` 生态在严禁宿主 SQLite、严禁无界缓冲、并要求稳态热路径零堆分配的前提下，如何交付一套客户端上报与服务端留存的可观测底座？此前，本仓依赖多 crate Rust、C 版 rusqlite 与无界 `loss.jsonl`，空闲稳态仍逐分钟产生 `reporter.loss`。

## Responsibility

Locus（正式封域）拥有观测原子（Atom）的采集、定长分段缓冲、异步投递、服务端留存与查询。根 `simplex.toml`（`simplex.workspace/v1`）声明三个成员 Lemma 与两个应用；外部单元测试规格归档于 `https://specs.locus.perish.uk`，发行元数据归档于 `https://releases.locus.perish.uk`。

- **`lemmas/locus`**（`perish/locus`，公开发布）：客户端 Lemma，仅依赖 `perish/wenzi` 与 `perish/enigma`。提供 `segmented-spool/v1` 定长分段 Spool、帧校验头、原子消费游标与零堆分配单 Atom 写热路径；`local` 滚动模式静默过期最旧封存段，已注册生产者缓冲仍发出 `reporter.loss` 且 `loss.jsonl` 以 1 MiB 轮转。
- **`lemmas/relay`、`lemmas/derive`**（私有，不发布）：传输与存储、查询与派生支撑，依赖 `wangluo`、`keel`。
- **`apps/locus-api`**：零拷贝服务端，建立在 Keel Space 之上，回环入口收 Spool，边缘入口经 Ensign 凭证收 Atom。
- **`apps/locus`**：三端命令行，含 `deliver --buffer`、`query`、`span`、`tree`、`inspect`、`analyze`、`metric`、`adapt codex`、`quality codex`。
- **`packages/*`、`charts/locus`、`packaging/deb`、`Containerfile`**：浏览器 UI 与部署载体，随批次演进。

## Invariants

- **纯 `.sx`**：仓库不含 Rust、Cargo 或 SQLite；`lemmas/locus` 不依赖 `wangluo` 与 `keel`。
- **有界与零堆**：任何缓冲均有硬上限；稳态单 Atom 写不分配堆内存；空闲稳态不产生 `reporter.loss`。
- **冷切**：服务端数据直接落新 Keel Space，不保留旧 SQLite、旧列或 `.jsonl` 迁移，不向后兼容。
- **词法与结构铁律**：零注释、单字词表（额外词入 `terms`）、`file <= 300` 行；外部规格无宿主能力且不克隆既有函数。
- **无锁四元组**：Lemma 清单严守 `simplex.lemma/v1`，不引入 `simplex.lock` 或仓内 `tools/`。

## Non-goals

- 不保留任何 Rust 或 SQLite 兼容桥接。
- 不在客户端 Lemma 内实现网络传输；投递由独立进程 `locus deliver` 承担。
- 本批不迁移 `packages/*` 的 npm 发布链。

## Authorities

- [plumb.toml](plumb.toml) 与 `simplex.toml`：骨架席位、封域身份（`ns = "locus"`）、发布配置与规格源。
- 各 `lemmas/*/simplex.toml`：Lemma 四元组清单。
- 生态规划归于 [Project #27 (`Simplex · 全域换血`)](https://github.com/orgs/PerishLab/projects/27)；变更与验收记录于 `PerishLab/locus` Issues 与 pull requests。

## Verification

```sh
simplex format --check
simplex build --verify
simplex seal lemmas/locus
simplex specs <specs-dir>
ectropy .
plumb doctor .
```
提交与推送前须跑通以上命令及 `plumb guard`。宪章或公开语义改动须执行 `plumb affirm --write`。

## Exit

- **退役（Retire）**：若更高阶观测底座完整覆盖本封域承诺且全生态无损迁移，则按治理程序冻结并退役。
- **拆分（Split）**：若服务端或浏览器 UI 形成独立演进节奏，则拆为平行封域。
