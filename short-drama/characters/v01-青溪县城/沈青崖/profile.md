# 角色卡：沈青崖（第一卷 · 青溪县城）

> **原著对齐**：严格遵循 [writing/02-人物与关系图谱.md](../../../../writing/02-人物与关系图谱.md) 与 [writing/state/current_state.md](../../../../writing/state/current_state.md) 中第一卷「沈青崖」设定。

---

## 一、角色设定摘要

- **所属板块 / 纪元**：第一纪 · 常昼常夜板块 · 青溪县城（`county`）
- **人物身份**：携带碎屏死机旧手机（万古黑砖）穿越而来的前世古建木工，顶替青溪巷尾老木匠远房学徒外乡白籍；第一世入世年龄从 **25 岁青年**起，随后按凡尘法则逐年添纹白发，至永熙三十二年假死破棺后复归 25 岁青年容颜。
- **核心特征与随身信物**：
  - **木匠手艺**：善用无钉燕尾暗榫（活棺、青桥救险、长街千斤锁机关），常用木工凿、刨子、大木槌与**鲁班尺**。
  - **「平安」枣木墨斗**：`ch006` 苏晚晴攒钱定制赠予的定情手艺信物，背面刻有「三弯一折平安结」，`ch014` 退场时与鲁班尺融合为「鲁班残尺」。
  - **右腕「红尘初印」暗疤**：`ch010` 长街千斤锁护民一战，右腕断筋合拢后皮肤深处烙下半寸长的淡朱色暗疤，成为跨十四世不可磨灭的身体印记。
  - **后期印记提示**：`ch012` 燃寿 10 年偷拍油灯补衣背影后，右耳后隐现一缕微霜银丝（青年期前期可不显，中后期特写须保留）。
- **性格关键词**：温润克制、市井狡黠、嘴硬心软、重情护短、绝不搞龙傲天碾压。

---

## 二、定妆照参考说明（`定妆照-v1.jpg`）

![沈青崖定妆照 v1](./定妆照-v1.jpg)

- **文件**：[定妆照-v1.jpg](./定妆照-v1.jpg)（`1500×2000`，`3:4` 竖构图，已完成右下角平台水印清理且保持人物、木簪、鲁班尺与腰悬墨斗完整）
- **画面评估（已达标项）**：
  - **年龄与气质**：25 岁清朗青年匠人面相，剑眉俊朗而神色沉稳克制，微带风霜尘灰，兼具木匠的实干感与文雅底色。
  - **服化道**：头顶粗木簪束半髻，灰青粗布交领短褐外罩深棕粗布无袖坎肩，缝线粗糙自然、微有木屑尘迹。
  - **核心细节还原**：
    - **右腕暗疤**：右手前臂外侧清晰可见一道淡朱红「红尘初印」细长暗疤（适用于 `ch010` 之后或作为全剧总角色定妆标识）。
    - **工坊环境**：身处暗调老木匠铺，后方木架悬木工具与绳索，右后方木格窗外大雪飘落，右侧工作台点一支暖光蜡烛，台面散落木构件与刨花。
    - **腰悬墨斗**：腰间绳结下垂挂深棕圆肚木质墨斗。

---

## 三、v1 已知穿帮问题与 v2 优化待办

> [!WARNING]
> **v1 穿帮记录（道具重复）**：在 `定妆照-v1.jpg` 中，沈青崖**手中拿着一把木质刻度鲁班尺（与木凿同握），同时左腰带间又别着另一把一模一样的木尺**——属于“手中与腰间同时出现两把木尺”的典型 AI 生图重复道具穿帮。

- **v2 优化待办清单**：
  1. **移除腰间多余木尺**：局部重绘（Inpaint）或重新生成 v2 时，**去掉左腰带处插着的第二把木尺**，仅保留双手持握的一把鲁班尺 + 木凿（或反过来：手握木凿与木刨，腰间只别一把鲁班尺）。
  2. **强化「平安」墨斗细节**：v2 可为腰悬枣木墨斗补充“三弯一折平安结”浅刻纹样特写，作为第一卷到第七卷、第十三卷的跨世伏笔锚点。
  3. **分阶段外观变体**：
     - `v2-ch001-clean`：去除重复木尺 + 去除右腕红尘初印（用于 `ch001–ch009` 时期，此时尚未获得 `ch010` 朱印）。
     - `v2-ch010-scar`：去除重复木尺 + 保留右腕「红尘初印」淡朱暗疤（用于 `ch010` 之后及总角色卡）。

---

## 四、服化道约束

1. **动作与身体红线**：第一卷为纯凡人木匠，没有任何飞天法术或缩地瞬移；打斗/机关戏聚焦巧劲、卡榫、木槌与墨斗弹线。
2. **工具唯一性**：同一镜头内，鲁班尺、墨斗、木凿、木槌各仅允许出现一件；不持尺时可单悬墨斗。
3. **黑砖道具**：碎屏黑铁块不得在工坊戏份中亮出花哨科幻屏幕，仅能以“暗哑带裂纹的巴掌大黑铁块”压在图纸角落。

---

## 五、生图 Prompt 模板（9:16 竖屏适配）

### 正向 Prompt（v2 修复版参考）
```text
Cinematic historical Chinese realism, 9:16 vertical portrait, 25-year-old young Chinese carpenter man (Shen Qingya) standing in a dim traditional wooden carpentry workshop on a snowy night. Handsome calm face with slight dust smudge, dark hair tied in a topknot secured with a simple rustic wooden hairpin, stray wisps around temples. Wearing faded slate-grey coarse linen cross-collar tunic with hand-stitched seams over a worn dark brown sleeveless vest, cloth waist sash. Holding a wooden chisel in right hand and ONLY ONE wooden traditional Luban ruler in left hand (nothing else tucked in waist except one round dark jujube-wood carpenter inkpot/modou hanging from his belt). Faint pale cinnabar scar mark on right outer forearm. Behind him: rustic timber beams, wooden tools hanging on shadow-filled wall, traditional wooden lattice window with falling snow outside, one warm flickering candle on the right workbench beside fresh wood shavings and carved joinery pieces. Moody warm-versus-cold chiaroscuro lighting, film grain, 35mm lens, shallow depth of field, no text, no watermark.
```

### 负向 Prompt
```text
duplicate ruler, two rulers, extra ruler in belt, modern wristwatch, modern clothing, metal zipper, plastic tools, laser level, glowing magic aura, fantasy armor, modern haircut, anime, 3d render, extra fingers, watermark, text, logo
```
