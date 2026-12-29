# ua

English | [简体中文](README.zh-CN.md)

Zero-dependency, zero-ReDoS single-pass linear-time `O(n)` User-Agent parser for Lin (`v0.1.2`, `Lin >= 0.22.0-rc.1`).

## Features

- **Zero-Allocation Single-Pass Scanner**: scans `ua.Bytes()` in a single `O(n)` case-insensitive pass with zero intermediate copy buffers, zero-copy `String.Slice` version extraction, zero regexes, and zero catastrophic backtracking (`0 unsafe`, `pure: true`).
- **Hard Input Cap**: enforces `MAX_UA_BYTES = 4096` before scanning and reports `truncated = true` if the input exceeded the limit.
- **Broad Client Coverage**:
  - Browsers & super-apps: Chrome, Edge, Opera, Brave, Vivaldi, Samsung Browser, UCBrowser, Firefox, Safari, Internet Explorer, WeChat (`MicroMessenger`), Alipay (`AlipayClient`), QQBrowser, DingTalk.
  - CLI / HTTP clients: `curl`, `Go-http-client`, `python-requests`, `Wget`, `Postman`, `okhttp`.
  - Engines: Blink, Gecko, WebKit, Trident, Presto.
  - OSes: Windows (NT version mapping), macOS, iOS, Android, HarmonyOS / OpenHarmony, ChromeOS, Linux.
  - Bots: Googlebot, Bingbot, Baiduspider, Bytespider, GPTBot, ClaudeBot, YandexBot, DuckDuckBot, Applebot, PetalBot, SogouSpider, 360Spider, social crawlers.
  - Device types: `Desktop`, `Mobile`, `Tablet`, `Bot`, `Unknown`.

## Benchmarks

Verified on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench . --opt speed --samples 5 --time 200ms`, `0 unsafe`, `pure: true`):

| Benchmark | `v0.1.1` | `v0.1.2` | Speedup | Throughput | Memory / Allocs |
| --- | --- | --- | --- | --- | --- |
| `BenchParseChromeDesktop` | `22.0 us` (`4.7 KB`, `144 allocs`) | **`860.4 ns`** | **25.6×** | **`127.5 MB/s`** | **`0 B`, `0 allocs`** |
| `BenchParseMobileWeChat` | `16.4 us` (`3.3 KB`, `95 allocs`) | **`1.0 us`** | **16.4×** | **`133.1 MB/s`** | **`13 B`, `1 alloc`** |

## Usage

```lin
import ua

let info = ua.Parse("Mozilla/5.0 (iPhone; CPU iPhone OS 17_4 like Mac OS X) AppleWebKit/605.1.15 Mobile/15E148 MicroMessenger/8.0.49")
// info.browserName == "WeChat", info.osName == "iOS", info.deviceType == .Mobile
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
