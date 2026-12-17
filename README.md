# DeepSeek Pen · 点读笔 DeepSeek 客户端

为小屏 Android 点读笔定制的 DeepSeek 客户端。实测设备为 Q5Max（Android 7.0、armeabi-v7a、1020×280 横屏、约 1GB 内存），把聊天、拍照识图、语音输入、自动联网配图和小鲸鱼悬浮球带进点读笔。

> **非官方项目**：本项目与 DeepSeek 官方无关，DeepSeek 的名称和服务归其权利人所有。使用本应用需要自备 DeepSeek API Key，并遵守 DeepSeek 的服务条款。

## 下载

[最新 APK](https://github.com/zhanjhn-studio/deepseek-pen/releases/latest)

当前版本：**v2.6**（versionCode 19）。

## 功能

- **DeepSeek 聊天**：流式显示回答，支持多轮对话、Markdown 排版。
- **模型与思考强度**：支持 `deepseek-flash`（文本 + 图像）与 `deepseek-v4-pro`（文本）；思考强度可选 关 / 低 / 高 / 最大。发送图片时会自动切换到 Flash。
- **拍照识图**：使用第二颗摄像头识图，避开与点读笔拍照/扫题服务的相机占用冲突，相机忙时自动重试；照片旋转和镜像问题已处理。
- **语音输入**：点「语音」进入录音页，录音完成后调用 DeepSeek 语音识别接口，把文字自动填入输入框。
- **自动联网搜图/配图**：不需要手动搜图按钮，由消息内容自动触发：
  - 说「帮我找长城的图片」「发几张长城的照片」「搜…壁纸」等 → 自动搜索并显示 **1 张**相关图片；
  - 说「详细介绍一下长城」或消息中包含「详细」 → 在详细文字回答后自动附 **1 张**相关图片；
  - 点击图片可以全屏预览，点右上角「关闭」、点背景或右划退出。
  - 图片搜索使用 360 图片搜索（第三方、非官方接口），图片下载后嵌入聊天；需要 Wi-Fi/网络。
- **小鲸鱼悬浮球**：在其他界面右侧显示小鲸鱼，点击回到 DeepSeek；点击悬浮球不会清空当前对话。它由前台服务保活并带常驻通知，支持开机自启；打开应用或拍照时自动隐藏。
- **小屏交互**：拍照、语音按钮位于输入栏左侧；右划屏幕可退出到桌面/取消拍照；顶部可切换模型、思考强度、新对话和设置。
- **系统提示词**：内置面向小屏的助手提示词，要求简洁回答；用户说「详细」时要求更全面的回答，并自动配图。

## 安装

1. 从 [Releases](https://github.com/zhanjhn-studio/deepseek-pen/releases) 下载 `DeepSeek-Pen-v2.6.apk`。
2. 在点读笔上允许安装未知来源应用，然后安装；或连接电脑后执行：

   ```bash
   adb install DeepSeek-Pen-v2.6.apk
   ```

3. 如果定制桌面不显示应用图标，用下面的命令启动，之后通过悬浮球进入：

   ```bash
   adb shell am start -n com.pen.deepseek/.MainActivity
   ```

4. 首次启动按提示授予**悬浮窗**权限；使用相机和语音时再授予相机、麦克风权限。悬浮窗权限用于显示小鲸鱼，缺少它时小鲸鱼不会出现。

系统要求：Android 7.0 及以上（minSdk 24），`armeabi-v7a` 32 位 APK；应用针对 1020×280 小屏优化。

## 首次配置

打开应用右上角「设置」，填写：

- **API Key**：自己的 DeepSeek API Key。它只保存在本机应用数据中，不包含在 APK 或本仓库内。
- **模型**：`deepseek-flash` 或 `deepseek-v4-pro`。
- **Base URL**：默认为 `https://api.deepseek.com`，可改为兼容接口地址。
- **思考强度**：关 / 低 / 高 / 最大。

设置保存后即可开始聊天。模型名和可用功能可能随 DeepSeek 官方调整而变化。

## 使用提示

- 输入文字后点发送；或点拍照、语音。
- 说「帮我找…的图片」会只搜图并显示，不请求文本回答；说「详细…」会先让模型详细回答，再追加相关图片。
- 图片搜索只取 1 张，长边压缩到 640px 左右，便于小屏查看和预览。
- 右划屏幕返回桌面/关闭当前层（设置页、图片预览或拍照页会优先关闭，而不是直接退出应用）。
- 新对话会清空当前会话，但不会清空设置。

## 权限与数据

应用声明以下权限：

- `INTERNET`：调用 DeepSeek API、语音识别、联网搜图。
- `CAMERA`：拍照识图。
- `RECORD_AUDIO`：语音输入。
- `FOREGROUND_SERVICE`：悬浮球前台服务保活。
- `SYSTEM_ALERT_WINDOW`：显示悬浮球。
- `RECEIVE_BOOT_COMPLETED`：开机后恢复悬浮球。

数据说明：

- 聊天内容、图片和语音会上传到你在设置中配置的 DeepSeek API 地址（默认 `api.deepseek.com`）进行处理；请遵守 DeepSeek 的服务条款与隐私政策。
- 自动搜图时，搜索关键词会发送给 360 图片搜索（`image.so.com`），图片从搜索结果对应地址下载；这些请求不经过本项目作者。
- API Key 存放在本机 `ds` SharedPreferences 中，不嵌入 APK，也不随本仓库发布。
- 应用不包含广告或统计 SDK，不向作者收集数据。
- 语音识别、文生图和联网搜索会按 DeepSeek/第三方接口规则产生相应费用；请留意 API 用量。

## 已知限制

- 没有本地模型，所有模型推理依赖 DeepSeek API；断网时只能使用已缓存的界面。
- 聊天记录不持久化：重启应用或点「新对话」会丢失当前会话。
- 自动搜图依赖第三方 360 图片接口，接口可能变更、限流或失效；只支持固定的常见触发句式，只取 1 张图。
- 点读笔的 Wi-Fi 在休眠时可能断开；搜图/语音/聊天失败时请检查 Wi-Fi。
- 仅支持第二颗摄像头，且每次识别一张照片；没有相册选择器。
- 小鲸鱼悬浮球依赖悬浮窗权限和前台服务；部分系统省电策略可能结束服务，重新打开应用即可恢复。
- 32 位（`armeabi-v7a`）APK；使用调试签名，适合测试和自用，若用于正式分发请重新签名。
- 当前仓库不包含源码，发布的是编译后的 APK 和说明文档。

## 技术信息

- 包名：`com.pen.deepseek`
- 版本：v2.6 / versionCode 19
- minSdk / targetSdk：24 / 24
- 架构：Java + Android WebView（界面资源在 APK 的 `assets/` 中）
- 组件：`MainActivity`、`CameraActivity`、`VoiceActivity`、`OverlayService`、`BootReceiver`
- 主要接口：DeepSeek `/chat/completions`（流式）、`/v1/tools/asr`（语音识别）；第三方 360 图片搜索
- 无第三方 Java 依赖，无需 root。

## 第三方素材与许可

- 小鲸鱼悬浮球图标由 `dsh-whale-widget` 插件的美术素材改编而来：
  - 项目：[MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)
  - 该插件代码采用 MIT 许可，但 `assets/` 美术素材**不在 MIT 范围内**，原说明仅允许随插件使用、不授权再分发。
  - 本项目已获得素材权利人的分发授权，在此保留署名与许可说明。
- DeepSeek 名称及相关商标归其权利人所有；本项目为非官方客户端。
- 360 图片搜索为第三方公开服务，本项目与其没有关联；接口可能随时变化。
- 本项目发布不附带任何明示或暗示担保，使用风险由使用者自行承担。

第三方插件 MIT 许可原文：

```text
MIT License

Copyright (c) 2026 MeteorNOX

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
