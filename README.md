# Figurecraft Atlas · 科研图法图谱

**按问题选图，不按期刊选图。** 现收录 4 张论文图件，来自 The Lancet Planetary Health、Cell、Nature Communications 和 Proceedings of the National Academy of Sciences。这是面向各学科科研读者的公益图件参考，按图型、数据和分析任务收录。

| 我想展示什么 | 图型 | 案例 |
|---|---|---|
| 多个城市的综合指数在哪里高或低 | 分级点符号地图 | [01 · The Lancet Planetary Health](#01--欧洲城市健康设计) |
| 大型矩阵如何同时展示全局和局部 | 注释热图＋局部详图 | [02 · Cell](#02--全局热图与局部放大) |
| 全球格局和分组差异如何互证 | 点地图＋分组统计组合图 | [03 · Nature Communications](#03--全球城市扩张与人口增长) |
| 地图上的空间分布与分组构成如何一起展示 | 双变量点地图＋统计插图＋桑基图 | [04 · PNAS](#04--全球城市绿化与降温趋势) |

> 期刊指标以可核查的 **2024 年 JCR 快照**统一展示，不是论文发表当年的指标，也不表示当前最新值。图解是本仓库的阅读笔记，不是原作者的图注。

## 01 · 欧洲城市健康设计

**文章**：Building a Healthy Urban Design Index (HUDI): how to promote health and sustainability in European cities  
**期刊**：The Lancet Planetary Health，2025 · **[JCR Q1 · IF 21.6](https://topj.lib.whu.edu.cn/show.asp?cat=esi&id=8302)**  
**原图**：[Fig. 4](https://ars.els-cdn.com/content/image/1-s2.0-S2542519625001093-gr4_lrg.jpg) · [论文 DOI](https://doi.org/10.1016/S2542-5196(25)00109-3)

![HUDI Figure 4：城市尺度分级符号地图](hudi-fig4.jpg)

*Federica Montana 等，2025，Fig. 4 · [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)*

- **图型**：分级符号地图。点的位置表示地点，颜色表示指标等级，大小表示规模或数量。
- **适用数据**：带坐标的地点记录，至少有一项可分级的指标；若用点大小，还需要一项可排序或可量化的变量。
- **用法**：比较空间分布、识别集中区和异常点。颜色断点和圆大小要有独立图例；多期对照应固定分级标准，密集区域可加局部放大。

## 02 · 全局热图与局部放大

**文章**：Tabula Sapiens 2.0: A comprehensive transcriptomic atlas of human cell types  
**期刊**：Cell，2026 · **[JCR Q1 · IF 42.5](https://topj.lib.whu.edu.cn/show.asp?cat=sci&id=3074)**  
**原图**：[Fig. 2](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426009372-gr2_lrg.jpg) · [论文 DOI](https://doi.org/10.1016/j.cell.2026.08.010) · [许可记录](https://weizmann.elsevierpure.com/en/publications/tabula-sapiens-20-a-comprehensive-transcriptomic-atlas-of-human-c/)

![Cell Figure 2：全局注释热图与局部放大](cell-fig2.jpg)

*The Tabula Sapiens Consortium，2026，Fig. 2 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)*

- **图型**：带分组注释的热图与局部放大。总图看矩阵整体结构，标框和放大图呈现重点区域。
- **适用数据**：样本 × 变量、类别 × 指标等二维矩阵；有可解释的分组、排序或标准化依据时尤其合适。
- **用法**：查看成块模式、组间差异和异常值。不同面板共用尺度才可直接比颜色；尺度不同时分别标注，缺失值不要画成零。

## 03 · 全球城市扩张与人口增长

**文章**：Dramatic uneven urbanization of large cities throughout the world in recent decades  
**期刊**：Nature Communications，2020 · **[JCR Q1](https://www.iit.comillas.edu/publicacion/info_revista/en/426/Nature_Communications) · [IF 15.7](https://www.nature.com/ncomms/ncomms/journal-information)**  
**原图**：[Fig. 1](https://www.nature.com/articles/s41467-020-19158-1/figures/1) · [论文 DOI](https://doi.org/10.1038/s41467-020-19158-1)

![Nature Communications Figure 1：全球城市扩张和人口增长组合图](urbanization-fig1.png)

*Liqun Sun、Ji Chen、Qinglan Li、Dian Huang，2020，Fig. 1 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)*

- **图型**：地图与分组统计组合图。地图展示位置与空间分布，配图比较各组的变化量或构成。
- **适用数据**：带位置、分组和数值的记录；如比较变化，还需要可比的起止时期和统一的统计范围。
- **用法**：把整体空间格局与分组差异放在一起看。各面板尽量使用同一套颜色和分组，注明分母，分开呈现绝对变化与相对变化。

## 04 · 全球城市绿化与降温趋势

**文章**：Diminishing cooling returns of urban greening amid a warming climate  
**期刊**：Proceedings of the National Academy of Sciences，2026 · **[JCR Q1 · IF 9.1](https://www.iit.comillas.edu/publicacion/info_revista/en/499/Proceedings_of_the_National_Academy_of_Sciences_of_the_United_States_of_America)**  
**来源**：[论文 DOI](https://doi.org/10.1073/pnas.2616535123) · [Crossref 许可记录](https://api.crossref.org/works/10.1073/pnas.2616535123)

![全球城市绿化与降温趋势：双变量点地图、统计插图与分区域桑基图](pnas-urban-greening.jpg)

*Song Leng、Hongbin He、Alfredo Huete、Ekena Rangel Pinagé、Wenjie Zhang、Honghao Ding、Liding Chen、Ranhao Sun，2026，123(43)，e2616535123 · [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)*

- **图型**：双变量点地图与统计插图组合。地图显示空间格局，小图补充分布和比例，底部用并列的桑基图比较分组构成。
- **适用数据**：带坐标的观测记录，含两项可比较的指标、分组标签，以及可交叉汇总的类别。
- **用法**：先看空间聚集，再用分布图比较组间差异，用桑基图看类别如何对应。多组对照应注明分母；连线宽度表示数量或比例，不代表因果。

## 继续添加

新条目请复制 [收录模板](ENTRY-TEMPLATE.md)。编号按 DOI＋图号去重，一篇论文可以收多个有不同用途的图。原图再分发只在核验对应图件许可后进行；未明确授权的只链接原图并用原创示意标注，第三方图片权利不因进入本仓库而改变。
