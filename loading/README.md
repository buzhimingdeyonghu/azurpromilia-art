# 加载界面背景图

游戏加载界面（loading screen）的背景图，原尺寸 **2048×736** 无损 PNG，共 20 张。

## 清单

```
tex_bg_loading_101.png ~ tex_bg_loading_107.png
tex_bg_loading_109.png ~ tex_bg_loading_119.png
tex_bg_loading_cul101010.png
tex_bg_cul104001_loding_bg_01.png
```

- `tex_bg_loading_108.png` 不存在（资源表里没有这个编号）。

## 国服改动：`tex_bg_loading_113.png` 被换掉了

国服客户端里这张图在正常游玩中**不会出现**。

国服与日服（PC 1.0.2）的 `tips_group` 配置表逐行对比，53 行里只有第 12、29 行不同：

| id | 国服 `bg` | 日服 `bg` |
|---|---|---|
| 12 | `tex_bg_loading_112.png` | **`tex_bg_loading_113.png`** |
| 29 | `tex_bg_loading_112.png` | **`tex_bg_loading_113.png`** |

其余列（`bg01` / `material` / `loadingtype` / `tips` / `Tipsicon` / `groupId`）两边完全一致。

也就是说国服没有删文件，只是把这两行的背景引用从 113 改成了 112。表里 53 行只有这 2 行指向它，所以正常游玩很难刷到。

两张图对照：

- `tex_bg_loading_112.png` —— 国服正常显示的那张
- `tex_bg_loading_113.png` —— 国服被替换掉的那张

## 说明

图片版权归原作者与发行方所有，仅作资料留存与版本对照之用。
