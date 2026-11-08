# Changelog

## Unreleased

### Changed

- 构建改用 npm 发布的插件 SDK 3.0.0，无需检出 Nons 源码；CI 与 Release 直接安装发布包。

## 2.0.0

### Breaking

- 需要 Nons 插件 API 3.0.0 与 UI API 3.0.0；不再兼容 2.x 宿主。
- 网络能力在插件 API 3 中默认开启；当前 NCM 转换仍在本地完成，不发网络请求。

### Changed

- 适配 Nons 插件 API 3 与新的 Manifest 校验。
- 网络能力默认开启；当前 NCM 转换仍在本地完成，不发网络请求。
