<p align="center">
  <img src="docs/images/logo.png" alt="Inkwell 图标" width="96">
</p>

<h1 align="center">Inkwell · 墨韵</h1>

<p align="center">
  <b>真实的墨，在桌面上流动。</b><br>
  一款安卓动态壁纸，模拟墨滴落入液体，全部在你的 GPU 上实时计算。
</p>

<p align="center">
  <a href="https://github.com/flykhan/InkWell/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/flykhan/InkWell?style=flat-square&color=1f6feb"></a>
  <a href="LICENSE"><img alt="许可证：MIT" src="https://img.shields.io/badge/license-MIT-2ea043?style=flat-square"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7f52ff?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="不联网" src="https://img.shields.io/badge/permissions-no%20internet-8250df?style=flat-square">
</p>

<p align="center">
  <img src="docs/images/banner.webp" alt="Inkwell：真实的墨，在桌面上流动" width="100%">
</p>

> **关于本仓库**：这里是 [kb019/InkWell](https://github.com/kb019/InkWell) 的中文翻译版（fork）。
> 界面与 README 均为中文，代码逻辑未改动；英文原文见 [README.en.md](README.en.md)。
> 中文版由本仓库自行签名，和官方版签名不同，安装前请先卸载官方版。

## 截图

<table align="center">
  <tr>
    <td align="center"><img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.jpeg" width="170" alt="青瓷"></td>
    <td align="center"><img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.jpeg" width="170" alt="潮汐，微调"></td>
    <td align="center"><img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.jpeg" width="170" alt="设置"></td>
    <td align="center"><img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.jpeg" width="170" alt="桌面"></td>
    <td align="center"><img src="fastlane/metadata/android/en-US/images/phoneScreenshots/5.jpeg" width="170" alt="锁屏"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>青瓷</b></sub></td>
    <td align="center"><sub><b>潮汐，微调</b></sub></td>
    <td align="center"><sub><b>设置</b></sub></td>
    <td align="center"><sub><b>桌面</b></sub></td>
    <td align="center"><sub><b>锁屏</b></sub></td>
  </tr>
</table>

## 功能

**随手玩**
- **碰它。** 轻点落一滴墨，长按拉出一缕细丝，拖动可以搅动液体而不加墨。
- **六种墨形。** 漩涡、绽放、圆环、迸散、丝缕、薄雾。
- **自己也会动。** 新的墨滴会自行飘入，每次点亮屏幕都会落下一滴。
- **体感。** 可以开启倾斜让墨往低处流，或摇一摇来搅动（两项默认关闭）。

**调成你的样子**
- **十一种样式。** 青瓷、墨、潮汐、深溟、焦糖、熏香、极光、绯晕、余烬、兰、月石。有墨色晕染浅色液体的，有墨在深色液体中发光的，也有乳白墨云沉入咖啡色水中的。
- **每种样式都能微调。** 轻重、涡旋、停留、墨滴大小、流速、光照、辉光、焦散，以及墨量和液体色调。
- **主题设置。** 可以显示全部样式、跟随系统深浅色，或只用浅色、只用深色液体。
- **保存一帧。** 把当前画面导出为全分辨率 PNG。

**克制是设计的一部分**
- 没有广告、账号、统计或追踪，也完全没有 `INTERNET` 权限。
- 壁纸不可见时停止渲染，液面平静后降低帧率。
- 隐私政策与服务条款在应用内离线可读。

## 安装

本中文版请从 [**GitHub Releases**](https://github.com/flykhan/InkWell/releases/latest) 下载：已签名 APK，可用 `SHA256SUMS.txt` 校验。

> 签名与官方版不同，覆盖安装会失败，请先卸载以前装的 Inkwell（壁纸需要重新设置一次）。

安装后打开墨韵，点击 **设为壁纸** 即可。

**系统要求：** Android 8.0（API 26）或更高，显卡需要支持半浮点纹理渲染（OpenGL ES 3.0，或带 `EXT_color_buffer_half_float` 的 ES 2.0）。不满足条件的设备会显示提示，无法设为壁纸。

## 从源码构建

需要 JDK 17 或更高版本，以及 Android SDK（编译 SDK 37）。

```bash
git clone https://github.com/flykhan/InkWell.git
cd InkWell
./gradlew assembleDebug
```

APK 输出在 `app/build/outputs/apk/debug/`。格式检查用 `./gradlew spotlessCheck`，自动修复用 `./gradlew spotlessApply`。

## 实现原理

模拟采用 stable fluids（稳定流体）方法。每一帧先把速度场做平流，再根据墨的密度施加浮力、做涡量约束、用压力求解使速度场无散度，最后用速度场平流染料。染料存在一张纹理里，RGB 是颜色、alpha 是密度，所以浓墨下沉、淡墨上浮，具体随样式而变。最后由显示着色器把染料变成画面，共三种模式：墨把浅色液体染深、墨在深色液体中发光、淡色墨云沉入深色液体。

壁纸引擎在渲染线程上跑自己的 EGL 上下文。倾斜和摇晃用加速度计：低通滤波把重力（推动墨往低处流）和突然的晃动（超过阈值触发搅拌）分离。只有壁纸可见且这两项中至少一项开启时，才会注册传感器。

<details>
<summary><b>项目结构</b></summary>

```
app/src/main/java/com/kodalibhargav/inkwell/
  InkSim.kt              流体模拟与着色器（OpenGL ES）
  InkStyles.kt           样式、墨形与持久化设置
  InkWallpaperService.kt 壁纸引擎与 EGL 渲染线程
  MainActivity.kt        带实时预览的设置界面（Compose）
  InkCapture.kt          把画面保存到相册
  MotionSource.kt        倾斜与摇晃用的加速度计输入
  LegalText.kt           设置里显示的隐私政策与服务条款
docs/                    隐私政策与服务条款
fastlane/                商店元数据与截图
```

</details>

## 备注

- 桌面上的触摸依赖启动器把触摸事件转发给壁纸，部分启动器不会转发长按和拖动。
- 应用 ID 是 `com.kodalibhargav.inkwell`。
- [隐私政策](docs/privacy-policy.md) · [服务条款](docs/terms-of-service.md)

## 参与贡献

欢迎提 issue 和 PR。提交信息与 PR 标题遵循 [Conventional Commits](https://www.conventionalcommits.org/)（`feat:`、`fix:`、`docs:` 等），因为发布说明是由它们生成的。代码通过 Spotless 用 ktlint 格式化：提交前跑一次 `./gradlew spotlessApply`。CI 会在每个 PR 上检查这两项。

## 许可证

[MIT](LICENSE)。流体求解器改编自 Pavel Dobryakov 的 [WebGL Fluid Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation)（MIT）。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。