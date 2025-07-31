
# 🧭 Project Context

This page provides background information about the **Cryptic Creations** project, including its purpose, architecture, and operational boundaries.

---

## 🎯 Vision

Cryptic Creations is a private, modular project designed to enhance a single Discord community through custom bots, gamification, and cross-platform integration.

The project emphasizes:

- Engagement through achievements and XP
- Transparency via centralized documentation
- Security, privacy, and internal consistency
- Full control of all systems under one ecosystem

---

## 🧱 Technical Structure

The ecosystem is split across multiple internal repositories (all private):

| Module              | Description |
|---------------------|-------------|
| `Crypt Helper`      | Moderation, tickets, audits |
| `Crypt Achievements`| Achievement tracking, XP rewards |
| `Dashboard`         | Web interface for XP, roles, and insights |
| `Central`           | This repo – documentation & issue center |

All modules interact with a shared database and internal APIs.

---

## 🔐 Private Scope

- Runs exclusively on **one Discord server**
- All code is closed-source
- No third-party hosting or sharing
- OAuth2 integrations (Twitch, Kick, YouTube) are account-bound
- Privacy and security are top priorities

---

## 📦 Key Features

- XP system for activity, Twitch viewership, donations, and more
- Unlockable roles and visual achievements
- Weekly XP distribution engine
- Central audit tracking (mod actions, XP events)
- Custom giveaways, events, and integration logic

---

## 📁 Documentation Goals

This wiki acts as the **single source of truth** for the project:

- Internal knowledge for maintainers and contributors
- Reference for systems, roles, and logic
- Central roadmap and changelog
- Linked directly from dashboard and bot help commands (planned)

---

## 🛠 Maintained by [Zangreot](https://github.com/Zangreot)

Repository: [Cryptic-Creations/Central](https://github.com/Cryptic-Creations/Central)
