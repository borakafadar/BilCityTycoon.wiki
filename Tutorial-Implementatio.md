# 🎓 Tutorial System – BilCity Tycoon

## Overview

The `Tutorial` class introduces new players to the core mechanics of **BilCity Tycoon** using an interactive in-game overlay. It guides users through key actions—such as building structures, managing budgets, and monitoring student satisfaction—via pop-up dialogs and visual highlights on the game map and UI.

Each tutorial step features:
- A unique avatar (representing group members)
- Contextual guidance messages
- Grid/UI highlights for interactive elements

---

## 🎮 Tutorial Steps

| Step | Constant             | Description                                 |
|------|----------------------|---------------------------------------------|
| 0    | `WELCOME`            | Introduction to the game and tutorial       |
| 1    | `BUILD_RECTORATE`    | Instructs player to place the Rectorate     |
| 2    | `BUILD_FACULTY`      | Guides faculty construction                 |
| 3    | `HANDLE_BUDGET`      | Explains budget mechanics and income flow   |
| 4    | `CHECK_SATISFACTION` | Emphasizes importance of student happiness  |
| 5    | `END_TUTORIAL`       | Ends tutorial and resumes standard gameplay |

---

## 🧱 Structure

```java
public class Tutorial
