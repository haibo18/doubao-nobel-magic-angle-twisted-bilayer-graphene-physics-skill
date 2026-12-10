# Changelog / 变更记录

## 0.1.0 — 2026-12-11 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：魔角扭转双层石墨烯（Magic-Angle Twisted Bilayer Graphene）——莫尔平带、半填充关联绝缘态与非常规超导，2011 年 Bistritzer–MacDonald 理论预言、2018 年 Cao–Jarillo-Herrero 两篇 Nature 实验突破（物理学）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 占位 stub，namespace NobelDaily；开放物理问题未形式化为可判定命题，证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出可追溯来源：两篇 2018 Nature、2011 PNAS 理论、MIT News 与 Wolf Foundation 的 2020 Wolf Prize 记录、UT Austin CNS、Jarillo-Herrero 课题组主页。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明，本开放物理问题本身未在此形式化为可判定命题。
- 非常规超导微观机制仍为开放问题，无被普遍接受的完整理论。

### Added (English)

- Initial topic repository: Magic-Angle Twisted Bilayer Graphene — moiré flat bands, half-filling correlated insulators and unconventional superconductivity; 2011 Bistritzer–MacDonald theoretical prediction; the two 2018 Cao–Jarillo-Herrero Nature experimental breakthroughs (Physics).
- README.md (Chinese summary) and README.en.md (English summary, aligned section by section).
- Topic.lean: Lean 4 placeholder stub, namespace NobelDaily; the open physics question is not formalized as a decidable proposition, the proof target is marked with sorry and there is no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References list traceable sources: the two 2018 Nature papers, the 2011 PNAS theory, the MIT News and Wolf Foundation 2020 Wolf Prize records, UT Austin CNS, and the Jarillo-Herrero group page.

### Notes (English)

- "Potential laureate" is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof, and the open physics question is not formalized as a decidable proposition here.
- The microscopic mechanism of unconventional superconductivity remains an open problem without a universally accepted complete theory.
