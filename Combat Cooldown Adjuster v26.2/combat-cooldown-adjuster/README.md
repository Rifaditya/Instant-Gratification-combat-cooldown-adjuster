<div align="center">
  <img src="src/main/resources/assets/cca/icon.png" width="128" alt="Combat Cooldown Adjuster Icon">
</div>

<p align="center">
    <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
    <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-blue?style=for-the-badge&logo=modrinth" alt="Modrinth: Dasik Library"></a>
    <img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java" alt="Java">
    <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
    <img src="https://img.shields.io/badge/Minecraft-26.1+-brightgreen?style=for-the-badge" alt="Minecraft 26.1+">
</p>

# ⚔️ Combat Cooldown Adjuster

**Active Version Policy:** I build **1 JAR for 1 Version**. I only update and maintain the latest active Minecraft version (e.g. when 26.3 is released, 26.2 is retired). No backports or legacy version maintenance. Please do not ask.

> **Stop waiting. Start fighting. High-gratification combat is here.**

**Combat Cooldown Adjuster** completely replaces the rigid, hard-coded vanilla combat timings with a flexible, tick-precise categorical system. Take control of your combat rhythm and remove the friction that slows you down.

Part of the **Instant Gratification Collection** — mods that respect the player's time.

---

## ✨ Features

### 🕰️ Categorical Tick Overrides
Adjust attack speeds per item category with millisecond precision. No more messy multipliers—set exact tick delays for:
- 🗡️ **Swords** (Default: 4 ticks)
- 🪓 **Axes** (Default: 8 ticks)
- ⛏️ **Pickaxes** (Default: 4 ticks)
- 🧹 **Shovels** (Default: 2 ticks)
- 🎋 **Hoes** (Default: 1 tick)
- 🔱 **Spears** (Native support for `c:spears` tag)
- 📦 **Generic** (Fallback for anything else)

### 🏎️ Swap Agility
Vanilla resets your attack cooldown every time you switch items. **Combat Cooldown Adjuster** lets you bypass this reset entirely. Switch between weapons in your hotbar and strike instantly.

### 🎞️ Combat Juice
Every high-charge hit now feels impactful. 
- **Visuals**: Extra `crit` and `enchanted_hit` particles on impact.
- **Audio**: Pitch-shifted strong attack sounds that scale with your weapon's charge.

---

## ⚙️ Configuration (Native Game Rules)

No config files needed. Everything is handled via the native **Edit Game Rules** screen.

```sql
/gamerule ig:sword_cooldown_ticks 3
/gamerule ig:prevent_item_swap_cooldown true
/gamerule ig:enable_combat_juice true
```

---

## 📖 Documentation
Detailed guides and references are located in the `Doc/` directory:
- **[Player Guide](Doc/Players/index.md)**
- **[Developer Guide](Doc/Develop/index.md)**
- **[Technical Index](Doc/doc_index.md)**

---

## ☕ Support
If you enjoy the **Instant Gratification** collection, consider fueling the next update!

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/dasikigaijin/tip)
[![SocioBuzz](https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge)](https://sociabuzz.com/dasikigaijin/tribe)
[![Saweria](https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge)](https://saweria.co/DasikIgaijinn)

---

## 📜 Credits
| Role | Author |
| :--- | :--- |
| **Architect** | **Dasik (Rifaditya)** |
| **Collection** | Instant Gratification |
| **License** | [DSRL v1.0](https://rifaditya.github.io/DSRL/license.html) |

---

<div align="center">

**Made with ❤️ for the Minecraft community**

*Part of the Instant Gratification Collection*

</div>

