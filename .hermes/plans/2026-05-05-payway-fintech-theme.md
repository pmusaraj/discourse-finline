# Payway fintech-inspired Discourse theme plan

## Reference URL

- Source: https://dribbble.com/shots/27350209-Saas-Fintech-Website-Design
- Inspected: Dribbble shot page and primary shot image from CDN.
- Visual target: “Payway – Global payments, reimagined” SaaS/fintech landing-page design.

## Visual extraction

- Palette: pale green/blue page background, white cards, deep fintech green primary action, mint highlight, soft blue/cream/lavender accents, dark green-black text.
- Typography: modern geometric sans; use Inter/system UI stack, tight headings, medium-weight labels.
- Radius: generous rounded cards (20–28px), pill buttons/tags/nav states, 10–14px inputs.
- Surfaces: white cards over a pale green background, subtle green-tinted borders, soft diffuse shadows.
- Buttons: compact pill CTAs; dark green primary, white/soft green secondary.
- Layout motifs: SaaS dashboard cards, pastel feature tiles, calm open spacing, minimal header, soft gradients.

## Discourse mapping

- Use `about.json` `color_schemes` for core palette:
  - primary `07130D`
  - secondary `FFFFFF`
  - tertiary `0B6B3A`
  - quaternary `14A15F`
  - header background `F5F8F6`
  - header primary `07130D`
  - highlight `DFF4E8`
- Use CSS custom properties in `common/common.scss` for Payway tokens and Discourse variable overrides:
  - `--font-family`, `--heading-font-family`
  - `--d-border-radius`, `--d-button-border-radius`, `--d-input-border-radius`, `--d-nav-pill-border-radius`
  - Payway tokens for surfaces, shadows, borders, pastels.
- Style only broad Discourse surfaces/components:
  - body/page background
  - header
  - nav pills
  - topic list
  - category boxes
  - topic posts
  - buttons
  - tags/badges
  - composer
  - menus/dropdowns/inputs
- Intentionally avoid custom JS, copied assets, exact landing-page hero, or brittle DOM restructuring.

## Theme scaffold

Path: `/Users/pmusaraj/Projects/discourse-payway-fintech-theme`

Files:

- `about.json`
- `common/common.scss`
- `README.md`

Optional later:

- `screenshots/light.webp`, `screenshots/dark.webp` after visual approval.
- `desktop/desktop.scss` / `mobile/mobile.scss` only if the common CSS needs device-specific fixes.

## Testing plan

1. Create the theme scaffold and CSS.
2. Copy/sync the local theme into `/Users/pmusaraj/Projects/discourse/tmp/theme-builds/payway-fintech-inspired` so the Docker container can import it at `/var/discourse/tmp/theme-builds/payway-fintech-inspired`.
3. Import/update the theme with a Rails runner in `discourse-docker-web-1`.
4. Set theme and its color scheme as default if import succeeds.
5. Open `https://disco2021.musaraj.com/latest` and inspect:
   - topic list
   - category page
   - a topic page if available
   - composer if possible
6. Verify no theme error banner and no relevant browser console errors.
7. Iterate CSS once if obvious visual issues appear.
