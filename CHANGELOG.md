# Changelog / 变更记录

## 0.1.0 — 2026-12-10 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：量子自旋液体（QSL）——Anderson RVB 图景、Kitaev 可解模型与 α-RuCl₃ 实验候选（Physics，物理学，凝聚态磁学）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 开放命题占位 stub，namespace NobelDaily；`candidateStatement := True`，证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出可追溯来源：Science 2020 QSL 综述、Banerjee 等 2017 Science（aah6015）与 Nature Physics（nphys4264）、npj QM 2018 场致 QSL、APL Materials 2022 Kitaev 材料综述、npj QM 2019 实验识别综述、PNAS 2025 书目核对，以及 NobelPrize.org 物理奖全列表（2016 拓扑相变、2022 纠缠光子、2025 超导电路避让核对）。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。

### Added (English)

- Initial topic repository: Quantum Spin Liquids (QSL) — the Anderson RVB picture, the Kitaev solvable model and the α-RuCl₃ experimental candidate (Physics, condensed-matter magnetism).
- README.md (Chinese summary) and README.en.md (English summary, aligned section by section).
- Topic.lean: Lean 4 open-problem placeholder stub, namespace NobelDaily; `candidateStatement := True`, the proof target is marked with sorry and there is no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References list traceable sources: the Science 2020 QSL review, Banerjee et al. 2017 Science (aah6015) and Nature Physics (nphys4264), the npj QM 2018 field-induced QSL paper, the APL Materials 2022 Kitaev-materials review, the npj QM 2019 experimental-identification review, the PNAS 2025 bibliography check, and the NobelPrize.org full Physics-prize list (2016 topological phase transition, 2022 entangled photons, 2025 superconducting circuits avoidance check).

### Notes (English)

- "Potential laureate" is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof.
