# FIB Style Guide — Certificate Verification Page

Style reference extracted from two sources, for building the static page that opens when the certificate's QR code is scanned.

| Source | What it is | How values were obtained |
|---|---|---|
| **A. Certificate** | "وثيقة معتمدة لنقاط سحب الرواتب" (Authorized Document for Salary Withdrawal Points), A4 landscape, 3508 × 2480 px | Pixel sampling of the image. Colors are accurate to within a few units; fonts and sizes are visual estimates. |
| **B. fib.iq** | Live public website (WordPress, custom "FIB" theme), read 21 Dec 2026 | Computed styles and the theme's stylesheets. Values are exact. |

The two sources use **different greens**: the certificate is light and teal, the website is white with a very dark green. Section 7 recommends how to combine them.

---

## 1. Color

### 1.1 Certificate palette (Source A)

| Token | Hex | Used for |
|---|---|---|
| `--cert-teal` | `#10AE9F` | Ribbon banner, field labels, corner frame, diamond ornaments |
| `--cert-teal-logo` | `#18A599` | The "B" logo mark (slightly deeper than the banner teal) |
| `--cert-green-title` | `#0C6C58` | Bank name headline "المصرف العراقي الأول" |
| `--cert-mint` | `#DAEEEF` | Card / panel background |
| `--cert-paper` | `#FDFDFD` | Page background outside the card |
| `--cert-grey` | `#6D6E71` | "FIB" wordmark, QR code, signature rule, logo divider |
| `--cert-gold-light` | `#EEE475` | Seal highlight |
| `--cert-gold-mid` | `#D4B450` | Seal mid-tone |
| `--cert-gold-dark` | `#B4782C` | Seal shadow |
| white | `#FFFFFF` | Text on the ribbon |

Seal gradient (approximation): `linear-gradient(135deg, #EEE475 0%, #D4B450 35%, #B4782C 70%, #BE8C35 100%)`.

### 1.2 Website palette (Source B)

| Token | Hex | Used for |
|---|---|---|
| `--fib-green` | `#003630` | Primary buttons, footer, dark CTA sections, outline borders, links |
| `--fib-green-2` | `#134E4A` | Secondary dark green (hover / alt) |
| `--fib-green-soft` | `#4C8682` | Muted green accents |
| `--fib-ink` | `#121212` | All body and heading text |
| `--fib-white` | `#FFFFFF` | Page and header background |
| `--fib-grey-bg` | `#F2F4F7` | Notice bar, neutral cards |
| `--fib-mint` | `#DCFCE7` | Pastel card, success popup, icon circles |
| `--fib-mint-2` | `#F0FDF4` | Lightest mint tint |
| `--fib-lilac` | `#DFD8FF` | Pastel card |
| `--fib-sky` | `#DAF3FD` | Pastel card |
| `--fib-lemon` | `#FEF9C3` | Pastel card |
| `--fib-red` | `#FF0202` | Errors / required markers |
| `--fib-grey-text` | `#9E9E9E` | Placeholder / disabled text |
| `--fib-line` | `#DFE3E7` | Hairlines and dividers |

Shadow tint: `rgba(0, 54, 48, 0.12)` — shadows are green-tinted, not black.

---

## 2. Typography

### 2.1 Website (exact)

| Role | Family | Size / weight / line-height |
|---|---|---|
| Latin text | `"SF Pro Display", sans-serif` (self-hosted, weights 200–700) | — |
| Arabic & Kurdish text | `"AbarLow", sans-serif` (self-hosted, 400 / 600 / 700 / 800 / 900), applied under `[dir=rtl]` | — |
| Hero H1 | | 64px / 600 / 1.1 |
| Section H1 | | 56px / 600 / 1.1 |
| H2 | | 40px / 600 / 1.1 |
| H3 | | 32px / 600 / 1.15 |
| H4 / card title | | 24px / 600 / 1.45 |
| Lead paragraph | | 24px / 400 / 1.45 |
| Body | | 18px / 400 / 1.45 |
| Small body | | 14px / 400 / 1.35 |
| Button / link label | | 14px / 700 / 1.25 |
| Nav / bold label | | 16px / 700 / 1.25 |

- Letter-spacing is `normal` everywhere; no uppercase transforms.
- In RTL, body line-height opens up to **1.65** (1.55 on larger screens) to suit Arabic script.
- Headings are centered in hero blocks and start-aligned in cards.

### 2.2 Certificate (visual estimate)

- Arabic face is a rounded, low-contrast geometric sans, consistent with **AbarLow** from the website. This is an inference from appearance, not confirmed from the source file.
- "FIB" wordmark: heavy rounded Latin sans, grey `#6D6E71`.

| Element | Weight | Size relative to card width | Color |
|---|---|---|---|
| Bank name headline | Bold (700–800) | ~3.6% (≈ 48–56px on a 1300px layout) | `#0C6C58` |
| Ribbon title | Medium (500–600) | ~2.3% (≈ 28–32px) | white on `#10AE9F` |
| Field labels | Regular (400) | ~1.6% (≈ 18–20px) | `#10AE9F` |

### 2.3 Font licensing note

SF Pro Display is Apple's and AbarLow is a commercial face; both are served from FIB's own theme folder. Use them only if the page is covered by FIB's licenses. Fallback stack otherwise:

```css
font-family: "AbarLow", "IBM Plex Sans Arabic", "Noto Sans Arabic", system-ui, sans-serif; /* RTL */
font-family: "SF Pro Display", -apple-system, "Inter", "Segoe UI", sans-serif;            /* LTR */
```

---

## 3. Shape, spacing, elevation

### 3.1 Website (exact)

| Property | Value |
|---|---|
| Button radius | `30px` (full pill at 50px height) |
| Card radius | `30px` (large), `20px` (small / menus) |
| Modal radius | `40px` |
| Tag / chip radius | `50px`; circles `50%` |
| Button padding | `16px 40px`, height ≈ 50px |
| Outline border | `1.5px solid #003630` |
| Card padding | `24px`–`30px` |
| Container | `max-width: 1300px`, side padding `30px` (20px on mobile) |
| Header | Fixed, white, `56px` tall on mobile, `16px` vertical padding |
| Header shadow on scroll | `0 6px 20px rgba(0, 54, 48, 0.12)` |
| Modal shadow | `3px 4px 14px rgba(0, 0, 0, 0.1)` |
| Cards | **No shadow, no border** — flat pastel fills |
| Section rhythm | ~`90px` top padding on large sections |

### 3.2 Certificate (measured)

| Property | Value |
|---|---|
| Format | A4 landscape (aspect 1.414 : 1) |
| Card inset | ~4.8% left/right, ~7.7% top/bottom |
| Card radius | Small, ~1.5% of width (≈ 20–24px on web) |
| Corner frame | Teal line, ~0.2% of width (≈ 2–3px), chamfered 45° outer corners, open-ended brackets on all four corners |
| Ribbon | ~41% of card width, ~5% tall, V-notched (swallow-tail) ends |
| Signature rule | 1px grey `#6D6E71` with a centered diamond ornament |

---

## 4. Components

### 4.1 Buttons (website)

| Variant | Background | Text | Border |
|---|---|---|---|
| Primary (`btn-simple`) | `#003630` | white | none |
| Outline (`btn-outline`) | transparent | `#003630` | `1.5px solid #003630` |
| White (`btn-white`) | white | `#003630` | none — used on dark/pastel surfaces |
| Outline white | transparent | white | `1.5px solid #fff` — used on dark green |
| Text link | none | `#003630`, 14px/700 | none |

All: `border-radius: 30px; padding: 16px 40px; font: 700 14px/1.25;`
`transition: background-color .4s ease-out, color .4s ease-out, border-color .4s ease-out;`

### 4.2 Website building blocks

- **Header:** white, fixed, logo at start (62 × 24 px SVG on mobile), hamburger at end; language switcher EN / AR / KU.
- **Notice bar:** full-width `#F2F4F7` strip, centered 16px text with an info icon.
- **Pastel cards:** flat fill (mint, lilac, lemon, sky or grey), 30px radius, 24px title, 18px body.
- **Icon circle:** logo mark inside a `#DCFCE7` circle (seen in the cookie modal).
- **Dark CTA section / footer:** `#003630` background, white text, white or white-outline buttons.
- **Modal:** white, 40px radius, soft shadow, stacked full-width pill buttons.

### 4.3 Certificate motifs

- **Triple-diamond ornament:** one large diamond flanked by two small ones, teal; centered on each edge of the frame (horizontal on top/bottom, vertical on the sides) and reused in grey on the signature rule.
- **Bracket frame:** thin teal corner brackets with chamfered corners, sitting outside the mint card.
- **Ribbon banner:** solid teal with notched ends, white centered title.
- **Gold starburst seal:** ~32-point serrated circle, metallic gradient, embossed "B" mark, rotated about −20°.
- **Logo lockup:** teal "B" mark · thin grey vertical divider · grey "FIB" wordmark, centered at the top.
- **Field grid:** two RTL columns of label–value rows, labels in teal, generous row spacing (~1.8× label height).
- **Texture:** very faint dot/halftone grain over the mint card.

---

## 5. Certificate content model

Fields printed on the document — the verification page should display the same set.

| Arabic label | English | Column |
|---|---|---|
| اسم الوكيل | Agent name | Right |
| اسم المخوّل | Authorized person's name | Right |
| المحافظة | Governorate | Right |
| العنوان | Address | Right |
| رقم الوكيل | Agent number | Right |
| رقم الشهادة | Certificate number | Left |
| تاريخ الإصدار | Issue date | Left |
| تاريخ الانتهاء | Expiry date | Left |
| التوقيع والختم | Signature and seal | Left, bottom |

Headline: **المصرف العراقي الأول** (First Iraqi Bank). Ribbon: **وثيقة معتمدة لنقاط سحب الرواتب**.

---

## 6. Layout and behaviour

- **Direction:** the certificate is Arabic, so the page is `dir="rtl"` `lang="ar"`. Use logical CSS properties (`margin-inline`, `padding-inline`, `text-align: start`).
- **Breakpoints (website):** mobile-first, `min-width` at **576 / 768 / 1024 / 1200 px**, plus a `1921px` large-screen step.
- **Hover** effects are wrapped in `@media (hover: hover)`.
- **Motion:** color changes `0.4s ease-out`; small UI `0.2s ease`; reveal animations fade plus translate over `0.4–0.8s ease-out`.
- **QR scans arrive on phones:** design for ~360–430px width first — a single column, with the two certificate columns stacked.

---

## 7. Recommended blend for the verification page

1. **Page shell from the website:** white fixed header with the logo, `#003630` footer, 30px side padding, AbarLow type scale.
2. **Certificate as the hero card:** mint `#DAEEEF` panel, ~24px radius, bracket frame and diamond ornaments, teal ribbon title, labels in `#10AE9F`, values in `#121212`.
3. **Status first:** a pill at the top of the card — valid on `#DCFCE7` with `#003630` text; expired or not found on a light red tint with `#FF0202` text.
4. **Actions in website style:** pill buttons, primary `#003630`, outline for secondary.
5. **Contrast caution:** teal `#10AE9F` on mint `#DAEEEF` is roughly 2.3 : 1 — fine for decoration and large labels as on the print piece, but too low for small text. Use `#0C6C58` (≈ 5.4 : 1) or `#003630` for anything users must read at small sizes; keep white-on-teal for large ribbon text only.
6. **Gold only for the seal** — it appears nowhere on the website and should stay a single accent.

---

## 8. Ready-to-use tokens

```css
:root {
  /* Certificate */
  --cert-teal: #10AE9F;
  --cert-teal-logo: #18A599;
  --cert-green-title: #0C6C58;
  --cert-mint: #DAEEEF;
  --cert-paper: #FDFDFD;
  --cert-grey: #6D6E71;
  --cert-gold: linear-gradient(135deg, #EEE475 0%, #D4B450 35%, #B4782C 70%, #BE8C35 100%);

  /* Website */
  --fib-green: #003630;
  --fib-green-2: #134E4A;
  --fib-ink: #121212;
  --fib-white: #FFFFFF;
  --fib-grey-bg: #F2F4F7;
  --fib-mint: #DCFCE7;
  --fib-lilac: #DFD8FF;
  --fib-sky: #DAF3FD;
  --fib-lemon: #FEF9C3;
  --fib-red: #FF0202;
  --fib-line: #DFE3E7;

  /* Type */
  --font-ar: "AbarLow", "IBM Plex Sans Arabic", "Noto Sans Arabic", system-ui, sans-serif;
  --font-en: "SF Pro Display", -apple-system, "Inter", "Segoe UI", sans-serif;
  --lh-ar: 1.65;
  --lh-en: 1.45;

  /* Shape */
  --radius-pill: 30px;
  --radius-card: 30px;
  --radius-card-sm: 20px;
  --radius-modal: 40px;
  --border-outline: 1.5px solid var(--fib-green);

  /* Elevation */
  --shadow-header: 0 6px 20px rgba(0, 54, 48, 0.12);
  --shadow-modal: 3px 4px 14px rgba(0, 0, 0, 0.1);

  /* Layout */
  --container: 1300px;
  --gutter: 30px;
  --gutter-mobile: 20px;

  /* Motion */
  --ease-color: 0.4s ease-out;
  --ease-ui: 0.2s ease;
}

.btn {
  display: inline-block;
  padding: 16px 40px;
  border-radius: var(--radius-pill);
  font-weight: 700;
  font-size: 14px;
  line-height: 1.25;
  transition: background-color var(--ease-color), color var(--ease-color), border-color var(--ease-color);
}
.btn-primary { background: var(--fib-green); color: #fff; }
.btn-outline { background: transparent; color: var(--fib-green); border: var(--border-outline); }
```

---

## 9. Not captured

- The logo files themselves (mark, wordmark, seal emboss) — these need to come from FIB's brand assets, not be redrawn.
- Exact certificate font and point sizes — confirm against the original design file.
- The Arabic (`/ar/`) and Kurdish (`/ku/`) site versions were read from the stylesheet rules only, not rendered and inspected.
