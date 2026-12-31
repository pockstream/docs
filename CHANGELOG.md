# PockStream Release Notes

All notable player-facing updates across official PockStream releases are documented here.
- **Official Website & Latest Installer**: [https://pockstream.com/#downloads](https://pockstream.com/#downloads)

---

## v1.2.4 · Build 83 (2026-12-31)
**Concurrent Dual-Window Desktop Streaming, Native PS5 DualSense Compatibility & 5G Anti-Artifact Shield**
- Added persistent desktop lobby and concurrent multi-console dual-window streaming so console cards and settings stay accessible while streaming up to two different consoles side by side.
- Strengthened native PS5 DualSense game compatibility and upgraded mobile 5G connectivity with two-stage progressive NAT traversal and a 200ms reversible weak-network anti-artifact shield.
- Added multi-layer browser PSN login fallback and refined multi-PSN account card pairing with smart same-Wi-Fi LAN acceleration and one-tap 8-digit PIN switch.

---

## v1.2.3 · Build 82 (2026-12-31)
**Built-In Windows D3D11VA HEVC/HDR10, SmoothFlow Lite & One-Tap PS5 Pairing**
- Added built-in Windows D3D11VA H.265/HEVC (8-bit SDR & 10-bit HDR10) hardware decoding without external Store codec extensions, plus R30 / SmoothFlow Lite adaptive frame-budget pacing and 4K dark-scene denoising.
- Added one-tap same-account PS5 pairing without an 8-digit PIN and a 35s cloud session cooldown bar, boosting cross-carrier & 5G packet-loss resilience and automatic long-session token refresh on room release.
- Upgraded Windows silent in-place self-updates, single-instance window activation, and redesigned friend referral share cards.

---

## v1.2.2 · Build 80 (2026-12-29)
**Dense Optical-Flow 120FPS, Capture-Card-Free MP4 Recording & Visual KBM Mapping**
- Upgraded dense optical-flow frame generation and dual-tier super-resolution (with NVIDIA RTX VSR/Optical Flow, Apple MetalFX, and live split-screen comparison) for smoother 4K 120FPS streaming.
- Added standalone borderless desktop streaming window, zero-reencode MP4 recording & 30s instant replay, visual keyboard-and-mouse mapping, and distraction-free F8 mouse lock.
- Added 60-minute friend referral rewards, improved PSN/Xbox token refresh stability, automatic home LAN switch for paired PS5 consoles, and Xbox 1440p/anti-idle reliability.

---

## v1.2.1 · Build 79 (2026-12-26)
**Instant Home-Wi-Fi PS5 LAN Direct Play, Seamless Remote Handoff & Smoother Rest Mode Wake**
- Restored ultra-fast default home-Wi-Fi LAN direct play for paired PS5 consoles with seamless automatic switching to remote play when away from home.
- Improved PS5 Rest Mode cross-network wake transitions for faster, more reliable remote startup.
- Refined remote connection waiting prompts across all 12 supported languages for clearer live status feedback.

---

## v1.2.0 · Build 78 (2026-12-26)
**Pure Native Xbox Engine, PS5 Smart LAN & High-Bitrate Unlock, and Edge-Clean 120FPS Upscaling**
- Launched a pure native Xbox streaming engine that cuts input latency and boosts 5G packet-loss recovery.
- Added PS5 smart home-LAN preference with higher bitrate unlock and smoother exit/reconnect transitions.
- Upgraded up to 120 FPS super-resolution and SmoothMotion across platforms to eliminate motion-edge artifacts on large screens.
- Refined per-console Network Health Check, active VPN direct-connect compatibility, and controller stability.

---

## v1.1.8 · Build 56 (2026-12-22)
**Per-Console Network Health Check, Xbox 1080p/2K Tiers & Live VPN Warning**
- Added per-console Network Health Check and plain-language connection diagnostics for PS5 & Xbox.
- Unlocked Xbox 1080p HD & 1440p (BETA) quality tiers plus 1P controller guidance.
- Added live VPN/proxy detour warning during connection and upgraded in-app update prompt cards.
- Improved long-session Xbox token persistence, PS5 standby-on-exit consistency, and overall stability.

---

## v1.1.7 · Build 55 (2026-12-22)
**Stronger 5G Remote Connectivity, 2K Super Resolution + Keep-Awake & Faster Xbox Reconnect**
- Stronger 5G Remote Connectivity & Jitter Resilience: Upgraded PS5 multi-egress NAT hole-punching, verified endpoint prioritization, and out-of-order control packet reordering for higher cellular remote-play success rates.
- 2K Super Resolution, High-Refresh Display & Screen-Awake Protection: Added up to 2K (2560x1440) GPU super-resolution output for PS5 with automatic same-resolution high-refresh display matching, plus automatic screen-awake protection across all platforms during active streaming.
- Faster Xbox Reconnect, Per-Console Quality & Controller Compatibility: Added smart Xbox auth caching for faster launches, per-console 720p / 1080p / 2K quality persistence, touch-only A/B button swap, and improved analog trigger & right-stick support across Bluetooth and third-party controllers.

---

## v1.1.6 · Build 54 (2026-12-21)
**Faster 5G Remote Play, Dual-Wi-Fi Anti-Artifact, Xbox Dual-Stack Recovery & Foldable Layout**
- Faster & More Reliable 5G Remote Play: Significantly reduced PS5 cellular connection time, improved dynamic and symmetric NAT hole-punching hit rates, and added smart post-exit reconnect protection, concurrent switch safety, and automatic busy-host retry.
- Dual-Wi-Fi Anti-Artifact & Low-Latency Wireless: Added LAN packet-reorder anti-artifact protection with rapid keyframe recovery across all quality presets, smart hardware HEVC auto-selection, and OS-level low-latency Wi-Fi hardware lock.
- Xbox Dual-Stack Recovery & Adapter Precision: Added automatic pre-stream IPv6 recovery and canonical address matching for Xbox remote sessions, while eliminating false VPN detection on dual-SIM and system cellular tunnels.
- Foldable & Split-Posture Experience Upgrade: Optimized layout for foldable displays and tabletop half-fold compact viewports with full-width 16:9 upper video above the hinge and zero-overlap PS5/Xbox virtual controls.

---

## v1.1.5 · Build 45 (2026-12-19)
**Multi-Xbox Isolated Sign-In, Native IPv6 Direct Streaming & Multi-Router LAN Discovery**
- Multi-Xbox & Multi-Account Upgrade: Adding an Xbox console now goes straight to fresh sign-in with an isolated in-app login window to prevent browser account mix-ups, displaying dedicated Home cards for every signed-in Xbox account.
- Direct IPv6 Remote Play & Multi-Router Home LAN: Enabled dual-stack native IPv6 direct Xbox streaming on Windows and Apple devices, restored cross-subnet PS5 pairing & wake across multi-router home networks, and isolated virtual VPN/proxy adapters from hijacking direct routes.
- Streaming & Cellular Stability Polish: Improved pure-5G connection reliability, automatic LAN rescan after permission grant, and smoother Apple video frame pacing under network jitter.

---

## v1.1.4 · Build 44 (2026-12-19)
**Xbox 1080p/2K & 30 Mbps, PS5 100 Mbps LAN + Live Covers & Gen-2 120FPS SmoothMotion**
- Xbox HD & 2K Streaming Upgrade: Added 1080p and 2K (1440p BETA) resolutions with customizable bitrate up to 30 Mbps, plus seamless multi-Microsoft-account switching.
- PS5 100 Mbps LAN Bitrate & Live Game Covers: Unlocked up to 100 Mbps LAN bitrate for PS5, live Now-Playing & Recently-Played HD game cover art on Home console cards, and second-generation anti-artifact 60->120 SmoothMotion on Windows.
- Controller & Remote Polish: Auto-hides touch controls when a physical controller connects (restoring on unplug), cleaner Xbox audio across platforms, and smoother 5G remote connectivity.

---

## v1.1.3 · Build 36 (2026-12-18)
**Smart Dual-Mode Frame Generation (30->60 & 60->120) & Stronger 5G Remote Connectivity**
- Smart Dual-Mode SmoothMotion on Windows (30->60 BETA & 60->120): Automatically boosts 30fps console titles to smooth 60fps (including on 60Hz monitors for PS5) and 60fps titles up to 120fps on high-refresh displays, with live HUD mode badges and automatic low-VRAM fallback.

---

## v1.1.2 · Build 30 (2026-12-16)
**More Reliable PS5 Remote Startup & Smoother Pro Checkout Flow**
- Improved PS5 remote connection stability across strict NAT and cross-region networks for more reliable remote startup.
- Improved Pro plan checkout responsiveness and smoother store purchase flow.

---

## v1.1.1 · Build 29 (2026-12-16)
**Major PS5 Remote Upgrade & Native Windows DualSense / DS4 Support**
- Major PS5 remote streaming upgrade: fixed remote audio, accelerated visual recovery on packet loss, and refined initial latency display.
- Smarter network resilience protects healthy streams from transient network changes, speeds up cancel/reconnect, and adds clear connection guidance.
- Improved remote PS5 button reliability plus native plug-and-play Windows support for DualSense & DualShock 4 controllers (wired & Bluetooth, full PS5/Xbox mapping including PS/Guide, View/Menu, Touchpad, and rumble).
- Polished sub-24h Pro hourly countdown, reliable Windows update installer retry, and steadier PSN nickname loading.

---

## v1.1.0 · Build 28 (2026-12-15)
**UI Polish, Stronger Remote Connectivity & Smoother Windows Playback**
- **Refined Cross-Platform UI & Desktop Polish**: Unified translucent HUD overlay cards across Windows and mobile, crisp rounded Windows icon, and clearer remote console status.
- **Stronger Remote Play Connectivity**: Improved PS5 remote handshake reliability across strict office networks and 5G cellular connections.
- **Smoother Windows Presentation**: Upgraded frame handoff synchronization on Windows to eliminate occasional frame flicker during intensive play or recording.
- **Clearer Activation & Updates**: Instant in-dialog activation status feedback, streamlined Pro view, and in-app update dialogs with full release notes.

---

## v1.0.0 · Build 25 (2026-12-14)
**Official Windows One-Click Installer Launch**
- Official Windows one-click installer launch with native hardware decoding and smooth in-app updates.
- Direct P2P streaming for both PS5 & Xbox with AMD FSR upscaling and up to 120FPS frame generation.
- Faster LAN discovery, higher remote streaming bitrate, and refreshed deep-space connection experience.
- Real-time translucent HUD overlay for live picture enhancement, aspect ratio, and touch controls.
- Full 12-language support with plug-and-play controller compatibility.
