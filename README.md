![Awesome Cloud Video Infrastructure Banner](assets/banner.svg)

# 🎬 Awesome Cloud Video Infrastructure

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Video-Infrastructure/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Video-Infrastructure?style=flat-square&color=yellow" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Video-Infrastructure/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of Cloud Video Infrastructure SaaS Platforms & Open-Source Video Streaming Projects**  
*Focused on Cloud Video Transcoding APIs, Adaptive Bitrate Streaming (HLS/MPEG-DASH), Low-Latency WebRTC SFUs, Live Streaming Servers & Self-Hosted Video CMS*  

**Last updated: December 2026**

This repository tracks notable **SaaS video platforms** and **open-source video infrastructure projects** for building scalable live and on-demand (VOD) video pipelines. These tools ingest, transcode, package, deliver, protect (Multi-DRM), and monetize video streams across global CDNs and self-hosted Kubernetes/edge clusters.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global cloud video infrastructure and streaming platform market is estimated at **$12B–$15B+** in annual revenue, driven by OTT media, interactive live commerce, edtech, and AI-powered video workflows. The sector is **moderately fragmented** rather than winner-take-all: hyperscale CDNs (Cloudflare), developer-first APIs (Mux, api.video), and enterprise OVPs (Vimeo, Brightcove, Kaltura) coexist with specialized self-hosted open-source stacks.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Stream](https://cloudflare.com)** | Serverless on-demand and live video streaming platform combining encoding, storage, a customizable player, and global Anycast CDN delivery. | $5/mo (per 1,000 min stored) + ~$1 per 1,000 min delivered | No standalone free plan; 100 min stored & 10,000 min delivered/mo included on Cloudflare Pro ($20/mo) or Business ($200/mo) plans | ~$120B–$138B market cap (~$2.7B+ TTM revenue) |
| **[Vimeo Enterprise](https://vimeo.com)** | All-in-one cloud video hosting, live event broadcasting, interactive video tools, and enterprise security/compliance suite. | $400/mo billed annually (Studio tier; Enterprise is custom-quoted above Studio) | Free forever plan limited to 3 GB managed/private storage (unlimited public videos); 7–14 day free trial on self-serve plans | $1.38B acquisition valuation (~$415M–$420M annual revenue) |
| **[Mux](https://mux.com)** | Developer-first video infrastructure API offering instant just-in-time encoding, live streaming, AI video workflows, and real-time QoE analytics (Mux Data). | $20/mo (Launch plan, includes $100 usage credits; $0.0024/min storage, ~$0.0008/min delivery) | Free forever plan: up to 10 on-demand video assets stored, 100,000 delivery minutes/mo, 100,000 Mux Robots units/mo (VOD only) | $1B valuation (~$45M+ est. annual revenue) |
| **[Brightcove](https://brightcove.com)** | Enterprise cloud video platform engineered for broadcasters, OTT media networks, server-side ad insertion (SSAI), and multi-DRM delivery. | ~$78,000/year average starting enterprise contract | No self-serve free tier or free trial; requires sales-led custom Proof-of-Concept (PoC) | ~$233M acquisition valuation (~$190M–$200M+ TTM revenue) |
| **[Kaltura Cloud](https://kaltura.com)** | Cloud video experience platform powering virtual events, enterprise video portals, and educational LMS media ecosystems. | $19/mo entry cloud config ($150/mo for Kaltura Webinars Business) | $1 limited trial account or 30-day trial with $100 credits (Webinars trial capped at 100 registrants, 1–2 sessions) | ~$175M–$180M enterprise value (~$185M+ LTM revenue) |
| **[Wistia](https://wistia.com)** | B2B video marketing and hosting platform featuring customizable brand players, lead-generation gates, heatmaps, and CRM analytics. | $79/mo (Business tier) | Free forever plan: 1 user, 25 GB storage, 200 GB bandwidth, 3,000 one-time AI credits, mandatory Wistia branding | ~$100M–$200M+ est. valuation (~$67M est. ARR) |
| **[Livepeer Studio](https://livepeer.studio)** | Decentralized video infrastructure network providing cost-efficient live transcoding and AI video processing APIs. | ~$0.0055/min transcoding + ~$0.0005/min delivery ($100/mo minimum for active production accounts) | Free forever sandbox: 1,000 free transcoding minutes/mo | ~$50M–$60M LPT market cap (~$500K–$700K+ annualized on-chain protocol fees) |
| **[Wowza Video](https://wowza.com)** | Integrated live and on-demand cloud streaming platform built for ultra-low-latency broadcasting, adaptive bitrate delivery, and enterprise workflows. | $99 entry cloud plan ($195/mo for Wowza Streaming Engine Basic) | 30-day free trial: capped at 5 hours of stream processing and 10 concurrent viewers | ~$25M–$35M est. annual revenue (private, Summit Partners-backed) |
| **[api.video](https://api.video)** | End-to-end video-as-a-service API for rapid video upload, adaptive bitrate encoding, live streaming, and developer SDK integration. | $0.004/min storage + $0.002/min delivery (pay-as-you-go; free encoding) | Free sandbox: videos capped at 30 seconds max duration, watermarked, and deleted after 24 hours | ~$25M–$30M est. valuation (~$3M–$5M est. ARR) |
| **[Bunny Stream](https://bunny.net)** | High-performance, cost-effective video delivery pipeline integrating automated transcoding, replicated edge storage, and global CDN distribution. | $1/mo minimum ($0.01/GB storage, $0.005–$0.01/GB delivery, free standard encoding) | 14-day free trial (no credit card required; no permanent free tier) | Private (~$6M Series A, 100,000+ customers; valuation undisclosed) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending) for self-hosted streaming servers, distributed video transcoding, WebRTC SFUs, and video CMS platforms:

- **[OBS Studio](https://github.com/obsproject/obs-studio)** [![GitHub_Stars](https://img.shields.io/github/stars/obsproject/obs-studio?style=social&color=white)](https://github.com/obsproject/obs-studio/stargazers)  
  Open-source live video production, scene compositing, and RTMP/SRT/WHIP broadcasting software.

- **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** [![GitHub_Stars](https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=social&color=white)](https://github.com/FFmpeg/FFmpeg/stargazers)  
  The foundational cross-platform multimedia framework for decoding, encoding, transcoding, muxing, filtering, and streaming virtually every video format.

- **[Whisper.cpp](https://github.com/ggml-org/whisper.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/whisper.cpp?style=social&color=white)](https://github.com/ggml-org/whisper.cpp/stargazers)  
  High-performance C/C++ port of OpenAI's Whisper for automated open-source speech-to-text captioning and WebVTT subtitle generation.

- **[Video.js](https://github.com/videojs/video.js)** [![GitHub_Stars](https://img.shields.io/github/stars/videojs/video.js?style=social&color=white)](https://github.com/videojs/video.js/stargazers)  
  Industry-standard open-source HTML5 web video player supporting HLS, DASH, and extensible plugin ecosystems.

- **[SRS (Simple Realtime Server)](https://github.com/ossrs/srs)** [![GitHub_Stars](https://img.shields.io/github/stars/ossrs/srs?style=social&color=white)](https://github.com/ossrs/srs/stargazers)  
  High-efficiency, single-binary real-time video server supporting RTMP, WebRTC, HLS, HTTP-FLV, SRT, and GB28181 for low-latency live streaming.

- **[LiveKit](https://github.com/livekit/livekit)** [![GitHub_Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers)  
  Open-source, end-to-end WebRTC SFU (Selective Forwarding Unit) stack engineered for real-time interactive video, live streaming, and multimodal AI agents.

- **[MediaMTX](https://github.com/bluenviron/mediamtx)** [![GitHub_Stars](https://img.shields.io/github/stars/bluenviron/mediamtx?style=social&color=white)](https://github.com/bluenviron/mediamtx/stargazers)  
  Zero-dependency, ready-to-use real-time media server and proxy capable of publishing, reading, proxying, recording, and converting RTSP, WebRTC, HLS, SRT, and RTMP streams.

- **[ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit)** [![GitHub_Stars](https://img.shields.io/github/stars/ZLMediaKit/ZLMediaKit?style=social&color=white)](https://github.com/ZLMediaKit/ZLMediaKit/stargazers)  
  High-performance operational C++11 media server framework supporting RTSP, RTMP, HLS, HTTP-FLV, WebSocket-FLV, and WebRTC.

- **[hls.js](https://github.com/video-dev/hls.js)** [![GitHub_Stars](https://img.shields.io/github/stars/video-dev/hls.js?style=social&color=white)](https://github.com/video-dev/hls.js/stargazers)  
  JavaScript Media Source Extensions (MSE) adaptive streaming engine for playing HLS streams in modern browsers.

- **[PeerTube](https://github.com/Chocobozzz/PeerTube)** [![GitHub_Stars](https://img.shields.io/github/stars/Chocobozzz/PeerTube?style=social&color=white)](https://github.com/Chocobozzz/PeerTube/stargazers)  
  Federated, ActivityPub-powered video hosting and streaming platform utilizing WebTorrent P2P delivery to reduce single-server bandwidth load.

- **[Nginx RTMP Module](https://github.com/arut/nginx-rtmp-module)** [![GitHub_Stars](https://img.shields.io/github/stars/arut/nginx-rtmp-module?style=social&color=white)](https://github.com/arut/nginx-rtmp-module/stargazers)  
  Battle-tested Nginx media streaming module supporting RTMP live ingestion, on-the-fly HLS/MPEG-DASH segmentation, and stream relaying.

- **[Owncast](https://github.com/owncast/owncast)** [![GitHub_Stars](https://img.shields.io/github/stars/owncast/owncast?style=social&color=white)](https://github.com/owncast/owncast/stargazers)  
  Self-hosted, single-binary live video streaming and chat server providing a decentralized, open-source alternative to Twitch and cloud live platforms.

- **[Janus WebRTC Server](https://github.com/meetecho/janus-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/meetecho/janus-gateway?style=social&color=white)](https://github.com/meetecho/janus-gateway/stargazers)  
  Modular, general-purpose open-source WebRTC server written in C for real-time media routing, streaming, and SIP/RTMP bridging.

- **[Shaka Player](https://github.com/shaka-project/shaka-player)** [![GitHub_Stars](https://img.shields.io/github/stars/shaka-project/shaka-player?style=social&color=white)](https://github.com/shaka-project/shaka-player/stargazers)  
  Google-backed open-source JavaScript library for adaptive media playback (DASH and HLS) with built-in EME DRM and offline storage support.

- **[Mediasoup](https://github.com/versatica/mediasoup)** [![GitHub_Stars](https://img.shields.io/github/stars/versatica/mediasoup?style=social&color=white)](https://github.com/versatica/mediasoup/stargazers)  
  Cutting-edge Node.js and C++ WebRTC SFU library designed for building high-scale, low-latency multi-party video applications.

- **[Restreamer (datarhei)](https://github.com/datarhei/restreamer)** [![GitHub_Stars](https://img.shields.io/github/stars/datarhei/restreamer?style=social&color=white)](https://github.com/datarhei/restreamer/stargazers)  
  Complete self-hosted live video streaming server with a web UI for ingesting IP cameras/OBS streams and restreaming simultaneously to multiple platforms.

- **[MediaCMS](https://github.com/mediacms-io/mediacms)** [![GitHub_Stars](https://img.shields.io/github/stars/mediacms-io/mediacms?style=social&color=white)](https://github.com/mediacms-io/mediacms/stargazers)  
  Modern, full-featured open-source video and media CMS built with Django and React featuring automated FFmpeg transcoding and adaptive HLS playback.

- **[Ant Media Server (Community Edition)](https://github.com/ant-media/Ant-Media-Server)** [![GitHub_Stars](https://img.shields.io/github/stars/ant-media/Ant-Media-Server?style=social&color=white)](https://github.com/ant-media/Ant-Media-Server/stargazers)  
  Scalable streaming engine supporting ultra-low-latency WebRTC, CMAF, HLS, and RTMP ingestion and playback.

- **[GStreamer](https://github.com/GStreamer/gstreamer)** [![GitHub_Stars](https://img.shields.io/github/stars/GStreamer/gstreamer?style=social&color=white)](https://github.com/GStreamer/gstreamer/stargazers)  
  Graph-based, hardware-accelerated cloud video processing and real-time media pipeline framework.

- **[GPAC](https://github.com/gpac/gpac)** [![GitHub_Stars](https://img.shields.io/github/stars/gpac/gpac?style=social&color=white)](https://github.com/gpac/gpac/stargazers)  
  Advanced multimedia packaging framework for low-latency CMAF chunked streaming and MP4Box manipulation.

- **[OvenMediaEngine](https://github.com/AirenSoft/OvenMediaEngine)** [![GitHub_Stars](https://img.shields.io/github/stars/AirenSoft/OvenMediaEngine?style=social&color=white)](https://github.com/AirenSoft/OvenMediaEngine/stargazers)  
  Open-source streaming server built for sub-second latency broadcasting via WebRTC, LL-HLS, and SRT.

- **[Jitsi Videobridge](https://github.com/jitsi/jitsi-videobridge)** [![GitHub_Stars](https://img.shields.io/github/stars/jitsi/jitsi-videobridge?style=social&color=white)](https://github.com/jitsi/jitsi-videobridge/stargazers)  
  WebRTC-compatible Selective Forwarding Unit (SFU) designed to run thousands of video streams from a single server.

- **[Shaka Packager](https://github.com/shaka-project/shaka-packager)** [![GitHub_Stars](https://img.shields.io/github/stars/shaka-project/shaka-packager?style=social&color=white)](https://github.com/shaka-project/shaka-packager/stargazers)  
  Google-backed open-source media packaging and encryption SDK for DASH and HLS supporting Widevine, PlayReady, and FairPlay DRM.

- **[Bento4](https://github.com/axiomatic-systems/Bento4)** [![GitHub_Stars](https://img.shields.io/github/stars/axiomatic-systems/Bento4?style=social&color=white)](https://github.com/axiomatic-systems/Bento4/stargazers)  
  Fast C++ class library and CLI toolset for MP4 parsing, CMAF/HLS/DASH packaging, and multi-DRM encryption.

- **[go-livepeer](https://github.com/livepeer/go-livepeer)** [![GitHub_Stars](https://img.shields.io/github/stars/livepeer/go-livepeer?style=social&color=white)](https://github.com/livepeer/go-livepeer/stargazers)  
  Official Go implementation of the decentralized Livepeer video transcoding and orchestration protocol.

- **[MistServer](https://github.com/DDVTECH/mistserver)** [![GitHub_Stars](https://img.shields.io/github/stars/DDVTECH/mistserver?style=social&color=white)](https://github.com/DDVTECH/mistserver/stargazers)  
  Full-featured, next-generation streaming media toolkit automatically converting live and VOD inputs across HLS, DASH, WebRTC, SRT, and RTSP.

**🧩 Frameworks for building custom systems**: Combine **MediaMTX** or **SRS**, **FFmpeg + Shaka Packager**, **MinIO / S3** for segment storage, and **Video.js / hls.js** for a complete, zero-lock-in cloud video platform.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Commercial video delivery at scale requires careful capacity planning for egress bandwidth, hardware GPU transcoding (NVENC/VAAPI), and CDN caching.
- Self-hosted open-source solutions must comply with applicable codec patent licensing, DRM rules, and copyright protections.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Video-Infrastructure&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Video-Infrastructure&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Video Infrastructure**! 🙏  
If you found this list helpful, please consider **starring ⭐**, **forking 🍴**, or **sharing 📢** this repository with fellow video engineers and builders.

☕ **Buy me a coffee / Sponsor my open-source work:** [GitHub Sponsors — ishandutta2007](https://github.com/sponsors/ishandutta2007)

---

**Made for video engineers, broadcasters, edtech builders, and cloud architects.**  
Let's make cloud video infrastructure more open, low-latency, and developer-friendly. 🚀
