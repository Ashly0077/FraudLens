# FraudLens

> Rule-based phishing URL detection engine with weighted risk scoring and modular check architecture.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Security](https://img.shields.io/badge/domain-cybersecurity-red?style=flat)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

---

## Overview

Phishing attacks account for over 90% of data breaches, and the majority rely on deceptive URLs that bypass casual inspection. FraudLens is a lightweight, zero-dependency URL analysis tool that applies a battery of heuristic checks to score a URL's risk level — no external APIs, no ML model weights, no internet required.

Phase 1 uses pure rule-based static analysis. The architecture is deliberately modular: each check is an independent function, scores are additive, and adding a new detection rule requires writing exactly one function. This makes the codebase easy to audit, test, and extend toward ML-based classification in Phase 2.

---

## Features

- **9 independent detection checks** targeting real phishing patterns
- **Weighted scoring system** — each check contributes a calibrated risk weight
- **4-tier risk classification** — `SAFE`, `LOW`, `MEDIUM`, `HIGH`
- **Visual score bar** — at-a-glance severity indicator in terminal output
- **Scheme normalization** — handles bare domains, HTTP, and HTTPS inputs
- **Zero dependencies** — Python stdlib only (`re`, `urllib.parse`, `dataclasses`)

---

## Detection Checks

| Check | Pattern Detected | Weight |
|---|---|---|
| HTTPS enforcement | Missing encryption (`http://`) | 30 |
| IP-as-hostname | e.g. `http://192.168.1.1/login` | 40 |
| Excessive subdomains | More than 4 dots in hostname | 25 |
| Suspicious keywords | login, verify, bank, update, etc. | 20 |
| Numbers in domain | Typosquatting indicator | 15 |
| URL length | Over 75 characters | 10 |
| Special char patterns | Obfuscated query strings | 20 |
| Lookalike TLD | `.com-something.xyz` patterns | 35 |
| Double-slash redirect | `//redirect` in path | 20 |

**Risk thresholds:**

| Score | Level |
|---|---|
| 0 – 14 | ✓ SAFE |
| 15 – 39 | ⚠ LOW |
| 40 – 69 | ⚠ MEDIUM |
| 70+ | ✗ HIGH — Likely Phishing |

---

## Tech Stack

| Layer       | Technology                        |
|-------------|-----------------------------------|
| Language    | Python 3.10+                      |
| URL parsing | `urllib.parse`                    |
| Pattern matching | `re` (regex)                 |
| Data model  | `dataclasses`                     |

---

## Getting Started

```bash
git clone https://github.com/yourusername/fraudlens
cd fraudlens
python main.py
```

**Requirements:** Python 3.10+. No pip installs needed.

---

## Example Usage

```
  ╔══════════════════════════════╗
  ║   FraudLens — URL Scanner   ║
  ║   Phase 1: Rule-Based        ║
  ╚══════════════════════════════╝

  URL › http://secure-login.bank-verify.com/update?user=1
```

```
  URL     : http://secure-login.bank-verify.com/update?user=1
  Risk    : ✗ HIGH RISK — Likely Phishing
  Score   : 90/100  [██████████████████░░]

  Flags:
    • No HTTPS — connection is not encrypted
    • Suspicious keywords: login, verify, bank, update
    • Lookalike TLD pattern detected (e.g. .com-...)
    • Unusual character patterns in URL path/query
```

```
  URL › https://github.com
```

```
  URL     : https://github.com
  Risk    : ✓ SAFE
  Score   : 0/100  [░░░░░░░░░░░░░░░░░░░░]

  No suspicious patterns detected.
```

---

## Project Structure

```
fraudlens/
├── main.py      # Scanner engine, detection checks, CLI
└── README.md
```

---

## Engineering Highlights

**Modular check architecture**
Each detection rule is a standalone function with the signature `check_*(result, parsed)`. They don't call each other, share no state, and can be independently enabled, disabled, or weighted. Adding a new rule means writing one function and calling it in `scan()` — nothing else changes.

**Dataclass-based result model**
`ScanResult` uses Python's `@dataclass` to group the URL, score, risk level, and flag list into a single structured object. The `add_flag()` method encapsulates both appending the message and incrementing the score, so checks stay clean:

```python
result.add_flag("No HTTPS — connection is not encrypted", weight=30)
```

**Weighted scoring over binary flags**
Binary pass/fail detection produces too many false positives. A weighted additive score lets high-confidence signals (IP as hostname: 40pts) dominate, while individually weak signals (URL length: 10pts) only contribute meaningfully when combined with others.

**Scheme normalization**
`scan()` prepends `http://` to bare URLs before passing to `urlparse` — ensuring the parser correctly identifies hostname vs path regardless of whether the user includes a scheme. This prevents false positives from misclassified URL components.

**Lookalike TLD detection**
The regex `r"\.(com|net|org)-"` catches a specific and common phishing technique — registering domains like `paypal.com-secure-login.xyz` that appear legitimate at a glance. Most simple URL checkers miss this pattern.

---

## Roadmap

### Phase 2 — Flask Web Interface
- REST API endpoint: `POST /scan` → JSON response
- Simple web UI with risk badge and flag breakdown

### Phase 3 — ML Classification
- Train on [PhishTank](https://www.phishtank.com/) + [OpenPhish](https://openphish.com/) datasets
- Feature extraction from current rule set
- Logistic regression or Random Forest classifier
- Confidence score alongside rule-based score

### Phase 4 — Browser Extension _(Advanced)_
- Real-time URL scanning on page load
- Warning overlay for HIGH/MEDIUM risk pages
- Powered by Phase 2 Flask API

---

## References

- [OWASP Phishing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Phishing_Prevention_Cheat_Sheet.html)
- [PhishTank — Community Phishing Dataset](https://www.phishtank.com/)
- [Google Safe Browsing API](https://developers.google.com/safe-browsing)
