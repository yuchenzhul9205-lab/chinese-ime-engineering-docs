# Windows 11 / macOS / Linux 中文输入法系统级排障手册

遇到「只能打英文」「候选框消失」「热键失效」时，切忌第一时间卸载重装导致未备份词库丢失。遵循**「10 秒记事本定界 → 修复 OS 文本服务 → 解除热键抢占」**顺序可安全解决 90% 故障。

## 1. Windows 11 TSF 服务与热键冲突排查

Windows 10/11 输入法统一依赖 Text Services Framework（架构文档见 [Microsoft Learn IME 文档](https://learn.microsoft.com/zh-cn/windows/apps/design/input/input-method-editors)）：

1. **全系统只能打英文**：按 `Win + R` 执行 `ctfmon.exe` 立即拉起核心文本服务；若重启复发，在任务计划程序重新启用 `Microsoft → Windows → TextServicesFramework → MsCtfMonitor`。
2. **仅游戏或高权限软件异常**：将游戏切换为「无边框窗口模式」；避免非必要以管理员身份启动普通聊天软件触发 UIPI 权限隔离。
3. **IDE 快捷键撞车**：在输入法按键设置中彻底取消 `Ctrl+Shift+F`（防撞 [VS Code 全局搜索](https://code.visualstudio.com/docs/configure/keybindings)）与 `Shift+Space`（防误触全角宽字符）；系统语言栏精简为「1 美式英文 + 1 主力中文」并用 `Win+Space` 切换。

完整分步骤图文排查详见 [Windows 打不出中文全步骤排障指南](https://hz-sogou.com/fix/zhongwen)。

## 2. macOS 输入源失效与 Secure Input 锁死修复

1. **手动加入输入源**：前往「系统设置 → 键盘 → 文字输入 → 输入法 → 编辑」，点击 `+` 勾选加入中文拼音源，并确认 `Control+Space` 未与 Spotlight 冲突（官方步骤见 [Apple macOS 键盘指南](https://support.apple.com/zh-cn/guide/mac-help/mh35735/mac)）。
2. **不重启秒修卡死进程**：打开「活动监视器」结束挂死的中文输入法进程，macOS 将于 1 秒内冷启动新进程，正在编辑的文件完全不受影响。
3. **解除安全键盘锁定**：密码管理器或终端开启 Secure Input 未释放时会锁定纯英文，退出对应锁定标签页即可恢复。Mac 端完整兼容排障可参考 [macOS 输入法兼容与故障修复指南](https://hz-sogou.com/fix/macban)。
