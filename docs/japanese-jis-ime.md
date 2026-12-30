# 日语 JIS 键盘环境下的中文输入与日中双语词库调校

在 Windows 11 与 macOS 的日本市售 JIS 配列键盘上同时使用**日语、英语与中文拼音**时，最常见的痛点在于符号键位偏移（`@`、`:`、括号）以及三语言循环切换失序。

## 1. JIS 配列三语言无冲突配置基线

- **Windows 11（TSF 框架）**：语言栏精简为「日语 Microsoft IME ＋ 主力中文拼音（仅保留 1 套）」，统一用 `Win + Space` 切换语言、单按 `Shift` 临时切英文（底层机制见 [Microsoft Learn 日本語版 Windows IME 文档](https://learn.microsoft.com/ja-jp/windows/apps/design/input/input-method-editors)）。
- **macOS**：在「系统设置 → 键盘 → 输入源」启用 `Caps Lock` 短按切 ABC 英文源（设置步骤见 [Apple サポート Mac 输入源切替指南](https://support.apple.com/ja-jp/guide/mac-help/mchlp1406/mac)），写代码或填邮箱时用 `Ctrl + .` 一键切换半角英文标点。
- **拼音 `ü` 键位代用**：JIS 与美式键盘均无独立 `ü` 键，直接输入字母 `v` 代用（如「女」打 `nv`、「旅行」打 `lvxing`）。

## 2. 日中跨语种词库与跨引擎同步

- 经常在中文文本中夹杂日本地名、品牌、ACG 或日中商贸术语时，精选 2–3 份针对性词表即可大幅减少逐字翻页选词，分类索引可参考 [日语与日中关联专业词库目录](https://hz-sogou.com/ciku/riyu)。
- 若在 Linux / macOS 侧希望完全离线维护多语种词表，可将 `.scel` 经 `--to rime` 或 `--to fcitx5` 导出至 [Rime 中州韵](https://github.com/rime/home) 或 [Linux Fcitx5](https://github.com/fcitx/fcitx5)（字符编码规范参见 [Unicode UTF / BOM FAQ](https://www.unicode.org/faq/utf_bom.html)）。
- 完整多端原版来源与入门概览详见 [搜狗输入法多平台知识库首页](https://hz-sogou.com/)。
