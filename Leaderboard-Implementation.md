# 🏆 Leaderboard System – BilCity Tycoon

## Overview

The `Leaderboard` class manages a dynamic ranking system of 80 universities in **BilCity Tycoon** — including the player's university and 79 AI-generated competitors.

It enables players to track their progress in two critical areas:

- **Reputation Points**
- **Student Satisfaction Rate**

Each metric is displayed as a small clickable label on the HUD. Clicking opens a scrollable pop-up showing the full ranking list.

---

## 🎯 Core Features

- **Dynamic Sorting**
  - Sorts universities by **Reputation** or **Satisfaction**
  - Rankings are recomputed dynamically

- **HUD Integration**
  - Adds two rank labels (`#5`, `#12`, etc.) near the BilCoins display
  - Labels update in real-time based on player stats

- **Interactive Pop-Up Windows**
  - Displays full sorted list of universities in a scrollable `Window`
  - Shows: Rank, Name, Reputation, Satisfaction
  - Includes a close button

---

## 🏗️ Constructor

```java
Leaderboard(BilCityTycoonGame game, Player player)
