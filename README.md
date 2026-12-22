# Spin Love — Telegram Mini App

Spin Love is a mobile-first Uzbek party game that can be opened as a Telegram Mini App. The client includes a welcome screen, Telegram WebApp SDK integration, an animated bottle, local room/player controls, questions, and virtual gifts.

## Run locally

Open `index.html` in a browser, or serve this folder:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. The Telegram SDK is optional when opened outside Telegram; the game and start screen still work in a regular browser.

## Deploy and connect a bot

Telegram Mini Apps must be served from a publicly reachable **HTTPS** URL. One static-hosting option is GitHub Pages:

1. Push `index.html` and this README to a GitHub repository.
2. In the repository, open **Settings → Pages**, select the deployment branch and `/ (root)` folder, then save.
3. Wait for Pages to publish the site and copy its HTTPS URL (for example, `https://<user>.github.io/<repository>/`).
4. Open [@BotFather](https://t.me/BotFather), create a bot with `/newbot`, then register a Mini App with `/newapp`. Select the bot and set the published HTTPS URL as its Web App URL.
5. To expose it from the bot's menu, use `/setmenubutton` in BotFather and set the same HTTPS URL. Alternatively, configure the app as the bot's main Mini App in BotFather.
6. Open the bot in Telegram and launch the app from its Mini App button. Test the welcome screen, native Start button, Back button, haptics, and sharing on a phone as well as Telegram Desktop.

The site must remain reachable over HTTPS; `file://` and a developer's `localhost` URL cannot be used as the production Mini App URL.

## Current multiplayer and security scope

Rooms, joins, spins, gifts, and questions currently run **in the browser only**. They are a playable UI prototype, not synchronized across different Telegram users, and room codes are not stored or validated by a server. Real multiplayer requires a backend (for example, WebSocket-based room state and persistent storage).

The app reads Telegram's first name only to personalize the welcome screen. It does not authenticate users or use `initDataUnsafe` for authorization. Before adding account-bound features or trusting a Telegram user ID, send `Telegram.WebApp.initData` to your backend and validate its signature there using Telegram's documented server-side validation flow. Never put a bot token in this static frontend.
