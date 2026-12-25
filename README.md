# iRoute

轻量的 App Store 地区切换页面。打开页面后点击对应地区，通过 Apple 的 `resetAndRedirect` 入口直接切换 storefront，无需二次确认。

## 功能与使用

- 收录 64 个常用国家与地区，在 iOS 设备上点击地区卡片会通过 `itms-apps://` 协议直接拉起对应地区的 App Store。
- 所有地区一屏完整呈现，无需滚动；页面会根据屏幕宽高自动调整列数与显示密度，空间不足的行自动切换为国家/地区缩写（如 `CN`、`US`、`JP`）。
