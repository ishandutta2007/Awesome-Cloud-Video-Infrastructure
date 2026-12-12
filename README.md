# Awesome-Cloud-Video-Infrastructure

# Top Cloud Video Infrastructure Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud Video Transcoding, Adaptive Streaming (HLS/DASH), WebRTC Live Servers & Video CMS*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cloud Video Infrastructure**. These tools ingest, transcode, package, deliver, protect (DRM), and monetize live and on-demand video streams across global CDNs and self-hosted clusters.

**Examples** include Cloudflare Video Stream, Mux, Vimeo, Wistia, Brightcove, Bunny Stream, api.video, Livepeer, Wowza, and Kaltura (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted streaming servers, distributed video transcoding, low-latency WebRTC delivery, and federated video platforms — ideal for media engineers, edtech builders, broadcasters, and developers creating scalable video pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Stream](https://cloudflare.com)**  
  Serverless on-demand and live video streaming platform combining encoding, storage, a customizable player, and global Anycast CDN delivery.

- **[Mux](https://mux.com)**  
  Developer-first video infrastructure API offering instant just-in-time encoding, live streaming, AI video workflows, and real-time QoE analytics (Mux Data).

- **[Vimeo Enterprise](https://vimeo.com)**  
  All-in-one cloud video hosting, live event broadcasting, interactive video tools, and enterprise security/compliance suite.

- **[Wistia](https://wistia.com)**  
  B2B video marketing and hosting platform featuring customizable brand players, lead-generation gates, heatmaps, and CRM analytics.

- **[Brightcove](https://brightcove.com)**  
  Enterprise cloud video platform engineered for broadcasters, OTT media networks, server-side ad insertion (SSAI), and multi-DRM delivery.

- **[Bunny Stream](https://bunny.net)**  
  High-performance, cost-effective video delivery pipeline integrating automated transcoding, replicated edge storage, and global CDN distribution.

- **[api.video](https://api.video)**  
  End-to-end video-as-a-service API for rapid video upload, adaptive bitrate encoding, live streaming, and developer SDK integration.

- **[Livepeer Studio](https://livepeer.studio)**  
  Decentralized video infrastructure network providing cost-efficient live transcoding and AI video processing APIs.

- **[Wowza Video](https://wowza.com)**  
  Integrated live and on-demand cloud streaming platform built for ultra-low-latency broadcasting, adaptive bitrate delivery, and enterprise workflows.

- **[Kaltura Cloud](https://kaltura.com)**  
  Cloud video experience platform powering virtual events, enterprise video portals, and educational LMS media ecosystems.

## Open-Source GitHub Projects

- **[FFmpeg](https://github.com)**  
  The foundational cross-platform multimedia framework for decoding, encoding, transcoding, muxing, filtering, and streaming virtually every video format.

- **[SRS (Simple Realtime Server)](https://github.com)**  
  High-efficiency, single-binary real-time video server supporting RTMP, WebRTC, HLS, HTTP-FLV, SRT, and GB28181 for low-latency live streaming.

- **[MediaMTX](https://github.com)**  
  Zero-dependency, ready-to-use real-time media server and proxy capable of publishing, reading, proxying, recording, and converting RTSP, WebRTC, HLS, SRT, and RTMP streams.

- **[Owncast](https://github.com)**  
  Self-hosted, single-binary live video streaming and chat server providing a decentralized, open-source alternative to Twitch and cloud live platforms.

- **[PeerTube](https://github.com)**  
  Federated, ActivityPub-powered video hosting and streaming platform utilizing WebTorrent P2P delivery to reduce single-server bandwidth load.

- **[Ant Media Server (Community Edition)](https://github.com)**  
  Scalable streaming engine supporting ultra-low-latency WebRTC, CMAF, HLS, and RTMP ingestion and playback.

- **[LiveKit](https://github.com)**  
  Open-source, end-to-end WebRTC SFU (Selective Forwarding Unit) stack engineered for real-time interactive video, live streaming, and multimodal AI agents.

- **[Janus WebRTC Server](https://github.com)**  
  Modular, general-purpose open-source WebRTC server written in C for real-time media routing, streaming, and SIP/RTMP bridging.

- **[Mediasoup](https://github.com)**  
  Cutting-edge Node.js and C++ WebRTC SFU library designed for building high-scale, low-latency multi-party video applications.

- **[Nginx RTMP Module](https://github.com)**  
  Battle-tested Nginx media streaming module supporting RTMP live ingestion, on-the-fly HLS/MPEG-DASH segmentation, and stream relaying.

- **[MistServer](https://github.com)**  
  Full-featured, next-generation streaming media toolkit automatically converting live and VOD inputs across HLS, DASH, WebRTC, SRT, and RTSP.

- **[go-livepeer](https://github.com)**  
  Official Go implementation of the decentralized Livepeer video transcoding and orchestration protocol.

- **[Kaltura Platform (Community Edition)](https://github.com)**  
  Open-source enterprise online video platform (OVP) offering full media management, transcoding pipelines, analytics, and HTML5 players.

- **[MediaCMS](https://github.com)**  
  Modern, full-featured open-source video and media CMS built with Django and React featuring automated FFmpeg transcoding and adaptive HLS playback.

- **[Shaka Packager](https://github.com)**  
  Google-backed open-source media packaging and encryption SDK for DASH and HLS supporting Widevine, PlayReady, and FairPlay DRM.

- **[Bento4](https://github.com)**  
  Fast C++ class library and CLI toolset for MP4 parsing, CMAF/HLS/DASH packaging, and multi-DRM encryption.

- **[Video.js](https://github.com)** & **[hls.js](https://github.com)**  
  Industry-standard open-source HTML5 web video players and JavaScript Media Source Extensions (MSE) adaptive streaming engines.

- **[Restreamer (datarhei)](https://github.com)**  
  Complete self-hosted live video streaming server with a web UI for ingesting IP cameras/OBS streams and restreaming simultaneously to multiple platforms.

- **[Live-transcode / AWS-Emulator Slotstream](https://github.com)**  
  Lightweight open-source video streaming and slot-based media delivery implementation for modern cloud-native video workflows.

### Additional Strong Open-Source Options

- **[OBS Studio](https://github.com)** for open-source live video production, scene compositing, and RTMP/SRT/WHIP broadcasting.
- **[GStreamer](https://github.com)** for graph-based, hardware-accelerated cloud video processing and real-time media pipelines.
- **[GPAC](https://github.com)** for advanced multimedia packaging, low-latency CMAF chunked streaming, and MP4Box manipulation.
- **[Whisper.cpp](https://github.com)** for automated open-source speech-to-text captioning and WebVTT subtitle generation.
- Many community **S3 + FFmpeg + Kubernetes** job workers for serverless event-driven VOD transcoding pipelines.

**Frameworks for building custom systems**: Combine **MediaMTX** or **SRS**, **FFmpeg + Shaka Packager**, **MinIO / S3** for segment storage, and **Video.js / hls.js** for a complete, zero-lock-in cloud video platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Commercial video delivery at scale requires careful capacity planning for egress bandwidth, hardware GPU transcoding (NVENC/VAAPI), and CDN caching.
- Self-hosted open-source solutions must comply with applicable codec patent licensing, DRM rules, and copyright protections.

---

**Made for video engineers, broadcasters, edtech builders, and cloud architects.**  
Let's make cloud video infrastructure more open, low-latency, and developer-friendly.
