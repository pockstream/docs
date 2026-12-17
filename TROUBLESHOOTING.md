# Connection & NAT Troubleshooting Guide

Over 90% of home broadband and 4G/5G cellular connections work out of the box with zero router configuration. Use this guide if you encounter high latency, black screens, or `Direct Connection Blocked / Strict NAT` errors.

- **Full Illustrated Web Guide**: [Fix Remote Play High Latency & Strict NAT (Xbox & PS5)](https://pockstream.com/guides/fix-remote-play-high-latency-strict-nat-xbox-ps5/)

---

## 1. Basic Console & Local Wi-Fi Checklist
1. **Console Power & Remote Play Toggle**: Ensure **Remote Play** is enabled in your PS5 or Xbox system settings, and keep the console in **Rest Mode / Sleep** (not completely powered off) so remote wake works.
2. **Router Isolation**: Disable **AP Isolation** or Guest Wi-Fi mode on your router. Wire your console via Ethernet whenever possible, and connect wireless client devices to 5GHz Wi-Fi.

## 2. Why Xbox and PS5 Behave Differently with Gaming VPNs / Boosters
- **Xbox Remote Play (Turn OFF Gaming Boosters / VPNs)**:
  - Xbox remote streaming natively supports **direct IPv6 peer-to-peer connections**.
  - Turn **OFF** any router VPN, gaming VPN, game booster (e.g., ExitLag, GearUP), or client TUN/proxy adapter on both ends. Direct local broadband / IPv6 typically runs at **10–30ms locked 60fps**, whereas routing video through a distant VPN/booster node often triggers 250–350ms latency spikes and bandwidth throttling.
- **PS5 Remote Play (IPv4-Only Protocol)**:
  - Sony's PS5 remote play protocol is **strictly IPv4-only** (no IPv6).
  - If your home broadband has a public IPv4 address (with UPnP enabled), direct connection without any VPN/booster delivers the lowest latency (~20ms).
  - **Special CGNAT Case**: If your home ISP uses carrier-grade NAT (CGNAT / double-NAT without public IPv4) AND your client is on strict symmetric cellular or corporate NAT, a raw IPv4 punch may be blocked. In that specific scenario, enabling a nearby low-latency gaming booster node on the PS5 can provide an open public IPv4 entry point so remote devices connect reliably.

## 3. Fixing Strict Office / Campus Firewalls (3-Step Ladder)
1. **Step 1**: Disable client VPNs, proxies, and TUN adapters, then test **5G mobile data** (which usually provides native IPv6 for Xbox).
2. **Step 2 (1-Minute Home Router Open NAT)**: Enable **UPnP**, **IPv6**, and **Open NAT / Full Cone NAT** on your home router, or assign your console a static LAN IP and place **only that console IP** in **DMZ**. *(Security note: Never place a PC or NAS IP in DMZ—only closed-system game consoles.)*
3. **Step 3**: Set your ISP modem/gateway to **Bridge Mode** so your main Wi-Fi router dials directly, or configure a custom nearby **TURN relay** inside PockStream's Xbox settings when a corporate network blocks all outbound UDP.

## 4. Picture, Frame Rate & Controller Tips
- **Black or Green Screen**: Switch **Decoder Compatibility Mode** in Settings and test with **120FPS SmoothMotion** temporarily turned off.
- **Competitive Ranked Play**: Switch to **Competitive Low-Latency Native Mode** for FPS, sports, or fighting games.
- **Diagnostic Ticket (`LOG-XXXXX`)**: Need deeper help? Go to `Settings → Advanced → Upload Diagnostic Logs` to generate a sanitized `LOG-XXXXX` code (all tokens, passwords, and private IPs are stripped automatically) and include it in your [GitHub Issue](https://github.com/pockstream/docs/issues/new/choose) or [Discord `#support`](https://pockstream.com/discord) post.
