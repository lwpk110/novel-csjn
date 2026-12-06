# 《长生纪年》短剧工程总览

> 本目录为小说《长生纪年：红尘百世，一棺藏万古》的 **9:16 竖屏漫剧 / AI 短剧** 资产与制作工作区，聚焦把原著正文的十四世群像与草蛇灰线转化为可工业化生产的视觉资产、剧本、分镜与成片交付件。

---

## 一、目录结构与职责

| 路径 | 职责说明 | 核心产出 |
| :--- | :--- | :--- |
| [00-pipeline-规范.md](./00-pipeline-规范.md) | 短剧工业化生产 SOP | 选章改编 → 角色定妆 → 分镜与 Prompt → 视频生成与质检全流程 |
| [bible/README.md](./bible/README.md) | 短剧视觉圣经模板 | 年代服化道、光影板块色调基调、防现代穿帮红线 |
| [characters/README.md](./characters/README.md) | 角色资产索引与定妆档案 | 角色卡 `profile.md`、去水印定妆照 `定妆照-v*.jpg`、生图 Prompt |
| [episodes/README.md](./episodes/README.md) | 分集短剧剧本库 | 适配原著章节的单集剧本（节奏切分、台词、音效标记） |
| [storyboards/README.md](./storyboards/README.md) | 分镜脚本与镜头清单 | 景别、运镜、时长、图生视频 Prompt、口型/音效表 |
| [prompts/README.md](./prompts/README.md) | 通用短剧 Prompt 模板库 | 9:16 竖屏构图模板、跨镜头一致性词库、负向防穿帮词库 |
| [exports/README.md](./exports/README.md) | 成片交付清单与 Manifest | `manifest.json` 交付元数据、分辨率/帧率质检表、外部媒体索引 |

---

## 二、与 `writing/` 设定的同步规则（Single Source of Truth）

1. **总纲设定唯一真源**：所有世界观、主角反龙傲天边界、四大光影板块规则、万古黑砖与红尘缩地步体系，一律以 [writing/00-设定圣经-总纲.md](../writing/00-设定圣经-总纲.md) 为准（该文件由 `scripts/sync-writing-bible.ts` 从 `src/data/novelData.ts` 同步生成）。
2. **人物命名与关系基准**：角色名字、昵称、寿元与跨世关系边必须严格对齐 [writing/02-人物与关系图谱.md](../writing/02-人物与关系图谱.md)。例如第一卷男女主严格写作 **沈青崖** 与 **苏晚晴**，不得错写为同音异字。
3. **当前状态与伏笔校验**：编写第一卷或后续卷分集剧本与分镜道具细节时，须核对 [writing/state/current_state.md](../writing/state/current_state.md) 与 [writing/state/pending_hooks.md](../writing/state/pending_hooks.md)（如 `ch010` 右腕「红尘初印」暗疤、`ch006`「平安」枣木墨斗与「三弯一折平安结」、紫檀木梳与星纹桃木簪等关键信物），严禁在前期未解锁的卷次提前使用后期能力（例如第一卷尚未习得红尘缩地步）。
4. **回写原则**：若短剧改编过程中为强化视听表现新增了视觉锚点（例如特定服饰纹样、木工工具细节），不得反向违背 `writing/` 核心设定，应以视觉补充形式沉淀在 `bible/` 与对应 `profile.md` 中。

---

## 三、9:16 竖屏交付与大文件管理规范

### 1. 成片交付技术指标
- **画幅比例**：`9:16` 竖屏（推荐成片 `1080×1920`，测试样片最低 `720×1280`）。
- **帧率与编码**：`24fps` 或 `30fps`，H.264（`mp4`）封装，音频 `48kHz / 16-bit / AAC` 立体声，人声响度目标 `-14 LUFS ± 1 LU`。
- **单集时长**：契合抖音 / 红果 / 快手竖屏短剧节奏，单集控制在 **90 – 150 秒**，前 3 秒必须出现强视听钩子（画面冲突或悬念台词）。

### 2. Git 仓库大文件管理规范
- **入库文件**：文本资产（`*.md`、`*.json`）、分镜/Prompt 配置，以及单张体积可控且已完成去水印质检的定妆照参考图（如 `characters/**/定妆照-v*.jpg`）可直接提交 Git 跟踪。
- **忽略大体积二进制**：成片视频与多轨音频二进制（`short-drama/exports/**/*.{mp4,mov,mkv,wav,mp3,aac,flac}`）已在仓库根目录 [.gitignore](../.gitignore) 中配置忽略，禁止直接 commit 进 Git 历史。
- **可追溯交付**：每次成片输出均须在 `short-drama/exports/` 对应目录保留 `README.md` 与 `manifest.json`，记录外部网盘/对象存储地址、SHA-256 校验码与版本号，保证“仓库轻量、交付可溯”。
