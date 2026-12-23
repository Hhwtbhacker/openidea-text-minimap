# Text Minimap for OpenIDEA

Read code at a glance in a 172 px editor panel. Text Minimap starts in text mode. Shift-click the panel to switch to compact blocks, and Shift-click again to restore text. Click outside the viewport to jump, drag the viewport to scroll, or use the wheel. Reloading the panel resets the mode.

This is an independently maintained derivative of [Minimap 0.1.5 by wildcatDownstairs](https://github.com/wildcatDownstairs/openidea-minimap/tree/62800fbb63747d58e4c6e69b51a3fa46f12f162d). It includes a Rust/WebAssembly text renderer, a wider panel, and text-first defaults. The original MIT notice is preserved in [LICENSE](LICENSE).

## Install

Install **Text Minimap** by **Hhwtbhacker** from the OpenIDEA community marketplace once listed. Alternatively, download the signed `.oiplugin` from [Releases](https://github.com/Hhwtbhacker/openidea-text-minimap/releases) and choose **Settings → Plugins → Install Plugin from Package File**. Tested on OpenIDEA 0.1.62 with the local build. Disable other minimap plugins if you see two panels.

The only requested permission is `editor.read`. The panel reads editor text, syntax highlights and viewport information to render the map. Rendering stays in the editor panel. The plugin makes no external requests. The text layout uses approximate widths for wide glyphs and soft wrapping.

## 中文说明

Text Minimap 基于 wildcatDownstairs 的 Minimap 0.1.5 独立维护，沿用 MIT 许可。默认在编辑器右侧以文字显示代码，面板宽 172 像素。按住 Shift 单击可切换色块模式，再次操作恢复文字。单击可见区域外的位置跳转，拖动视口框或使用滚轮浏览。

从上方 Releases 下载签名插件包，在“设置 → 插件 → 从插件包文件安装”中选择该文件。仅申请读取编辑器的权限。若出现两条缩略图，请禁用其他 Minimap 插件。

## Build and verify

Use Node.js 22.18+ or 24, npm, Rust with Cargo and the [OpenIDEA plugin CLI](https://github.com/l0ng-ai/openidea/releases/tag/v0.1.62). The build compiles renderer/src/lib.rs to WebAssembly and embeds it in the Vite output. The TypeScript bridge passes UTF-16 text and paints the returned glyphs on Canvas.

```sh
rustup target add wasm32-unknown-unknown
npm ci
npm test
npm run build
openidea-plugin check .
openidea-plugin pack .
```
