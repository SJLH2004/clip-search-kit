# 更新日志

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.0.3] - 2026-12-17

- **PyPI 分发名改为 `clip-search-kit`**：原包名 `clipkit` 已被 PyPI 上的另一个项目占用，
  无法发布。模块名与 CLI 仍为 `clipkit`，安装命令：`pip install clip-search-kit`。
- 修正 `pyproject.toml` 中占位的 Homepage 链接（`<you>` → `SJLH2004`）。

## [1.0.2] - 2026-12-07

- 文档：新增英文概览（语义检索 / 台词检索 / 本地运行 / 快速开始）。

## [1.0.1] - 2026-10-12

文档与来源说明补充，无功能变更。

### 新增
- `PROVENANCE.md`：说明项目的真实起点、用途到的外部模型，以及本版做过的工程优化与修掉的缺陷
- `PROVENANCE.en.md`：上述说明的英文版
- README 增加「来源与演变」章节，并链接到来源说明

### 修正
- `PROVENANCE.md` 中一处模板拼接残留
- `sync_from_skill.sh` 的同步清单补齐

### 说明
- 包内自测 36 项全部通过，零第三方依赖

## [1.0.0] - 2026-10-11

首个公开版本。
### 核心能力
- **画面语义检索**：中文描述 → 画面帧 + 素材名 + 时间码
- **VLM 描述混合排序**：CLIP 视觉相似度 + 画面描述关键词加权，每条结果附带命中理由
- **台词检索**：关键词优先，无字面命中时用 CLIP 对台词段做语义兜底
- **时间线视图**：画面帧与台词按时间码合并
- **分类筛选**：从 VLM 的结构化字段（景别 / 是否手部特写 / 有无器械）推导，而非关键词瞎猜

### 流水线命令
- `init` / `update`：初始化与修改配置（所有路径来自 `clipkit.json`，代码零硬编码）
- `doctor`：逐项报告环境能力与缺口，支持跨解释器探测
- `scan`：扫描素材目录（ffprobe 读时长 / 分辨率）
- `frames`：按 20%/50%/80% 多帧抽取，支持并发与断点续跑
- `index`：中文-CLIP 向量索引
- `tag`：视觉大模型打标（智谱 / Kimi / 火山方舟），断点续跑
- `transcribe`：faster-whisper 本地转写，全程离线
- `serve` / `query`：网页检索 / 命令行检索
- `demo`：零依赖生成合成数据，用于快速验证

### 工程
- **零云依赖**：HTTP 服务只用标准库 `http.server`，无 Flask
- **优雅降级**：缺 numpy 退化关键词检索；缺 pillow 跳过占位图；缺 tkinter 降级控制台菜单；缺 faster-whisper 无台词检索
- **三种界面**：tkinter 图形面板 / 控制台菜单 / Web 面板，自动按环境选择
- **跨平台**：Windows / macOS / Linux 均可（ffmpeg 探测覆盖三平台常见路径）
- **可安装**：`pip install --user --no-deps .` 后任意目录可用
- **自测**：`selftest.py` 35 项检查，零第三方依赖，可直接在 CI 跑
- **可作 AI 技能**：`SKILL.md` + `INSTRUCTIONS.md` + `PORTABILITY.md`，可被多种 agent 平台复用

### 已知边界
- 检索是模糊排序，结果需人工核对
- 时间码为粗定位（默认每条素材 3 帧）
- 纯英文查询效果一般（使用中文 CLIP）