# Plainstack Studio website

A static, one-page website for Plainstack Studio. It is self-contained: one HTML file, one stylesheet, and one logo image. There is no build step, and the page loads no external fonts, scripts, or stylesheets.

Source for the Plainstack Studio website at https://plainstack-studio.github.io/.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The one-page site |
| `styles.css` | Styling, including responsive and print rules |
| `assets/plainstack-logo.png` | Studio logo, also used as the favicon |
| `.nojekyll` | Lets GitHub Pages serve the folder without Jekyll processing |
| `README.md` | This overview |

## Sections

1. **Holiday discount bar**: 25% off standard rates for engagements with written scope confirmed by January 1, 2027, 11:59 PM ET.
2. **Hero**: headline, subhead, and the "View Sample Audit" and "Book a Scope" buttons.
3. **Who we are**: studio positioning and three summary points.
4. **Services & pricing**: Repo Security & Secret/PII Hygiene Audit and CI / GitHub Actions & Bug-Fix Sprints, each with standard rates (effective Jan 2, 2027) and holiday discount prices.
5. **Sample audit**: link to the live sample report and the GitHub org.
6. **Payment**: direct 0% platform fee USDC or ETH settlement, pay on delivery, with the gas-fee and ETH conversion notes.
7. **Contact**: studio email (`plainstack.io@gmail.com`), X (`@Plainstack_io`), and the GitHub org.
8. **Footer**: copyright line and the four privacy and scope disclaimers (Privacy, Repository access, Point-in-time review, Authorization).

## Preview locally

From this folder:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`. You can also open `index.html` directly in a browser.

## Publish with GitHub Pages

1. Put the contents of this folder at the root of the Pages source.
2. Keep `.nojekyll` next to `index.html`.
3. Enable GitHub Pages for that source in the repository settings.
