# 分镜脚本与镜头清单规范（Storyboards）

> 本目录将 `episodes/` 中的单集剧本拆解为可执行 AI 图生图 / 图生视频的逐镜清单（命名：`vXX-epXXX-storyboard.md`）。

---

## 一、镜头表字段规范

| 字段 | 说明 | 示例值 |
| :--- | :--- | :--- |
| `Shot ID` | 镜头编号（`S01` 起顺序递增） | `S01` |
| `时间轴` | 预计起止秒数与单镜时长（建议 2–5 秒） | `00:00–00:03 (3s)` |
| `景别 / 机位` | 特写 / 近景 / 中景 / 全景 + 仰俯角 | `特写 · 低机位平视` |
| `运镜` | 固定 / 慢推 / 微摇 / 缓拉 / 手持微晃 | `极慢推镜（Slow Push-in）` |
| `参考角色 / 资产` | 绑定的定妆照或场景参考路径 | `characters/v01-青溪县城/苏晚晴/定妆照-v1.jpg` |
| `图生视频 Prompt` | 英文动作与物理微动态指令（控制幅度） | `Slowly blinking teary eyes, gentle snow falling outside window, flickering oil lamp flame...` |
| `台词 / 音效 / 字幕` | 配音台词（无声动作标注 `[无台词]`）与环境声效 | `[无台词] 寒风呜咽，木窗轻响；指尖在灰尘写下“平安”` |

---

## 二、分镜清单模板（可直接复制使用）

```markdown
# v01-ep001 分镜清单：雪夜无钉棺与一饭收留

- **关联剧本**：`short-drama/episodes/v01-ep001-*.md`
- **画幅 / 帧率**：`9:16`（`1080×1920`），`24fps`

| Shot ID | 时间轴 | 景别 / 机位 | 运镜 | 参考资产 | 图生视频 Prompt（动作与光影） | 台词 / 音效 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `S01` | `00:00–00:03 (3s)` | 俯拍特写 | 急推 | `bible/README.md` | Heavy rain splashing on muddy tomb stone, jagged lightning flash revealing a cracked dark iron phone screen lighting up with a glowing green full-battery icon and briefly flashing a dim warm oil-lamp photo of a woman mending clothes from behind | 暴雨雷鸣 + 一声清脆「叮」 |
| `S02` | `00:03–00:07 (4s)` | 中近景 | 固定微晃 | `沈青崖/定妆照-v1.jpg` | Cypress coffin lid sliding open smoothly along dovetail wooden grooves without nails, young carpenter sitting up shivering with wood shavings on hair | 「咔哒」木槽滑动声；沈青崖：「阿嚏！手艺没退步。」 |
| `S03` | `00:07–00:11 (4s)` | 近景 | 缓推 | `苏晚晴/定妆照-v1.jpg` | Frail young woman curled against snowy wall corner at night, pressing worn cloth over mouth to suppress cough, snow drifting past lattice light | 压抑闷咳声 + 寒风呼啸 |
```

---

## 三、分镜质检三原则

1. **防动作崩坏**：图生视频单镜控制在 `2–5 秒`，仅驱动微表情、火苗、风雪、推碗或落笔等单一清晰动作，避免同一镜头内同时发生剧烈转身与远距离走位。
2. **安全区留白**：9:16 画面顶部 15% 与底部 22% 留作短剧平台标题与字幕区，人物眼部与核心特写道具须位于中段黄金视区。
3. **无声戏份张力**：第一卷苏晚晴大部分镜次无口语台词，须通过「特写手部推碗」「指尖落灰写字」「油灯映照低垂眼睫」完成情绪传递。
