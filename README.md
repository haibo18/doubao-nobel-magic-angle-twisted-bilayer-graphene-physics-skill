# 魔角扭转双层石墨烯（Magic-Angle Twisted Bilayer Graphene）：莫尔平带、关联绝缘态与非常规超导

- 日期 / date: 2026-12-11 02:08 (Asia/Shanghai)
- 学科 / field: Physics（物理学，凝聚态 / twistronics 莫尔量子物质）
- 状态 / status: Open — 形式化表述占位，未证明 / Open — formal statement stub, NOT proved

## 研究背景

魔角扭转双层石墨烯（magic-angle twisted bilayer graphene, MATBG）是凝聚态物理「twistronics（扭转电子学）」与「莫尔量子物质（moiré quantum matter）」领域的代表性体系。把两层单层石墨烯以一个很小的相对转角堆叠，晶格失配会产生长周期的莫尔（moiré）超晶格图案；当转角接近约 1.1° 的第一个「魔角」时，电子在莫尔超晶格中形成近乎无色散的平带（flat bands），电子动能被压低到与电子间库仑相互作用同量级甚至更小，从而进入强关联 regime。

理论预言先于实验：2011 年，得克萨斯大学奥斯汀分校的 Rafi Bistritzer 与 Allan H. MacDonald 在 *PNAS* 发表「Moiré bands in twisted double-layer graphene」（PNAS 108(30):12233–12237, 2011-07-26），计算指出两层石墨烯间的电子隧穿速度依赖于失配角，并在约 1.1° 的魔角处趋于消失，从而在电荷中性点附近产生平带。

实验突破由麻省理工学院（MIT）Pablo Jarillo-Herrero 组完成，研究生 Yuan Cao（曹原）为第一作者，于 2018 年 3 月 5 日在 *Nature* 同期发表两篇论文：

- 「Correlated insulator behaviour at half-filling in magic-angle graphene superlattices」，*Nature* 556, 80–84 (2018)：在魔角平带中观测到半填充（每个莫尔原胞整数/半整数电子）处、零磁场下的 Mott 型强关联绝缘态。
- 「Unconventional superconductivity in magic-angle graphene superlattices」，*Nature* 556, 43–50 (2018)：在远离这些关联绝缘态进行静电掺杂后，观测到可调的零电阻态，临界温度 Tc 最高约 1.7 K；温度—载流子密度相图呈现与铜氧化物（cuprates）相似的超导穹顶，量子振荡显示小费米面，载流子密度低至约 10¹¹ cm⁻²。这是首个纯碳基二维超导体，被归入强耦合超导、接近 BCS–BEC 交叉的区间，且不能用弱电子—声子耦合解释。

两篇论文的合作者包括提供高质量六方氮化硼（h-BN）晶体的 K. Watanabe 与 T. Taniguchi（日本 NIMS）、理论合作者 E. Kaxiras，以及 R. Ashoori。后续该体系扩展到魔角三层石墨烯（MATTG，*Nature* 590, 249–255, 2021，超导更强、更可调）与扭转双层—双层石墨烯（TBBG，*Nature* 583, 215–220, 2020）等。

荣誉方面：2020 年沃尔夫物理学奖（Wolf Prize in Physics）共同授予 Pablo Jarillo-Herrero、Allan H. MacDonald 与 Rafi Bistritzer，授奖词为「for pioneering theoretical and experimental work on twisted bilayer graphene」；Jarillo-Herrero 另获 2020 年美国物理学会 Oliver E. Buckley 凝聚态物理奖。

## 待解命题

本课题记录的开放科学问题是：魔角扭转双层石墨烯中观测到的非常规超导（以及半填充关联绝缘态），其微观配对机制究竟是什么——是电子—电子关联驱动、强耦合配对，还是某种与铜氧化物高 Tc 超导共通的机制？目前尚无被普遍接受的完整微观理论。

本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub：`candidateStatement : Prop := True`，`theorem candidate : candidateStatement := by sorry`。其中 `sorry` 标记的是「未作证明 / 无证明对象」，并非一个尚未完成的数学证明；该物理开放问题本身也未在此被形式化为可判定命题。

## 预期贡献

- 梳理魔角石墨烯从 2011 年 Bistritzer–MacDonald 理论预言，到 2018 年 Cao–Jarillo-Herrero 两篇 *Nature* 实验突破，再到三层/双层—双层扩展的事实时间线，作为凝聚态候选评估的可追溯底本。
- 记录关键物理量：魔角约 1.1°、平带、半填充 Mott 型关联绝缘态、Tc 最高约 1.7 K、载流子密度约 10¹¹ cm⁻²、类铜氧化物超导穹顶、首个纯碳二维超导体。
- 记录所获荣誉（2020 Wolf Prize、2020 Buckley Prize）与代表性合作者，为后续比较其他凝聚态候选提供结构化参照。
- 说明该体系作为可调平带平台研究强关联、非常规超导与量子自旋液体候选的应用价值。

## 局限与风险

- 「有望获奖」是基于公开热度、里程碑论文与所获荣誉（Wolf、Buckley）的选题判断，不构成对诺贝尔物理学奖归属的预测；非常规超导微观机制仍未解决，评选结果受委员会偏好与时机影响。
- 论文中的 Tc、载流子密度、转角等数值均来自原始论文摘要与公开机构来源，引用时应以原始 *Nature* / *PNAS* 论文为准；不同样品、不同器件的数值存在离散。
- 本仓库是对公开资料的整理，不构成独立实验复现或理论结论，也不代表原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 关键资料 References

- Cao, Fatemi, Fang, Watanabe, Taniguchi, Kaxiras, Jarillo-Herrero — Unconventional superconductivity in magic-angle graphene superlattices, *Nature* 556, 43–50 (2018)（魔角约 1.1°、平带、Tc 最高约 1.7 K、类铜氧化物超导穹顶、首个纯碳二维超导体）: https://www.nature.com/articles/nature26160
- Cao, Fatemi, Demir, Fang, Tomarken, Luo, Sanchez-Yamagishi, Watanabe, Taniguchi, Kaxiras, Ashoori, Jarillo-Herrero — Correlated insulator behaviour at half-filling in magic-angle graphene superlattices, *Nature* 556, 80–84 (2018)（半填充 Mott 型关联绝缘态，PDF）: http://ciqm.harvard.edu/uploads/2/3/3/4/23349210/cao_fatemi_demir2018.pdf
- Bistritzer & MacDonald — Moiré bands in twisted double-layer graphene, *PNAS* 108(30):12233–12237 (2011)（魔角约 1.1°、层间隧穿速度趋零、平带理论预言）: https://www.pnas.org/doi/10.1073/pnas.1108174108
- MIT News — Pablo Jarillo-Herrero wins Wolf Prize for groundbreaking work on twistronics（2020 Wolf Prize，与 MacDonald、Bistritzer 共享；2011 理论预言启发 2017 实验）: https://news.mit.edu/2020/mit-pablo-jarillo-herrero-wins-wolf-prize-physics-0116
- Wolf Foundation — Pablo Jarillo-Herrero（授奖词 for pioneering theoretical and experimental work on twisted bilayer graphene；2011 MacDonald–Bistritzer 计算魔角 1.1°）: https://wolffund.org.il/pablo-jarillo-herrero/
- UT Austin College of Natural Sciences — Allan MacDonald Wins Wolf Prize in Physics（Bistritzer–MacDonald 2011 计算、1.1° 魔角、2017 Jarillo-Herrero 实验验证）: https://cns.utexas.edu/news/accolades/allan-macdonald-wins-wolf-prize-physics
- Jarillo-Herrero Group, MIT — Research（MATBG 两篇 2018 *Nature*、MATTG *Nature* 590,249 2021、多层魔角 *Nature Materials* 2022 代表论文清单）: https://jarillo-herrero.mit.edu/research/

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 占位 stub，namespace NobelDaily；开放物理问题未形式化为可判定命题，证明目标以 sorry 标记，无证明对象。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定（leanprover/lean4:v4.37.0-rc1）。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；相关著作权归原作者、期刊及权利方所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明，本开放物理问题本身也未在此被形式化为可判定命题。
