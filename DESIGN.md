---
omd: 0.1
brand: 류준영 — Developer Portfolio
bootstrapped_from: wanted
bootstrapped_at: 2026-07-31
---

## 1. Visual Theme & Atmosphere

This is a personal developer portfolio for 류준영, who moved from elementary-school teaching into software development. Its job is quieter and denser than a campaign page: white surfaces, `#171719` headings, `#333333` body copy, restrained metadata, and `#0066ff` reserved for recognizable actions — links, the featured-project CTA, email. The signature visual unit is not a generic elevated card but a career/project unit composed from a compact title, dated or tagged metadata, and supporting description, laid out with generous grid rhythm.

The tone is inherited from Wanted Montage, Wanted's official product-experience design system, which frames reusable foundations and components as a way to combine individual parts into one consistent, intuitive experience. On this portfolio that means the same discipline applied to a single person's evidence instead of a job marketplace: hero identity, career timeline, one featured project (배구구), a skills matrix, and education/certifications, all built from the same small set of primitives. Pretendard Variable remains the visible UI family throughout.

**Key Characteristics:**
- `#0066ff` interactive accent on a white portfolio canvas
- Pretendard Variable across hero, timeline, project card, and skill pills
- 12px card/media geometry, 8px controls, and 16px overlay surfaces
- One featured-project card (배구구) composed like a verified job-card, not a marketing tile
- Career and education rendered as dense, scannable lists — not decorative timelines

## 2. Color Palette & Roles

- **Primary action** (`#0066ff`): email/GitHub/blog links, the featured-project accent, any future primary button.
- **Heading** (`#171719`): name, section headings (Career, Featured Project, Skills, Education), role titles.
- **Body** (`#333333`): bio copy, career descriptions, project tagline.
- **Secondary** (`#858688`): dates, metadata, muted list values (education notes).
- **Canvas** (`#ffffff`): page background, card and dialog surfaces.
- **Subtle surface** (`#f8f8f8`): secondary background for grouped content (skill groups, footer band).
- **Hairline** (`#e8e9ea`): card borders, list dividers, control boundaries.

Do not introduce marketing colors (orange, pink, violet) or semantic error/success/warning hues without a concrete need (e.g. a contact-form validation state) — none is evidenced in the current site.

## 3. Typography Rules

### Font evidence boundary

| Evidence class | Resolution |
|---|---|
| Live surface-use | Pretendard Variable is the only font loaded and rendered across the current site. |
| Inherited system | Wanted Montage publishes a broader typography utility scale; only the roles actually used here are promoted below. |
| Unresolved | No secondary/display face is evidenced; do not introduce one without a stated reason. |

### Current observed hierarchy

| Role | Size | Weight | Line height | Tracking | Use |
|---|---:|---:|---:|---:|---|
| Name (h1) | 22px | 600 | 1.36 | -0.4268px | Hero name |
| Section heading (h2) | 22px | 600 | 1.36 | -0.4268px | Career / Featured Project / Skills / Education |
| Role / project title | 16px | 600 | 1.5 | 0.0912px | Career role, project name |
| Body | 14px | 400 | 1.43 | normal | Bio, career description, project tagline |
| Metadata / caption | 12px | 500 | 1.33 | 0.3024px | Career period, tags, pills, education note |

## 4. Component Stylings

### Requested components (button, input, table, card, badge, tabs, dialog)

#### Button
- Primary link/action: transparent background, `#0066ff` label, 8px radius, 1px translucent inset boundary (`rgba(112,115,124,0.16)`), 7px × 14px padding, 32px height, 14px/400. Used for Email / GitHub / Blog links in the hero.
- Secondary/filter-style button: transparent, `#171719` label, same 8px radius and inset boundary, 7px × 11px padding, 36px height. Reserve for a future filter or navigation control; no filled/solid button variant is evidenced — do not invent one.

#### Input
- White surface, `#171719` foreground text, 16px/400/24px input font. Modeled on Wanted's full-screen search-dialog input. Apply this to any future contact-form or search field on the portfolio.

#### Table
- No literal table exists in the current site or in the Wanted capture it inherits from. If one is needed (e.g. a skills-comparison matrix), build it from the base scale only: 14px/400 body cells, 12px/500 header/caption row, `#e8e9ea` hairline row dividers, `8px`/`14px` (xs/md) cell padding. Do not invent striping, hover-highlight, or sort-icon styling without a stated need.

#### Card
- Featured-project card (배구구): flat, no shadow, 12px media/thumbnail radius, 14px internal gap, 16px/600 title, 14px/400 tagline, a case list (14px/600 case title + 14px/400 one-line summary, hairline dividers, no numbers), tag row beneath. Mirrors Wanted's job-card composition: information leads, decoration stays secondary.
- Career/education rows read as a lighter card variant: no border or shadow, just spacing rhythm (see §5).

#### Badge
- Tag/pill (`WEB`, `iOS`, `ANDROID`, skill pills like `Java`, `Redis`): 12px/500 caption type, `#f8f8f8` subtle-surface background, `#171719` or `#858688` foreground, pill radius (`9999`). No filled-color semantic badges (success/warning) are evidenced — keep neutral until a real status exists.

#### Tabs
- Not evidenced in the Wanted capture (no segmented-control token was promoted there either) and not present on this single-page portfolio. Do not add tabs speculatively; if the site grows multi-section navigation, derive tab styling from the button tokens above rather than inventing a new visual language.

#### Dialog
- Full-screen or centered overlay: white surface, `#171719` foreground, 16px radius, 4px internal gap, two-layer low-opacity shadow (`0 2px 4px -2px rgba(23,23,23,0.06), 0 4px 6px -1px rgba(23,23,23,0.06)`). Reserve for a future contact modal or expanded project view; none exists today.

## 5. Layout Principles

- Portfolio sections repeat the same block rhythm (heading → content) top to bottom: Hero, Career, Featured Project, Skills, Education.
- Keep 12px media/card rounding distinct from 8px controls and 16px overlays — do not collapse the scale to a single radius.
- Dense metadata (career period, tags, education notes) belongs below or beside a clear 16px/600 title, never competing with it in weight.
- Career and education lists stay flat and list-like; only the one featured project earns card treatment.

## 6. Depth & Elevation

The portfolio stays flat by default — hero, career rows, and skill pills carry no shadow. The one place elevation appears is an overlay surface (dialog/menu), which uses the low-opacity two-layer shadow inherited from Wanted Montage. Do not add shadow to the featured-project card or to list rows.

## 7. Do's and Don'ts

### Do
- Reserve `#0066ff` for real actions (email, GitHub, blog, project link) and nothing decorative.
- Keep the featured-project card as the only card-elevated element; everything else stays flat and list-driven.
- Pull all career/education/skill facts from `_data/career.yml`, `_data/education.yml`, and `index.html` — never invent credentials or dates.

### Don't
- Do not add filled/solid CTA buttons, tabs, or semantic status colors that have no real use case on this site.
- Do not turn the career timeline or education list into shadowed cards.
- Do not introduce a second display font "for polish" — Pretendard Variable is the only evidenced face.

## 8. Responsive Behavior

Single-column, list-forward layout scales down naturally: hero stacks avatar above text, career/education rows stay full-width, the featured-project card and skill pills wrap without needing a grid rebuild. No breakpoint-specific navigation exists (no header nav to collapse), so responsive work should focus on spacing/type-scale reduction rather than structural rearrangement.

## 9. Agent Prompt Guide

> Build a calm Korean developer-portfolio surface with a white canvas, `#171719` headings, `#333333` body text, `#0066ff` actions/links, Pretendard Variable, one flat featured-project card with 12px media radius, and compact 8px buttons/tags. Pull all facts (career, education, project) from the site's own data files. Omit fabricated testimonials, stock photography, filled CTAs, tabs, or status colors with no real use case.

## 10. Voice & Tone

Direct, practical, and evidence-first — the same register Wanted uses for its own product copy, applied to one person instead of a marketplace. Bio and career copy should make what 류준영 actually did legible without overpromising or over-specifying tasks he isn't confident claiming ("책임연구원으로 근무", not "검색 시스템 설계·구현 전문가" or "혁신적인 검색 솔루션 전문가"). When unsure exactly what was done, prefer a general, unclaimed framing (company/title/project names) over a specific technical verb. Project copy (배구구) should lead with concrete stack and platform facts before tone or slogan. Avoid motivational clichés and unverifiable superlatives; let the timeline and stack list carry the credibility.

## 11. Brand Narrative

류준영's story is a career transition made concrete through work, not through claims: about seven years as an elementary-school teacher (인헌초, 염동초, 2016.03–2023.02), then a move into software development at 큐리온 코리아 (2023.06–2025.10) as a 책임연구원, and a short AI-education coordinator role at 서울당서초 (2026.09–2026.12). Since 2025.07 류준영 has run 배구구 alone — a community platform for amateur volleyball spanning web, iOS, and Android (Spring Boot, JPA, PostgreSQL, Redis, Next.js, TypeScript, Flutter, GCP Cloud Run), registered as a sole proprietorship in 2026.11. Site copy mirrors the job-application resume in `~/projects/job-applications`; operating metrics (user counts, before/after percentages) stay off this public site. The portfolio's job is to make that trajectory — teacher to developer, plus one real shipped product — legible to a reviewer in under a minute. Like Wanted Montage's own framing, the site composes consistency from a small set of reusable parts (hero, timeline row, one project card, skill pills, education list) rather than one-off decoration, because the story itself is already the differentiator; the design should not compete with it.

## 12. Principles

1. **Let the transition speak for itself.** Teacher-to-engineer is the narrative; the design should present it plainly, not dramatize it.
2. **Compose consistency from reusable parts.** Follow Wanted Montage's extensibility/consistency framing: hero, timeline row, project card, pill, and list share the same token set.
3. **Information leads decoration.** Role, dates, stack, and platform facts establish hierarchy before any accent color.
4. **Claims follow evidence.** Every skill, date, or credential shown must trace back to `_data/career.yml`, `_data/education.yml`, or the project description — nothing implied that isn't listed.

## 13. Personas

Derived from the site's actual audience, not invented psychographics:
- A recruiter or hiring manager scanning career history and stack fit in under a minute.
- A technical collaborator or reviewer evaluating 배구구's architecture (Next.js/Spring Boot/Flutter stack) and platform reach.
- A peer engineer curious about the teacher-to-developer transition and the work at 큐리온.

## 14. States

No interactive states beyond default link hover are currently implemented. If a contact form or expanded project view is added, define hover/focus/error/success states using the token set in §2–§4 rather than introducing new colors.

## 15. Motion & Easing

No reusable duration or easing token is established on the current site or inherited with confidence from the Wanted capture. Any future transition (e.g. a dialog open/close) should stay subtle and use the overlay shadow in §6 as its only depth cue, not a bespoke animation language.

---

**Bootstrapped from:** wanted (Wanted Montage design system, https://montage.wanted.co.kr/)
**Project facts sourced from:** `index.html`, `_data/career.yml`, `_data/education.yml` (this repository)
**Deprecated original:** see `DESIGN_DEPRECATED.md` (raw Wanted reference, replaced 2026-07-31)

---

## Included Components

The following components are part of this design system:

- Button
- Input
- Table
- Card
- Badge
- Tabs
- Dialog
