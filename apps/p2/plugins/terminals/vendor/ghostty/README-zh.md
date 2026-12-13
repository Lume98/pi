# libghostty-vt

`ghostty-vt.wasm` 是 [Ghostty](https://github.com/ghostty-org/ghostty) 的终端库（VT 解析器、终端状态、渲染状态、按键编码、格式化器），为 WebAssembly 构建。浏览器用它来渲染终端（`plugins/terminals/Terminal.tsx`），终端宿主则为每个终端保留一份无头副本，供浏览器重连（`plugins/terminals/main.ts`）。两者都通过 `plugins/terminals/ghostty.ts` 加载它。

- 版本：libghostty-vt 1.0.1，标签 `vt-1.0.1`（ghostty-org/ghostty `108cacb17ed8990840cd14abfce43d8ed8503ca1`）
- 文件：官方发布构建 `ghostty-vt-1.0.1-small.wasm`（ReleaseSmall，再经 `wasm-opt -O3`；需要 WebAssembly SIMD），来自 <https://release.files.ghostty.org/libghostty-vt/1.0.1/>，其 minisign 签名已对照 Ghostty `PACKAGING.md` 中的密钥（`RWQlAjJC23149WL2sEpT/l0QKy7hMIFhYdQOFy0Z7z7PbneUgvlsnYcV`）校验
- SHA-256：`e226900d2126faab515668e5400b69fc78ba3d99aaf9525b325f79707b29bf01`（与发布版的 `SHA256SUMS` 一致）
- 许可证：MIT，见 [LICENSE](LICENSE)。

结构体布局在运行时来自 `ghostty_type_json()`；枚举值和函数签名硬编码在 `ghostty.ts` 中。libghostty-vt 在同一主版本内保持 C ABI 稳定，因此 1.x 更新只需要新文件和这份 README。
