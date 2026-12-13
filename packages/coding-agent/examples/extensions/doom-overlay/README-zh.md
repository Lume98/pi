# DOOM 覆盖层演示

在 pi 中以覆盖层形式玩 DOOM。它演示了覆盖层系统能够以 35 FPS 处理实时游戏渲染。

## 用法

```bash
pi --extension ./examples/extensions/doom-overlay
```

然后运行：
```
/doom-overlay
```

共享版 WAD 文件（约 4MB）会在首次运行时自动下载。

## 操作

| 操作 | 按键 |
|--------|------|
| 移动 | WASD 或方向键 |
| 奔跑 | Shift + WASD |
| 开火 | F 或 Ctrl |
| 使用/开门 | 空格 |
| 切换武器 | 1-7 |
| 地图 | Tab |
| 菜单 | Escape |
| 暂停/退出 | Q |

## 工作原理

DOOM 以 WebAssembly 形式运行，由 [doomgeneric](https://github.com/ozkl/doomgeneric) 编译而来。每一帧都用半块字符（▀）和 24 位色彩渲染，其中上方像素用前景色，下方像素用背景色。

覆盖层使用：
- `width: "90%"` - 终端宽度的 90%
- `maxHeight: "80%"` - 终端高度的最大 80%
- `anchor: "center"` - 在终端中居中

高度根据宽度计算，以保持 DOOM 的 3.2:1 宽高比（并计入半块字符渲染）。

## 致谢

- [id Software](https://github.com/id-Software/DOOM) 创作了最初的 DOOM
- [doomgeneric](https://github.com/ozkl/doomgeneric) 提供了可移植的 DOOM 实现
- [pi-doom](https://github.com/badlogic/pi-doom) 提供了最初的 pi 集成
