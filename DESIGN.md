# DESIGN.md — AirReader Official Website

> Standard: Google `DESIGN.md` Specification (Atmospheric Glass / iOS Liquid Glass Light)
> Product: **AirReader** (`com.floppy26p.airreader`) — iPhone & iPad Comic / Document Reader (v1.5+)

---

## 1. Visual Thesis & Brand Direction

AirReader is built around a single promise: **weightless reading** — open ZIP, CBZ, RAR, CBR, 7z, CB7, and PDF files straight from iCloud Drive, cloud storage, or external drives with zero importing and automatic cache cleanup.

The website translates that weightlessness into **Atmospheric Glass** inspired by Apple's iOS Liquid Glass aesthetic:
- **Airy daylight atmosphere**: soft cool-sky mist backdrop with subtle blue optical light diffusion (never heavy dark walls or flat grey templates).
- **Tactile frosted glass**: translucent white glass panes (`backdrop-filter: blur(24px) saturate(180%)`) defined by 1px specular top-edge highlights and soft ambient shadows.
- **Restrained focus**: the manga/iPad reading screen and clear typography are the protagonists; decoration stays quiet.

---

## 2. Design Tokens

```yaml
tokens:
  color:
    sky-canvas: "#F3F7FD"          # Primary atmospheric daylight background
    sky-canvas-deep: "#E7F0FA"     # Subtle lower-band depth
    glass-surface: "rgba(255, 255, 255, 0.72)"
    glass-surface-strong: "rgba(255, 255, 255, 0.88)"
    glass-border: "rgba(15, 23, 42, 0.08)"
    glass-specular: "rgba(255, 255, 255, 0.92)"
    air-blue: "#007AFF"            # iOS system blue / primary CTA & brand core
    air-blue-deep: "#0056CC"       # Hover / high-contrast link state
    air-cyan: "#38BDF8"            # Atmospheric optical aura highlight
    ink-primary: "#0B1220"         # Headings & primary body (>15:1 contrast)
    ink-secondary: "#475569"       # Supporting copy (>6.5:1 contrast)
    ink-muted: "#64748B"           # Captions & metadata (>4.6:1 contrast)
    theme-sepia: "#F4ECD8"         # Interactive reader theme preview (Sepia)
    theme-dark: "#111318"          # Interactive reader theme preview (Dark)

  typography:
    display: '-apple-system, BlinkMacSystemFont, "SF Pro Display", "Hiragino Sans", "Hiragino Kaku Gothic ProN", sans-serif'
    body: '-apple-system, BlinkMacSystemFont, "SF Pro Text", "Hiragino Kaku Gothic ProN", "Hiragino Sans", sans-serif'
    mono: '"SF Mono", ui-monospace, Menlo, Consolas, monospace'
    display-tracking: "-0.03em"
    japanese-kerning: '"palt" 1'

  radius:
    card: "24px"
    card-sm: "16px"
    pill: "999px"
    icon: "22.5%"                  # Apple continuous squircle proportion

  elevation:
    glass-shadow: "0 1px 2px rgba(15, 23, 42, 0.04), 0 12px 32px rgba(15, 23, 42, 0.06)"
    glass-shadow-hover: "0 2px 4px rgba(15, 23, 42, 0.05), 0 20px 44px rgba(0, 122, 255, 0.10)"
    device-shadow: "0 28px 72px rgba(11, 18, 32, 0.16), 0 4px 16px rgba(11, 18, 32, 0.08)"
```

---

## 3. Layout & Signature Interaction

1. **Floating Glass Navigation Bar (`masthead`)**:
   - Sticky translucent glass bar with authentic AirReader App Icon (`assets/app-icon.png`), wordmark, anchor links (`特徴` / `Pro` / `画面` / `サポート`), and primary App Store pill CTA.
2. **Hero with Interactive Reader Theme Switcher (Signature Element)**:
   - Centered headline + 7-format monospace strip (`ZIP · CBZ · RAR · CBR · 7z · CB7 · PDF`) + primary App Store button.
   - Below: floating iPad hardware bezel showcasing the live manga two-page spread (`iPad_3.png`) with an interactive **背景テーマ切替コントロール (`ライト` / `セピア` / `ダーク`)** that lets visitors experience v1.5's reader themes directly in the hero.
3. **Bento Feature Grid (Atmospheric Glass Cards)**:
   - Asymmetric 2-column / 3-column bento layout highlighting:
     - 解凍・インポート不要（iCloud / クラウド / 外部ドライブ直接オープン）
     - 自動クリーンアップで省ストレージ（＋必要な本だけオフライン保存）
     - 読書中広告ゼロ（没入感最優先）
     - 見開き自動最適化・表紙単ページ表示・背景テーマ・キーボード操作
4. **AirReader Pro Showcase Card**:
   - Dedicated luminous glass card highlighting the optional ¥800 one-time upgrade: complete ad removal + on-device AI super-resolution (with free Before/After preview, no subscriptions, Family Sharing supported).
5. **App Screens Gallery (`iPad_1.png`, `iPad_2.png`, `iPad_3.png`)**:
   - Clean 3-up glass showcase with authentic credits (`ブラックジャックによろしく / 佐藤秀峰`).
6. **Sub-pages (`support.html`, `privacy-policy.html`)**:
   - Same Atmospheric Glass masthead, readable single-column glass document container (`max-width: 780px`), clean `<details>` FAQ accordions, and full v1.5 compliance (7 formats, offline Downloads, AirReader Pro, Firebase Analytics & Crashlytics).

---

## 4. Accessibility & Motion Rules

- Maintain WCAG AA+ contrast (`>= 4.5:1` for body text, `>= 3:1` for large text & UI controls).
- Visible `:focus-visible` ring (`3px solid #007AFF`, `outline-offset: 2px`) on every interactive element.
- Minimum `44px` touch target height on all buttons, pills, and navigation links.
- Respect `@media (prefers-reduced-motion: reduce)` by disabling all transitions and ambient animations.
- Zero external CDN dependencies (100% self-contained static site for GitHub Pages).
