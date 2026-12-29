# ua-parser

[English](README.md) | 简体中文

基于 [`lin-community/bytes`](https://github.com/lin-community/bytes) 实现的零 ReDoS、线性时间 `O(n)` User-Agent 解析库。

## 功能特性

- **线性时间字节扫描**：基于 `bytes` 的 ASCII 小写转换与子串查找，无正则表达式、无回溯灾难风险。
- **硬输入上限**：扫描前强制截断至 `MAX_UA_BYTES = 4096`，超长输入会在 `truncated` 字段中显式标记。
- **完整客户端覆盖**：
  - 浏览器与超级应用：Chrome、Edge、Opera、Brave、Vivaldi、Samsung Browser、UCBrowser、Firefox、Safari、Internet Explorer、微信（`MicroMessenger`）、支付宝（`AlipayClient`）、QQBrowser、钉钉。
  - CLI / HTTP 客户端：`curl`、`Go-http-client`、`python-requests`、`Wget`、`Postman`、`okhttp`。
  - 渲染内核：Blink、Gecko、WebKit、Trident、Presto。
  - 操作系统：Windows（NT 版本映射）、macOS、iOS、Android、HarmonyOS / OpenHarmony、ChromeOS、Linux。
  - 爬虫识别：Googlebot、Bingbot、Baiduspider、Bytespider、GPTBot、ClaudeBot、YandexBot、DuckDuckBot、Applebot、PetalBot、SogouSpider、360Spider 及主流社媒爬虫。
  - 设备分类：`Desktop`、`Mobile`、`Tablet`、`Bot`、`Unknown`。

## 使用示例

```lin
import ua_parser

let info = ua_parser.Parse("Mozilla/5.0 (iPhone; CPU iPhone OS 17_4 like Mac OS X) AppleWebKit/605.1.15 Mobile/15E148 MicroMessenger/8.0.49")
// info.browserName == "WeChat", info.osName == "iOS", info.deviceType == .Mobile
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
