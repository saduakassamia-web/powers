# Powers & Their Properties — Collaborative Team Lab

An interactive web application for secondary mathematics lessons on **Powers and Their Properties**, designed for collaborative group problem-solving and end-of-lesson student feedback.

## Features

- **Team Rooms & Collaboration:** Students join a class room code (default: `7A-POWERS`), pick a preset team (`Team Alpha`, `Team Beta`, `Team Gamma`, `Team Delta`) or create a custom team, and share progress and team chat.
- **12 Exponent Law Problems:** Covers all six core exponent properties:
  1. Product Rule ($a^m \cdot a^n = a^{m+n}$)
  2. Quotient Rule ($a^m \div a^n = a^{m-n}$)
  3. Power of a Power ($(a^m)^n = a^{mn}$)
  4. Power of a Product ($(ab)^n = a^n b^n$)
  5. Zero Exponent ($a^0 = 1$, $a \neq 0$)
  6. Negative Exponent ($a^{-n} = \frac{1}{a^n}$)
- **Hints & Formula Reference:** Built-in step-by-step hints and a quick exponent properties reference card.
- **Exit Reflection & Teacher Dashboard:** Students submit confidence ratings (1–5) and short reflections at the end of class. Teachers can inspect team stats, reflections, and export results to **CSV**.

## Project Structure

```text
.
├── index.html   # Main application markup and client-side logic
├── styles.css   # Layout, theme tokens, and responsive styles
└── README.md    # Project documentation
