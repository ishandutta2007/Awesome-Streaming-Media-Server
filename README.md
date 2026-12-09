# Awesome-Streaming-Media-Server

![Awesome Streaming Media Server Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Media-Server/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Streaming-Media-Server?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Media-Server/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Streaming-Media-Server?style=flat-square&logo=github&color=9cf" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Media-Server/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Streaming-Media-Server?style=flat-square&logo=github&color=red" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Media-Server/pulls"><img src="https://img.shields.io/github/issues-pr/ishandutta2007/Awesome-Streaming-Media-Server?style=flat-square&logo=github&color=green" alt="GitHub PRs" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Media-Server/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Streaming-Media-Server?style=flat-square&color=blue" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Media-Server/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Streaming-Media-Server?style=flat-square&logo=github&color=orange" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **global video streaming infrastructure market** is estimated at **$30–40B+ annually** (2024), growing at ~18% CAGR driven by live commerce, creator economy, enterprise video, and WebRTC adoption. The sector is **moderately concentrated** at the top (AWS, Mux, Cloudflare, Agora control ~40% of enterprise spend) but has a **long tail of specialized vendors** and a vibrant open-source ecosystem — no single "winner-take-all" due to protocol diversity (WebRTC vs HLS vs SRT), latency requirements (sub-second vs 5–30s), and deployment models (cloud, hybrid, on-prem).

---

## 📋 SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Valuation / Revenue |
|----------|-------------|------------------------|-------------------------|----------------------------|
| **AWS Elemental MediaLive** | Broadcast-grade live video processing with AWS MediaPackage integration for TV & multiscreen delivery | $0.15/min (HD AVC) / $0.30/min (4K HEVC) — pay-as-you-go | **12-month Free Tier**: 10 hrs/mo HD transcoding + 5 GB outbound/mo | 🏢 **Amazon** — ~$1.5T valuation, ~$500B+ revenue |
| **Oracle Cloud Infrastructure (OCI) Media Services** | Enterprise cloud media processing & streaming suite: live transcoding, packaging, CMS, CDN delivery | $0.015/min (HD) / $0.045/min (4K) — always free tier eligible | **Always Free**: 500 hrs/mo transcoding + 10 TB/mo egress | 🏢 **Oracle** — ~$350B valuation, ~$50B revenue |
| **Cloudflare Stream** | Serverless live & VOD platform unifying ingestion, encoding, storage, global edge CDN & player | $1/1000 min streamed + $5/1000 min stored/mo | **Free**: 10,000 min streamed + 1,000 min stored/mo forever | 🏢 **Cloudflare** — ~$30B valuation, ~$1.3B revenue |
| **Mux** | Developer-first video API: live streaming, on-demand encoding, adaptive streaming, real-time QoE analytics | $0.005/min live + $0.008/min encoded + $0.0015/min stored | **Free**: 500 min live + 500 min encoded + 100 GB stored/mo forever | 🦄 **Mux** — ~$1B+ valuation, ~$100M+ ARR |
| **Agora** | Real-time engagement (RTE) cloud: ultra-low-latency audio/video/interactive broadcasting SDKs over global SD-RTN | $0.99/1000 min (voice) / $3.99/1000 min (video) — volume discounts | **Free**: 10,000 min/mo forever (voice+video combined) | 🦄 **Agora** — ~$3B valuation, ~$150M revenue |
| **Vimeo Enterprise** | Cloud video hosting, live town-halls, interactive events, secure corporate media management | Custom — typically $500–$2,000+/mo for enterprise | **Free Trial**: 30 days, up to 5 live events, 500 GB bandwidth | 🏢 **Vimeo** — ~$1.5B valuation, ~$400M revenue |
| **Wowza Streaming Engine / Wowza Video** | Enterprise-grade media server software & cloud platform: RTMP, SRT, WebRTC, HLS, adaptive bitrate | **Engine**: $125/mo/instance (perpetual) / **Video**: $49/mo + usage | **Engine**: 30-day full trial / **Video**: 10 hrs streaming free trial | 🏢 **Wowza** — ~$500M valuation, ~$50M revenue |
| **Brightcove** | Enterprise video hosting, live events, monetization, analytics for broadcasters & media companies | Custom — typically $500–$5,000+/mo | **Free Trial**: 30 days, limited to 100 GB bandwidth, 5 users | 🏢 **Brightcove** — ~$500M valuation, ~$200M revenue |
| **Ant Media Server (Enterprise)** | Real-time streaming engine: sub-second WebRTC, CMAF, HLS, RTMP, SRT clustering for interactive apps | $99/mo/instance (cloud) / $2,999 perpetual (on-prem) | **Community Edition**: Free open-source / **Enterprise**: 30-day trial | 🏢 **Ant Media** — ~$200M valuation, ~$20M revenue |
| **Livepeer Studio** | Scalable live video streaming & transcoding API powered by decentralized GPU network | $0.035/min transcoded + $0.005/min streamed | **Free**: $10 credits/mo (~285 min transcoded) forever | 🦄 **Livepeer** — ~$1B valuation, ~$10M revenue |

> **Sorting**: By company valuation/revenue (descending) — reflecting market weight & enterprise trust.

---

## 🌟 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page.*

| Project | ⭐ GitHub_Stars | Description |
|---------|:-------:|-------------|
| **[OBS Studio](https://github.com/obsproject/obs-studio)** [![Stars](https://img.shields.io/github/stars/obsproject/obs-studio?style=social&color=white)](https://github.com/obsproject/obs-studio/stargazers) | 80,666 | Industry-standard software for live video recording, scene compositing, and RTMP/SRT/WHIP streaming to media servers |
| **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** [![Stars](https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=social&color=white)](https://github.com/FFmpeg/FFmpeg/stargazers) | 69,069 | Foundational multimedia framework for decoding, encoding, transcoding, muxing, filtering, and streaming virtually every audio/video format |
| **[Frigate NVR](https://github.com/bluenviron/frigate-nvr)** [![Stars](https://img.shields.io/github/stars/bluenviron/frigate-nvr?style=social&color=white)](https://github.com/bluenviron/frigate-nvr/stargazers) | 38,295 | Open-source RTSP/WebRTC network video recorder combining MediaMTX restreaming with real-time AI object detection |
| **[SRS (Simple Realtime Server)](https://github.com/ossrs/srs)** [![Stars](https://img.shields.io/github/stars/ossrs/srs?style=social&color=white)](https://github.com/ossrs/srs/stargazers) | 29,490 | High-efficiency real-time video server supporting RTMP, WebRTC, SRT, HLS, HTTP-FLV, and GB28181 for live broadcasting |
| **[LiveKit](https://github.com/livekit/livekit)** [![Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers) | 22,566 | Scalable, distributed WebRTC Selective Forwarding Unit (SFU) in Go for real-time audio, video, screen sharing, and multimodal AI agents |
| **[MediaMTX](https://github.com/bluenviron/mediamtx)** [![Stars](https://img.shields.io/github/stars/bluenviron/mediamtx?style=social&color=white)](https://github.com/bluenviron/mediamtx/stargazers) | 20,858 | Zero-dependency, high-performance media server & proxy supporting WebRTC, SRT, RTMP, RTSP, LL-HLS, and seamless protocol conversion |
| **[ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit)** [![Stars](https://img.shields.io/github/stars/ZLMediaKit/ZLMediaKit?style=social&color=white)](https://github.com/ZLMediaKit/ZLMediaKit/stargazers) | 17,794 | High-performance C++11 streaming media server framework supporting RTSP, RTMP, HLS, HTTP-FLV, WebSocket-FLV, WebRTC, SRT |
| **[Pion WebRTC](https://github.com/pion/webrtc)** [![Stars](https://img.shields.io/github/stars/pion/webrtc?style=social&color=white)](https://github.com/pion/webrtc/stargazers) | 16,945 | Pure-Go implementation of the WebRTC API widely used to build custom media servers, broadcast gateways, and IoT/robotics video |
| **[PeerTube](https://github.com/Chocobozzz/PeerTube)** [![Stars](https://img.shields.io/github/stars/Chocobozzz/PeerTube?style=social&color=white)](https://github.com/Chocobozzz/PeerTube/stargazers) | 15,468 | Decentralized, federated video hosting & live streaming platform powered by ActivityPub and WebTorrent P2P delivery |
| **[Go2RTC](https://github.com/AlexxIT/go2rtc)** [![Stars](https://img.shields.io/github/stars/AlexxIT/go2rtc?style=social&color=white)](https://github.com/AlexxIT/go2rtc/stargazers) | 14,842 | Ultra-lightweight zero-dependency camera & media streaming proxy bridging RTSP, WebRTC, HomeKit, and MSE |
| **[nginx-rtmp-module](https://github.com/arut/nginx-rtmp-module)** [![Stars](https://img.shields.io/github/stars/arut/nginx-rtmp-module?style=social&color=white)](https://github.com/arut/nginx-rtmp-module/stargazers) | 14,024 | Classic battle-tested module turning NGINX into high-throughput RTMP/HLS/MPEG-DASH live streaming, relaying, and recording server |
| **[Owncast](https://github.com/owncast/owncast)** [![Stars](https://img.shields.io/github/stars/owncast/owncast?style=social&color=white)](https://github.com/owncast/owncast/stargazers) | 11,737 | Self-hosted live video streaming & chat server (Twitch alternative) with built-in web player, RTMP ingest, Fediverse integration |
| **[Janus WebRTC Server](https://github.com/meetecho/janus-gateway)** [![Stars](https://img.shields.io/github/stars/meetecho/janus-gateway?style=social&color=white)](https://github.com/meetecho/janus-gateway/stargazers) | 9,216 | Modular, general-purpose WebRTC server in C supporting SFU video rooms, SIP gateways, RTSP streaming, and recording |
| **[mediasoup](https://github.com/versatica/mediasoup)** [![Stars](https://img.shields.io/github/stars/versatica/mediasoup?style=social&color=white)](https://github.com/versatica/mediasoup/stargazers) | 7,432 | Cutting-edge ultra-low-latency WebRTC SFU in C++ with Node.js/Rust APIs for custom multi-party video conferencing & live broadcast |
| **[Node-Media-Server](https://github.com/illuspas/Node-Media-Server)** [![Stars](https://img.shields.io/github/stars/illuspas/Node-Media-Server?style=social&color=white)](https://github.com/illuspas/Node-Media-Server/stargazers) | 6,244 | Lightweight Node.js implementation of RTMP, HTTP-FLV, and WebSocket-FLV media server with FFmpeg transcoding hooks |
| **[Restreamer (datarhei)](https://github.com/datarhei/restreamer)** [![Stars](https://img.shields.io/github/stars/datarhei/restreamer?style=social&color=white)](https://github.com/datarhei/restreamer/stargazers) | 5,259 | Self-hosted, Dockerized live video server with web UI to restream cameras and RTMP/SRT feeds simultaneously |
| **[Ant Media Server (Community Edition)](https://github.com/ant-media/Ant-Media-Server)** [![Stars](https://img.shields.io/github/stars/ant-media/Ant-Media-Server?style=social&color=white)](https://github.com/ant-media/Ant-Media-Server/stargazers) | 4,751 | Open-source real-time streaming engine supporting WebRTC, RTMP, HLS, MP4/WebM recording, and REST APIs |
| **[AzuraCast](https://github.com/AzuraCast/AzuraCast)** [![Stars](https://img.shields.io/github/stars/AzuraCast/AzuraCast?style=social&color=white)](https://github.com/AzuraCast/AzuraCast/stargazers) | 4,138 | Self-hosted all-in-one web radio management suite powered by Icecast and Liquidsoap for 24/7 audio streaming |
| **[Red5 Server](https://github.com/Red5/red5-server)** [![Stars](https://img.shields.io/github/stars/Red5/red5-server?style=social&color=white)](https://github.com/Red5/red5-server/stargazers) | 3,418 | Established Java media server supporting live audio/video streaming, recording, and shared-object real-time messaging |
| **[GStreamer](https://github.com/gstreamer/gstreamer)** [![Stars](https://img.shields.io/github/stars/gstreamer/gstreamer?style=social&color=white)](https://github.com/gstreamer/gstreamer/stargazers) | 3,386 | Pipeline-based multimedia framework for broadcast-grade live transcoding, SRT/WebRTC pipelines, hardware-accelerated workflows |
| **[OvenMediaEngine](https://github.com/AirenSoft/OvenMediaEngine)** [![Stars](https://img.shields.io/github/stars/AirenSoft/OvenMediaEngine?style=social&color=white)](https://github.com/AirenSoft/OvenMediaEngine/stargazers) | 3,315 | Open-source sub-second latency streaming server accepting RTMP, SRT, WebRTC inputs delivering WebRTC & LL-HLS at scale |
| **[Jitsi Videobridge (JVB)](https://github.com/jitsi/jitsi-videobridge)** [![Stars](https://img.shields.io/github/stars/jitsi/jitsi-videobridge?style=social&color=white)](https://github.com/jitsi/jitsi-videobridge/stargazers) | 3,116 | Enterprise-ready WebRTC SFU powering Jitsi Meet, routing multi-party video efficiently with Simulcast and SVC support |
| **[Shaka Packager](https://github.com/google/shaka-packager)** [![Stars](https://img.shields.io/github/stars/google/shaka-packager?style=social&color=white)](https://github.com/google/shaka-packager/stargazers) | 2,678 | Google's media packaging SDK for preparing live/VOD streams into adaptive HLS/DASH with Widevine/PlayReady DRM support |
| **[Castopod](https://github.com/Castopod/Castopod)** [![Stars](https://img.shields.io/github/stars/Castopod/Castopod?style=social&color=white)](https://github.com/Castopod/Castopod/stargazers) | 884 | Open-source, self-hosted podcast & audio streaming platform with ActivityPub federation and analytics |
| **[MistServer](https://github.com/DDFA/mistserver)** [![Stars](https://img.shields.io/github/stars/DDFA/mistserver?style=social&color=white)](https://github.com/DDFA/mistserver/stargazers) | ~1,000 | Full-featured next-generation streaming media toolkit handling OTT/live delivery across WebRTC, SRT, HLS, DASH, RTMP, RTSP |

> **Frameworks for building custom systems**: Combine **MediaMTX** or **SRS** (RTMP/SRT/RTSP ingestion & protocol bridging), **LiveKit** or **mediasoup** (sub-second WebRTC SFU delivery), **FFmpeg + Shaka Packager** (adaptive bitrate transcoding & HLS/DASH packaging), and **Owncast** or **PeerTube** (self-hosted player & viewer chat interface) for a complete open-source Streaming & Media Server stack. 🛠️

### 🔧 Additional Strong Open-Source Options

- **[Go2RTC](https://github.com/AlexxIT/go2rtc)** — Ultra-lightweight camera/media streaming proxy (RTSP, WebRTC, HomeKit, MSE)
- **[Restreamer](https://github.com/datarhei/restreamer)** — Dockerized live video server with web UI for multi-camera restreaming
- **[Frigate NVR](https://github.com/bluenviron/frigate-nvr)** — RTSP/WebRTC NVR with MediaMTX restreaming + real-time AI object detection
- **[Castopod](https://github.com/Castopod/Castopod)** — Self-hosted podcast & audio streaming with ActivityPub federation
- **[AzuraCast](https://github.com/AzuraCast/AzuraCast)** — All-in-one web radio suite (Icecast + Liquidsoap) for 24/7 audio

---

## 🤝 How to Contribute

1. **Fork** the repo 🍴
2. Add/edit entries in `README.md` (follow existing format) ✏️
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source 📝
4. Submit PR with a short explanation 🚀

⭐ **Star the repo if you find it useful!**

---

## 📜 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement. 📋
- Streaming and media server deployments must comply with copyright/DRM licensing, broadcast regulations, regional data privacy laws (GDPR), and content moderation policies. ⚖️

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Streaming-Media-Server&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Streaming-Media-Server&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Streaming-Media-Server&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Streaming-Media-Server&type=date&legend=top-left)

---

## ❤️ Support

Thank you for checking out **Awesome-Streaming-Media-Server**! 🙏

If this curated list helped you discover the right streaming infrastructure, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to build your own curated list
- 🔗 **Sharing** with fellow video engineers & architects
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list fresh, comprehensive, and useful for the streaming community! 🚀

---

*Last updated: December 2026* 📅
