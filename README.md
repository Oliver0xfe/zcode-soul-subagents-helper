# zcode-soul-subagents-helper

一个适用于 [zcode-soul](https://github.com/errorcode864/zcode-soul) 的轻量插件，用于优化 ZCode 桌面端的子智能体交互体验：

1. **隐藏输入框上方「已结束 N」悬浮条**：子智能体全部结束后自动隐藏悬浮胶囊，不占用输入区空间，且不影响运行中的子智能体状态显示。
2. **在右侧「打开」菜单新增「子智能体」入口**：在「辅助对话」下方增加原生样式的「子智能体」选项，点击「打开」直接打开或切换到「子智能体目录」标签页（无需再停留在悬浮预览）。

## 前置要求

已安装 [zcode-soul](https://github.com/errorcode864/zcode-soul)（Windows）。

## 安装方法

将本仓库克隆或下载到 `zcode-soul` 安装目录下的 `plugins/` 文件夹中：

```powershell
git clone https://github.com/VishvaWang/zcode-soul-subagents-helper.git C:\Users\<你的用户名>\zcode-soul\plugins\subagents-helper
```

> `zcode-soul` 每 5 秒自动检测插件目录变更并热重载，无需重启 ZCode。

## 开关管理

通过 `ZCode (soul)` 启动 ZCode 后，访问扩展管理页 `http://127.0.0.1:9340/`，即可随时开启或关闭「子智能体助手」。

## License

MIT
