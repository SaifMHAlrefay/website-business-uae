# Building bilingual Arabic/English sites

## Structure

- Separate URLs per language: `/ar/…` and `/en/…` (or subdomains); each page self-canonical;
  reciprocal hreflang with `x-default` (see the web-ux-quality skill's SEO notes if installed).
- Language switcher visible on every page, linking to the **equivalent** page, labelled in its own
  language ("العربية" / "English"); never auto-redirect by IP.
- `<html lang="ar" dir="rtl">` for Arabic pages; `lang="en"` on inline English phrases inside Arabic
  pages; `dir="auto"` or `<bdi>` for user-generated names/reviews.

## CSS for RTL

- Use **logical properties** everywhere: `margin-inline-start`, `padding-inline-end`,
  `inset-inline-start`, `border-inline-start`, `text-align: start`. Then one stylesheet mirrors
  automatically.
- Flex and grid follow the writing direction automatically; check `row-reverse` usages.
- Transforms and absolute positions written with left/right need RTL overrides
  (`[dir="rtl"] .x { … }`) — avoid them where logical properties work.
- Mirror directional icons (arrows, chevrons, back); **don't mirror** logos, media play buttons,
  clocks, checkmarks, brand images, or graphs where time runs left-to-right.
- Carousels/sliders: swipe direction and "next" arrows flip in RTL.

## Typography

- Choose an Arabic font designed to pair with the Latin one (IBM Plex Sans Arabic + IBM Plex Sans;
  Noto Sans Arabic + Noto Sans; Readex Pro; Cairo; Tajawal; Almarai; Rubik).
- Arabic often needs a slightly larger size and taller line-height (1.6–1.8) than Latin at the same
  nominal size; set per-language tokens (`:lang(ar) { --body-size: 1.125rem; --leading: 1.75; }`).
- **Never letter-space Arabic**; no italics; emphasise with weight or colour.
- Subset and load Arabic and Latin fonts separately with `unicode-range`.

## Numbers, dates, currency, phone

- Pick Western (0–9) or Eastern Arabic (٠–٩) numerals per brand and use consistently; many UAE
  businesses use Western digits even in Arabic text.
- Prices: "AED 150" / "150 درهم" (or the new dirham symbol where fonts support it — check support
  before relying on it), always VAT-inclusive for consumers.
- Phone numbers: `+971 4 xxx xxxx` with `tel:+9714xxxxxxx` links; display LTR inside RTL text using `<bdi>`.
- Dates: localise formats; consider Hijri dates only if the audience expects them.
- Opening hours: include Friday/weekend conventions and Ramadan hours.

## Content and translation workflow

- Write or transcreate Arabic with a **native professional** — machine translation leaves errors
  and mixed-direction bugs; consumer-facing Arabic is also a legal requirement in the UAE.
- Keep a bilingual glossary of brand/service terms; translate alt text, form labels, error
  messages, emails, PDFs, meta titles/descriptions and structured data.
- CMS must support per-locale fields and RTL editing (check before choosing).
- QA on real devices: iPhone + Android, both languages, long Arabic words, mixed Arabic/English
  strings, numbers in text, forms with Arabic input, emails rendered in Arabic.

## Test checklist

1. `lang`/`dir` correct on every page; switcher goes to the equivalent page.
2. Layout mirrors correctly; no left/right leftovers; icons mirrored only where directional.
3. Arabic font, size and line-height comfortable on a phone.
4. Forms accept Arabic input and show Arabic errors.
5. hreflang reciprocal; each version indexed.
6. Prices, phones, hours displayed correctly in both languages.
