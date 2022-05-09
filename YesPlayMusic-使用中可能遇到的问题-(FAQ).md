> 建议您提问前查阅 [issues](https://github.com/qier222/YesPlayMusic/issues) 和 [discussions](https://github.com/qier222/YesPlayMusic/discussions)。

>  💡 本文收集了一些群中常问的问题。你可以使用浏览器的页面内查找（tip：按 `Ctrl` + `F`，或旁边的侧边栏，以快速找到问题。

## 应用工作不正常，如何卸载重装客户端？

按 <kbd>F12</kbd> 打开控制台，输入 `resetApp()`，再重启客户端，即可重置客户端。

## 应用显示 `Error: listen EACCES: permission denied 0.0.0.0:10754`

您可以先尝试重启 YesPlayMusic。如果还是不行，请检查 10754 端口被谁占用。若未知占用者是哪个进程，重新启动亦不失为一个好方法。

## 应用无法正常加载？

![应用无法正常加载的画面](https://user-images.githubusercontent.com/28441561/157833433-fdcdd4bd-bd37-449d-86eb-d8c4d415529b.png)

您可以尝试：

- 重新启动客户端
- 更换 DNS 服务器（如 1.1.1.1 、 114.114.114.114 等）
  - [如何更改DNS服务器？](https://adguard-dns.com/zh_cn/public-dns.html)
- 关闭现有的 UnblockNeteaseMusic 服务实例（如路由器和本地存在的服务）

## 有计划支持 桌面歌词 / 状态栏歌词吗？

因为之前的版本出现了问题被移除，且不符合 YesPlayMusic 的设计目标，因此暂无计划支持。

您可以使用 [YesPlayMusicOSD](https://github.com/shih-liang/YesPlayMusicOSD) 这个 fork 版本。（许久未更新）

## M1 芯片的 Mac 运行时提示已损坏怎么办？

将 YesPlayMusic 安装至 `/Applications` 后，在终端里执行
`xattr -r -d com.apple.quarantine /Applications/YesPlayMusic.app` 就可以了。

> credit: [#297 (comment)](https://github.com/qier222/YesPlayMusic/issues/297#issuecomment-782555219)

## 有计划支持本地音乐播放功能吗？

暂时无计划，但是未来可能会增加这个功能。

## 为什么有时候播放的歌曲跟歌曲名对不上？

你播放的可能是网易云灰色的歌曲。项目使用了 [UnblockNeteaseMusic](https://github.com/UnblockNeteaseMusic/server) 解锁灰色歌曲，
由于技术限制，可能会匹配到错误的歌曲。

> 👉🏻 据开发团队的观察，在歌曲进度条走完后的切歌也会出现这个情况。目前可以等修复。

## 有计划支持移动端吗？

暂无计划支持移动端，也无计划做安卓或 iOS 客户端。

目前网页端支持 PWA ，可以通过浏览器访问 demo 等实例安装。
目前移动体验不太好，之后可能会有移动适配版放出，敬请期待。

> 📎 （由 GrassBlock 部署）第三方的移动端网页适配版：<https://ypm-lab-m.vercel.app/> （credit: [pr#1248](https://github.com/qier222/YesPlayMusic/pull/1248)

## 支持下载MP3文件吗？

因版权疑虑，不支持下载MP3文件。有此需求可以另去它处。

## 缓存文件存储位置在哪？我要怎么样清除缓存？

根据 Electron 文档，缓存存储在：

- Windows: `%APPDATA%` 中
- Linux: `$XDG_CONFIG_HOME` 或 `~/.config` 中
- macOS: `~/Library/Application Support` 中

你可以在应用的设置里清除缓存，或按 <kbd>F12</kbd> 启动控制台，执行 `resetApp()` 来重置应用。

## Windows 系统下播放时弹出“`EBADF: bad file descriptor, write`”问题如何解决？

![Windows 系统下播放时的 UNM 弹窗](https://user-images.githubusercontent.com/96377681/147851950-52d774ce-58b9-450a-b3f2-acc6e895d7dc.png)

> 💡 参考了 [#1145](https://github.com/qier222/YesPlayMusic/issues/1145) [disc#1238](https://github.com/qier222/YesPlayMusic/discussions/1238)

## 下载修正版

**下载此修正版**：[ypm-win-patch-0.4.3-win64.zip](https://1drv.ms/u/s!AiC-9Gl0ltrag9ou2gaLo9VVOIrQQw?e=VpeQEH)

如果您所在的网络不方便访问 OneDrive 个人版及相关服务，也可以使用以下的蓝奏 link：[https://gblock.lanzoup.com/iiVcYzsx9bg](https://gblock.lanzoup.com/iiVcYzsx9bg)（完全照原样提供）

**详细教学**：<https://github.com/qier222/YesPlayMusic/discussions/1238>

## 其他方案

从终端启动 YesPlayMusic，并保持终端开启

补充：
需要使用 Setup 版本，如果是单文件版，請将 exe 以压缩文件打开，并解压其中的 `$PLUGINSDIR/app-64.7z`，
里面是程序的运行文件，运行其中的 `YesPlayMusic.exe` 即可。

## 为什么首页的 Apple Music 歌单不会自动换新？

v1 的 Apple Music 歌单是写死的，纯粹是为了增加 YesPlayMusic 首页歌单的美感。

## 没有想提出的问题？

欢迎 [开 issue](https://github.com/qier222/YesPlayMusic/issues/new/choose)、在 [discussions](https://github.com/qier222/YesPlayMusic/discussions) 提出，或者是到 Telegram 询问，开发者将尽量为您解决。