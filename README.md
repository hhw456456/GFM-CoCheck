# GFM-CoCheck

**构网型储能支撑下农业微电网电水协同运行充裕度评估方法**

*An Operational Adequacy Assessment Method for Power–Water Coordination in Agricultural Microgrids Supported by Grid-Forming Energy Storage*

本仓库提供论文的[实验结果](data/)、[图件](figures/)和[加密代码包](code/GFM-CoCheck.7z)。GFM-CoCheck 用于校核农业微电网孤岛运行时的启泵安全和固定时段供水能力，并将缺水量分解到管网、库容、电量和构网功率四个环节。

> **代码已加密，论文录取后解密。** 届时作者将在此处公布解密密码。实验结果与图件现可直接下载。
>
> The source code is encrypted. The authors will publish the decryption password here after the paper is accepted. The data and figures are available now.

[查看完整框架图](figures/fig07.pdf) · [表 2 充裕度比较](data/block2_summary_table2.csv) · [表 3 启泵方案经济性](data/block5_starter_economics_table3.csv) · [表 4 多园区复核](data/block4_ieee33_summary_table4.csv)

![图 7 构网安全代理、四元缺水归因与电水替代边界校核框架](figures/fig07.png)

## 如何核对论文结果

以表 2 的长时孤岛算例为例，在 [block2_summary_table2.csv](data/block2_summary_table2.csv) 中筛选 `regime = Regime-A_SteadySized` 和 `fault_window = W3_Long_05-15`。读取 `mean_disp_wdef` 列即可比较日均可调度缺水量。

| 调度方法 | CSV 中的标识 | 日均可调度缺水量（m³/d） | 日均运行成本（元/d） |
| --- | --- | ---: | ---: |
| 传统能量法 | `Energy-Only (M2)` | 51.9351 | 2169.09 |
| GFM-CoCheck | `Proposed (M3)` | 9.1561 | 1112.22 |

在该配置和停电时窗下，按两行未取整的数值计算，日均可调度缺水量降低 82.4%，日均运行成本降低 48.7%。这里使用的是可调度缺水量，表中的总缺水量另见 `mean_wdef`。

## 图表与数据

[figures](figures/) 目录的 `fig01` 至 `fig17` 对应论文图号。每幅图含一份高清 PNG 和一份矢量 PDF。图 7 保留完整流程和跨模块连线。图 1 至图 7 为结构、机理和方法示意图。

[data](data/) 目录提供 13 份 UTF-8 CSV 文件。曲线、节点电压及调度统计均来自模型计算。

| 论文内容 | 数据文件 |
| --- | --- |
| 图 8 至图 11 · 启泵暂态 | [四组波形](data/block1_transient_waveforms.csv)、[暂态指标](data/block1_transient_summary.csv)、[39 组安全域判别](data/block1_cross_scale_sweep.csv) |
| 表 2、图 12 · 充裕度与缺水归因 | [方法对比](data/block2_summary_table2.csv)、[各随机种子的统计](data/block2_per_seed_results.csv) |
| 图 13 · 不同配置下的缺水瓶颈 | [四元分解](data/block2_intrinsic_4way_sweep.csv)、[小库容补充算例](data/block2_small_tank_4way_allnonzero.csv) |
| 图 14、图 15 · 电水替代边界 | [电池容量](data/block3_frontier_H_vs_E.csv)、[变流器功率](data/block3_frontier_H_vs_S.csv)、[参数扫描](data/block3_substitution_grid.csv) |
| 图 16、图 17、表 4 · IEEE 33 节点多园区验证 | [节点电压](data/block4_ieee33_bus_profiles.csv)、[运行指标](data/block4_ieee33_summary_table4.csv) |
| 表 3 · 启泵方案经济性 | [五种启泵方案](data/block5_starter_economics_table3.csv) |

`dw1_pipe`、`dw2_storage`、`dw3_energy` 和 `dw4_gfm` 分别表示管网、库容、电量和构网功率引起的缺水量。字段名后缀 `_pu` 表示标幺值，`_pct` 表示百分数。

## 气象输入

实验使用 [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) 提供的 ERA5-Seamless 逐时再分析数据（Copernicus Climate Change Service / ECMWF，Weather data by Open-Meteo，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）。采样位置为元谋地区北纬 25.71°、东经 101.87°，时区为 Asia/Shanghai。程序据气象变量推算灌溉需水量。

原始下载覆盖 2021 至 2024 年，共 35,064 条小时记录。实验用 2021 至 2022 年构建历史样本，以 2023 年检验。2024 年数据未参与上述比较。仓库不分发原始气象文件，解密后的脚本提供下载和版本校验。文中用于校核的[元谋站观测资料](https://doi.org/10.12380/Meteo.msdc.000059)请通过数据提供方获取。

## 论文录取后的复现步骤

下载完整仓库。用 7-Zip 打开 [GFM-CoCheck.7z](code/GFM-CoCheck.7z)，将包内文件解压至仓库根目录，使 `agriplat/`、`experiments/`、`plotting/` 与 `data/` 同级。以下命令均在根目录执行，建议使用 Python 3.12 独立环境。

```sh
python -m pip install -r requirements.txt
python experiments/gfm_special_issue_suite.py --blocks 1 --workers 1
```

第 1 模块可离线验证启泵暂态。完整实验还需要逐时气象输入。若下载数据的校验值与归档版本不同，脚本会提示并停止写入。

```sh
python experiments/prepare_weather.py --download
python experiments/prepare_weather.py --check
python experiments/gfm_special_issue_suite.py --blocks 1,2,3,4 --workers 4
python experiments/check_small_tanks.py
```

第 3 模块同时计算第 5 模块的启泵经济性。小库容补充算例由独立复核脚本重新计算。新结果写入 `results/`，归档表保留在 `data/`。

重绘图件需要 XeLaTeX、TikZ、宋体、黑体、Times New Roman 和 TeX Gyre Termes Math。仅重绘数值图时可使用 `--section plots`，无需 XeLaTeX。

```sh
python plotting/build_figures.py --source data
python plotting/build_figures.py --source results
```

上述命令分别使用归档数据和新计算结果，输出到 `reproduced_figures/data/` 和 `reproduced_figures/results/`。

## 归档校验

本次打包已用归档数据重绘 17 幅图，并复算第 1 模块和小库容补充算例。暂态汇总及安全域判别与归档值一致，逐时刻波形存在微小浮点差异。其余模块沿用归档结果，未在本次打包时完整重跑。

加密包使用 7z AES-256 并加密文件名。`code/GFM-CoCheck.7z` 的 SHA-256 校验值为

```text
c4009de42cef8e463a2539ab98b931de0740c73a70fc8cbb60948a232c1de371
```
