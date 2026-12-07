# 蓝色星原 · 游戏内美术资料

从游戏客户端里取出的原尺寸美术资源，按类型分目录存放。

国服与日服有差异的部分会单独标注比对。

---

## 下载

**GitHub 直下**：点进对应目录，选文件后点右上角 `Download`。

**网盘镜像**（打包好，适合一次拿全）：

```
加载图    https://pan.quark.cn/s/5569c6b6c4de?pwd=x27Z    提取码 x27Z
定弦图    https://pan.quark.cn/s/7026edc98e5b?pwd=ifKp    提取码 ifKp
```

> 网盘的是打包件，更新可能滞后于仓库；要最新版本以仓库为准。

---

## 相关视频

这批图的介绍视频：

```
加载图  B站  https://www.bilibili.com/video/BV1MmkQznE1q/
定弦图  B站  https://www.bilibili.com/video/BV18Tk9zxErG/
```

---

## 目录

| 目录 | 内容 | 数量 | 状态 |
|---|---|---|---|
| [`loading/`](loading/) | 加载界面背景图，2048×736 PNG | 20 张 | ✅ 已收录 |
| [`constellation/`](constellation/) | 角色定弦（命座）大图，2048×1133 PNG | 24 张 | ✅ 已收录 |
| `ui/` | UI 图标、界面素材 | — | 待补 |
| `character/` | 角色立绘、头像 | — | 待补 |
| `bgm/` | 音乐、音效 | — | 待补 |

每个目录下有一份自己的 `README.md`，说明该批资源的来源与特点。

---

## 国服与日服的差异

部分资源在国服被替换掉了，但文件仍在客户端里。目前确认的一处：

**`loading/tex_bg_loading_113.png`** —— 国服配置表把加载界面的背景引用从 113 换成了 112，日服保持 113。

详细对比见 [`loading/README.md`](loading/README.md)。

---

## 定弦（命座）

`constellation/` 每个角色一张**定弦解锁态大图**，原尺寸 2048×1133。

定弦是角色养成界面（按 C 进入）里的命座页，这张是该页的主视觉。

```
constellation/
├── 101003_寒悠悠/bg.png
├── 101007_芃芃/bg.png
└── …（共 24 个角色）
```

**完整的定弦素材（未解锁态、三张小图、名字条，共 216 张）在网盘**，仓库只放每角色一张大图，避免仓库过重。

---

## 校验

[`SHA256SUMS.txt`](SHA256SUMS.txt) 收录全部文件的哈希，可在本地核对：

```bash
sha256sum -c SHA256SUMS.txt      # Linux / macOS
Get-FileHash -Algorithm SHA256   # Windows PowerShell，逐个比对
```

---

## 说明

图片版权归原作者与发行方所有。本仓库仅作资料留存与版本对照之用，不包含任何工具或脚本；如权利人提出要求会立即删除。
