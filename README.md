# Awesome-Web-Network-Traffic-Analytics

# Top Web & Network Traffic Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Web Analytics, Product Analytics & Network Observability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Web & Network Traffic Analytics**. These tools help teams understand visitor behavior, product usage, application performance, and network-level traffic patterns—from privacy-focused pageview counters to full-stack observability platforms that correlate logs, traces, and session replays.

**Examples** include Cloudflare Analytics, Plausible, Fathom Analytics, PostHog, Google Analytics, Mixpanel, Amplitude, Datadog RUM, New Relic, Fastly Observability, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is one of the strongest categories for open-source alternatives. Web analytics has a mature ecosystem of self-hostable, privacy-first tools (Plausible, Umami, Matomo), product analytics has PostHog as a genuine MIT-licensed competitor to Mixpanel and Amplitude, and observability has HyperDX and Traceway as open-source alternatives to Datadog and New Relic. The main trade-off is operational overhead: self-hosted analytics requires you to manage databases, scaling, and data retention.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Analytics](https://www.cloudflare.com/)**  
  Free web analytics available to all Cloudflare users, plus a GraphQL Analytics API for querying HTTP request data, firewall events, and load balancing metrics across Cloudflare's network . No open-source codebase and limited data export compared to Plausible .

- **[Plausible](https://plausible.io/)**  
  Lightweight, cookie-free web analytics with a simple dashboard and EU data residency (Finland). Starter at $9/month; the codebase is AGPLv3 and self-hostable as a Community Edition .

- **[Fathom Analytics](https://usefathom.com/)**  
  Privacy-focused web analytics with a clean interface and no cookie banners required. Closed-source and cloud-only; 7-day trial available, with paid plans for production use .

- **[PostHog](https://posthog.com/)**  
  Product analytics platform combining web analytics, session recording, feature flags, A/B testing, and a data warehouse. MIT-licensed open core with a generous free tier (1 million events/month); self-hosting is possible but unsupported .

- **[Google Analytics](https://analytics.google.com/)**  
  The default free analytics platform, deeply integrated with Google Ads and the broader Google ecosystem. Closed-source, complex interface, and subject to increasing privacy regulation scrutiny in many jurisdictions.

- **[Mixpanel](https://mixpanel.com/)**  
  Product analytics focused on event tracking, funnels, retention, and user cohorts. Strong for mobile and SaaS product teams; pricing scales with monthly tracked users.

- **[Amplitude](https://amplitude.com/)**  
  Product analytics and experimentation platform with behavioral cohorting, path analysis, and data governance features. Positioned for larger product organizations with dedicated analytics teams.

- **[Datadog RUM](https://www.datadoghq.com/)**  
  Real User Monitoring within Datadog's broader observability platform; correlates frontend performance with backend traces, logs, and infrastructure metrics. Pricing is usage-based and can escalate quickly at scale.

- **[New Relic](https://newrelic.com/)**  
  Full-stack observability with browser monitoring, APM, infrastructure, and logs. Usage-based pricing with a free tier; a frequent target for open-source alternatives like HyperDX and Traceway .

- **[Fastly Observability](https://www.fastly.com/)**  
  Observability integrated into Fastly's edge cloud platform; provides real-time logging, metrics, and trace data from edge compute and CDN delivery. Best suited for teams already on Fastly's network.

## Open-Source GitHub Projects

- **[Plausible Analytics (Community Edition)](https://github.com/plausible/analytics)**  
  AGPLv3-licensed, cookie-free web analytics with a sub-1KB tracking script. Self-hostable with ClickHouse and PostgreSQL; the hosted SaaS uses the same codebase. The most mature open-source alternative to Google Analytics for content and marketing sites .

- **[PostHog](https://github.com/PostHog/posthog)**  
  MIT-licensed (open core) product analytics with web analytics, session replay, feature flags, and experiments. Free self-hosting is available but unsupported; the hosted cloud is the primary distribution model .

- **[Umami](https://github.com/umami-software/umami)**  
  MIT-licensed, privacy-first web and product analytics with a lightweight tracking script (~2KB gzipped). Docker + PostgreSQL deployment in 10–30 minutes; supports campaigns, UTM tracking, and simple client-site analytics .

- **[Matomo](https://github.com/matomo-org/matomo)**  
  GPLv3-licensed, full-featured self-hosted analytics and the longest-standing open-source Google Analytics alternative. Supports advanced segments, campaign tracking, goal conversion, and GA migration. Heavier resource footprint than Umami or Plausible .

- **[HyperDX](https://github.com/hyperdxio/hyperdx)**  
  MIT-licensed (open core) observability platform positioned as an open-source Datadog/New Relic alternative. Correlates logs, metrics, traces, exceptions, and session replays in one interface, powered by ClickHouse. OpenTelemetry-native with Docker Compose deployment .

- **[Traceway](https://github.com/tracewayapp/traceway)**  
  Fully MIT-licensed observability platform with no open-core feature gating. Combines logs, traces, metrics, RUM (Core Web Vitals), session replay, and on-call paging. Self-hosts as a single container with DuckDB, or scales to ClickHouse + PostgreSQL. OpenTelemetry-native .

- **[Shynet](https://github.com/milesmcc/shynet)**  
  Apache-2.0-licensed, privacy-friendly web analytics that works without cookies or JavaScript. Suitable for environments where JS tracking is restricted or undesirable .

### Additional Strong Open-Source Options

- **Fathom Lite** — MIT-licensed, self-hosted version of Fathom's analytics; simpler than the commercial product but fully open .
- **Offen** — Apache-2.0-licensed, fair and lightweight web analytics with a focus on user data access and consent .
- **PoeticMetric** — AGPL-3.0-licensed, privacy-first and regulation-compliant web analytics .
- **Swetrix** — AGPL-3.0-licensed web analytics with a self-hostable Docker deployment .
- **NetHawk** — Lightweight terminal-based network traffic analyzer with real-time bandwidth monitoring, protocol breakdown, top source IPs, attack detection (SYN flood, UDP amplification), and JSON output; a zero-config, single-binary alternative to iftop and Wireshark for network-level visibility .
- **Netmoth** — Open-source traffic analysis and intrusion detection with eBPF/PF_RING packet capture, TCP stream reassembly, blocklist checks (IP, botnet, certificate, tracker), and a web interface .

**Frameworks for building custom systems**: For **web analytics**, **Plausible** or **Umami** cover the privacy-first pageview use case with minimal setup; choose **Matomo** if you need GA-level feature depth. For **product analytics**, **PostHog** is the only serious open-source option with session replay and feature flags. For **observability**, **Traceway** is the most permissively licensed full-stack option (MIT, no open-core gating), while **HyperDX** offers a more mature ClickHouse-backed alternative with a hosted cloud option. For **network-level** traffic analysis, **NetHawk** handles real-time CLI monitoring and attack detection, while **Netmoth** adds intrusion detection and a web UI. These tools operate at different layers—web analytics (pageviews/visitors), product analytics (events/funnels), observability (logs/traces/metrics), and network analytics (packets/bandwidth)—and are often complementary rather than substitutes.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Scope note**: This list spans multiple distinct analytics layers—web analytics (Plausible, Umami), product analytics (PostHog, Mixpanel), observability/RUM (Datadog, HyperDX, Traceway), and network traffic analysis (NetHawk, Netmoth). These are not direct substitutes for one another; evaluate which layer you actually need.
- Self-hosted analytics platforms require database management (ClickHouse, PostgreSQL, or DuckDB depending on the tool), backups, and scaling decisions. "Free" software still incurs infrastructure costs and operational time.
- Open-source licensing varies significantly: **Plausible** is AGPLv3 (network copyleft) , **PostHog** is MIT for the core but cloud features are separately licensed , **Traceway** is fully MIT with no open-core gating , and **HyperDX** is MIT open core with a hosted cloud that has additional features .
- Privacy claims should be verified against your jurisdiction's requirements; "cookieless" and "GDPR-compliant" are not standardized terms and implementations differ between tools.

---

**Made for web developers, product teams, SREs, and privacy-conscious organizations evaluating analytics and observability options.**  
Let's make traffic analytics more open, privacy-respecting, and self-hostable.
