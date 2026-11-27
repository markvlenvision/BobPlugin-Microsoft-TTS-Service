# Microsoft-TTS-Service-BobPlugin

适用于 macOS 翻译软件 **Bob** 的微软语音合成（TTS）插件，基于原作者 [akl7777777/bob-plugin-akl-microsoft-free-tts](https://github.com/akl7777777/bob-plugin-akl-microsoft-free-tts) 修改而成。原插件在调用语音服务时容易出现失败情况（推测与东南亚接口网络有关），本仓库版本改用官方接口，并补充了多语言支持、语速/音量调节以及本地语音缓存机制。

![插件预览](https://github.com/markvlenvision/BobPlugin-Microsoft-TTS-Service/blob/main/img.png)

## ✨ 功能特点

- **官方接口与多区域支持**：支持配置微软语音资源密钥与区域（如东亚、美国东部等），提升调用稳定性。
- **语速与音量调节**：支持在插件设置中调整朗读语速和音量。
- **本地语音缓存**：自动缓存已合成的音频，重复朗读相同文本可快速响应，并支持设置缓存数量上限（最高 100 条；若读写较慢可适当调小）。
- **支持在线更新**：配置了更新信息地址，可在 Bob 中检测新版本。
- **语言与方言调整**：新增支持西班牙语、俄语，并移除了台湾方言。

## 📋 准备工作

使用本插件需要满足以下条件：

1. 拥有 [Azure 订阅](https://azure.microsoft.com/free/cognitive-services)（可自行注册申请免费 `F0` 语音资源；免费 `F0` 层神经网络声音每月上限为 **50 万字符**，单次限制 **3000 字符**）。
2. 在 Azure 门户中 [创建语音资源](https://portal.azure.com/#create/Microsoft.CognitiveServicesSpeechServices)，部署完成后进入“转到资源”查看密钥与区域（详见 [获取资源密钥](https://learn.microsoft.com/zh-cn/azure/ai-services/multi-service-resource?pivots=azportal#get-the-keys-for-your-resource)）。
3. 自行搜索教程，10分钟的事情

参考文档：
- [支持的语言查询](https://learn.microsoft.com/zh-cn/azure/ai-services/speech-service/language-support?tabs=tts)
- [可用的区域查询](https://learn.microsoft.com/zh-cn/azure/ai-services/speech-service/rest-text-to-speech?tabs=streaming)

## 📦 安装与使用

1. 前往 [Releases](https://github.com/markvlenvision/BobPlugin-Microsoft-TTS-Service/releases) 下载最新版本的插件安装包（当前最新版本为 `v1.1.7`）。
2. 安装包导入到 **Bob**，在 Bob 设置中启用并填写对应的密钥与区域即可使用。

## 🗂️ 缓存目录说明

语音缓存会在删除插件时一并清理；如需手动清理缓存文件，可前往以下目录：

- **社区版**：`~/Library/Application Support/com.ripperhe.Bob/VirtualSandbox/Documents/InstalledPluginSandbox/com.microsoft-text-to-speech`
- **商店版**：`~/Library/Containers/Bob/Data/Documents/InstalledPluginSandbox/com.microsoft-text-to-speech`

## 📝 更新日志

### `v1.1.7` (2024-02-04)
- 增加俄语支持。
- 移除原东南亚接口，改为需要密钥调用。
- 增加美国东部接口选项。

### `v1.1.4` (2024-02-04)
- 修复 Bob `v1.9.0` 中 `info.json` 的 `menuValues-value` 数据类型为 `int` 导致的错误。

### `v1.1.2` (2023-09-26)
- 测试在线更新是否正常。

### `v1.1.1` (2023-09-26)
- 进行部分优化。
- 增加插件发布信息 URL。

### `v1.1.0` (2023-09-26)
- 新增缓存数量设置（最高 100 条，若感觉慢可调小）。
- 曾加入原作者东南亚接口作为备选，使用官方接口需申请密钥。
- 优化代码并使用官方 Logo。
- 补充社区版与商店版缓存目录说明。

### `v1.0.0` (2023-09-25)
- 改用官方东亚接口，弃用 Java 服务端。
- 删除台湾方言。
- 增加语速和音量选项。

### 服务端说明（2023-09-25 已弃用）
- 早期曾使用 Java 封装 `speech-service-1.0.0.jar`（默认调用地址 `http://127.0.0.1:9527/ms-tts`），现已弃用。

### `v0.0.10` (2023-09-24)
- 增加 Java 服务端、西班牙语支持与语音缓存。

## 🙏 致谢

- 感谢原作者：[akl7777777/bob-plugin-akl-microsoft-free-tts](https://github.com/akl7777777/bob-plugin-akl-microsoft-free-tts)


## Stargazers over time

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=markvlenvision/BobPlugin-Microsoft-TTS-Service&type=date&theme=dark&legend=top-left" />
  <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=markvlenvision/BobPlugin-Microsoft-TTS-Service&type=date&legend=top-left" />
  <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=markvlenvision/BobPlugin-Microsoft-TTS-Service&type=date&legend=top-left" />
</picture>