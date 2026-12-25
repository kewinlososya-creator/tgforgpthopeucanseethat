# Telegram Life

A single-player social-life simulator built around a modern Telegram Web K-inspired interface.

## Current direction

- **Interface first:** modern Telegram Web K, not the 2013-era visual style.
- **Game layer:** fictional chats, simulated users, gifts/collectibles, an off-chain NFT-style market, and an influencer progression system.
- **One player:** NPCs and market activity are simulated locally; no real-money trading or real blockchain transactions.
- **Responsive:** desktop multi-column layout and a mobile-first single-column navigation flow.

## Upstream source

The exact upstream Telegram Web K repository is pinned as a Git submodule at `vendor/telegram-web-k`. See [docs/UPSTREAM.md](docs/UPSTREAM.md) before working with it.

Clone with the upstream source included:

```bash
git clone --recurse-submodules https://github.com/kewinlososya-creator/tgforgpthopeucanseethat.git
```

The upstream source is licensed under GPL-3.0-only. This project must preserve its license and notices when adapting or distributing covered code.

## Status

This branch establishes the real upstream source reference and the integration boundary. It is **not yet a finished port or playable build**. The next implementation step is to adapt the Web K dialog-list, chat, message-bubble, and composer patterns into a deterministic game client, replacing Telegram network/account services with local simulation services.
