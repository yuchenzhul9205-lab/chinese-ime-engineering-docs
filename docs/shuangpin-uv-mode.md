# 五大双拼键位映射工程对照与 U/V 模式速查

双拼将 `zh/ch/sh` 及复韵母映射至单个英文字母键，实现**任意汉字恒定 2 键上屏**。根据开源权威规范 [rime-double-pinyin](https://github.com/rime/rime-double-pinyin) 对 6 大行业 120 组长词（572 汉字）实测：全拼需 **1,816 键**（3.17 键/字），双拼稳定压降至 **1,144 键**（2.00 键/字），**减少 37.0% 击键量**。

## 1. 主流双拼方案选型矩阵

| 方案 | 声母键（zh/ch/sh） | 零声母规则（a/an/ang/er） | 跨平台生态适配 |
| :--- | :--- | :--- | :--- |
| **小鹤双拼** | `V=zh · I=ch · U=sh` | 单字双写 / 两字直打 / 三字首字母+韵母（`aa/an/ah/er`） | 左右手最均衡，RIME / Fcitx5 / 主流桌面全内置 |
| **自然码双拼** | `V=zh · I=ch · U=sh` | 与小鹤基本一致（`aa/an/ah/er`） | **Apple iOS / macOS 系统键盘原生内置**（见 [Apple iPhone 键盘指南](https://support.apple.com/zh-cn/guide/iphone/iph73b71eb/ios)） |
| **搜狗双拼** | `V=zh · I=ch · U=sh` | 统一以 `O` 引导（`oa/oj/oh/or`） | 26 键韵母位置与自然码完全一致 |
| **微软双拼** | `V=zh · I=ch · U=sh` | 统一以 `O` 引导；`ing` 位于分号键 `;` | Windows 11 原生微软拼音默认内置（见 [Microsoft IME 文档](https://learn.microsoft.com/zh-cn/windows/apps/design/input/input-method-editors)） |

完整 26 键位图与 7 天速成口诀可查阅 [双拼方案设置与键位口诀指南](https://hz-sogou.com/gu/shuangpin)。

## 2. U 模式生僻字拆字与 V 模式大写金额

无需打开字典网页或系统计算器，在中文输入状态空输入串首位直接键入：

- **U 模式拆字 / 笔画**：`u + huo + huo + huo` → **焱 (yàn)**、`u + jin + jin + jin` → **鑫 (xīn)**、`u + shui + shui + shui` → **淼 (miǎo)**；不识部件读音时可直接输入 `h`(横) `s`(竖) `p`(撇) `n`(捺) `z`(折) 笔画代号（汉字字符集标准参见 [Unicode 官方 FAQ](https://www.unicode.org/faq/utf_bom.html)），进阶组合示例见 [U 模式拆字与笔画输入教学](https://hz-sogou.com/gu/u-mode)。
- **V 模式财务大写与行内算式**：`v12850.65` 直接候选财务大写「壹万贰仟捌佰伍拾元陆角伍分」；`v(1280+360)*1.05` 直接行内求值上屏。
