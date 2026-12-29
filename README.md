# ua-parser

English | [简体中文](README.zh-CN.md)

Zero-ReDoS linear-time `O(n)` User-Agent parser for Lin, built on [`lin-community/bytes`](https://github.com/lin-community/bytes).

## Features

- **Linear-Time Byte Scanner**: uses ASCII lowercasing and substring scanning from `bytes` with zero regexes and zero catastrophic backtracking.
- **Hard Input Cap**: enforces `MAX_UA_BYTES = 4096` before scanning and reports `truncated = true` if the input exceeded the limit.
- **Broad Client Coverage**:
  - Browsers & super-apps: Chrome, Edge, Opera, Brave, Vivaldi, Samsung Browser, UCBrowser, Firefox, Safari, Internet Explorer, WeChat (`MicroMessenger`), Alipay (`AlipayClient`), QQBrowser, DingTalk.
  - CLI / HTTP clients: `curl`, `Go-http-client`, `python-requests`, `Wget`, `Postman`, `okhttp`.
  - Engines: Blink, Gecko, WebKit, Trident, Presto.
  - OSes: Windows (NT version mapping), macOS, iOS, Android, HarmonyOS / OpenHarmony, ChromeOS, Linux.
  - Bots: Googlebot, Bingbot, Baiduspider, Bytespider, GPTBot, ClaudeBot, YandexBot, DuckDuckBot, Applebot, PetalBot, SogouSpider, 360Spider, social crawlers.
  - Device types: `Desktop`, `Mobile`, `Tablet`, `Bot`, `Unknown`.

## Usage

```lin
import ua_parser

let info = ua_parser.Parse("Mozilla/5.0 (iPhone; CPU iPhone OS 17_4 like Mac OS X) AppleWebKit/605.1.15 Mobile/15E148 MicroMessenger/8.0.49")
// info.browserName == "WeChat", info.osName == "iOS", info.deviceType == .Mobile
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
