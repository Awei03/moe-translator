# MoeTranslator — Discord 翻译插件（Revenge）

长按消息翻译成中文；输入框上方有「译」按钮，把要发的内容中英互译后替换。免费接口，无需 API Key。

## 安装

1. 先装好 **Revenge** 客户端并用它打开 Discord（Revenge Manager 给官方 Discord 打补丁，安卓免 root）。
2. 在 Discord 里打开：设置 → Revenge → Plugins → 右上角 **+**
3. 粘贴这个地址，点 Install：

```
https://raw.githubusercontent.com/Awei03/moe-translator/main
```

4. 在插件列表里把 **MoeTranslator** 打开。

## 用法

- **看消息**：长按任意一条消息 → 菜单里点「翻译消息」→ 弹窗显示译文（默认简体中文）。
- **发消息**：在输入框打字后，输入框上方会出现一个圆形的「译」按钮，点一下就把内容替换成译文（中文→英文，英文→中文，自动判断），确认后正常发送。
- **设置**：插件设置页里可以改目标语言（简中/繁中/英/日/韩）、关掉自动判断方向。

## 说明

- 翻译走 Google 免费接口，失败时自动切 MyMemory 兜底，都不用 Key。
- Discord 本身需要能直连的网络环境，翻译接口走同一条线。
- 插件更新：本仓库更新后，在 Revenge 插件页对 MoeTranslator 重新拉取即可。
