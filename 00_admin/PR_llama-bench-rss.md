# PR 起草：给 llama-bench 加 `--rss`（峰值常驻内存）

## 0. 当前状态

| 项 | 值 |
| --- | --- |
| fork | `Allianlove/llama.cpp` |
| 分支 | `feat/llama-bench-rss` |
| 提交 | `a25cf5aa8` — `llama-bench : add --rss to report peak RSS`（带 `Assisted-by: Doubao`） |
| 变更量 | `tools/llama-bench/llama-bench.cpp`，+105 / −2，单文件、单目的 |
| base | `ggml-org/llama.cpp:master` @ `59b716523` |
| **PR** | **https://github.com/ggml-org/llama.cpp/pull/34641**（2026-12-14 创建，open） |

已完成：代码（含 `rss_sampler` 析构兜底）、本地编译（MSVC 19.41 + CMake 4.4.4）、五种输出格式实测、提交信息按上游风格改写并强推、PR 已在上游创建。

以下 1–5 节保留为过程记录；第 2、3 节的正文与 issue 草稿已经实际用于 #34641。#34641 创建时未附 issue，若维护者要求先走 issue，用第 3 节改写成 issue 再在 PR 里补 `Closes` 链接。

---

## 1. 开 PR 前必须先定的三件事

1. **要不要先开 issue。** `CONTRIBUTING.md` 明确写"功能类改动通常应先有 issue"，`AGENTS.md` 的 quick-reject 清单第一条就是"有没有先行 issue/discussion"。这是一个新命令行开关，属于典型的功能类改动。两条路：先开 issue（第三节有草稿，等维护者一句"PR welcome"再开 PR，成功率最高），或者直接开 PR 并在正文里说明"issue 搜索未发现同类功能，属小增量"。我推荐前者，但要多等一到几天。
2. **AI 披露写 YES。** 模板里 "AI usage disclosure" 一栏不能空着，代码和这段描述都有 AI 参与，如实写 YES 并说明用了什么。这是硬性要求，写 NO 属于虚假陈述。
3. **新贡献者同时只能有 1 个 open PR。** 你账号下目前没有已合并 PR，所以第二个候选（Windows CUDA 构建文档 / llama-bench 默认线程数）必须等这个有结果再提。

另外一条边界：按 `AGENTS.md` 与 `skills/code-review/SKILL.md` 的硬规则，AI 不能代写、代发 PR 评论或评审回复，所以 PR 提交后评论区得你自己回，我可以帮你把要说的东西整理成私有草稿。

---

## 2. PR 正文（英文，整段复制进网页表单）

标题：`llama-bench : add --rss to report peak RSS`

````markdown
## Overview

Adds a `--rss` flag to `llama-bench` that reports the peak resident set size of the process in MiB, as a new `peak_rss_mb` field in the csv, json, jsonl, markdown and sql output. Deciding on a quantization or on an offload configuration is a memory decision as much as a speed one, and the GGUF file size does not answer it: the resident set also holds the KV cache, the compute buffers and the runtime.

The sampler is a background thread started after warmup and stopped after the timed repetitions, so the number covers the same window as the reported timings. It reads `K32GetProcessMemoryInfo` on Windows, `task_info(MACH_TASK_BASIC_INFO)` on macOS and `/proc/self/statm` on Linux, and reports 0 on other platforms. The field is always present so the output schema does not depend on the flags; without `--rss` it stays 0.

<details>
<summary>Test output, Windows 11 / MSVC 19.41 / i7-13650HX, Qwen3-0.6B Q4_K_M</summary>

```
llama-bench -m Qwen3-0.6B-Q4_K_M.gguf -p 512 -n 128 -t 6 -r 3 --rss -o md

| model                    |       size |   params | backend | threads |   rss |  test |              t/s |
| ------------------------ | ---------: | -------: | ------- | ------: | ----: | ----: | ---------------: |
| qwen3 0.6B Q4_K - Medium | 372.65 MiB | 596.05 M | CPU     |       6 |   742 | pp512 | 448.72 ± 10.93   |
| qwen3 0.6B Q4_K - Medium | 372.65 MiB | 596.05 M | CPU     |       6 |   685 | tg128 |  77.31 ± 2.13    |
```

The prompt-processing row is higher because it carries the whole 512-token batch buffer, the decode row settles back to the weight file plus the KV cache.

Sampling costs nothing measurable: six alternating runs of `-p 0 -n 128 -t 6 -r 5` gave 78.28, 76.63 and 78.41 t/s with the flag against 77.44, 77.21 and 77.02 t/s without it, which is inside the run-to-run spread of this machine.

Only the Windows path is tested on hardware; the macOS and Linux paths are written against the documented APIs but not executed here.
</details>

## Additional information

The field is appended at the end of `get_fields()`, so csv/json/jsonl/sql pick it up without touching their printers; only the markdown table needs the conditional column. `-fitt` already reports device memory for offload fitting, but nothing in the tool reports host RSS, which is what decides whether a model plus its KV cache fits in system RAM.

## Requirements

- [x] I have read and agree with the [contributing guidelines](https://github.com/ggml-org/llama.cpp/blob/master/CONTRIBUTING.md)
- [x] AI usage disclosure: YES - the flag, the platform helpers and this description were written with an AI assistant (Doubao); I reviewed the diff, built it locally and ran the tests above, and take full responsibility for the change.

_Written with Doubao_
````

正文写法守的是 `AGENTS.md` 的规矩：开头两句说清改了什么、为什么，正文不超过三段，日志和测试细节全部塞进 `<details>`，没有加粗、没有 emoji、没有长 bullet 列表，结尾带 `_Written with Doubao_`。三个 `##` 标题是仓库 PR 模板自带的骨架，不是自己加的装饰。

---

## 3. issue 草稿（选"先开 issue"这条路时用）

标题：`llama-bench: report peak RSS of the run`

```markdown
llama-bench reports tokens per second but not how much memory the run needed, so comparing two quantizations or two offload settings only tells half the story. The GGUF size is not a substitute, since the resident set also contains the KV cache, the compute buffers and the runtime, and it changes with context depth and batch size.

Would a `--rss` flag that samples the resident set during the timed repetitions (warmup excluded) and reports the peak as a `peak_rss_mb` field be welcome? I have a small implementation ready: a 20 ms sampling thread, `K32GetProcessMemoryInfo` on Windows, `task_info` on macOS, `/proc/self/statm` on Linux, no change to the benchmark loops, and the markdown/csv/json output gains one column that stays 0 when the flag is off.

There is a PR at #<number> if the direction looks right.
```

如果先开 issue，PR 正文第一句改成 "Closes #<issue>"，其余不动。

---

## 4. 提交时怎么点

1. 打开 `https://github.com/Allianlove/llama.cpp/pull/new/feat/llama-bench-rss`。
2. base 选 `ggml-org/llama.cpp` `master`，head 选 `Allianlove/llama.cpp` `feat/llama-bench-rss`。
3. 标题、正文照第 2 节粘；"AI usage disclosure" 那行保持 YES。
4. 提交后把 PR 号告诉我，我据此调整报告第 7 章里"提 PR"那段的措辞（报告里目前只写了分支与提交，没有 PR 号）。

---

## 5. 被 review 之后（备忘）

- 改代码：在 `C:\Users\Allianlove\Desktop\计组实验\core-repo` 改，复制到 `C:\llama-cpp-win\core-repo` 编译验证，再 `commit --amend` + `push --force-with-lease`。
- 维护者常问的两点，答案已经准备好：为什么不做成默认开启（会多一个线程，虽然 <1%，但基准工具默认路径不该多东西）；为什么不直接读模型文件大小（KV cache 随 `-d`/`-c` 变化，实测 0.6B 在 `-d 8192` 下 KV 占 1680 MB，比权重还接近）。
- 若被判"应先有 issue"，退回第 3 节，开 issue 等回复，PR 先关掉再重开，不硬顶。
