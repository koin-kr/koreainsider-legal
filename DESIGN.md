# koreainsider.kr Design Tokens

All landing page UI (`index.html`) must use **only** the tokens defined in this file. Do not introduce any color, font family, border radius, shadow, or image aspect ratio outside this specification.

## 1. Color Tokens

| Token | Value | Role |
| --- | --- | --- |
| `--bg` | `#F7F8FA` | Unified page background across all sections (header, hero, features, proof, community, curation, FAQ, CTA, footer) |
| `--surface` | `#FFFFFF` | Card surfaces, Q&A cards, language bar, device frame canvas, mobile sticky bar |
| `--text` | `#1A1D21` | Primary headings, body copy, statistics |
| `--muted` | `#6B7280` | Secondary descriptions, metadata, captions, inactive controls |
| `--accent` | `#2563EB` | Brand blue — strictly limited to logo, links, subtle accents (stat underline, ratio bar, scan line, review stars). Header download button uses `--text`, not `--accent`; the sticky bottom bar button stays `--accent` |
| `--accent-muted` | `#3369CC` | Selected language pill ONLY (header, mobile bar, mobile menu) |
| `--border` | `#E5E7EB` | Hairline borders, section dividers, card strokes, device frame outline |

### Statistics Ratio Bar
- Only the first (largest) segment uses `--accent`, at full opacity. No tinted or translucent `--accent` segments.
- Remaining segments, in order: `--text`, `--muted`, `--muted` at 50% opacity, `--border`.

### Logo Symbol
- `assets/koin-logo.png` carries its own blue (`#418AF9`) inside the image. Do not use that value for UI.

### Prohibited Colors & Effects
- No cream/warm page background or borders (`#FAF6EC`, `#E7E0D2`)
- No neon or pastel lime (`#e6fb6b`, `#ecf5c0`)
- No orange/persimmon outline chips (`#a94a16`)
- No per-section background color swaps (navy `#18234a`, sky blue `#f8faff` / `#eef4ff` / `#dbeafe`, warm beige `#f4eadf`, blue CTA box `#2452d6`)
- No yellow stars (`#f5a623`)
- No gradients, gradient text, glowing blobs, or glassmorphism

## 2. Typography Tokens

| Token | Value | Usage |
| --- | --- | --- |
| `--font-display` | `"Gapyeong Hanseokbong", "Noto Serif KR", serif` (with `zh`/`ja`/`vi` language fallbacks) | **Hero headline (`h1.hero-title`) ONLY** — 1 place on the entire page |
| `--font-sans` | `"Pretendard", "Apple SD Gothic Neo", "Hiragino Sans", "PingFang SC", "Microsoft YaHei", "Yu Gothic", "Noto Sans CJK SC", "Noto Sans JP", "Segoe UI", sans-serif` (with `zh`/`ja`/`vi` language fallbacks) | All section titles (`h2` bold, lowered hierarchy), subheadings (`h3`), body text, cards, Q&A question/answer cards, buttons, navigation, statistics, footer |

### Typography Rules
- Display serif appears in **only one location**: the Hero `<h1>` headline.
- All other section titles (`<h2>`, `<h3>`) use `--font-sans` bold.
- No serif bold inside Q&A answer cards or stat numbers.
- Copy text across all 5 languages (`ko`, `en`, `zh`, `ja`, `vi`) must not be arbitrarily altered.

## 3. Border Radius Tokens

| Token | Value | Usage |
| --- | --- | --- |
| `--radius-card` | `16px` | Cards, Q&A containers, review cards, curation cards, phone device frames |
| `--radius-btn` | `12px` | Buttons, segmented language container |
| `--radius-pill` | `9999px` | Chips/pills only (active language pills, example tags) |

## 4. Elevation (Shadow) Tokens

| Token | Value | Usage |
| --- | --- | --- |
| `--shadow-soft` | `0 8px 24px rgba(26, 29, 33, 0.06)` | **Hero speech bubbles and K-uration marquee cards ONLY** |

- All other components (buttons, review cards, community frame, FAQ, CTA, sticky bar) use flat `--surface` + `1px solid var(--border)` with **no box-shadow**.

## 5. Image Aspect Ratio System

Only the following three aspect ratios are permitted for editorial photos and app screenshots:

| Asset Type | Ratio | Rule |
| --- | --- | --- |
| Hero photo strip | `4 / 3` desktop, near-square on mobile | 3 photos from one photographer (Theodore Nguyen / Pexels, credited in an `index.html` comment), equal height, 6px gap, full-bleed. Mobile: horizontal swipe with the next photo peeking. One speech bubble per photo, fully inside the photo and never over a face. Strip height is clamped (300–400px), so the ratio may drift at other widths. |
| K-uration cards | `3 / 4` | K-uration desktop width `280px–320px`; photo and localized title text separated inside each card |
| App screenshots | `9 / 19.5` | Screen-only crop placed inside a pure CSS device frame (K-amera before/after, K-ommunity, K-map) |

## 6. Motion Inventory (Strict Limit: 4 Motions Only)

All animations must honor `@media (prefers-reduced-motion: reduce)`.

1. **Hero speech bubble sequential entrance**: 1-shot sequence on initial load over the photo strip (local tip → question → local reply). No loop, not replayed on language change.
2. **AI Camera scan transition**: 1-shot on scroll entry (single `--accent` scan line sweep across original photo → result screen reveal).
3. **Statistics count-up & ratio bar fill**: 1-shot on scroll entry.
4. **K-uration slow horizontal marquee**: Continuous slow horizontal flow of 6 `3:4` cards; pauses on hover/focus, pauses when outside viewport, and degrades to a static grid under `prefers-reduced-motion: reduce`.

All other entrance animations (`[data-reveal]` fade-up, parallax, auto-playing carousels, hover lift bounces) are prohibited.
