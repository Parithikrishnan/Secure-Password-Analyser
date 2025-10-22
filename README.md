# Secure Password Analyser 🔐

A small, hands‑on **CLI** tool I built in pure Python as part of my early learning projects.  
It generates passwords, analyzes their strength using pattern-detection heuristics, displays visual analyses of common passwords, and contains a controlled dictionary-based test mode (Selenium-driven) intended **only** for educational/demo use on local test pages or systems you own.

> ⚠️ **Important — Read Before Using:** This project includes a local dictionary-test *demo* and simple brute-force loops for illustration and learning. 

---

## What this tool does

- **Password generator** — builds random passwords (mixed letters, numbers, special characters).  
- **Pattern-based analyzer** — scores passwords on length, character variety, and simple pattern heuristics and reports human-friendly ratings (Very Weak → Very Strong).  
- **Pwned check (local)** — queries the `pwnedpasswords` API wrapper to check if a password appears in known leak databases and prints the leak count.  
- **Local dictionary demo (Selenium)** — automates attempts against a **local** HTML login form to demonstrate how common passwords can be discovered (for education only).  
- **Common-passwords analysis** — uses `pandas` + `matplotlib`/`seaborn` to visualize password length and strength distributions from a CSV of common passwords.

---

## High-level components

- `analysing(password)` — scores a password using simple weighted heuristics (length, uppercase, lowercase, digits, specials, spaces).  
- `console(password12)` — checks the password against the pwned-passwords service (via `pwnedpasswords` wrapper).  
- `generator()` — builds and prints a random password (length up to 16 in the included script).  
- `cracker()` — two demo modes:
  - numeric brute-force loop (illustrative only; extremely slow for realistic lengths),
  - dictionary-driven Selenium loop that targets a local HTML login file (`loginforcracking.html`) — **local-only demo**.  
- `analysisofpassword()` — loads a CSV of common passwords and renders histograms & bar charts showing length and strength distributions.

---

## Tech & dependencies

- Python 3.8+  
- Python packages:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `pwnedpasswords` (API wrapper)
  - `selenium`
- Firefox browser + [geckodriver] matching your Firefox version (required only for the Selenium demo).

Install dependencies (example):

```bash
pip install pandas numpy matplotlib seaborn pwnedpasswords selenium
