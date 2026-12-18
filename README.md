# rules

Personal proxy rule sets and Loon plugins shared across Clash / Mihomo (FlClash) and Loon.

## Structure

### Clash / Mihomo (`clash/`)

Consumed as HTTP `rule-providers` (`format: yaml`, `behavior: classical`):

| File | Purpose |
| --- | --- |
| `clash/Anthropic.yaml` | Anthropic / Claude / MCP / Auth0 / telemetry / AS399358 + `GEOSITE,anthropic` & `GEOSITE,category-ntp` |
| `clash/Meta.yaml` | Meta / Muse (`muse.ai`, `meta.ai`, `ecto1usercontent.com`, `meta-agents-apps.workers.dev`) / Instagram / Facebook / Messenger / Threads / WhatsApp / Oculus / AS32934 |
| `clash/PaperTracker.yaml` | Academic paper sites and conference proceedings routed `DIRECT` (arXiv, ACM, Springer, NeurIPS, ICLR, ACL, USENIX, etc.) |
| `clash/XiaoHongShu.yaml` | XiaoHongShu / RedNote domains and CDN hosts routed `DIRECT` |

### Loon (`loon/`)

Consumed via `[Remote Rule]` and `[Plugin]`:

| File | Purpose |
| --- | --- |
| `loon/Anthropic.list` | Loon equivalent of `clash/Anthropic.yaml` (excludes Clash-only `GEOSITE`) |
| `loon/Meta.list` | Loon equivalent of `clash/Meta.yaml` |
| `loon/PaperTracker.list` | Loon equivalent of `clash/PaperTracker.yaml` |
| `loon/XiaoHongShu.list` | Loon equivalent of `clash/XiaoHongShu.yaml` |
| `loon/DomesticAppDNS.lpx` | Loon plugin routing DouYin / DJI direct and pinning domestic apps & CDNs to AliDNS DoH |
| `loon/CamScanner.VIP.lpx` | Optional on-demand Loon plugin (`loon/scripts/camscanner-vip.js`) |
