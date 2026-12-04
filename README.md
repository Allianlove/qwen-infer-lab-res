# qwen-infer-lab-res

「计算机组成原理」课程项目 **端侧小模型推理性能优化** 的资料与数据仓库。核心代码在 fork 的 [llama.cpp](https://github.com/Allianlove/llama.cpp) 仓库 `lab/` 目录下，本仓库只放不进入代码仓库的内容。

## 实验概况

| 项 | 内容 |
|---|---|
| 题目 | 题目（一）AI 推理与搜索 —— Qwen3 小模型 CPU 推理优化 |
| 模型 | Qwen3-0.6B、Qwen3-1.7B（GGUF，Q4_K_M / Q8_0 / FP16） |
| 推理引擎 | llama.cpp 1.1.0-dev，CPU 后端 |
| 硬件 | Intel i7-13650HX（6P+8E，20 线程，2.6 GHz）、15.7 GiB DDR5、RTX 4070 Laptop |
| 系统与工具链 | Windows 11 26200 / MSVC 19.41；对照组 WSL2 Ubuntu 20.04 / GCC 9.4 |
| 核心结论 | 解码阶段受内存带宽约束，优化主轴是降低每 token 的搬运字节数 |

## 目录结构

| 目录 | 内容 |
|---|---|
| `00_admin/` | 选题论证、报告正文 |
| `10_literature/` | 文献清单（含 DOI / arXiv 编号） |
| `20_data/` | 模型权重来源登记、原始实验数据 |
| `30_logs/` | 实验日志、环境快照、踩坑记录 |
| `50_slides/` | 汇报提纲与答辩预备问题 |

## 复现路径

1. 克隆核心仓库并切到 `lab/scaffold` 分支；
2. 按 `lab/README.md` 安装依赖（numpy / psutil / matplotlib）；
3. 用 `lab/bench/bench_matrix.py --exp E1..E5` 重跑实验，数据落到 `lab/results/`；
4. 按 `20_data/模型来源登记.csv` 下载同名权重，可用登记的 SHA256 校验。

## 数据约定

所有吞吐数字均为 `llama-bench` 重复 5 次的均值 ± 标准差，不做挑选；每组配置附完整命令行，保证任何人重跑可得到同一量级的结果。报告为 1 人独立完成，个人系数 1.0。
