# Android 应用更新

用手机打开 [Releases](https://github.com/GlitterBlizzard/App-Releases/releases)，按应用名称选择版本，展开 **Assets** 下载 APK。已公开的版本可以直接下载。

## 应用内检查更新

每个应用以自己的 Android 包名读取独立清单，固定地址为 `https://raw.githubusercontent.com/GlitterBlizzard/App-Releases/main/channels/<包名>.json`。该地址在首个正式版本发布后生效。

清单中的 `packageName` 标识应用，`versionCode` 是递增的整数版本号，`versionName` 是展示名称，`minSdk` 是最低 Android API。核对包名、系统兼容性，且远端版本号高于本机版本号时才提示更新。`apkUrl` 指向这个版本的安装文件，`sha256` 用于校验下载内容。

## 发布更新

为每个应用分别创建 Release，标签使用 `<包名>-v<版本名>`。如果同一个版本名有多个构建，在标签中追加 `-build.<versionCode>`。上传签名 APK 并正式发布，验证匿名下载、文件摘要、包名、版本号和签名后，再更新对应的清单。已发布的 APK 保持原地址和内容。
