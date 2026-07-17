# CoyoteTV — Download

A Windows IPTV client with a phone/tablet companion.

## Install

1. Download the latest **`CoyoteTV-Setup-*.exe`** from
   **[Releases](https://github.com/knarrlyllc/coyotetv-download/releases/latest)**.
2. Run it — it's self-contained and installs the WebView2 runtime if it's missing.
3. On first launch, enter your IPTV provider (Xtream login, an M3U/playlist URL, or
   try the free demo channels).

Installing a newer version over an older one **keeps all your data** — recordings,
settings, and favorites carry over automatically.

## Watch on your phone

The app runs a small companion server on your home network; it shows a web address
(`http://<your-pc>:8590`) you open in a phone browser to watch live TV, movies and
shows, catch-up, and your recordings — set an access password on first visit. To use
it away from home, put your PC and phone on a [Tailscale](https://tailscale.com)
network and browse to the PC's Tailscale address instead. Full details are in the
app's built-in **User Guide**.

---

_This repository hosts installer downloads only. Builds are provided for evaluation._
