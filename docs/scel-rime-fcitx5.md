# `.scel` 细胞词库解析与 RIME / Linux Fcitx5 无损转换管线

搜狗 `.scel` 细胞词库采用紧凑的小端序二进制布局，核心偏移结构如下（字符编码遵循 [IETF RFC 2781 UTF-16 标准](https://www.rfc-editor.org/rfc/rfc2781)）：

| 偏移范围 | 区块说明 | 解析要点 |
| :--- | :--- | :--- |
| `0x0000–0x000B` | 文件魔数头 | 固定 `40 15 00 00 44 43 53 01`，校验文件有效性 |
| `0x0130–0x153F` | 元数据区 | 词库名、分类、描述与示例词（UTF-16LE Null 结尾） |
| `0x1540–0x2627` | 全局拼音索引表 | 跳过 `9D 01 00 00` 后循环读取 `(idx, len, utf16le_py)` |
| `0x2628–EOF` | 同音词组区 | 每块含同音词数、拼音索引串及 12-byte 扩展词频区 |

## 1. 导出 RIME `.dict.yaml`（小狼毫 / 鼠须管 / fcitx5-rime）

开源框架 [Rime 中州韵](https://github.com/rime/home) 使用遵循 [YAML 1.2.2 规范](https://yaml.org/spec/1.2.2/) 的 UTF-8 无 BOM 纯文本词典：

```bash
python3 src/sogou_dict_kit.py convert tech.scel -o custom_tech.dict.yaml --to rime --dict-name custom_tech --min-len 2
```

> **版本控制铁律**：仅将 `*.yaml` 提交进 Git 私有仓，务必在 `.gitignore` 忽略 `build/` 与 `*.userdb/` 动态词频二进制目录，避免多机同步发生锁文件冲突。

## 2. 编译 Linux Fcitx5 二进制词典（`libime_pinyindict`）

Ubuntu 24.04 / Arch Linux / Fedora 桌面使用 [fcitx/libime](https://github.com/fcitx/libime) 提供的 `libime_pinyindict` 将 `词条 pin'yin 词频` 文本编译为高速二进制 `.dict`：

```bash
# 生成 libime 兼容文本源并编译部署
python3 src/sogou_dict_kit.py convert tech.scel -o tech_f5.txt --to fcitx5
mkdir -p ~/.local/share/fcitx5/pinyin/dictionaries/
libime_pinyindict tech_f5.txt ~/.local/share/fcitx5/pinyin/dictionaries/tech.dict
fcitx5 -r -d
```

## 3. Linux 环境变量排查与编程词库参考

在 Wayland 下的 VS Code / Electron 应用若无法唤起候选窗，请在 `~/.config/environment.d/fcitx5.conf` 统一配置 `GTK_IM_MODULE=fcitx`、`QT_IM_MODULE=fcitx` 与 `XMODIFIERS=@im=fcitx` 并停用冲突的 `ibus-daemon`。

- Ubuntu / Debian / Arch 详细依赖排查步骤可参考 [Linux 中文输入法安装与无法输入排查指南](https://hz-sogou.com/fix/linux)。
- 开发者常用技术名词与计算机专业词汇清单可参考 [编程开发行业词库目录](https://hz-sogou.com/ciku/biancheng)。
