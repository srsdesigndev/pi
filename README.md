# π — Exploring Pi Through Projects

> π is infinite. We're just getting started.

A collection of small, fun projects that explore the digits of Pi — through tools, games, and visualisations. No heavy math required. Just curiosity.

---

## What is this?

Pi (`π ≈ 3.14159…`) is one of the most fascinating numbers in mathematics. It never ends, never repeats, and shows up everywhere — from circles to quantum mechanics to the shape of rivers.

This repo is a playground for exploring Pi in ways that are **visual, interactive, and fun**. Each project is self-contained, runs in the browser, and uses real Pi digits computed from scratch.

---

## Projects

### 01 — π Explorer
A browser tool for generating and analysing Pi digits in real time.

- Stream any number of digits (10 → 2000+) using the Rabinowitz–Wagon spigot algorithm
- Digit frequency chart — see how often each digit (0–9) appears
- Pattern detection — consecutive runs, ascending/descending sequences, palindromes, alternating pairs
- Live stats — digit sum, average, odd/even split, longest run
- Generates hex colors, HSL colors, and seed values purely from π digits

**File:** `pi-explorer/pi-playground.html`

---

### 02 — π Crush
A Candy Crush-style game where every tile is a real digit of Pi.

- Streams 1000 digits of π live before the game starts — you watch the computation happen
- 10×10 grid filled with actual π digits, each with its own color
- Swap adjacent digits to match 3 or more in a row or column
- Chain reactions, gravity, combo multipliers, and 10 levels of progression
- Even the board shuffle is powered by π digits

**File:** `pi-crush/pi-crush.html`

---

## How the Math Works

Every project uses the **Rabinowitz–Wagon spigot algorithm** (1995) — a method that produces digits of π one at a time using only integer arithmetic.

No floating point. No lookup tables. No trig. Just pure math.

```
q=1, r=0, t=1, k=1, n=3, l=3
→ each iteration either emits a digit or refines the estimate
→ every digit produced is mathematically exact
```

The library powering this is [`pi-generic.js`](https://github.com/srsdesigndev/pi_loader) by [@srsdesigndev](https://github.com/srsdesigndev) — loaded via CDN, zero dependencies.

---

## Running Locally

Every project is a single `.html` file. No install, no build step.

```bash
git clone https://github.com/your-username/pi-projects
cd pi-projects
# open any .html file in your browser
open pi-crush/pi-crush.html
```

Or just open the file directly in any modern browser.

---

## Roadmap

Things I want to build next:

- [ ] π Clock — a clock where time is encoded in Pi digits
- [ ] π Art — generative art driven entirely by Pi's digit sequence
- [ ] π Music — map digits to musical notes and play Pi as a melody
- [ ] π Search — find your birthday, phone number, or any sequence inside Pi
- [ ] π Statistics — deep dive into normality testing across millions of digits

---

## Why?

> "Mathematics is not about numbers, equations, computations, or algorithms — it is about understanding."
> — William Paul Thurston

Pi is infinite, deterministic, and (probably) contains every possible sequence of digits somewhere inside it. That makes it an endlessly interesting canvas to build on.

This repo is my attempt to make that interesting to everyone — not just mathematicians.

---

## License

MIT — do whatever you like with it.

---

*Built with curiosity. Powered by π.*