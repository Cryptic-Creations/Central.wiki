
# 🔄 XP Event Hooks

This page explains the internal event hooks that trigger XP gains or achievements in the Cryptic Creations system.  
Hooks are used by all modules (bots, dashboard, backend) to detect activity and apply logic in real time or via batch.

---

## 🧠 What is a Hook?

An **XP event hook** is an internal trigger that responds to a user action.  

---

## ⏱ Trigger Modes

- 🔁 **Real-time:** Hooks fire instantly (e.g. message, reaction)
- 🕓 **Batch:** Aggregated weekly (e.g. viewer XP, average stats)
- 🎯 **Triggered:** Only when achievement logic is fulfilled

---

## 🧩 Custom Rules

Hooks can be combined or filtered by:

- **Cooldowns** (anti-spam)
- **Minimum message length or quality**
- **VIP or booster multiplier**
- **Streak detection**
- **Authenticated viewer sessions only**

---

## 📁 Related Pages

- [Crypt Achievements – Overview](./Crypt-Achievements)
- [Achievement Types](./Crypt-Achievements-Types)
- [Reward Logic](./Crypt-Achievements-Rewards)
- [XP System & Progression Logic](./XP-System-and-Progression-Logic)
