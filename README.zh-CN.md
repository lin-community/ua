# ua

[English](README.md) | 简体中文

零依赖、零 ReDoS、单遍线性时间 `O(n)` 的纯 Lin User-Agent 解析库（`v0.1.2`，`Lin >= 0.22.0-rc.1`）。

## 功能特性

- **零分配单遍字节扫描**：直接对 `ua.Bytes()` 执行单遍大小写不敏感 `O(n)` 扫描与零拷贝 `String.Slice` 版本提取，无中间副本缓冲、无正则表达式、无回溯灾难风险（`0 unsafe`，`pure: true`）。
- **硬输入上限**：扫描前强制截断至 `MAX_UA_BYTES = 4096`，超长输入会在 `truncated` 字段中显式标记。
- **完整客户端覆盖**：
  - 浏览器与超级应用：Chrome、Edge、Opera、Brave、Vivaldi、Samsung Browser、UCBrowser、Firefox、Safari、Internet Explorer、微信（`MicroMessenger`）、支付宝（`AlipayClient`）、QQBrowser、钉钉。
  - CLI / HTTP 客户端：`curl`、`Go-http-client`、`python-requests`、`Wget`、`Postman`、`okhttp`。
  - 渲染内核：Blink、Gecko、WebKit、Trident、Presto。
  - 操作系统：Windows（NT 版本映射）、macOS、iOS、Android、HarmonyOS / OpenHarmony、ChromeOS、Linux。
  - 爬虫识别：Googlebot、Bingbot、Baiduspider、Bytespider、GPTBot、ClaudeBot、YandexBot、DuckDuckBot、Applebot、PetalBot、SogouSpider、360Spider 及主流社媒爬虫。
  - 设备分类：`Desktop`、`Mobile`、`Tablet`、`Bot`、`Unknown`。

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --opt speed --samples 5 --time 200ms`，`0 unsafe`，`pure: true`）上实测：

| 基准项 | `v0.1.1` | `v0.1.2` | 加速比 | 吞吐量 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- | --- |
| `BenchParseChromeDesktop` | `22.0 us`（`4.7 KB`，`144 allocs`） | **`860.4 ns`** | **25.6×** | **`127.5 MB/s`** | **`0 B`，`0 allocs`** |
| `BenchParseMobileWeChat` | `16.4 us`（`3.3 KB`，`95 allocs`） | **`1.0 us`** | **16.4×** | **`133.1 MB/s`** | **`13 B`，`1 alloc`** |

## 使用示例

```lin
import ua

let info = ua.Parse("Mozilla/5.0 (iPhone; CPU iPhone OS 17_4 like Mac OS X) AppleWebKit/605.1.15 Mobile/15E148 MicroMessenger/8.0.49")
// info.browserName == "WeChat", info.osName == "iOS", info.deviceType == .Mobile
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
