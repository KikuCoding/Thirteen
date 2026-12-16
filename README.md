# 🃏 Tiến Lên Miền Nam (Thirteen)

A polished, single-file HTML/CSS/JavaScript implementation of **Tiến Lên Miền Nam** (Vietnamese Thirteen) featuring 3 smart AI opponents, authentic combination & bomb (*Chặt*) rules, a complete points economy, bespoke inline SVG assets, procedural Web Audio foley, and smooth 60fps animations.

---

## ✨ Features

- **Authentic Tiến Lên Miền Nam Rules**
  - Full 52-card hierarchy (`3♠` lowest → `2♥` highest; `♠ < ♣ < ♦ < ♥`).
  - Mandatory `3♠` opening lead in Round 1 (highlighted with a gold star badge).
  - Trick lockout on pass until all other players pass.
  - Supports **Singles**, **Pairs**, **Triples**, **Sequences** (3+ consecutive ranks, excluding `2`s), **Consecutive Pairs** (*Đôi thông*), and **Four of a Kind** (*Tứ quý*).
  - Full **Chặt (Bomb)** mechanics and escalating **Chặt Chồng** (over-chop) bonuses.
  - Automatic detection of **Tới Trắng** (instant win on deal: Four `2`s, 3–A Dragon Straight, 6 Pairs, or 5 Consecutive Pairs).

- **Complete Points & Scoring Economy**
  - **500 PTS** starting bankroll for all players; play to **1,500 PTS** or highest score after **5 rounds**.
  - **Mid-Round *Chặt* Transfers:**
    - Black `2`: **+40 PTS** | Red `2`: **+80 PTS**
    - Pair of `2`s: **+120 PTS** (both black) / **+160 PTS** (any red)
    - *Chặt Chồng* (over-chop): **+100 PTS** escalating bonus
  - **End-of-Round Settlement:** **5 PTS** per unplayed card (**2× *Cóng*** multiplier if a player played 0 cards).
  - ***Thối Heo / Thối Hàng* Penalties:** Unplayed Black `2` (`-30`), Red `2` (`-60`), 3 Consecutive Pairs (`-60`), Four of a Kind (`-80`), 4 Consecutive Pairs (`-100`).
  - ***Tới Trắng* Instant Sweep:** **+450 PTS** (`+150` from each opponent).

- **Grand Tabletop Visuals & Bespoke SVG Assets**
  - Carved walnut & brass outer rail framing a matte emerald linen-baize felt surface with a recessed lotus compass medallion.
  - Museum-grade linen-stock playing cards with double-ended royal court SVGs (`J`, `Q`, `K`), an ornate Ace of Spades, gold `HEO` crests on `2`s, and woven diamond card backs.
  - Illustrated SVG avatars for all 4 players (You, Minh, Linh, Tuấn) with dynamic expressions for active, winning, shocked, passed, and frozen states.
  - 3D SVG casino chips and a Champion Trophy modal.

- **60fps Animations & Procedural Audio**
  - Visual riffle shuffle, FLIP-based hand reflow when sorting or playing, curved Bézier flying casino chips, localized combo choreography (staggered straight cascade, ribbon sweep, felt impact ripple, center *Chặt* slash), odometer score counters, ambient dust motes, and victory confetti.
  - Layered Web Audio foley synthesizer for shuffling, dealing, combo slaps, blade-draw *Chặt* gong, and chip clinks (with mute toggle).
  - Game speed selector (`1x`, `1.5x`, `2x`).

---

## 🎮 Controls

| Action | Description |
| :--- | :--- |
| **Click / Drag Cards** | Select or deselect one or multiple cards in your hand. |
| **Play Hand** | Play your currently selected valid combination. |
| **Pass** | Pass your turn and lock out of the current trick. |
| **Hint** | Cycle through valid playable combinations in your hand. |
| **Clear** | Deselect all currently selected cards. |
| **Sort: Rank / Suit** | Toggle hand sorting between rank power and suit grouping. |
| **1x / 1.5x / 2x** | Adjust animation and AI turn speed. |
| **Sound Toggle** | Mute or unmute procedural Web Audio effects. |

---

## 🚀 Getting Started

No build step, server, or dependencies required—everything runs directly in your browser.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/tien-len-thirteen.git
   ```
2. Open `tien_len.html` in any modern web browser (Chrome, Firefox, Edge, Safari).

*(Note: Internet access is only used for Tailwind CSS CDN and Google Fonts `Cinzel` & `Inter`; all card graphics, avatars, chips, icons, and audio are generated inline.)*

---

## 📁 Project Structure

```text
.
├── tien_len.html   # Complete self-contained game (HTML, CSS, inline SVG assets, Web Audio, JS engine)
└── README.md       # Project documentation
```

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).
