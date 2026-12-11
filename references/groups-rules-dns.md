# Reference spec for the v2 Mihomo subscription builder

Verified against the live implementation on 2026-12-11. Local regression suite 69/69. When this file and the code disagree, the code wins and this file gets updated.

## Repo layout

- config/policies.yaml for domains, order, keywords and process rules
- config/rules.lock.json for external rule sources with revision and blob hashes
- config/shadowrocket-rules.lock.json for native Shadowrocket rule sources
- config/extensions.example.json for the EXTRA_PROXIES_JSON shape
- src/builder.py for the builder, about 600 lines
- src/shadowrocket.py for the Shadowrocket exporter
- src/subscription_download.py for subscription download with cached node fallback
- tests/test_builder.py and tests/test_subscription_download.py for regression tests
- scripts/check_kernel.py, scripts/cloud_smoke.py, scripts/generate_fixture.py and scripts/verify_providers.py for checks
- docs/architecture-v2.md for the as-built doc
- .github/workflows/update.yml for the branch workflow
- requirements.txt for Python dependencies

## Secrets and environment

Names only, never values. The user creates these in GitHub Secrets himself.

- AIRPORT_SUB_URL for the Clash subscription link of the airport
- LANDING_SERVER, LANDING_PORT, LANDING_USERNAME, LANDING_PASSWORD and LANDING_TYPE for the single landing, defaults to type http
- LANDINGS_JSON for an optional list that overrides the single landing fields
- SOURCES_JSON for an optional source list, defaults to one airport source
- EXTRA_PROXIES_JSON for self-hosted nodes, each entry with id, proxy, region and optional enabled
- ACCOUNTS_JSON for optional per-account groups and listeners, not active in production

## Sources and node naming

- Airport nodes keep their subscription names verbatim
- Self-hosted nodes whose id contains vps are renamed to flag Own name, for example a US node becomes a US flag followed by Own ServerHost VLESS
- Drop info pseudo nodes whose names mention remaining traffic, plan, expiry, website or similar, and drop nodes whose server is 127.0.0.1 or localhost
- Fail the build on an upstream dialer-proxy, on a duplicate node name, or on a node missing server, type or a port from 1 to 65535
- Infer regions from node names for US, HK, TW, JP and SG only. A name matching zero or more than one region gets no region
- Never re-sort nodes. All groups keep the subscription order except the PRE front-hop tiers

## Landing and front hop

- One landing with id exit-us-01 and region US, generated name flag LANDING-exit-us-01, dialer-proxy PRE-exit-us-01
- udp false is written only when the landing type is http. A SOCKS5 landing carries no udp field and cannot carry UDP by proxy limitation
- PRE-exit-us-01 holds all nodes sorted into three tiers with subscription order kept inside each tier
  - Tier 0 is same region US with a west coast city in the name, Los Angeles, San Jose or Seattle
  - Tier 1 is US without a west coast city
  - Tier 2 is non-US
- The landing is never a member of its own PRE pool. The pre_sources field can limit front-hop sources and is unused in production

## The 21 groups

All groups are type select. First member is the default. File order is creation order and does not affect routing.

- GENERAL with all nodes in subscription order plus all landings appended, default first airport node
- GENERAL-BACKUP with all nodes and no landing, default first airport node
- PRE-exit-us-01 with all nodes in tier order, default first tier 0 node
- REGION-US with US nodes plus US landings appended, default first US node
- REGION-HK with Hong Kong nodes, default first Hong Kong node
- REGION-TW with Taiwan nodes, default first Taiwan node
- REGION-JP with Japan nodes, default first Japan node
- REGION-SG with Singapore nodes, default first Singapore node
- OPENAI-US with US nodes plus US landings last, default first US node
- CLAUDE-US with primary landing first plus US nodes, default landing
- MUSE-US with primary landing first plus US nodes, default landing
- META-US with primary landing first plus US nodes, default landing
- X-US with US nodes plus primary landing last, default first US node
- FINANCE-PINNED with US nodes plus primary landing last, default first US node
- GOOGLE with primary landing first plus all nodes, default landing
- BINANCE with Taiwan nodes only, default first Taiwan node
- POLYMARKET with Hong Kong nodes only, default first Hong Kong node
- MEDIA with GENERAL plus each REGION group plus self-hosted VPS nodes plus primary landing last, default GENERAL
- DEV-DOWNLOAD with GENERAL plus primary landing, default GENERAL
- TELEGRAM with GENERAL plus primary landing, default GENERAL
- DEFAULT with primary landing plus GENERAL-BACKUP, default landing

Rules behind the member choices.

- REGION groups are created only when the region has nodes. REGION-US is the only region group that includes landings
- BINANCE and POLYMARKET never include a landing, a US exit would defeat their region pin
- GENERAL-BACKUP stays node-only by design because DEFAULT already leads with the landing
- Group icons are added in one post pass with a fixed map, and every reference is renamed with it. PRE groups get a plane prefix and ACCOUNT groups get a person prefix

## Rule emission order

The builder emits rules in this exact order, deduplicates them keeping first occurrence, and validates that exactly one MATCH sits at the end.

1. IP-CIDR private ranges to DIRECT for 127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, ::1/128 and fc00::/7
2. RULE-SET private to DIRECT
3. For each target in the policy order, exact DOMAIN rules first, then DOMAIN-SUFFIX rules, then DOMAIN-KEYWORD rules. The policy order is BINANCE, POLYMARKET, FINANCE-PINNED, REGION-HK, X-US, OPENAI-US, CLAUDE-US, META-US, DIRECT, TELEGRAM, MEDIA, DEV-DOWNLOAD, GOOGLE
4. PROCESS-NAME rules to BINANCE for Binance, Binance Helper and com.binance.dev
5. RULE-SET direct to DIRECT, RULE-SET proxy to GENERAL, RULE-SET telegramcidr to TELEGRAM with no-resolve, RULE-SET cncidr to DIRECT with no-resolve
6. MATCH to DEFAULT

## Domain lists in policies.yaml

- BINANCE with 15 suffixes for binance.com, binancefuture.com, bnbstatic.com, binance.vision, binance.info, binance.cloud, binance.me, binance.org, binancecnt.com, bntrace.com, bnappzh.co, bnbzh.ac, appsflayer.com, binance.click and mokexapp.tv, plus keyword saasexch
- POLYMARKET with polymarket.com
- FINANCE-PINNED with 16 suffixes for paypal.com, wise.com, bankofamerica.com, chase.com, irs.gov, schwab.com, fidelity.com, id.me, login.gov, intuit.com, paypalobjects.com, stripe.com, coinbase.com, ssa.gov, usps.com and polymarket.us
- REGION-HK with futunn.com
- X-US with x.com, twitter.com, t.co and twimg.com
- OPENAI-US with openai.com, chatgpt.com, oaistatic.com, oaiusercontent.com and sora.com
- CLAUDE-US with anthropic.com, claude.ai, claude.com and claudeusercontent.com
- META-US with 14 suffixes for meta.ai, facebook.com, facebook.net, fbcdn.net, fb.com, instagram.com, cdninstagram.com, threads.net, threads.com, messenger.com, whatsapp.com, whatsapp.net, meta.com and oculus.com
- GOOGLE with 7 suffixes for google.com, googleapis.com, googleapis.cn, gstatic.com, googleusercontent.com, gmail.com and googlemail.com, plus 4 exact domains for accounts.google.com, myaccount.google.com, mail.google.com and play.google.com
- DIRECT with 16 suffixes for qq.com, weixin.qq.com, wechat.com, dingtalk.com, aliyun.com, alipay.com, taobao.com, tmall.com, jd.com, meituan.com, bilibili.com, douyin.com, deepseek.com, qwen.ai, tongyi.com and doubao.com
- TELEGRAM with telegram.org, t.me and telegra.ph
- MEDIA with 8 suffixes for youtube.com, youtu.be, ytimg.com, googlevideo.com, netflix.com, nflxvideo.net, spotify.com and scdn.co
- DEV-DOWNLOAD with 8 suffixes for github.com, githubusercontent.com, githubassets.com, npmjs.org, pypi.org, pythonhosted.org, huggingface.co and hf.co
- MUSE-US has no domain entries. It is reachable only through the muse-us listener

## Top level fields

```yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
keep-alive-idle: 15
keep-alive-interval: 15
disable-keep-alive: false
tcp-concurrent: true
profile:
  store-selected: true
  store-fake-ip: true
```

## DNS block

```yaml
dns:
  enable: true
  listen: 127.0.0.1:1053
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter: ["*.lan", "*.local", "localhost", "+.pool.ntp.org"]
  default-nameserver: ["223.5.5.5", "119.29.29.29"]
  proxy-server-nameserver: ["https://dns.alidns.com/dns-query#DIRECT", "https://doh.pub/dns-query#DIRECT"]
  direct-nameserver: ["https://dns.alidns.com/dns-query#DIRECT", "https://doh.pub/dns-query#DIRECT"]
  nameserver: ["https://1.1.1.1/dns-query#GENERAL", "https://8.8.8.8/dns-query#GENERAL"]
  nameserver-policy: {"+.qq.com": ["https://dns.alidns.com/dns-query#DIRECT", "https://doh.pub/dns-query#DIRECT"]}
```

The nameserver-policy maps every DIRECT domain to the Chinese DoH pair. There is no respect-rules field and no dns-hijack field in the file.

## Listeners

- mixed-port 7890 as the system rule entry
- claude-us on 127.0.0.1:17894 to CLAUDE-US
- muse-us on 127.0.0.1:17895 to MUSE-US
- Android output strips listeners and sub-rules. ACCOUNTS_JSON would add ACCOUNT groups and account listeners, and it is not configured in production

## Generated outputs

- mihomo-macos.yaml with the full config, copied verbatim to output.yaml
- mihomo-linux.yaml with the same content
- mihomo-android.yaml without listeners and sub-rules
- shadowrocket.conf and shadowrocket-ios.conf with the same Shadowrocket export
- report.json with version 2, rule_revision, nodes, groups, rules, rule_mode remote-providers, external_providers, profile_sizes, export_degradation and verification

The verification block is fixed to structure passed, kernel pending, device not-run and egress_region not-verified until a real check replaces it.

## Shadowrocket exporter

- Supported node types are ssr, ss, vmess, vless, trojan, hysteria2, hy2, http, https and socks5. Only tcp and ws transports are supported and anything else fails the build
- Each landing node becomes a CHAIN relay line and group members are rewritten to the CHAIN name
- PROCESS-NAME rules are skipped and counted in the degradation report
- Every RULE-SET needs a native source in shadowrocket-rules.lock.json or the build fails
- Listeners are not exported. The file header says chain, DNS and UDP need iOS device verification. DNS servers are 1.1.1.1 and 8.8.8.8 and ipv6 is false

## Automation

- Branch workflow on push to test/routing-v2 ignoring profiles plus workflow_dispatch. Python 3.12, unittest discover, build, publish profiles back to the same branch with a skip ci message
- Main workflow build-v2 job on cron 17 every 6 hours UTC, which is 04:17, 10:17, 16:17 and 22:17 Beijing time, plus dispatch. It checks out test/routing-v2, runs the same pipeline and pushes profiles back. Concurrency group my-sub-routing-v2-test with cancel-in-progress false
- A manual run on main refreshes both the production line and the v2 line in one run

## Verification checklist

- Local suite passes with python -m unittest discover -s tests
- Report counts match the previous build and the landing node, the PRE group and the MATCH rule are present in the output
- Each business group selects its intended exit in a client. Only connections with a remote IP count on the connections page
- The generated file and the client both show the result before calling a change done
