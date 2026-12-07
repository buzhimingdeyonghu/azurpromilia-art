# 蓝色星原 · 加载界面背景图

游戏客户端内置的加载界面背景图（loading background），原尺寸 **2048×736** PNG，共 20 张。

这个仓库只做资料留存，不含任何工具、脚本或加密文件。

---

## 国服改动：`tex_bg_loading_113.png` 被换掉了

国服客户端里这张图在正常游玩中**不会出现**，因为配置表把引用指向了别的图。

CN 版与日服（PC 1.0.2）的 `tips_group` 表逐行对比，53 行里只有第 12、29 行不同：

| id | CN 版 `bg` | 日服 `bg` |
|---|---|---|
| 12 | `tex_bg_loading_112.png` | **`tex_bg_loading_113.png`** |
| 29 | `tex_bg_loading_112.png` | **`tex_bg_loading_113.png`** |

其余列（`bg01` / `material` / `loadingtype` / `tips` / `Tipsicon` / `groupId`）两边完全一致。

也就是说国服没有删文件，只是把这两行的背景引用从 113 改成了 112。

---

## 清单

```
tex_bg_loading_101.png ~ tex_bg_loading_107.png
tex_bg_loading_109.png ~ tex_bg_loading_119.png
tex_bg_loading_cul101010.png
tex_bg_cul104001_loding_bg_01.png
```

- `tex_bg_loading_108.png` 不存在（资源表里没有这个编号）。
- 全部为无损 PNG，2048×736。

## 校验

`SHA256SUMS.txt` 里有全部文件的哈希。

## 说明

图片版权归原作者与发行方所有。本仓库仅作资料留存与版本对照之用，如权利人提出要求会立即删除。
