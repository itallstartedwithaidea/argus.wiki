# ARGUS Wiki

> 👁️ Algorithmic Authenticity Analysis Platform by [googleadsagent.ai](https://googleadsagent.ai)
> **VirusTotal for fake social media profiles — free, open source, Cloudflare-native**

---

## Quick Navigation

| Section | What's In It |
|---------|-------------|
| [Home](Home) | This page — overview and navigation |
| [Getting Started](Getting-Started) | Installation, setup, first deployment |
| [Architecture Overview](Architecture-Overview) | Full system design, data flow, component map |
| [Detection Engines](Detection-Engines) | How each engine works, models used, signal weights |
| [Scoring System](Detection-Engines#score-aggregation) | How trust scores are calculated, weights, thresholds |
| [Admin Dashboard](API-Reference#admin-endpoints) | Approval queue, disputes, watchlist |
| [Public Registry](Architecture-Overview) | How landing pages work, SEO, URL structure |
| [Browser Extension](Getting-Started#step-10--load-the-browser-extension) | Installation, platform support, badge behavior |
| [API Reference](API-Reference) | All endpoints, request/response schemas |
| [Dispute System](Dispute-System) | Opt-out flow, evidence tiers, resolution process |
| [Platform Connectors](Architecture-Overview#data-flow-community-submission) | Supported platforms, ingestion methods |
| [Legal Framework](Legal-Framework) | Defamation protection, framing, safe harbor |
| [Cloudflare Setup](Getting-Started#step-3--create-cloudflare-resources) | D1, R2, KV, Queues, Workers, Pages config |
| [Contributing](Contributing) | How to add engines, platforms, or features |
| [Roadmap](FAQ-and-Roadmap#now-v10-) | What's coming next |
| [FAQ](FAQ-and-Roadmap) | Common questions answered |

---

## What Is ARGUS?

ARGUS is a free, open-source platform that analyzes social media profiles, posts, images, audio, and text for authenticity signals and publishes scored results publicly — with full transparency, a human approval step, and a robust dispute/opt-out mechanism.

Think of it as **VirusTotal for fake content**: submit anything, get a unified trust score backed by multiple detection engines, with every signal explained in plain English.

### The Core Problem

The internet has no universal authenticity layer. Fake profiles, AI-generated images, cloned voices, synthetic comments, and coordinated bot networks operate freely across LinkedIn, Reddit, Instagram, and X — with no cross-platform detection, no consumer-accessible scoring, and no open-source solution that unifies all signals into a single verdict.

Enterprise tools exist (Verisoul, Reality Defender, ZeroFox) but they're expensive, closed-source, and inaccessible to regular people. Academic research is extensive but lives in papers, not products.

ARGUS closes that gap.

### The Key Insight

Facebook detects a copyrighted song in a video in milliseconds using audio fingerprinting — matching against a database of known patterns. ARGUS applies the same architecture to authenticity: instead of matching known songs, we match against known patterns of synthetic, fake, and coordinated inauthentic content.

---

## How It Works in 60 Seconds

1. **You see a suspicious LinkedIn recruiter.** Right-click → "Submit to ARGUS."
2. **ARGUS pulls the profile data** using platform-specific ingestion (via Agent-Reach).
3. **Four detection engines run in parallel** — image, text, behavioral, network graph.
4. **Scores are weighted and aggregated** into a single trust score (0–100, lower = more suspicious).
5. **The result goes to your admin queue.** You review. One click to approve or reject.
6. **If approved, a public landing page is published** at `argus.googleadsagent.ai/profiles/[slug]`.
7. **Google indexes it automatically.** Now anyone who googles that name sees the analysis.
8. **The profile owner can dispute** at any time. Evidence reviewed within 14 days.

---

## Naming

**ARGUS** — in Greek mythology, the all-seeing giant with 100 eyes. Tasked by Hera to watch and never sleep. Perfect fit for a platform that watches inauthentic behavior across the entire internet.

---

## Status

| Component | Status |
|-----------|--------|
| D1 Schema | ✅ Complete |
| Worker API | ✅ Complete |
| Detection Pipeline | ✅ Core complete, engines stubbed for production keys |
| Admin Dashboard | ✅ Complete |
| Public Profile Pages | ✅ Complete |
| Community Submission Form | ✅ Complete |
| Browser Extension | ✅ Complete |
| Dispute System | ✅ Complete |
| Evidence Vault (R2) | ✅ Complete |
| SEO / Google Indexing | ✅ Complete |
| Audio Engine | 🔄 In Progress |
| Video Engine | 🔄 In Progress |
| Network Graph (Neo4j-style queries via D1) | ✅ Basic complete |
| Watchlist & Monitoring | 🔄 Planned |
| Embed Widget | 🔄 Planned |
| Reporter Toolkit API | 🔄 Planned |
