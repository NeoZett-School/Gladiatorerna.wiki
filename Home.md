# 🏛️ Gladiatorerna  

> *Become a part of ancient rome.*

---

## ⚔️ About the Project  

**Gladiatorerna** is a **text-based gladiator game** written in **Python**, created as part of a **programming course project** — but also as a tribute to the ancient spirit of combat.  

Our mission:  

The game combines strategic combat, dynamic systems, and the timeless drama of gladiatorial battles — all within a simple text interface.

---

## 🧠 What Is This Game?  

You are a gladiator — a lone fighter standing in the dusty sands of an ancient arena.  
The crowds are silent, waiting. Every move, every command, determines your fate.  

Gladiatorerna is designed as a **text-console experience**, but with **deep systems** and **dynamic mechanics**.

### 🎯 Core Features  
- **Characters:** Play as different fighters, each with unique traits and fighting styles.  
- **Dynamic Combat:** Enemies evolve alongside your player level.  
- **Shops & Upgrades:** Buy and repair weapons, armor, and equipment.  
- **Rewards & Losses:** Earn points or lose a share of your winnings based on performance.  
- **Inventory & Blacksmith:** Manage your items and upgrade your gear strategically.  
- **Timing System:** Wait longer between turns to gain passive equipment regeneration.  

---

## 🏗️ Technical Overview  

| Feature | Description |
|----------|--------------|
| **Language** | Python 🐍 |
| **Type** | Text-based adventure / combat simulation |
| **Status** | Early Prototype *(v1.0 in development)* |
| **Focus** | In-game balancing, expanded enemy logic, and new content |
| **Platform** | Cross-platform (Windows, macOS, Linux) |

Follow the progress here:  
🔗 [GitHub Repository](https://github.com/neoostlundzetterberg-svg/Gladiatorerna)  
🔗 [Upcoming Updates Issue](https://github.com/neoostlundzetterberg-svg/Gladiatorerna/issues/1)

---

## 🎮 Gameplay Documentation  

### Section 1 — Saving  

**Saved data:**
- Settings  
- Player stats  
- Inventory items  

**Not saved:**
- Enemy and environment data (reset each session)  

---

### Section 2 — Player  

**Default Character:** Jim  

Each character offers a unique **specialization** that alters combat strategy.  

**Stats Overview:**  
- Max Health  
- Protection (from armor)  
- Experience (EXP)  
- Level Progression  

Stats increase through leveling, which occurs via earned experience in the arena.  
Max health is dynamically influenced by your current equipment and shielding.

---

### Section 3 — Enemy  

Enemies are **generated dynamically** and scale to your level.  

- Their strength and weapons match your progression.  
- Equipment and stats are partially randomized.  
- Enemy **names** determine their **combat dialogue**.  

Each encounter is unique, ensuring fresh challenges every battle.  

---

### Section 4 — Items  

Weapons and armor have **durability** — measured as *Health* and *Max Health*.  

- When an item’s health hits zero, it becomes unusable until repaired.  
- Armor contributes to total **protection**. When protection reaches zero, health damage begins.  
- Both players and enemies **regenerate health** based on internal stats.  

Upkeep and timing are essential — fight too fast, and your gear may break mid-battle.  

---

### Section 5 — Rewards  

Rewards scale with player level:  
- Higher levels yield **greater prizes** and **tougher enemies**.  
- Balance ensures no item is overpowered — victory depends on **skill and timing**.  

---

### Section 6 — Loss  

Loss results in forfeiting **a quarter** of your potential winnings.  
Even in defeat, experience and insight are your rewards.  

---

### Section 7 — Shop  

Two categories:
- **Weapons**  
- **Armor**  

Accumulate points from victories to purchase new gear and advance further in the arena.  

---

### Section 8 — Inventory  

Manage all owned equipment:  
- Equip or unequip weapons and armor.  
- Switch strategies between fights.  

Your inventory defines your fighting style.  

---

### Section 9 — Blacksmith  

Upgrade rather than replace your weapons.  

- Each upgrade increases durability or power.  
- Balancing between upgrading and purchasing new gear is a strategic choice.  
- Different weapons serve different tactics — experiment freely.  

---

### Section 10 — Inspection  

Inspect every aspect of your gladiator and items.  

- Full stat overview.  
- Item health and protection breakdown.  
- Easy comparison between equipped and stored gear.  

---

### Section 11 — Documentation & About  

Access all relevant project information here, including links to the GitHub page and this documentation.  
Perfect for understanding both **game logic** and **development philosophy**.  

---

### Section 12 — In-Game Fights  

**Fight Layout Overview:**
- **Top Bar:** Enemy name, level, and round.  
- **Combat Log:** Records each attack and outcome.  
- **Health Display:** Track player and enemy health and protection.  
- **Attack Menu:** Choose weapons, view health and stats.  

**Mechanics:**
- Leaving the arena removes the log but not the ongoing fight.  
- Repairs occur naturally over time depending on upgrades and item type.  
- Waiting before attacking slightly regenerates your equipment.  

This creates a balance between **speed** and **strategy**, forming the core of the Gladiatorerna experience.  

---

## 🧩 Development Philosophy  

Gladiatorerna isn’t just a student project — it’s a creative exploration of **code as combat**.  

We believe that:
> “Every algorithm can be a weapon. Every function can be a shield.”  

Our goal is to create a *living*, *interactive* text world where gameplay emerges from logic itself.  
The project is both a learning exercise and a tribute to game design’s simplest roots.  

---

## 💬 Feedback & Contribution  

This is a **learning project**, open to feedback and collaboration.  

If you’d like to contribute:  
1. Fork the repository  
2. Make your improvements  
3. Submit a pull request  

We welcome:
- Code suggestions  
- Bug reports  
- Balance discussions  
- Feature ideas  

---

## 🏺 Closing Words  

From the sands of ancient Rome to your terminal window — **the fight lives on**.  
Prepare your code, sharpen your logic, and enter the arena once more.  

---
