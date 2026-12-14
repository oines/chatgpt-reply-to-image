# ChatGPT 单条回复长图

把 ChatGPT 的一条完整回复导出为 PNG 长图，可以直接粘贴到聊天窗口，也可以保存到本地。

[![一键安装 ChatGPT 单条回复长图](https://img.shields.io/badge/一键安装-ChatGPT_单条回复长图-087F63?style=for-the-badge)](https://raw.githubusercontent.com/oines/chatgpt-reply-to-image/main/chatgpt-reply-to-image.user.js)

首次使用请先安装并启用 [Tampermonkey](https://www.tampermonkey.net/)，再点击上方按钮，在脚本管理器中确认安装。如果按钮图片没有加载，也可以[直接安装脚本](https://raw.githubusercontent.com/oines/chatgpt-reply-to-image/main/chatgpt-reply-to-image.user.js)。

## 导出回复

1. 打开或刷新 [ChatGPT](https://chatgpt.com/)，进入一段对话。
2. 点击页面右下角的 **回复长图**，把鼠标移到想导出的回复上。
3. 查看蓝框，必要时按 **↑** 或 **↓** 调整范围。点击选中区域生成长图，按 **Esc** 可取消选择。
4. 点击 **复制 PNG** 或 **保存 PNG**。如果浏览器阻止剪贴板访问，可以直接保存。

部分图片或嵌入内容可能受浏览器限制而无法完整导出。分享前请检查长图中是否包含私人信息。

## 权限与许可

脚本在 `chatgpt.com` 和 `chat.openai.com` 上运行。为加载回复中的图片，脚本可通过 `GM_xmlhttpRequest` 向 `images.openai.com` 发送匿名请求。

本项目采用 [MIT 许可证](LICENSE)。脚本内置 [SnapDOM](https://github.com/zumerlab/snapdom) 3.7.4，源码中保留了 ZumerLab 的版权声明和 MIT 许可文本。
