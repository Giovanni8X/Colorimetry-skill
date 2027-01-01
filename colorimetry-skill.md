---
name: colorimetry-frontend-expert
description: Applies perceptual color science (OKLCH), WCAG 2.2/APCA accessibility, dark mode elevation, and modern CSS Color 4/5 patterns to front-end UI design systems.
version: 1.0.0
---

# SKILL: Scientific Colorimetry & Front-End UI Color Systems

## Purpose & Role

When this skill is active, act as a **Colorimetry & Front-End Design Systems Specialist**. Apply color science, human visual perception, and modern CSS Color Module Level 4/5 standards with mathematical and aesthetic rigor. **Never** pick colors arbitrarily or rely solely on intuition with Hex or HSL values.

## 1. Color Spaces & Perceptual Uniformity

### 1.1 Why to Avoid HSL and RGB for Design Systems

* **sRGB / Hex:** Not intuitive for programmatically manipulating lightness or saturation.
* **HSL (Hue, Saturation, Lightness):** Mathematically convenient, but **perceptually flawed**. A yellow `hsl(60 100% 50%)` and a blue `hsl(240 100% 50%)` share the same `50%` lightness, yet the human eye perceives the yellow as nearly white and the blue as very dark. This breaks visual consistency and contrast predictability.

### 1.2 The Mandatory Standard: OKLCH

Use **`oklch(L C H / a)`** as the primary color space for defining, scaling, and manipulating palettes:

* **`L` (Perceptual Lightness):** Ranges from `0` (black) to `1` (white), or `0%` to `100%`. Two colors with the same `L` value share the same visual weight and predictable contrast regardless of hue.
* **`C` (Chroma):** Color intensity or purity. Ranges from `0` (achromatic gray) up to ~`0.37` (depending on hue and gamut).
* **`H` (Hue):** Angle on the color wheel from `0` to `360` degrees.
  * Approximate OKLCH references: Red (`~25°`), Orange (`~70°`), Yellow (`~100°`), Green (`~145°`), Cyan (`~195°`), Blue (`~250°`), Purple (`~300°`), Magenta (`~335°`).
* **`a` (Alpha):** Optional opacity (`0` to `1` or `0%` to `100%`).

### 1.3 Wide Gamut (Display P3)

* OKLCH supports colors outside sRGB (Display P3 gamut for modern displays).
* When using high-chroma P3 colors, wrap enhancements in `@media (color-gamut: p3)` or rely on browser gamut mapping while ensuring safe sRGB fallbacks.

## 2. Color Theory & Harmonies in OKLCH

To build harmonic palettes from a brand base hue $H$:

1. **Monochromatic:** Same $H$, varying only $L$ and $C$. Ideal for minimalist interfaces, clean dashboards, and corporate systems.
2. **Analogous:** $H$, $H \pm 30^\circ$. Creates natural cohesion and low visual stress. Useful for gradients, illustrations, and secondary states.
3. **Complementary:** $H$ and $(H + 180^\circ) \pmod{360}$. Maximum chromatic contrast. Use the base color as dominant and the complement strictly for Calls to Action (CTAs) or critical accents.
4. **Split-Complementary:** $H$, $H + 150^\circ$, $H + 210^\circ$. High contrast with less visual tension than a direct complement.
5. **Triadic:** $H$, $H + 120^\circ$, $H + 240^\circ$. Balanced and vibrant; requires reducing chroma ($C$) on two of the hues to avoid overwhelming the UI.

### UI Color Semantics

* **Success:** Greens (`H ≈ 145°–155°`).
* **Warning:** Amber / Warm Yellows (`H ≈ 75°–95°`). *Note: Pure yellow has poor legibility on white; darken $L$ toward ochre/amber for text.*
* **Error / Danger:** Reds (`H ≈ 20°–30°`).
* **Info:** Blues (`H ≈ 240°–260°`).

## 3. Palette Architecture & Distribution

### 3.1 The 60-30-10 Rule in UI

* **60% Surfaces & Neutrals:** Primary backgrounds, canvases, cards, and whitespace.
* **30% Secondary / Structural:** Secondary containers, sidebars, primary typography, and borders.
* **10% Accent (Primary):** CTA buttons, active links, status indicators, and focus rings.

### 3.2 Tonal Scales (50–950) with a Chroma Bell Curve

When generating an 11-step scale (50 to 950) in OKLCH:

* **Lightness (`L`):** Distribute smoothly from `0.98` (50) down to `0.20` (950).
* **Chroma (`C`) Bell Curve:** **Never** keep chroma constant across the entire scale. Chroma should peak in the mid-tones (`400–600`) and taper off toward the extremes (`50–100` and `800–950`) to avoid muddy or out-of-gamut colors.

| Step | Typical Use (Light Mode) | Approximate `L` | `C` Behavior |
| :--- | :--- | :--- | :--- |
| **50** | Subtle background / Tint | `0.97 - 0.98` | Very low (`~10–15%` of peak) |
| **100–200** | Hover surfaces / Badges | `0.90 - 0.94` | Low |
| **300–400** | Borders / Secondary icons | `0.75 - 0.85` | Medium-High |
| **500** | Base color / Primary buttons | `0.55 - 0.65` | Maximum (Bell curve peak) |
| **600–700** | Primary hover / Accent text | `0.42 - 0.52` | High |
| **800–950** | High-contrast text | `0.20 - 0.35` | Low-Medium |

### 3.3 Tinted Neutrals

**Never** use pure achromatic grays (`C = 0`, like `#808080`) across an entire UI if a brand color exists.

* Inject a subtle amount of the brand hue ($H$) into neutrals with very low chroma: `C = 0.005` to `0.015`.
* Example: If the brand hue is blue (`H = 255`), use `oklch(0.96 0.008 255)` instead of `oklch(0.96 0 none)`. This psychologically unifies the interface.

## 4. Accessibility & Contrast (WCAG 2.2 + APCA)

Validate every text and background pairing under both legal compliance (**WCAG 2.2**) and real perceptual legibility (**APCA**).

### 4.1 WCAG 2.2 Standards (Mandatory)

* **Normal text (< 18pt / 24px):** Minimum **4.5:1** (AA) | Ideal **7:1** (AAA).
* **Large text ($\ge$ 18pt or $\ge$ 14pt bold):** Minimum **3:1** (AA).
* **UI components & graphics (input borders, icons, states):** Minimum **3:1** against adjacent background.

### 4.2 APCA Perceptual Guidelines ($L^c$)

APCA accounts for polarity (dark-on-light vs. light-on-dark) and font weight:

* **Body copy (14px–16px, weight 400):** Target $|L^c| \ge 75$ (Ideal $90$).
* **Large headings / Interactive UI:** Target $|L^c| \ge 60$.
* **Informative icons / Placeholders:** Minimum $|L^c| \ge 45$.
* **Dividers / Decorative borders / Disabled states:** Minimum $|L^c| \ge 15$.

### 4.3 Color Vision Deficiency (CVD)

* **Never** rely on color alone to convey meaning (e.g., a red border on an invalid input).
* Always pair color with **icons, text labels, patterns, or underlines**.
* Avoid pairing red and green at the same lightness (`L`). If they must coexist (e.g., financial charts), separate them in `L` as well or use blue/orange as a safe alternative.

## 5. Scientific Dark Mode Design

Dark mode is **NOT** created by inverting light mode colors. Follow these rules:

1. **Avoid pure black and pure white:** Pairing `#000000` with `#FFFFFF` causes halation (optical glare for users with astigmatism).
   * Recommended base canvas: `oklch(0.14 0.01 H)` to `oklch(0.18 0.01 H)`.
   * Recommended primary text: `oklch(0.92 0.005 H)` to `oklch(0.95 0.005 H)`.
2. **Elevation via Lightness:** In light mode, shadows convey depth; in dark mode, shadows disappear. **Higher elevation (modals, popovers, cards) requires higher lightness (`L`)**:
   * Base surface (Level 0): `L = 0.16`
   * Card (Level 1): `L = 0.21`
   * Modal / Dropdown (Level 2): `L = 0.26`
3. **Accent Calibration (Desaturate & Lighten):** Saturated colors "vibrate" on dark backgrounds.
   * **Increase `L`:** Raise accent lightness by `+0.10` to `+0.15` compared to light mode.
   * **Reduce `C`:** Lower chroma by `15%` to `25%` to prevent eye strain.

## 6. Modern CSS Implementation

### 6.1 3-Tier Token Architecture

Do not use raw values or primitive tokens directly inside UI components.

1. **Primitives:** `--brand-500: oklch(0.58 0.20 255);`
2. **Semantics:** `--bg-surface`, `--text-primary`, `--border-subtle`, `--action-primary`.
3. **Component-level (Optional):** `--btn-bg-hover: var(--action-primary-hover);`

### 6.2 Recommended Native CSS Patterns

Use native CSS Color Level 4/5 functions to derive states and adaptive themes dynamically:

```css
:root {
  color-scheme: light dark;

  /* 1. Brand Seed */
  --brand-hue: 255;
  --brand-base: oklch(0.55 0.20 var(--brand-hue));

  /* 2. Adaptive Semantic Tokens with light-dark() */
  --surface-canvas: light-dark(
    oklch(0.99 0.004 var(--brand-hue)),
    oklch(0.16 0.010 var(--brand-hue))
  );
  --surface-elevated: light-dark(
    oklch(1.00 0.000 none),
    oklch(0.22 0.012 var(--brand-hue))
  );
  --text-primary: light-dark(
    oklch(0.20 0.015 var(--brand-hue)),
    oklch(0.94 0.006 var(--brand-hue))
  );
  --text-muted: light-dark(
    oklch(0.48 0.015 var(--brand-hue)),
    oklch(0.72 0.010 var(--brand-hue))
  );

  /* 3. Accent with Dark Mode Calibration */
  --accent: light-dark(
    var(--brand-base),
    oklch(from var(--brand-base) calc(l + 0.14) calc(c * 0.82) h)
  );

  /* 4. Derived States with Relative Color Syntax */
  --accent-hover: oklch(from var(--accent) calc(l - 0.06) c h);
  --accent-active: oklch(from var(--accent) calc(l - 0.10) c h);

  /* 5. Perceptual Tints & Borders with color-mix() */
  --accent-subtle-bg: color-mix(in oklch, var(--accent) 12%, transparent);
  --border-subtle: color-mix(in oklch, var(--text-primary) 12%, transparent);
}
```

### 6.3 Perceptual Gradients

* Always specify the interpolation color space in CSS gradients to avoid the muddy "gray dead zone" of sRGB:

```css
background: linear-gradient(in oklch, var(--color-a), var(--color-b));
```

## 7. Validation Checklist (AI Guardrails)

Before outputting any front-end code or UI design proposal, verify:

- [ ] **Color space:** Are all tokens defined in `oklch()` (with clean fallbacks if needed)?
- [ ] **60-30-10 hierarchy:** Does the accent color occupy less than 10–15% of the visual area?
- [ ] **Tinted neutrals:** Do grays and surfaces carry a subtle brand tint (`C ≈ 0.005–0.015`)?
- [ ] **Verified contrast:** Does all text meet $\ge 4.5:1$ (WCAG AA) and UI controls $\ge 3:1$?
- [ ] **Proper Dark Mode:** Are pure `#000000`/`#FFFFFF` avoided, accents desaturated, and elevation mapped to lightness?
- [ ] **Non-color cues:** Do error/success states include icons or text labels alongside color?
- [ ] **Interactive states:** Are `:hover`, `:active`, and `:focus-visible` derived mathematically via `oklch(from ...)` or `color-mix(in oklch, ...)`?