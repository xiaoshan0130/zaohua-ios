# 造化仙府 · iOS 壳

一个极简 WKWebView 壳，打开就加载 `http://117.72.178.15:81/`，
其余的登录、选区、游戏逻辑、聊天全都由服务器上的 H5 自己跑。

- 全屏、竖屏、隐藏状态栏和底部横条
- 音频走 playback 类别，静音键不影响
- 允许 http 明文（ATS 全放行），否则连不上 IP 服务器
- 连不上时显示重试页，不会白屏卡死
- 屏幕常亮，玩游戏不锁屏

## 先做个 0 成本验证

用 iPhone 的 **Safari** 直接打开 `http://117.72.178.15:81/`，登录进游戏走两步。

- 能正常玩 → 壳一定能跑，继续往下。
- 卡在加载 / 黑屏 / 报错 → 先别急着打包，把报错发我。

## 你没有 Mac，所以走 GitHub 的 macOS 机器编译

GitHub Actions 免费给 macOS 机器，编译这个壳大概 2 分钟。

### 1. 建仓库并上传

1. 注册/登录 GitHub，点右上角 **+** → **New repository**
2. 名字随便，比如 `zaohua-ios`，选 **Private**（或 Public 都行），**不要**勾 README，Create
3. 进入仓库，点 **uploading an existing file**
4. 把本目录里的这些**全部**拖进去：
   ```
   ZaoHua.xcodeproj/
   ZaoHua/
   .github/
   README.md
   ```
   > `.github` 是隐藏文件夹，网页上传可能看不见它——如果拖不上去，
   > 就在网页上手动新建文件路径 `.github/workflows/build-ios.yml`，把内容粘进去。

5. 点 **Commit changes**

> 注意：不要上传本地的 `build/` 和任意大文件，这个仓库只有几十 KB。

### 2. 跑编译

1. 仓库页面点 **Actions** 标签
2. 左边选 **Build iOS IPA**，右边点 **Run workflow** → 绿色按钮
3. 等 1~3 分钟，刷新，点进那次运行
4. 底部 **Artifacts** 里下载 **ZaoHua-ipa**（一个 zip，里面是 `ZaoHua.ipa`）

### 3. 签到自己手机上（Windows 就行）

需要：Windows 电脑 + 数据线 + iPhone + 一个 Apple ID。

1. 装 **iTunes**（官网版，不是微软商店版）：<https://www.apple.com/itunes/download/win64>
2. 装 **Sideloadly**：<https://sideloadly.io/>
3. iPhone 连电脑，手机上点「信任此电脑」
4. 打开 Sideloadly：
   - **IPA** 选刚下载的 `ZaoHua.ipa`
   - **Apple ID** 填你的 Apple ID（免费账号就行）
   - 点 **Start**
   - 会弹框要 Apple ID 密码，输进去（只用于本地签名，不会上传）
5. 手机上：**设置 → 通用 → VPN 与设备管理 → 开发者 App → 信任**

> 免费 Apple ID 签的名 **7 天过期**，到期 App 打不开，重新跑一遍 Sideloadly 就行。
> 想自动续签可以换 AltStore（altstore.io），电脑装 AltServer，手机装 AltStore，
> 同一个 WiFi 下会自动刷新。
>
> 想长期不掉可以看 TrollStore（只支持特定 iOS 版本，先查自己系统版本再折腾）。

## 改服务器地址

`ZaoHua/GameViewController.swift` 第一行常量：

```swift
private let gameURL = URL(string: "http://117.72.178.15:81/")!
```

改完提交，重新跑 workflow 就行。

## 排错

| 现象 | 原因 |
|---|---|
| 白屏 / 转圈 | 81 端口页面没加载出来。先 Safari 验证 |
| 「连接游戏服务器失败」 | 手机网络连不上 117.72.178.15。检查 WiFi/流量、服务器防火墙 |
| 登录转圈但进不去 | 1002 端口的 dlxt 服务被拦，或 CORS 没放行 `http://117.72.178.15:81` |
| 进游戏后黑屏 | 资源加载失败，Safari 里看控制台（Mac 上 Safari → 开发 → 你的 iPhone） |
| 键盘挡输入框 | H5 登录页自身问题，iOS 上键盘弹起会顶布局，需要页面处理 |

## 想改横屏 / 加图标

- 横屏：`Info.plist` 里 `UISupportedInterfaceOrientations` 换成
  `UIInterfaceOrientationLandscapeRight`（或加两条允许旋转），
  再把 `GameViewController` 里的 `supportedInterfaceOrientations` 改成 `.landscape`。
- 图标：加一个 `Assets.xcassets` 放 AppIcon，工程里补上资源引用。
