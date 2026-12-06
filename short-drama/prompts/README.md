# 通用短剧 Prompt 模板库（Prompts）

> 本目录沉淀可复用的 9:16 竖屏风格头、光影词库、运镜指令与负向防穿帮词表。所有剧集分镜出图时，按「**画风头 + 场景光影 + 角色外观锁定 + 动作/景别 + 负向词**」五段式拼接。

---

## 一、五段式拼接公式

```text
[1. 通用画风与竖屏头] + [2. 光影板块基调] + [3. 角色外观锁定（引用 profile.md）] + [4. 镜头构图与微动作]
Negative: [5. 通用防穿帮负向词 + 角色专属负向词]
```

---

## 二、可复用模块词库

### 1. 通用画风与竖屏头（Style & Aspect）
```text
Cinematic historical Chinese realism, 9:16 vertical aspect ratio, 35mm film grain, natural skin texture, authentic hand-woven fabric texture, realistic chiaroscuro lighting, rich shadow detail, subtle depth of field, movie still
```

### 2. 第一卷 · 雪夜木匠铺光影基调（County Night Tone）
```text
Dim rustic timber workshop on a snowy winter night, cold slate-blue snowfall light filtering through traditional paper-lattice wooden window contrasting with single warm amber oil lamp or candle flame, natural soot and wood dust atmosphere
```

### 3. 图生视频（I2V）常用微运镜与物理动态词
| 用途 | 英文 Prompt 片段 | 适用场景 |
| :--- | :--- | :--- |
| 缓慢推近情绪 | `very slow dolly push-in, subtle breathing, gentle blink of teary eyes` | 苏晚晴油灯特写、沈青崖凝视 |
| 风雪与微火氛围 | `gentle snowflakes drifting diagonally outside, warm oil lamp flame softly flickering` | 雪夜窗景、静夜守候 |
| 手部工具动作 | `steady close-up of hands slowly pushing a ceramic porridge bowl forward / carving wood slowly with chisel` | 一饭收留、木工榫卯 |
| 无口型哑女互动 | `mouth remains gently closed, expressive eyes looking down shyly, writing softly on dusty wood` | 苏晚晴第一卷全戏 |

### 4. 通用防穿帮负向词（Negative Prompt）
```text
modern clothes, zipper, plastic, neon light, electric bulb, glass window, modern haircut, heavy modern makeup, glowing magic effects, floating UI text, watermark, logo, signature, Chinese characters overlay, extra fingers, extra limbs, duplicate tools, blurry face, 3d cgi, anime style
```
