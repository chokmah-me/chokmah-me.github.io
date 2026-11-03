# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the public site for Chokmah LLC (chokmah.me). Vanilla HTML/CSS. **Production is Cloudflare Pages** (`wrangler pages deploy . --project-name=chokmah-me-github-io --branch=main --profile yehuditam`). GitHub Pages from `main` is a mirror only.

## Site Architecture

### Core Pages Structure
- **index.html** - Homepage: two-lane practice map (Industrial & FuSA | AI custody), two short proof blocks (Governed Capability, NERC-CIP/OSCAL), depth essays, manifesto, About, FAQ, contact. Capacity is stated once above the proof blocks.
- **theme.html** - Brand color palette reference and Tailwind config documentation

### Demoted pages (not linked from nav/homepage as of 2026-09-14)
- **training/index.html**, **training/secure-sdlc-ai/index.html**, **ai-ciso-training/index.html**, **cloud-security-intro/index.html** — detailed course/curriculum pages from a training offering that was never actually delivered. Demoted to a single low-key "training available on inquiry" mention on the homepage (practice-map note plus `#ai-services`); keep out of `sitemap.xml`, nav, and the JSON-LD `hasOfferCatalog`. The files themselves are left in place and still reachable by direct URL (not deleted, not redirected) so existing links don't 404, but their curriculum/edition content should not be treated as current or actively maintained. Don't re-link them from index.html or CLAUDE.md instructions below without checking with the user first — this was a deliberate business decision, not an oversight.

### Key Design Elements
- **Color Scheme** (Sovereign Competence Theme):
  - Deep Anthracite (#0f172a) - Primary background
  - Slate Armor (#1e293b) - Cards and panels
  - Signal Amber (#d97706) - Accents and buttons
  - Active Amber (#f59e0b) - Hover states
  - Titanium White (#f8fafc) - Primary text
  - Cadet Grey (#cbd5e1) - Secondary text

- **CSS**: Homepage uses vanilla CSS in a `<style>` block (system UI fonts). `theme.html` still documents a Tailwind config snippet for the palette.
- **Responsive**: Mobile-first design with breakpoints at 600px, 640px, 768px, 1024px

### SEO & Schema Markup
Both main pages include comprehensive structured data:
- **Schema.org JSON-LD** for Organization, Person, ProfessionalService, Course (training is Course-only; no Product without a public price)
- **Open Graph** meta tags with social card images
- **Twitter Card** meta tags with large image preview
- Canonical URLs and multiple favicon formats (ICO, PNG, Apple Touch Icon)

## Common Development Tasks

### Local Development
```bash
# Serve locally (Python 3)
python -m http.server 8000

# Or with Node.js
npx http-server -p 8000
```

View at: http://localhost:8000

### Deployment
Production apex is **Cloudflare Pages**, not GitHub Pages. Pin Wrangler profile **`yehuditam`**, project **`chokmah-me-github-io`**, deploy from this repo root (full tree). `git push origin main` updates the GitHub Pages **mirror** only.

```powershell
python "C:\Users\Elke Shayna\Documents\00Dev\chokmah-site-schema-operator\scripts\check_deploy_profile.py" --profile yehuditam --expect-project chokmah-me-github-io
wrangler pages deploy . --project-name=chokmah-me-github-io --branch=main --profile yehuditam
git push origin main
```

Do not deploy from a subdirectory. Do not treat a green GitHub push as a live chokmah.me ship.

### Updating Content

#### Modify Service Offerings
Homepage IA (do not recreate the old emoji catalog):
1. **Practice map** (`.lane-map`): short phrases linking to in-page `#` essays. Two lanes only.
2. **Proof blocks**: `#governed-capability` and `#oscal-toolkit` — short, not co-heroes.
3. **Depth essays**: `#ai-services` and `#industrial` (plus manifesto / About / FAQ).

When adding a service, update the map item, the essay (with a stable `id`), and JSON-LD `hasOfferCatalog` together. Do not add a third catalog list.

#### Training pages
Demoted as of 2026-09-14 (see "Demoted pages" above) — not actively maintained. If the user asks to revive the training offering, treat it as reinstating a service, not a routine content update: re-add to sitemap.xml, homepage, and JSON-LD offer catalog deliberately.

#### Color Scheme Changes
1. Update CSS variables in both `index.html` (lines 137-144) and `theme.html` (lines 13-20)
2. Update Tailwind config snippet in `theme.html` (lines 136-154)
3. Verify color references in palette grid section

### SEO Maintenance

#### Update Sitemap
Edit `sitemap.xml` when adding/removing pages. Current structure:
- Main pages: priority 1.0 (homepage), 0.9 (research hub, expert-witness)
- Training pages (`training/`, `ai-ciso-training/`, `cloud-security-intro/`) are intentionally excluded (see "Demoted pages" above)
- Only includes direct site pages (not external GitHub repositories)
- Update `<lastmod>` dates in YYYY-MM-DD format when making content changes

#### robots.txt Configuration
Currently allows general crawling with no bot-specific blocks (disallows only `/404.html` and `/assets/`). Modify `robots.txt` to adjust crawler permissions.

## Important Constraints

### Content Philosophy
- **Professional tone**: No emojis in body content (emojis allowed only in headers/highlights as currently used)
- **No-nonsense approach**: Clarity, evidence, and results-focused messaging
- **Sovereign-grade competence**: Maintain technical credibility and precision

### Brand Consistency
- Always use the official color palette defined in `theme.html`
- Maintain the dark-mode-first aesthetic
- Keep typography limited to the homepage system UI stack or theme.html fallbacks
- Preserve the structured, card-based layout pattern

### Technical Standards
- **No build process**: Keep vanilla HTML/CSS for simplicity
- **No required CDN on the homepage**: critical CSS is inline; do not reintroduce Tailwind/Inter on `index.html` without an explicit request
- **Inline styles preferred**: Keep critical CSS in `<style>` blocks for performance
- **Minimal JavaScript**: Only essential interactivity (expand/collapse, copy email)

### UI Components & Interactive Elements

**Homepage (index.html)**:
- **GitHub Button Style** (`.github-btn`): Pill-shaped buttons; `.book` is the filled primary CTA
- **Practice map** (`.lane-map`): two columns, stacks at 600px; no emojis in the map
- **Card Components**: Slate armor background with subtle borders
- **CTA Buttons**: Amber-colored with glow effects on hover

**Training Page (ai-ciso-training/index.html)**:
- **Sticky Navigation**: Backdrop-blur nav bar with smooth scroll anchors
- **Expand/Collapse Details**: JavaScript functions `openAllDetails()` and `closeAllDetails()` for session sections
- **Email Copy Function**: `copyEmail()` JavaScript function with clipboard API and temporary success message
- **Responsive Time-Saved Cards**: Grid layout with card-hover effects and gradient backgrounds
- **Mobile Optimizations**: Responsive text sizes, hyphenation, and word-breaking for narrow viewports

## GitHub Portfolio Organization

The README.md features a categorized portfolio of Chokmah repositories organized into 4 main categories:

### 🎓 AI Engineering Playbooks
- **claude-code-playbook**: Token-efficient AI engineering workflows (67% reduction in conversation turns)
- **roo-kimi-playbook**: Kimi K2 optimization guide with Roo Code (92% task completion rate)

### 🔬 Research & Simulation
- **acp-simulation**: Asymmetric Cognitive Projection (ACP) framework for cybersecurity defense validation

### 🌐 Professional Services
- **chokmah-me.github.io** (this repository): Professional services portfolio website

When updating the GitHub Portfolio section in README.md:
- Maintain the categorized structure
- Keep descriptions concise and benefit-focused
- Include metrics where applicable (e.g., "67% reduction", "92% task completion")
- Use text-only format (no badges or shields)
- Update the Quick Start section if adding new repositories

## Repository Configuration

### Version Control
- **.gitignore**: Excludes `.claude/` directory (local Claude Code settings)

### Domain & Contact
- **Primary domain**: chokmah.me (configured in CNAME file)
- **GitHub Pages**: chokmah-me.github.io is the mirror; apex chokmah.me is Cloudflare Pages
- **Email**: info@chokmah.me (public-facing contact in schema markup and UI)
- **Email Implementation**: Contact forms use `mailto:info@chokmah.me` with pre-filled subject lines and fallback copy-to-clipboard functionality

## Assets & Images

The `assets/` directory contains:
- **social-card.png** (948KB): Main Open Graph image for homepage
- **ciso-training-card.png** (1.3MB): Social card for AI CISO training page
- **dummy.png**: Placeholder file

Root-level icons:
- **favicon.ico** (15KB): Browser favicon
- **favicon-32x32.png** (389 bytes): PNG favicon
- **apple-touch-icon.png** (5KB): Apple device icon
- **icon.svg**: Simple SVG logo with `>_` terminal prompt in brand colors

When adding/updating assets:
- Optimize images before upload (consider WebP for better compression)
- Update meta tag references in both `index.html` and `ai-ciso-training/index.html`
- Maintain consistent branding with the color palette
- Keep file sizes reasonable for page performance
