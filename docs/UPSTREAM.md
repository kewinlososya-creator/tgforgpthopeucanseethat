# Telegram Web K upstream

- Repository: https://github.com/morethanwords/tweb
- Pinned commit: `d738cc3564703c9073ecb2dbba82802530e76e35`
- Submodule path: `vendor/telegram-web-k`
- Upstream package identifies itself as `tweb`, uses Vite, TypeScript, SolidJS, and SCSS, and declares `GPL-3.0-only` in its package metadata.
- Relevant areas inspected:
  - `src/components/sidebarLeft/` — left navigation and dialog-list surface
  - `src/components/chat/` — chat view, bubbles, and composer
  - `src/lib/appColumns.ts` — mobile column navigation order (chat list, chat, profile)
  - `src/scss/` — global layout and visual system

## Integration rule

Do not try to boot the complete upstream client as if it were a standalone game UI. Web K is a full Telegram client with MTProto workers, account/session management, storage, media, and server-backed managers. The game needs a different data layer.

Instead:
1. Keep the upstream source pinned and inspect the actual component behavior/styles before each port.
2. Adapt only the interface pieces needed by the game, retaining required GPL notices for covered code.
3. Replace MTProto/account dependencies with game-owned interfaces for NPC chats, messages, profiles, gifts, and market state.
4. Keep game services isolated from presentation so future multiplayer persistence can replace local simulation without rebuilding the UI.

This repository currently contains the upstream submodule reference and this integration plan only. No upstream files have been copied or modified yet.
