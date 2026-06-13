# RIES — Inverse Equation Solver

A pure HTML/JavaScript implementation of [RIES](https://mrob.com/pub/ries/) (RILYBOT Inverse Equation Solver) by Robert P. Munafo.

**Feed it a number, it finds the equation.**

Enter any real number, and RIES searches for algebraic equations whose solution matches that number. For example, entering `3.14159265358979` might return `x = π` or `x² - π² = 0`.

## Features

- **Expression enumeration** — systematically generates mathematical expressions using postfix tree structures
- **Newton's method solver** — finds roots of `f(x) = g(x)` with 14 starting points for robust convergence
- **Exact match verification** — uses interval evaluation to confirm algebraic identities
- **Symbol exclusion** — disable π, e, φ, ln, exp, sin, cos, tan, cosπ, sinπ, x^n
- **5 search levels** — from quick (level 1) to exhaustive (level 5)
- **Share URLs** — search parameters encoded in URL for easy sharing
- **Preset constants** — one-click buttons for π, e, φ, √2, √3, γ, ln2, 1729

## Supported Operations

| Symbol | Meaning | Complexity |
|--------|---------|-----------|
| `+` `-` `*` `/` | Arithmetic | 3-5 |
| `^` | Exponentiation | 8 |
| `n√` | nth root | 8 |
| `√` | Square root | 8 |
| `ln` | Natural log | 10 |
| `log` | Log base 10 | 10 |
| `exp` | Exponential | 10 |
| `sin` `cos` `tan` | Trig (radians) | 10 |
| `sinπ` `cosπ` | Trig (×π) | 12 |
| `π` | Pi | 10 |
| `e` | Euler's number | 10 |
| `φ` | Golden ratio | 12 |

## Deploy to Cloudflare Pages

1. Create a new GitHub repository with just `index.html`
2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → Pages
3. Click **Create a project** → **Connect to Git**
4. Select your repository
5. Set **Build output directory** to `/` (or leave empty)
6. Click **Save and Deploy**

Your app will be live at `https://your-project.pages.dev`.

## Deploy to Vercel

1. Create a new GitHub repository with just `index.html`
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your repository
4. Vercel auto-detects static HTML — no configuration needed
5. Click **Deploy**

Your app will be live at `https://your-project.vercel.app`.

## Deploy locally

Just open `index.html` in any modern browser. No build step, no dependencies.

## Algorithm

Based on the original [RIES](https://mrob.com/pub/ries/) by Robert P. Munafo, with the approach described in [ries-rs](https://maxwellsantoro.com/projects/ries-rs/) by Maxwell Santoro:

1. **Expression generation** — Build expression trees using memoized enumeration by tree size
2. **Equation pairing** — Combine LHS expressions (containing x) with RHS expressions (constants only)
3. **Newton's method** — Solve `LHS(x) = RHS(x)` using numerical root-finding with multiple starting points
4. **Exact verification** — Confirm identities via interval evaluation
5. **Ranking** — Sort by exactness, then complexity, then error

## References

- [RIES — Munafo's original](https://mrob.com/pub/ries/)
- [ries-rs — Rust reimplementation](https://maxwellsantoro.com/projects/ries-rs/)
- [ries on crates.io](https://lib.rs/crates/ries)
