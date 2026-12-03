<p align="center">
  <img src="assets/banner.svg" alt="Awesome Web & Network Traffic Analytics Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Curated-2026-blue.svg?style=flat-square" alt="Curated 2026"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta200?label=Follow" /></a>
</p>

# 📊 Awesome-Web-Network-Traffic-Analytics

## 🌐 Top Web & Network Traffic Analytics Ecosystem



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



## Sector Overview & Market Dynamics

The combined web analytics and observability market is valued at roughly **$11B–$13B** in 2026 (with web analytics at ~$8B–$9.2B and IT/cloud observability at ~$2.9B–$3.5B), growing rapidly alongside cloud-native and AI workloads. The sector is **moderately fragmented with oligopolistic leaders**: giants like Google Analytics, Datadog, and New Relic dominate enterprise share, while open-source standards (e.g., OpenTelemetry) and privacy-first or usage-based challengers (Plausible, PostHog) keep the long tail highly competitive.

## SaaS/Hosted Platforms

| Product | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Analytics](https://analytics.google.com/)** | Default free analytics platform integrated with Google Ads; closed-source and subject to privacy regulation scrutiny. | $0 (GA4); GA360 starts at ~$50,000/yr | Free forever (GA4): 20 custom dimensions/metrics, standard API quotas & data sampling on large reports | ~$402.8B annual revenue (Alphabet, 2025) |
| **[Cloudflare Analytics](https://www.cloudflare.com/)** | Built-in web analytics and GraphQL Analytics API for HTTP requests, firewall events, and load balancing metrics. | $0 (Free plan); Pro starts at $20/mo | Free forever: rolling 24-hr zone analytics, privacy-first Web Analytics, 100,000 Workers requests/day | ~$2.73B TTM revenue (~$105B–$119B market cap) |
| **[Datadog RUM](https://www.datadoghq.com/)** | Real User Monitoring correlating frontend performance with backend traces, logs, and infrastructure metrics. | $0.15 / 1,000 sessions/mo (RUM Measure); $3.00 / 1,000 sessions/mo (RUM Investigate) | 14-day free trial for RUM (no perpetual free tier for RUM; permanent free tier is Infrastructure Monitoring up to 5 hosts) | ~$56B–$66B market cap |
| **[New Relic](https://newrelic.com/)** | Full-stack observability with browser monitoring, APM, infrastructure, and logs. | $0.40/GB ingest above 100 GB; Standard starts at $10/mo for 1st extra full user (then ~$99/user) | Free forever: 100 GB/month data ingest, 1 Full Platform User, unlimited Basic Users, 500 synthetic checks/mo | ~$925M ARR ($6.5B buyout valuation) |
| **[Fastly Observability](https://www.fastly.com/)** | Real-time logging, metrics, and trace data from edge compute and CDN delivery (Origin & Domain Inspector). | $50/mo minimum spend (or pay-as-you-go above free tier) | 30-day free trial for Origin/Domain Inspector; $50 sandbox credit for new accounts | ~$719M TTM revenue (~$2.5B–$2.8B market cap) |
| **[Amplitude](https://amplitude.com/)** | Product analytics and experimentation platform with behavioral cohorting, path analysis, and data governance. | Plus tier scales from $0 above 2M events; Growth median ~$64,000/yr | Free forever: up to 2,000,000 events/month, 10,000 session replays/mo, unlimited seats | ~$396M–$431M ARR (~$2.1B–$2.5B market cap) |
| **[Mixpanel](https://mixpanel.com/)** | Product analytics focused on event tracking, funnels, retention, and user cohorts. | Growth starts at ~$20/mo (scales at ~$0.28 per 1,000 events above free tier) | Free forever: up to 1,000,000 events/month, 10,000 session replays/mo, unlimited seats | ~$210M est. ARR ($1.05B valuation) |
| **[PostHog](https://posthog.com/)** | MIT-licensed open-core product analytics combining web analytics, session recording, feature flags, and A/B testing. | $0 base (Pay-as-you-go from $0.00005/event above free tier); Boost add-on $250/mo | Free forever: 1,000,000 events/mo, 5,000 web session replays/mo, 1,000,000 feature flag requests/mo | ~$55M–$60M est. ARR ($1.4B valuation) |
| **[Plausible](https://plausible.io/)** | Lightweight, cookie-free web analytics with a simple dashboard and EU data residency (AGPLv3). | $9/mo (Starter: 10,000 monthly pageviews, 1 site) | 30-day free trial (no credit card required, full Business features; self-hosting Community Edition is free) | ~$3.1M est. ARR (Bootstrapped) |
| **[Fathom Analytics](https://usefathom.com/)** | Privacy-focused web analytics with a clean interface and no cookie banners required. | $15/mo (100,000 monthly pageviews, up to 50 sites) | 7-day free trial (credit card required, full features during trial) | ~$1.5M+ est. ARR (Bootstrapped) |



## 🛠️ Open-Source GitHub Projects

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Open-source observability and data visualization platform for querying, visualizing, and alerting on metrics, logs, and traces across infrastructure and web traffic.

- **[Sentry](https://github.com/getsentry/sentry)** [![GitHub Repo stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Developer-first error tracking, performance monitoring, and Real User Monitoring (RUM) platform with session replay and distributed tracing.

- **[PostHog](https://github.com/PostHog/posthog)** [![GitHub Repo stars](https://img.shields.io/github/stars/PostHog/posthog?style=social&color=white)](https://github.com/PostHog/posthog/stargazers)  
  MIT-licensed (open core) product analytics with web analytics, session replay, feature flags, and experiments. Free self-hosting is available; hosted cloud is the primary distribution model.

- **[Umami](https://github.com/umami-software/umami)** [![GitHub Repo stars](https://img.shields.io/github/stars/umami-software/umami?style=social&color=white)](https://github.com/umami-software/umami/stargazers)  
  MIT-licensed, privacy-first web and product analytics with a lightweight tracking script (~2KB gzipped). Docker + PostgreSQL deployment in 10–30 minutes; supports campaigns and UTM tracking.

- **[Plausible Analytics (Community Edition)](https://github.com/plausible/analytics)** [![GitHub Repo stars](https://img.shields.io/github/stars/plausible/analytics?style=social&color=white)](https://github.com/plausible/analytics/stargazers)  
  AGPLv3-licensed, cookie-free web analytics with a sub-1KB tracking script. Self-hostable with ClickHouse and PostgreSQL; the most mature open-source alternative to Google Analytics.

- **[Matomo](https://github.com/matomo-org/matomo)** [![GitHub Repo stars](https://img.shields.io/github/stars/matomo-org/matomo?style=social&color=white)](https://github.com/matomo-org/matomo/stargazers)  
  GPLv3-licensed, full-featured self-hosted analytics and the longest-standing open-source Google Analytics alternative. Supports advanced segments, campaign tracking, goal conversion, and GA migration.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub Repo stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  MIT-licensed (open core) observability platform powered by ClickHouse and OpenTelemetry, combining logs, metrics, traces, exceptions, and session replays.

- **[ntopng](https://github.com/ntop/ntopng)** [![GitHub Repo stars](https://img.shields.io/github/stars/ntop/ntopng?style=social&color=white)](https://github.com/ntop/ntopng/stargazers)  
  High-speed web-based network traffic probe and flow analyzer providing real-time visibility into network usage, protocols, and bandwidth consumers.

- **[GoatCounter](https://github.com/arp242/goatcounter)** [![GitHub Repo stars](https://img.shields.io/github/stars/arp242/goatcounter?style=social&color=white)](https://github.com/arp242/goatcounter/stargazers)  
  Lightweight, privacy-friendly web analytics written in Go with no cookies, minimal resource footprint, and simple self-hosting.

- **[Ackee](https://github.com/electerious/Ackee)** [![GitHub Repo stars](https://img.shields.io/github/stars/electerious/Ackee?style=social&color=white)](https://github.com/electerious/Ackee/stargazers)  
  Self-hosted, Node.js-based analytics tool for privacy-conscious sites, offering a clean GraphQL API and minimal dashboard.

- **[Shynet](https://github.com/milesmcc/shynet)** [![GitHub Repo stars](https://img.shields.io/github/stars/milesmcc/shynet?style=social&color=white)](https://github.com/milesmcc/shynet/stargazers)  
  Apache-2.0-licensed, privacy-friendly web analytics that works without cookies or JavaScript. Suitable for environments where JS tracking is restricted or undesirable.

- **[Traceway](https://github.com/tracewayapp/traceway)** [![GitHub Repo stars](https://img.shields.io/github/stars/tracewayapp/traceway?style=social&color=white)](https://github.com/tracewayapp/traceway/stargazers)  
  Fully MIT-licensed observability platform with no open-core feature gating. Combines logs, traces, metrics, RUM (Core Web Vitals), session replay, and on-call paging.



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



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Web-Network-Traffic-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Web-Network-Traffic-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Web-Network-Traffic-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Web-Network-Traffic-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! 🙏 If you found it helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team and community
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

**Made for web developers, product teams, SREs, and privacy-conscious organizations evaluating analytics and observability options.**  

Let's make traffic analytics more open, privacy-respecting, and self-hostable. 🚀
