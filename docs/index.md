# 中文输入法工程手册（Chinese IME Engineering Handbook）

本开源文档面向在 **Windows 11、macOS 与 Linux（Ubuntu / Arch / Fedora）** 之间跨平台工作的开发者、技术作者与多语言办公人士，系统整理中文输入法底层架构、`.scel` 二进制词库迁移、双拼键位映射、粤语模糊音容错及系统级排障标准。

## 1. 为什么需要将输入法配置与词库工程化？

长期中文写作与代码注释中，真正高价值的资产并非客户端安装包，而是沉淀多年的**行业术语词库、自定义短语与零冲突快捷键习惯**。跨系统迁移或重装系统时，常见问题集中在：

- **编码与字节序差异**：二进制 `.scel` 与 Windows 微软拼音 `.dat` 采用小端序 `UTF-16LE`（参见 [IETF RFC 2781](https://www.rfc-editor.org/rfc/rfc2781) 与 [Unicode UTF / BOM 官方 FAQ](https://www.unicode.org/faq/utf_bom.html)），而开源引擎 RIME 与 Fcitx5 严格要求 `UTF-8` 无 BOM。
- **操作系统输入框架边界**：Windows 现代应用统一运行于文本服务框架 TSF（详见 [Microsoft Learn Windows IME 文档](https://learn.microsoft.com/zh-cn/windows/apps/design/input/input-method-editors)），macOS 由输入源与文本替换框架管理（详见 [Apple macOS 文本替换官方指南](https://support.apple.com/zh-cn/guide/mac-help/mh35735/mac)），Linux 桌面则主流采用 [Fcitx5](https://github.com/fcitx/fcitx5) 与 [Rime 中州韵](https://github.com/rime/home)。

## 2. 本手册目录导航

| 章节 | 核心主题 | 适用环境 |
| :--- | :--- | :--- |
| [词库转换管线](./scel-rime-fcitx5.md) | `.scel` 偏移解剖、RIME `.dict.yaml`、Linux Fcitx5 `libime_pinyindict` 编译 | Win11 / macOS / Linux |
| [双拼与 U/V 模式](./shuangpin-uv-mode.md) | 小鹤/自然码/搜狗/微软 5 大双拼 120 词省键实测 + U 拆字 / V 大写金额 | 全平台 |
| [粤语与港式模糊音](./cantonese-fuzzy-pinyin.md) | 广府话母语者 4 组高性价比模糊音开关、粤语口语词库与降重码策略 | 香港 / 粤语区 |
| [跨系统排障手册](./cross-os-troubleshooting.md) | `ctfmon.exe` TSF 急救、macOS Secure Input 解锁、Wayland Fcitx5 变量 | Win11 / macOS / Linux |
| [纯净与隐私基线](./clean-privacy-setup.md) | 数字签名核验、去弹窗静默收口、iOS 物理断网沙盒与短语备份 | 全平台 |
| [开源包与生态索引](./ecosystem-packages-bridges.md) | Go `pkg.go.dev` 模块、Node.js CLI、在线工作台与港台日双语专栏总览 | Go / Node / Python / Web |

## 3. 配套图文知识库与工具入口

- 日常桌面与移动端图文使用说明与总览可查阅 [搜狗输入法知识库首页](https://hz-sogou.com/)，双拼入门可对照 [双拼键位映射指南](https://hz-sogou.com/gu/shuangpin)。
- 细胞词库客户端管理与系统排障可分别参考 [细胞词库导入导出与管理指南](https://hz-sogou.com/gu/ciku-guanli) 与 [打不出中文排障专题](https://hz-sogou.com/fix/zhongwen)。
- Go 与 Node.js 开发者可直接引入 [pkg.go.dev/github.com/yuchenzhul9205-lab/scelparser](https://pkg.go.dev/github.com/yuchenzhul9205-lab/scelparser) 或访问 [Python Flask 在线 `.scel` 解析台](https://zhimekit410.pythonanywhere.com/)。
