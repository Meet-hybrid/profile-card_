# Profile Card — Stage 1B Task

A testable, accessible, responsive Profile Card built with semantic HTML, modern CSS, and vanilla JavaScript.

## Live Preview
Open `index.html` directly in any browser — no build step required.

## Running Locally
```bash
# Just open the file
open index.html

# Or serve with any static server
npx serve .
python3 -m http.server 8080
```

## Features
- All required `data-testid` attributes present and stable
- Epoch time in milliseconds — updates every 1 second with `aria-live`
- Semantic HTML: `<article>`, `<figure>`, `<nav>`, `<section>`, `<header>`, `<time>`
- WCAG AA color contrast throughout
- Keyboard-navigable with visible focus styles
- Responsive at mobile / tablet / desktop breakpoints

## data-testid Reference
| Attribute | Element |
|---|---|
| `test-profile-card` | Root `<article>` |
| `test-user-name` | `<h2>` |
| `test-user-bio` | `<p>` |
| `test-user-time` | `<time>` — epoch ms, updates every 1s |
| `test-user-avatar` | `<img>` with meaningful alt text |
| `test-user-social-links` | `<nav>` wrapping all social links |
| `test-user-social-twitter` | Twitter `<a>` |
| `test-user-social-github` | GitHub `<a>` |
| `test-user-social-linkedin` | LinkedIn `<a>` |
| `test-user-hobbies` | `<ul>` of hobbies |
| `test-user-dislikes` | `<ul>` of dislikes |

## Design
Warm editorial palette — tobacco, forest green, slate — using Cormorant Garamond (display) + Karla (body). No frameworks, no dependencies beyond Google Fonts.
