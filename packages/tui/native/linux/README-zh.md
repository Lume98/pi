# Linux 剪贴板辅助程序

使用 `libxcb.so.1` 提供异步的 X11 文本和图像读取。预构建支持 glibc 和 musl 上的 x64 与 arm64。读取有等待上限；如果某个原生操作卡住，该辅助程序会一直不可用，直到操作结束。

当原生读取不可用时，coding-agent 会回退到命令行工具。Wayland 读取使用 `wl-paste`；所有 Linux 写入都走现有的命令行或终端剪贴板通道。

## 构建

安装 C 编译器和 XCB 开发头文件，然后在仓库根目录针对每个受支持的 Linux 架构运行：

```sh
npm --prefix packages/tui run build:native:linux
```

## 测试

安装构建依赖以及 `pkg-config`、`Xvfb` 和 `xclip`，然后从 `packages/tui` 运行：

```sh
node --test test/native-clipboard-linux.test.ts
```

测试使用隔离的 X11 服务器，而不是桌面剪贴板。缺少依赖时测试会跳过。
