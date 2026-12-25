# Telegram Life — interface preview

Open `index.html` in a modern browser, or serve this folder as a static site.

## What works in this preview

- Responsive chat list and conversation view (desktop and mobile layouts).
- Search and chat folders.
- Sending messages in the local simulation; one NPC has a simple scripted reply.
- Profile/details panel.
- Separate character screen with level, XP, balance and follower stats.
- Collectible marketplace with an in-game TON-like balance.
- Local browser save for messages and balance.

## Important distinction

This is the first **playable interface slice** built for the game. It follows the Web K column/navigation model and adapts the dialog-list and composer behavior to a local game data model. It does not boot Telegram's full client or connect to Telegram/MTProto. The upstream source is pinned separately in `../vendor/telegram-web-k`; the next stage is to port selected upstream components/styles more directly where their dependencies can be cleanly separated.

All currencies and collectibles here are fictional game data. No wallet or blockchain is connected.
