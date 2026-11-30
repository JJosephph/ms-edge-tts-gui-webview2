# Edge TTS Voice Studio · WebView2

<img src="https://edgettsgui.ainav.site/product/webview2-icon.png" alt="Edge TTS Voice Studio WebView2 标志" width="64" height="64" />

给 EdgeTTSGUI 换了一套配音工作台。写文稿、挑音色、试听和导出都在同一个窗口里。熟悉经典版 v1.7.3 的用户，可以继续用普通、逐页、逐行和批量配音。

**[官网下载](https://edgettsgui.ainav.site/downloads/EdgeTTSGui-WebView2-Setup.exe)** · [GitHub Release](https://github.com/JJosephph/ms-edge-tts-gui-webview2/releases/tag/v1.7.3) · [网页交互教程](https://edgettsgui.ainav.site/webview2.html) · [原版开源仓库](https://github.com/JJosephph/ms-edge-tts-gui)

## 下载和安装

**v1.7.3 预览版** · Windows x64 · 约 164.6 MiB

在官网直接下载，或在 GitHub Release 的 **Assets** 中选择 `EdgeTTSGui-WebView2-Setup.exe`。新版使用独立安装包，可以和经典版一起安装。

安装需要 Windows 管理员权限。此预览版的安装包尚未签名，文件校验值见文末。

## 第一次使用

1. 打开「配音」，粘贴文稿。整篇导出用「普通」，按幻灯片拆分用「逐页」，一行一个音频用「逐行」。
2. 用「音色」下拉菜单快速切换声音，或打开「浏览音色库」，按语言或来源筛选后试听。
3. 点「生成音频」，在「结果」里试听并导出。需要 SRT 字幕时，先在配音设置中开启字幕和时间轴。

有多篇文稿时，切到「批量」添加文件，可以给每个文件单独选音色，再一起生成和打包导出。网页教程提供预录样本，适合安装前练习这套操作。

## 项目和反馈

经典版的代码和历次发布在[原版 EdgeTTSGUI 仓库](https://github.com/JJosephph/ms-edge-tts-gui)。这里是 WebView2 新版的下载和反馈入口，安装包授权和第三方组件声明随包放在 `notices` 目录。

遇到问题可以在 [GitHub Issues](https://github.com/JJosephph/ms-edge-tts-gui-webview2/issues) 提交反馈。请注明 Windows 版本、当时执行的操作和具体报错。

<details>
<summary>安装包 SHA-256 校验值</summary>

```text
28c318485d46ca0c94e9a49e38bafa3739c4d75f1432c67c700415baae9b290e
```

</details>
