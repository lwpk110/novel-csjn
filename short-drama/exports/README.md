# 成片交付清单与 Manifest 规范（Exports）

> 为保证 Git 仓库轻量，大体积音视频文件（`*.mp4`、`*.mov`、`*.mkv`、`*.wav`、`*.mp3`、`*.aac`、`*.flac`）已被根目录 [.gitignore](../../.gitignore) 忽略；本目录仅归档交付说明、`manifest.json` 校验元数据与轻量化封面/质检报告。

---

## 一、交付目录命名约定

每完成一集或一个里程碑样片，在 `short-drama/exports/` 下按卷与集数建立子目录，例如：

```text
short-drama/exports/
├── README.md
└── v01-ep001/
    ├── manifest.json          # 必须入库：版本、时长、分辨率、校验码与外部存储位置
    └── qa-checklist.md        # 可选：成片四道质检记录
```

---

## 二、`manifest.json` 规范示例

```json
{
  "project": "novel-csjn-short-drama",
  "volume": "v01-青溪县城",
  "episode": "v01-ep001",
  "title": "雪夜无钉棺与一饭收留",
  "sourceChapter": "writing/chapters/v01-ch001-荒坟绿光与雪夜无钉棺，一饭收留肺痨哑小姐.md",
  "aspectRatio": "9:16",
  "resolution": "1080x1920",
  "fps": 24,
  "durationSeconds": 118,
  "audio": {
    "sampleRateHz": 48000,
    "loudnessLUFS": -14.0,
    "codec": "aac"
  },
  "assetsUsed": [
    "short-drama/characters/v01-青溪县城/苏晚晴/定妆照-v1.jpg",
    "short-drama/characters/v01-青溪县城/沈青崖/定妆照-v1.jpg"
  ],
  "artifacts": [
    {
      "filename": "v01-ep001-final-1080x1920.mp4",
      "trackedInGit": false,
      "sizeBytes": 42857120,
      "sha256": "<sha256-checksum>",
      "storageUri": "<external-object-storage-or-release-url>"
    }
  ],
  "createdAt": "2026-12-06T20:00:00+08:00"
}
```

---

## 三、交付前自检清单

- [ ] 画幅为 `9:16` 竖屏，无黑边与裁剪失真；
- [ ] 全片已清除 AI 平台角标/水印；
- [ ] `manifest.json` 中 `sourceChapter` 与 `assetsUsed` 路径全部有效；
- [ ] 本地渲染产生的 `.mp4` / `.wav` / `.mp3` 文件未被 `git add` 强制纳入提交。
