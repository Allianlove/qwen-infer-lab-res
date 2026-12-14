# qwen-infer-lab-res

「计算机组成原理」课程项目 **端侧小模型推理性能优化** 的资料与数据仓库。核心代码在 fork 的 [llama.cpp](https://github.com/Allianlove/llama.cpp) 仓库 `lab/` 目录下，本仓库只放不进入代码仓库的内容。

## 交付物

| 交付物 | 位置 |
|---|---|
| 核心仓库（代码与实验脚手架） | [Allianlove/llama.cpp](https://github.com/Allianlove/llama.cpp)，实验代码在 `lab/scaffold` 分支的 `lab/` 目录 |
| 上游 PR（`llama-bench --rss`） | [#34641](https://github.com/ggml-org/llama.cpp/pull/34641)，分支 `feat/llama-bench-rss`，提交 `llama-bench : add --rss to report peak RSS`；起草记录见 `00_admin/PR_llama-bench-rss.md` |
| 项目报告 | `40_report/02_实验报告_端侧小模型推理性能优化.pdf`（另附 `.docx` 源文件） |
| 原始数据来源 | 本仓库 `20_data/`（数据、插图、模型来源登记） |

## 实验概况

| 项 | 内容 |
|---|---|
| 题目 | 题目（一）AI 推理与搜索 —— Qwen3 小模型端侧推理优化 |
| 模型 | Qwen3-0.6B（Q4_K_M / Q8_0 / BF16）、Qwen3-1.7B（Q4_K_M / Q8_0） |
| 推理引擎 | llama.cpp（`lab/scaffold` 分支），CPU 后端为主，CUDA 后端作对照 |
| 硬件 | Intel i7-13650HX（6P+8E，20 线程，2.6 GHz）、15.7 GiB DDR5-5600、RTX 4070 Laptop 8188 MiB |
| 系统与工具链 | Windows 11 26200 / MSVC 19.41.34120 / CMake 4.4.4 / Ninja 1.11.0 / CUDA 13.0 |
| 核心结论 | 解码阶段受内存带宽约束，优化主轴是降低每 token 的搬运字节数；实测带宽利用效率 η = 0.71 至 0.85 |

## 目录结构

| 目录 | 内容 |
|---|---|
| `00_admin/` | 选题论证、上游 PR 的起草记录（正文、issue 草稿、提交步骤） |
| `10_literature/` | 文献清单（含 DOI / arXiv 编号） |
| `20_data/` | 模型权重来源登记、原始实验数据（`results/`）与报告插图（`figures/`） |
| `30_logs/` | 实验日志模板与踩坑记录 |
| `40_report/` | 实验报告 PDF（提交版）与 DOCX 源文件 |
| `50_slides/` | 汇报提纲与答辩预备问题 |

## 实验矩阵

共六组、33 组配置，每组由 `llama-bench` 内部重复 5 次取平均。

| 组 | 目的 | 变化量 |
|---|---|---|
| E1 | 线程扩展性 | 线程 1/2/4/6/8/14/20 |
| E2 | 量化与规模 | 0.6B 三档 + 1.7B 两档 |
| E3 | GPU 卸载 | 卸载层数 0/14/99 |
| E4 | 预填充随提示长度 | 提示 384/1920/3968/8064 × KV F16/Q8_0 |
| E5 | 微批大小 | 批 128/256/512 |
| E6 | 解码随历史深度 | 深度 512/2048/4096/8192 × KV F16/Q8_0 |

## 数据文件

`20_data/results/` 内每个 CSV 的列固定为：`exp, config_hash, model_id, params, quant, threads, ctx, kv, gpu_layers, batch, depth, pp_ts, tg_ts, peak_rss_mb, duration_s, status, cmd`，其中 `pp_ts` 为预填充吞吐（token/s）、`tg_ts` 为解码吞吐（token/s）、`config_hash` 由全部配置项生成、`cmd` 是可直接复制的完整命令行。

| 文件 | 内容 | 数据行 |
|---|---|---|
| `e1_threads.csv` | 线程 1 至 20 的 pp/tg/峰值 RSS | 7 |
| `e2_quant.csv` | 五份权重的 pp/tg/峰值 RSS | 5 |
| `e3_backend.csv` | 卸载层数 0/14/99 的 pp/tg | 3 |
| `e4_context.csv` | 四档提示长度 × 两种 KV | 7 |
| `e5_batch.csv` | 批 128/256/512 的 pp/tg | 3 |
| `e6_depth.csv` | 四档深度 × 两种 KV | 8 |
| `thread_scaling.csv` | 八档线程的只读与读写内存带宽（512 MiB 缓冲区） | 8 |
| `summary.csv` | 全部配置汇总与带宽利用效率 η | 33 |

`20_data/figures/` 存报告用的五张 300 dpi 插图（`fig_e1_threads.png` 至 `fig_e6_depth.png`），由 `lab/bench/figures_report.py` 从上述 CSV 直接生成。

## 复现路径

1. 克隆核心仓库并切到 `lab/scaffold` 分支；
2. 按 `lab/README.md` 安装依赖（numpy / psutil / matplotlib）；
3. 按 `20_data/模型来源登记.csv` 从 ModelScope 镜像下载同名权重（huggingface.co 在本机直连超时）；
4. 跑单组实验：`python lab/bench/bench_matrix.py --exp E1 --models-dir <models> --bench-exe <llama-bench>`，已完成配置会按 `config_hash` 自动跳过；
5. 汇总与出图：`python lab/scripts/summarize.py --in lab/results --out lab/results/summary.csv --bw 48.94`，再执行 `python lab/bench/figures_report.py`。

## 数据约定

所有吞吐数字均为 `llama-bench` 重复 5 次的均值，不做挑选；每组配置附完整命令行，任何人重跑都能得到同一量级的结果。测量遵循三条纪律：横向比较只在同一会话内进行（跨会话因热降频可漂移 19%）、测量期间关闭占用带宽的后台程序、涉及 KV 的实验必须用 `-d` 指定深度而不是只改 `-p`。报告为 1 人独立完成，个人系数 1.0。
