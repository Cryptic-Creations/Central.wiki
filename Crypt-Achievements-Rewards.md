
# 🎁 Reward Logic

This page describes how rewards are granted when achievements are unlocked within the **Crypt Achievements** system.  
Rewards can include XP, roles, badges, unlocks, or future in-bot bonuses.

---

## 🎯 Reward Types

### 🧠 XP Reward

Most achievements grant XP automatically upon unlocking.

| Type        | Description                       |
|-------------|-----------------------------------|
| `flat`      | Fixed XP amount (e.g. +100 XP)    |
| `scaled`    | Based on user level or rarity     |
| `event-based` | Adjusted by multiplier (e.g. x2 XP week) |

---

### 🛡 Role Reward

Selected achievements can grant permanent or temporary Discord roles.

| Use Case               | Example                        |
|------------------------|--------------------------------|
| Permanent unlock       | Level-based color role         |
| Event-exclusive badge  | “Halloween 2025 Winner” role   |
| Tier unlock            | Bronze/Silver/Gold tiers       |

Roles are assigned via bot with permission scopes.

---

### 🏅 Badge / Visual Trophy (Planned)

Each achievement has an icon and metadata (e.g. tier, unlock date)  
Displayed in user profiles and possible leaderboard upgrades in future versions.

---

### 🧾 Store Credits / Spendables (Optional)

Some achievements may grant:

- Cryptiee Points
- Giveaway Tickets
- Redeemable perks

These are logged separately and can be used in future expansions (e.g. community store).

---

## 📁 Related Pages

- [Crypt Achievements – Overview](./Crypt-Achievements)
- [Achievement Types](./Crypt-Achievements-Types)
- [XP Event Hooks](./Crypt-Achievements-Hooks)
