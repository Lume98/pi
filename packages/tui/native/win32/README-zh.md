# Windows 原生预构建

提供控制台输入设置、修饰键状态，以及异步的文本/图像剪贴板访问。链接 `kernel32` 和 `user32`；不需要 Node 头文件。

## 构建

在 Windows 上安装 Visual Studio 的 "Desktop development with C++" 工作负载，然后在仓库根目录运行，以构建 x64 和 arm64：

```sh
npm --prefix packages/tui run build:native:win32
```

交叉构建或使用自定义工具链时，提供兼容 MinGW 的编译器：

```sh
PI_TUI_WIN32_TOOLCHAIN=mingw \
CC_X64=/path/to/x86_64-w64-mingw32-gcc \
CC_ARM64=/path/to/aarch64-w64-mingw32-gcc \
npm --prefix packages/tui run build:native:win32
```

## 测试剪贴板写入

在 Windows 测试桌面上，从 `packages/tui` 目录用 PowerShell 运行：

```powershell
$env:PI_TEST_NATIVE_CLIPBOARD = "1"
node --test test/native-platform.test.ts
```

这个需主动启用的测试会检查原生文本写入和读取。**它会替换系统剪贴板内容。**
