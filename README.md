# Figurecraft Atlas · 科研图法图谱

**按问题选图，不按期刊选图。** 现收录 3 张论文原图，来自 The Lancet Planetary Health、Cell 和 Nature Communications。优先收能借鉴到地理空间、城市、点云和遥感论文的做法。

| 我想展示什么 | 图型 | 案例 |
|---|---|---|
| 多个城市的综合指数在哪里高或低 | 分级点符号地图 | [01 · The Lancet Planetary Health](#01--欧洲城市健康设计) |
| 大型矩阵如何同时展示全局和局部 | 注释热图＋局部详图 | [02 · Cell](#02--全局热图与局部放大) |
| 全球格局和分组差异如何互证 | 点地图＋分组统计组合图 | [03 · Nature Communications](#03--全球城市扩张与人口增长) |

> 期刊指标以可核查的 **2024 年 JCR 快照**统一展示，不是论文发表当年的指标，也不表示当前最新值。Q1 为 JCR 学科分区，不等于中科院一区；只在另有来源时补注中科院分区。图解是本仓库的阅读笔记，不是原作者的图注。

## 01 · 欧洲城市健康设计

**文章**：Building a Healthy Urban Design Index (HUDI): how to promote health and sustainability in European cities  
**期刊**：The Lancet Planetary Health，2025 · **[JCR Q1 / Environmental Sciences；Public, Environmental & Occupational Health · IF 21.6（2024）](https://topj.lib.whu.edu.cn/show.asp?cat=esi&id=8302)** · [中科院医学一区、TOP（武大图书馆收录口径）](https://apps.lib.whu.edu.cn/topj/search.asp?cat=zk1&ordertype=asc&page=11&q=&xk=53)  
**原图**：[Fig. 4](https://ars.els-cdn.com/content/image/1-s2.0-S2542519625001093-gr4_lrg.jpg) · [论文 DOI](https://doi.org/10.1016/S2542-5196(25)00109-3)

![HUDI Figure 4：城市尺度分级符号地图](hudi-fig4.jpg)

*Federica Montana 等，2025，Fig. 4。按[原文许可 CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)收录，未裁剪、改色或修改图件；不是本仓库原创。*

- **图型**：分级点符号地图（graduated-symbol map）。颜色看指数分位组，圆的大小区分城市规模层级。
- **适合的数据**：城市坐标＋一个可排序指标＋一个规模分组，尤其适合地点数量多但没有统一行政区面数据的情形。
- **适合的分析**：区域格局、城市层级对照、离群位置初筛。可另配城市内部网格图分析街区差异。
- **值得借鉴**：在一张地图上同时保留城市层级与指标高低；在拥挤地区单独放大。跨年份对照要固定颜色断点，避免把分位组误读为绝对分数变化。

## 02 · 全局热图与局部放大

**文章**：Tabula Sapiens 2.0: A comprehensive transcriptomic atlas of human cell types  
**期刊**：Cell，2026 · **[JCR Q1 / Cell Biology · IF 42.5（2024）](https://topj.lib.whu.edu.cn/show.asp?cat=sci&id=3074)**  
**原图**：[Fig. 2](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426009372-gr2_lrg.jpg) · [论文 DOI](https://doi.org/10.1016/j.cell.2026.08.010) · [许可记录](https://weizmann.elsevierpure.com/en/publications/tabula-sapiens-20-a-comprehensive-transcriptomic-atlas-of-human-c/)

![Cell Figure 2：全局注释热图与局部放大](cell-fig2.jpg)

*The Tabula Sapiens Consortium，2026，Fig. 2；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，原图未修改。*

- **图型**：带分组注释的大矩阵热图＋局部放大。总图用边缘色带标出组别，用框把感兴趣的块定位到下方详图。
- **适合的数据**：对象×特征的高维矩阵；行或列有可解释的层级标签。例如三维城市指标综述中「论文×指标家族」，或点云基准中「模型×测试情景」。
- **适合的分析**：模块定位、指标共现、分组内的异质性；点击或纸面细读时都有明确入口。
- **易错点**：子面板量程不同就分别标色标。没有标准化或尺度不一致时，不要把不同子图的色深直接相互比较；二元矩阵的未报告和明确不使用要分开。

## 03 · 全球城市扩张与人口增长

**文章**：Dramatic uneven urbanization of large cities throughout the world in recent decades  
**期刊**：Nature Communications，2020 · **[JCR Q1](https://www.iit.comillas.edu/publicacion/info_revista/en/426/Nature_Communications) · [IF 15.7（2024）](https://www.nature.com/ncomms/ncomms/journal-information)**  
**原图**：[Fig. 1](https://www.nature.com/articles/s41467-020-19158-1/figures/1) · [论文 DOI](https://doi.org/10.1038/s41467-020-19158-1)

![Nature Communications Figure 1：全球城市扩张和人口增长组合图](urbanization-fig1.png)

*Liqun Sun、Ji Chen、Qinglan Li、Dian Huang，2020，Fig. 1；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，原图未修改。*

- **图型**：全球点地图＋分组分布统计的组合图。同一图里先看大城市扩张与人口增长的位置，再看不同经济组别的分布。
- **适合的数据**：位置、城市基准规模、同一时期的变化量与分组；适合数百至数千个城市。
- **适合的分析**：城市扩张与人口增减的空间对应关系，分层描述和异常案例定位。可借鉴到全国城乡聚落图谱。
- **易错点**：在正文标清分母是“城市个数”还是“面积/人口”；绝对变化和变化率分别作图。双轴是读图难点，若两个量纲都重要，可以拆分成并列小图。

## 继续添加

新条目请复制 [收录模板](ENTRY-TEMPLATE.md)。编号按 DOI＋图号去重，一篇论文可以收多个有不同用途的图。原图再分发只在核验对应图件许可后进行；未明确授权的只链接原图并用原创示意标注，第三方图片权利不因进入本仓库而改变。
