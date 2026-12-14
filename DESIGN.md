# Beacon — Design System (DESIGN.md)

A calm, zero-friction, high-trust crisis helpline and NGO directory. Every design decision prioritizes speed, legibility under stress, one-tap calling, and WCAG AA/AAA contrast across light and dark themes.

Inspired by `linear.app` (quiet hairline surfaces, crisp spacing) and `wired` / `stripe` (calm editorial typography, trustworthy teal-slate palette) from `references/awesome-design-md`.

## 1. Visual Theme and Atmosphere

- **Trust-first calm:** Light mode (pure white `#ffffff` canvas with `#f8fafc` sunken bands) is the default so the interface feels like an official public health resource, never an alarmist or cluttered ad page. Dark mode (`[data-theme="dark"]`) is opt-in via the header toggle (`localStorage` key `beacon-theme`) for late-night low-glare reading.
- **Zero-friction hierarchy:** Within 1 second of landing, the user sees:
  1. Quick Exit (`Esc` / header button) for personal safety.
  2. Search pill (`Search for a country or number…`) + auto-detected country pin.
  3. Primary local phone number (`1.25rem`, `700` weight, `tabular-nums`) as a large one-tap `tel:` button.

## 2. Color Palette and Functional Roles

### Light Mode (`:root` default)
- **Canvas (`#ffffff` / `--color-surface`):** Pure white card and page backdrop.
- **Sunken Band (`#f8fafc` / `--color-surface-sunken`):** Hero, footer, and metadata pills.
- **Primary Ink (`#0f172a` / `--color-ink`):** Deep slate for country headers, helpline names, and phone numbers.
- **Muted Ink (`#475569` / `--color-ink-muted`):** Notes, hours, and secondary labels.
- **Subtle Ink (`#64748b` / `--color-ink-subtle`):** Citations and timestamps.
- **Trust Teal (`#0f766e` / `--color-brand`, hover `#115e59`):** Primary `Call` CTA, active chips, and focus rings (`rgba(15, 118, 110, 0.22)`).
- **Warm Amber (`#b45309` / `--color-accent`, soft `#fffbeb`):** SMS/Text and alternate line indicators.
- **Emergency Crimson (`#dc2626` / `--color-emergency`, soft `#fff1f2`):** Local emergency fallback (`911`, `112`, `999`) and Quick Exit hover state.
- **Hairlines (`#e2e8f0` / `--color-border`, strong `#cbd5e1`):** Crisp 1px card boundaries instead of heavy drop shadows.

### Dark Mode (`[data-theme="dark"]`)
- Use a single `[data-theme="dark"]` override block in `styles.css` with deep slate surfaces, lifted card borders, and inverted `--color-on-brand` so text on `--color-brand` always maintains >= 4.5:1 contrast.

## 3. Typography and Numeric Discipline

- **Font Stack:** `Inter` (`--font-body` / `--font-display`) for UI and headings; `JetBrains Mono` (`--font-mono`) for ISO codes, `tel:` numbers, and review timestamps.
- **Scale:**
  - Hero Headline: `clamp(1.75rem, 3.5vw, 2.5rem)` (`800` weight, tight tracking).
  - Country Section Title: `1.375rem` (`700` weight).
  - Primary Phone Hero (`.phone-link.local`): `1.25rem` (`700` weight, `font-variant-numeric: tabular-nums`).
  - Body / Notes: `0.9375rem`–`1rem`, `1.6` line-height.
- **Alignment:** Always apply `tabular-nums` on phone numbers, counts, and dates.

## 4. Premium Layout and Component Polish

- **Header:** Sticky single-row bar (`56px`–`64px`) with Beacon mark, `Helplines` / `Food & Shelter` nav, Theme toggle, and high-contrast `Exit` button (`window.location.replace` for safety).
- **Search & Filter Chips:** Centered pill search (`--radius-full`, max-width `34rem`), followed by single-row horizontally scrollable filter chips on mobile (`flex-nowrap overflow-x-auto`) so helpline cards sit immediately above the fold without 4 rows of wrapping pills.
- **Card Architecture (`16px` radius):**
  - Top row: Helpline title + availability badge (`24/7` in `--color-brand-soft`).
  - Hero action row: Large one-tap `Call <number>` button + `Copy` icon button (`min-height: 44px` touch target).
  - Secondary row: SMS/Text, Live Chat link, and International dialing (`+CC ...`) as quiet `--color-surface-sunken` pills without heavy borders.
  - Footer row: Local emergency pill (`911`/`112`) + verified primary `sourceName` link + `lastChecked` date.
- **Responsive Grid:** 1 column on mobile (`< 640px`), 2 columns on tablet (`>= 640px`), 3 columns on desktop (`>= 1024px`).

## 5. Do's and Don'ts

- Do keep every color, spacing, and radius value tokenized in `styles.css` (`--color-*`, `--space-*`, `--radius-*`).
- Do ensure all interactive touch targets are at least `44px x 44px` for mobile crisis callers.
- Don't use inline `style="..."` attributes in `app.js` or HTML shells.
- Don't wrap local shortcodes (`988`, `112`, `116 123`) with a `+` prefix in `tel:` links.
- Don't stack multiple rows of filter chips above the first helpline card on mobile.
