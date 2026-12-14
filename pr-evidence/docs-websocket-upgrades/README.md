# Developer docs WebSocket upgrade evidence

Captured from the patched Docusaurus workspace on December 14, 2026 using Node 24 and Chrome via Playwright. The dependency commit is `df80a4db2ca2dffb993c38f05745140f3674563e` on top of main `919a100c122389ffae91cc1a0c943967fdd8cd9f`.

| Capture | Verified behavior |
| --- | --- |
| [Dev server startup](01-dev-startup.png) | The homepage returned HTTP 200. Chromium observed WebSocket HTTP 101 on startup and after reload, and received a webpack compilation status frame. |
| [English API reference](02-api-read-profile.png) and [Chinese API reference](03-api-read-profile-zh-CN.png) | The sidebar opened the Read Profile reference, the page rendered `GET /me`, and the locale menu opened the same route in Simplified Chinese. |
| [Docs browsing GIF](docs-browsing.gif) | Frames from the production browser session show Home → Docs → API → Users / Read Profile → 简体中文. |

## Verification

Run from `developers-docs`.

```sh
corepack pnpm@10.33.0 install --frozen-lockfile --registry=https://registry.npmjs.org/
corepack pnpm@10.33.0 audit --json --registry=https://registry.npmjs.org/ > audit.json
jq -e 'if (.advisories | type) != "object" then error("missing advisory data") else [.advisories[] | select(.module_name == "websocket-driver" or .module_name == "ws") | select(.severity == "critical" or .severity == "high")] | length == 0 end' audit.json
CI=1 BROWSER=none corepack pnpm@10.33.0 start --host 127.0.0.1 --port 4367 --no-open
CI=1 corepack pnpm@10.33.0 build
CI=1 corepack pnpm@10.33.0 serve --host 127.0.0.1 --port 4368 --no-open
```

The audit assertion went from 10 high/critical findings and `false` on main to zero and `true` on the patched tree. The full audit still exited 1 with `cross-spawn` and moderate `css-what` findings. PR #1560 covers `cross-spawn` in this workspace. PRs #1549 and #1575 modify the dashboard workspace.

A normal loopback SockJS session echoed synthetic data through the installed `ws` 7 client. The check resolved `websocket-driver` 0.8.3 from both SockJS and `faye-websocket`, `ws` 7.5.14 from the bundle analyzer, and `ws` 8.23.0 from webpack-dev-server. The build generated `build` and `build/zh-CN` with warnings about broken docs links and showcase imports. Both browser sessions completed without uncaught page errors. External browser requests were blocked, including fonts. The profile page displays a static API example. Live profile calls and Algolia search were outside the smoke scope.

## Advisory scope

| Package | GitHub-reviewed findings | Fixed version |
| --- | --- | --- |
| `websocket-driver` | Critical GHSA-v36f-rjg3-3v46 and high GHSA-c4gv-fww2-jp3r and GHSA-9g4r-f5gq-qjrr affect `<0.8.0`. High GHSA-7487-9gcw-9w8w and GHSA-v674-7268-hvqh affect `<0.8.1`. High GHSA-j7r2-xppq-m353 affects `<0.8.2`. High GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv affect `<0.8.3`. | `0.8.3` |
| `ws` | High GHSA-37g9-w4hg-h9qr affects `>=7.0.0 <7.5.14` and `>=8.0.0 <8.23.0` in the installed branches. | `7.5.14` and `8.23.0` |

SockJS 0.3.24 declares `websocket-driver@^0.7.4`, so resolving the fixed 0.8 release requires an override. webpack-dev-server 6 removes SockJS and requires Node 22.15 or later. Adopting it requires a Docusaurus release that supports that major or an independently validated integration change. Docusaurus 3.10.2 currently declares webpack-dev-server `^5.2.2` and Node 20 or later.
