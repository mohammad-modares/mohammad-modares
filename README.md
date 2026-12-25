# Mohammad Modares

JS/TS developer based in Budapest, Hungary. I build Telegram Mini Apps that real users pay for, and I write about crypto markets with sources you can check.

## What I build

- **MiniBazaar** — a Persian-language Telegram Mini App marketplace with real Telegram Stars and TON payments, a submission security layer (scam-pattern scanning, manual approval), developer self-service, and text reviews. Catalog: 151 approved apps, each with public trust checks — a green check is evidence, not a guarantee. Live: [minibazaar.app](https://minibazaar.app) · [@minibazaar_bot](https://t.me/minibazaar_bot/minibazaar)
- **Kalameh** — a daily word game on Telegram in 5 languages (Persian-first, with RTL support). Play: [@kalameh_game_bot](https://t.me/kalameh_game_bot/kalameh)
- **Admin Tools** — an 8-language group-management toolkit for Telegram: giveaways, polls/quizzes, event RSVP, anti-spam, and more, with a Stars-paid Pro tier. Try: [@grouptoolkitbot](https://t.me/grouptoolkitbot/admintools)
- **FiberTill** — a point-of-sale demo on the Fiber Network (CKB payment channels), built for the Fiber hackathon: [github.com/mohammad-modares/fiber-till](https://github.com/mohammad-modares/fiber-till)

Hackathon work includes ETHGlobal Agentic Markets, the Fiber (CKB) hackathon, and Codegeist (Atlassian Forge). Before JS/TS I shipped Android apps on Google Play; I also trade crypto (4 years) and forex (2 years), which is where my market writing comes from.

## Open source

I'm extracting the reusable parts of my Mini App work into small, tested packages:

- **[telegram-initdata](https://github.com/mohammad-modares/telegram-initdata)** — server-side validation of Telegram Mini App `initData`: HMAC-SHA256 signature check (timing-safe), `auth_date` freshness window, typed user extraction, Express middleware. Zero runtime dependencies.
- **[telegram-miniapp-trust-checker](https://github.com/mohammad-modares/telegram-miniapp-trust-checker)** — basic, explainable trust checks for Telegram Mini Apps as a CLI with JSON output: what was checked, what passed, and what still needs a human look.
- **Persian localization** — fa/fa-IR translation PRs to open-source projects (Dify, Umami, Joplin, Appwrite, Starlight), because Persian users deserve the same interface quality as everyone else.

Current focus: open-source Telegram Mini App tooling and Persian-language Web3 education (localization, explainers, and builder tutorials).

## Stack

`TypeScript` · `JavaScript` · `Node.js` · `React` · `Vite` · `Express` · `Telegram Mini Apps` · `TON` · `i18n / RTL` · `Android (past)`

## Elsewhere

- X: [@0xmadirax](https://x.com/0xmadirax) — crypto/macro analysis, mechanism over prediction
- Telegram: [@madirax](https://t.me/madirax)
- YouTube: [@believeinsth](https://www.youtube.com/@believeinsth) · [@godlovestruths](https://www.youtube.com/@godlovestruths) — daily Shorts
