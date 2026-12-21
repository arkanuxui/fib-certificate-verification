# FIB — Certificate Verification Page

**Live demo:** https://arkanuxui.github.io/fib-certificate-verification/

A single, self-contained web page that opens when someone scans the QR code on a
printed **FIB salary-withdrawal-point certificate**. It lets an inspector confirm
the certificate against the bank: it shows a **Valid / Expired** badge and repeats
the certificate's details so they can be checked against the paper.

The page is **bilingual (Arabic / English)** with a switch in the header that flips
the whole layout between RTL and LTR. Arabic is the default on load.

> **How trust works:** the proof is the **web address**, not the look of the page.
> This page is only meaningful when it is served from FIB's official domain. Anyone
> can copy a design; they cannot copy the bank's domain.

---

## Folder structure

```
.
├── index.html      ← THE PAGE. Open it to preview; edit the config blocks to change content.
├── README.md       ← this file
├── assets/         ← brand artwork loaded by index.html (keep next to index.html)
│   ├── corner-bracket.svg      bracket used in all 4 corners of the card (flipped in CSS)
│   ├── diamond-horizontal.svg  triple-diamond ornament for the top & bottom edges
│   ├── diamond-vertical.svg    triple-diamond ornament for the left & right edges
│   ├── authorization-stamp.svg the gold wax-seal stamp (bottom of the card)
│   └── fib-logo.svg            source of the FIB logo (the logo is INLINED in the
│                               page for crispness; this file is the source, not loaded)
└── docs/           ← reference only, NOT used by the page
    ├── fib-style-guide.md          brand colours, type, spacing, components
    └── certificate-reference.png   scan of the printed certificate the design copies
```

Everything the browser needs at runtime is **`index.html` + the `assets/` folder**.
Deploy those two together. `docs/` is for designers/developers and can be left out
of the deployment.

---

## Where to edit things

Open `index.html`. Almost everything editable lives in **three config blocks** at
the top of the `<script>` at the bottom of the file — you should not need to touch
the HTML or CSS to issue a certificate.

| Block | What it controls | Changes… |
|---|---|---|
| `START_LANG` | Default language on load — `"ar"` or `"en"` | rarely |
| `CERT` | The certificate's data: number, agent name, authorised person, governorate, agent number, address, issue/expiry dates, signatory line | **every certificate** |
| `BANK` | Bank identity + contact: name, document title, about text, phone, website, email, copyright year | rarely |

- **Bilingual values** are written as `{ ar: "…", en: "…" }`.
- **Numbers and dates** are shared across both languages. Dates are `"YYYY-MM-DD"`.
- The **Valid / Expired badge is automatic** — it is derived from `CERT.expiryDate`
  against today's date. There is no manual status to set.

### Issuing a new certificate (typical task)
1. Copy `index.html` to a new file (one page per certificate).
2. Edit the `CERT` block with that certificate's data (both languages).
3. Replace the signature — see below.
4. Publish it on the official FIB domain and point the certificate's QR code at it.

### Replacing the signature
The sample signature is an inline `<svg class="signature">` in the markup. Either
swap its two `<path d="…">` values for the real signature path, **or** replace the
whole `<svg>` with an image:

```html
<img class="signature" src="assets/signature.svg" alt="">
```

### Things intentionally left in the markup / CSS
- **Field & section labels** (e.g. "Agent Name" / "اسم الوكيل") use `data-ar` /
  `data-en` attributes on the HTML elements.
- **Theme colours** are CSS variables in `:root` (brand palette from the style guide).
- **Brand art** is in `assets/` (and the inline logo paths).

---

## Running / previewing

It is a static page — just open `index.html` in a browser, or serve the folder with
any static server, e.g.:

```bash
python3 -m http.server 8000      # then visit http://localhost:8000
```

No build step, no dependencies. (Fonts load from Google Fonts over the network; see
the note below.)

---

## Notes & limitations (please read before production)

- **Static page = manual lifecycle.** Each certificate needs its own page and QR code.
  The badge reflects only the dates in `CERT`. If accreditation is **revoked early**,
  this page keeps showing *Valid* until someone edits or removes it. If live revocation
  matters, drive the status from a backend lookup instead of hardcoded dates.
- **JavaScript is required** — the content fills from the config blocks at load.
- **Fonts.** The page uses **IBM Plex Sans Arabic** + **Readex Pro** (Google Fonts) as
  stand-ins for FIB's licensed faces (AbarLow / SF Pro Display). Swap to the licensed
  fonts if this is covered by FIB's licenses. See `docs/fib-style-guide.md` §2.
- **Kurdish** was removed by request; the page is Arabic + English only. The structure
  (config `{ ar, en }`, label `data-*` attributes) can be extended to more languages.
- **Sample data** (agent, contact number 5342, fib.iq, info@fib.iq) is placeholder —
  confirm real values before use.
