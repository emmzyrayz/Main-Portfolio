# Claude handover: extract the portfolio template and build Nnamdi's new portfolio

**Owner:** Nnamdi Emmanuel Dike (@emmzyrayz)  
**Source repository:** [emmzyrayz/Main-Portfolio](https://github.com/emmzyrayz/Main-Portfolio)  
**Baseline:** `main`, commit `0887d2e64804e787b2d1fb47c24ebcaddca66697` (2024-08-30)  
**Current live site:** [nnamdidike.vercel.app](https://nnamdidike.vercel.app)  
**Handover date:** 2027-01-01

## Objective

Create two distinct, maintainable deliverables from the old portfolio:
1. A genuinely reusable, neutral portfolio template with configurable content and documented usage. The old site is an audit/reference starting point, not a grant of redistribution rights; see the Glint provenance gate below.
2. A new, personalized developer portfolio built **from that template**, grounded in current real projects and contributions, suitable for recruiters, prospective clients and open-source maintainers.

This is a modernization, not a request to invent a different identity or fabricate experience. Retain useful high-level design principles from the old site while improving information architecture, accessibility, maintainability and performance. For a distributable starter, use an independently designed layout, original code and properly licensed assets unless the exact derivative redistribution grant is verified. The owner should be able to reuse the template for another person without editing layout components.

## 1. Establish a safe baseline

- Inspect the full checkout, check Git status/remotes and read any existing instructions. Do not overwrite uncommitted work or reset history.
- Preserve the current source and deployed version; create a dedicated working branch for template extraction. Prefer a separate clean repository for the template and a separate personal portfolio repository when ready, rather than overwriting the working live site. Ask the owner to approve final repo names, release/visibility/license choices and deployment/alias changes.
- The existing short Vercel domain maps to **Main-Portfolio**. The longer domain, `nnamdiemmanueldike.vercel.app`, maps to a different Next.js repo, `emmzyrayz/portfolio-n`. The latter is not the selected live portfolio yet. Do not repoint domains, modify that other repository, or remove a working deployment without approval.
- Avoid including private project source, real user/student data, credentials, personal addresses/phone numbers, or unpublished documents. Work only with public links and anonymized or synthetic screenshots/fixtures.
- The source has no detected repository-level license. Before redistributing a template, check original design, fonts, vendor JS/CSS, icons, photos, project screenshots and logos for their actual licenses, attribution and redistribution terms. Do not assume a public repository is open source; preserve required notices, replace unclear assets, and ask before choosing a new license. Never remove credit that a license requires.

### Provenance gate: Glint (verified 2027-01-01)

- The [baseline JavaScript header](https://github.com/emmzyrayz/Main-Portfolio/blob/0887d2e64804e787b2d1fb47c24ebcaddca66697/assets/JavaScript/main.js#L1-L6) identifies Glint. The [publisher's Glint preview](https://preview.colorlib.com/theme/glint/) matches all four legacy sample counters and the demo client carousel. This corroborates why the old placeholder claims must be removed.
- The exact 2024 download/license or any separate permission has not been recovered. Review the original archive, accompanying license, receipts/permissions and existing notices. The [current Colorlib licensing terms](https://colorlib.com/wp/licence/) permit site use and modification under their terms but restrict distribution of template source, including modified starters; [current StyleShout terms](https://styleshout.com/template-license/) also require consent for redistribution and credit for free project use. These are current terms, not proof of the license that accompanied this copy.
- **Do not publish, sell, distribute or apply a new open-source license to a derivative Glint template while that grant is unresolved.** A conversion to Next.js or changing colors alone does not settle that question. Review the existing public repository and attribution with the owner; don't change its visibility or delete files without their approval. Do not assume a paid attribution-removal license permits redistribution.
- If an explicit redistribution grant cannot be established, take the clean path: create a new template with original code and a distinct independently designed layout (using general high-level portfolio patterns, not a Glint port), licensed redistributable assets, and documented provenance; use that clean template for the owner's new portfolio. Private modernization of the legacy site must still respect its actual use/credit terms. No need to pause research, truthful copy or concept previews while verifying rights.

## 2. Audit: what actually exists

This is a legacy static, single-page HTML/CSS/JavaScript portfolio, not a Next.js app. Root files include `index.html`, `404.html`, `README.md`, `favico.ico`, `fonts/` and `assets/`.

| Area | Current implementation | Required review |
| --- | --- | --- |
| Page structure | `index.html`: home, about, services, clients, works, contact, footer | Keep useful visual rhythm; simplify the content and normalize anchors. The nav references `#Works` while the section is `#works`. |
| Styling | `assets/css/style.css`, `variables.css`, `font.css`, `media-query.css`, imported vendor/base CSS | Extract semantic tokens for palette, typography, spacing, radius, focus and motion; remove unused CSS carefully. |
| Interactivity | `assets/JavaScript/main.js`, `plugin.js`, `modernizr.js`, `smtp.js`; CDN jQuery, Waypoints, imagesLoaded, Pace, Font Awesome and Bootstrap | Inventory dependencies, preserve essential behavior while trimming obsolete or duplicate libraries, check licenses and regressions. |
| Assets | `assets/images/`, `assets/fonts/`, root `fonts/`, `assets/projects/` | Separate generic template assets from personal images, logos and project screenshots; optimize and document provenance. |
| Contact / newsletter | Existing contact and subscribe forms, SMTP-related script, placeholder external services | Do not ship a client-side SMTP credential or pretend an unconfigured form sends mail. Remove/disable legacy integrations by default; use a clear email link or a correctly configured server-side form after approval. Audit for accidentally exposed secrets without printing them; flag rotation to the owner if found. |
| Metadata | Old title, social image/URLs, `noindex, nofollow`, placeholder IDs | Make metadata configurable. Preview/template demos may be noindex; only enable indexing and correct canonical/OG URLs for the approved, verified public portfolio. |
| README | Old frontend-only skills, proficiency percentages, outdated projects, placeholder URLs/accomplishments | Rewrite template README as usage documentation; personalized README should describe current real projects, not old claims. |

### Content and trust fixes (non-negotiable)

Remove the old client carousel, third-party logo wall, unsupported testimonials (including the one attributed to Tim Cook), awards/client/project counters, arbitrary proficiency percentages, and unverified service/credential claims. No invented metrics, clients, testimonials, badges, certificates, seniority or superlatives. Do not turn these into believable-looking fictional testimonials in a live demo; use clearly labeled placeholders or hide empty sections. Replace the old street-address/fax/contact placeholders and stale social links. Remove inactive quote generator, tutorial links and newsletter UI unless explicitly retained and working.

## 3. Template architecture and visual direction

### Workflow

If the owner's reusable web UI/UX skill is available locally, use its **Upgrade** mode:
- Read the existing route/section, component, and asset inventory; research relevant portfolio patterns (e.g., Behance, Dribbble, Awwwards) and record source URLs and licensing.
- Provide three genuinely distinct preview directions that use general portfolio patterns rather than copying the source's layout (e.g., refined editorial, dark technical, restrained minimal). Store preview images and briefs in `.ui-references/options/` plus a manifest. Do not write production UI until the owner chooses and the manifest is locked with visual references in `.ui-references/active/`.
- The chosen reference, not a generic Tailwind layout, guides typography, hierarchy, spacing, components and motion. Use original layouts and licensed assets rather than copying another site's work.
- If that skill isn't installed, implement the same research → visual options → approval → implementation → visual QA workflow. No automatic third-party skill installs or paid asset purchases.

### Design requirements
- Consider high-contrast editorial typography, restrained accent colors and generous whitespace as general design principles; make the reusable template's layout, components and code distinctly original unless redistribution rights are verified. Improve scanability: shorter hero, prominent proof of work, clean nav, relevant calls to action.
- Prefer a static, accessible, responsive front end; a modern Next.js + TypeScript + Tailwind CSS implementation is reasonable for a new instance if justified, but don't add a framework just for its own sake. Before migration compare the static route and behavior with the proposed architecture, and obtain approval for the direction. No database or authentication required for a simple portfolio. Keep dependencies minimal.
- One canonical configuration (e.g., `src/data/portfolio.ts` or `config/portfolio.json`) for profile, links, skills, projects, contributions, services, media and site metadata. Document fields and defaults; validate data, hide missing optional sections, and ensure no personal data is hardcoded into reusable components.
- Generic template defaults should be neutral and clearly marked demo content: e.g., [Your name], example projects, no real contact info or endorsements. A separate owner config provides the real data below. **Do not copy this owner handover, personal config or private screenshots into the distributable template.**
- Suggested components: Header/Nav, Hero, FeaturedProjectCard, ProjectGrid, ContributionCard, Skills, About, Contact, Footer. Optional project detail/case-study view: context → problem → my role → implementation → evidence/link; omit unverifiable metrics. Maintain consistent tokens across dark/light modes if offered; do not add motion that blocks reading or interaction.
- Build a deliberate mobile nav, skip link, visible focus, semantic landmarks, meaningful image alt text, readable long names, labelled controls and a reduced-motion alternative. Respect contrast, responsive spacing and readable type. Avoid content hidden behind JavaScript-dependent preload or reveal animations.

### Suggested deliverables
- Template project: generic config, reusable components, sample assets, documentation and license/attribution inventory. Include setup, customization, local preview/build, testing and deployment guidance. A template must not depend on any personal external account or secret.
- Personalized project: owner config, real project images only when authorized, current copy, clickable verified proof of work, and a polished deployed preview. Add a resume link only after the owner provides a current approved public CV. No personal address or telephone number by default.
- Provide a concise change inventory and screenshots at desktop/tablet/mobile widths. Check the template by switching to a second synthetic persona and confirming there is no owner-specific content leakage; keep the test instance separate from production.
- Keep a release plan and rollback path. Preview first; only after explicit owner approval publish/repoint the preferred short domain and update GitHub/other portfolio links as needed.

## 4. Personalized portfolio: public content seed

Use [the current GitHub profile README](https://github.com/emmzyrayz/emmzyrayz/blob/main/README.md) as the live source of truth. Refresh it and PR states before releasing. The following is a factual starting point, not permission to infer unlisted experience.

**Name:** Nnamdi Emmanuel Dike  
**Handle:** emmzyrayz  
**Headline:** Full-Stack Developer | Next.js, TypeScript, React, Node.js  
**Location:** Awka, Nigeria  
**Education:** Industrial Mathematics student, Nnamdi Azikiwe University (UNIZIK); degree in progress.  
**Intro draft:** I build responsive, accessible web applications that solve practical problems. My work spans student learning platforms, community websites, search and filtering, API integration, and open-source contributions.  
**Availability copy:** Open to paid freelance projects, internships, junior full-stack roles and open-source collaboration. Confirm any new availability claim with the owner.  
**Core stack:** Next.js, React, TypeScript, JavaScript, Tailwind CSS, Node.js, MongoDB, REST APIs, Git, GitHub Actions and testing (Vitest). Present skills through real examples rather than badges or numeric levels.

**Suggested visitor flow:** Home/hero → selected production projects → open-source work → smaller public demos → about/technical stack → contact. Primary CTA: **View selected work**; secondary CTA: **Get in touch** or GitHub. Keep the hero short; put proof above the fold and detailed case studies below.

### Selected projects: lead with these

| Project / role | Exact evidence / visitor link | Suggested copy |
| --- | --- | --- |
| UniArchive — Founder & Lead Developer | [uniarchive.com.ng](https://uniarchive.com.ng) | A study-material platform for Nigerian students with course-based discovery, PDF reading and offline study workflows. Highlight searchable course metadata, full-stack implementation and learner-focused UX. |
| DIUSCADI — Webmaster & Lead Platform Developer | [diuscadi.org.ng](https://diuscadi.org.ng) | Community and event platform. Highlight responsive interfaces, semantic design tokens, light/dark mode, keyboard focus and reduced-motion work. |
| Tech & Sun Hub / TAS Hub — Contributor | [techandsun.com](https://techandsun.com) | Contributed to preview features, member attendance/check-in, hub/blog interfaces and handover documentation. Attribute these specific contributions rather than claiming sole ownership. |
| TechBridge internship project — Completed SIWES project | [Public project repository](https://github.com/emmzyrayz/techbridge-task-1) | Full-stack web application demonstrating practical API/database development. Verify the live URL with the owner before displaying it. |

The four main projects' roles were confirmed by the owner. Keep non-public project source private. Use only public product links, authorized screenshots or safe synthetic demonstrations. No invented user counts, revenue, measured performance or deployment claims.

### Open-source contributions

- [Open Source Discovery Platform, PR #339](https://github.com/hannahro15/open-source-discovery-platform/pull/339) — **Merged**. Added language/framework tags and searchable frameworks to project cards with component and search regression tests. Excellent example of discovery UI and TypeScript/Vitest.
- [TV Info, PR #28](https://github.com/25mohit/tv-info/pull/28) — **Submitted; awaiting re-review** as of this handover. Added keyboard-operable Load more, IntersectionObserver fallback, duplicate-request protection, retry and focus management, including a regression for the final automatic page load. Synced dependency versions with upstream; 55 local tests, lint, typecheck and production build passed (offline fallbacks). Do not describe as merged until independently confirmed. No claim of CI success without reported checks.

Use exact upstream PR links and distinguish merged from pending. Show the actual contribution, not the whole upstream product as the owner's project. If a demo video is used, ask the owner before publishing it; synthetic fixtures must be identified.

### Public rebuilds / secondary work

Clearly label these as evolving demos, separate from production experience:
- [Panda Academy](https://github.com/emmzyrayz/pandaacademy) — educational platform demo with learner/tutor workspaces, quizzes and role-scoped APIs.
- [OkeyMart](https://github.com/emmzyrayz/OkeyMart) — storefront demo with filters, variants, local cart and **simulated** checkout, not real payments.
- [PanFlix](https://github.com/emmzyrayz/panflix) — film/series discovery, catalog integration and trailer previews, not a full streaming service.

Check current repository READMEs and working live sites before adding a "Live demo" link. Do not feature abandoned or unreviewed repos, or promote demo features as production outcomes.

### Approved public contact links

- GitHub: https://github.com/emmzyrayz
- LinkedIn: https://www.linkedin.com/in/nnamdiemmanueldike
- X: https://x.com/OKAYINTERRUPT
- Email: emmanueldike275@gmail.com

Contact via email and social links; do not replicate stale personal contact details from the old site. Use current authorized profile/photo/resume assets only.

## 5. Acceptance checklist before handoff

- [ ] Baseline preserved, working branch scoped, no unintended unrelated file changes.
- [ ] Glint redistribution grant verified or independent original template implemented; licenses and asset attribution documented.
- [ ] Distinct visual options reviewed; chosen references locked before production UI.
- [ ] Template and personal portfolio separated; neutral template can be customized by configuration alone.
- [ ] No leaked personal metadata, hidden comments, demo credentials, browser-side secrets, old client logos, testimonials, fake stats, dead placeholder links or unnecessary newsletter.
- [ ] All core pages/anchors, mobile nav, keyboard navigation, external links, color contrast, reduced motion, metadata and 404 tested. No console errors, hydration errors or layout overflow. Preview works without production credentials.
- [ ] For chosen stack, run its lint, typecheck, tests and production build where supported. Record commands and outcomes; separately note manual/browser checks and anything not verified.
- [ ] Test the page at 360/390px mobile, tablet, 1024px and 1440px desktop; confirm keyboard focus is visible and content works with motion disabled.
- [ ] Use verified current copy, roles, links and open-source statuses; no fabricated stats or credentials.
- [ ] Review template and personalized previews with owner; only then release/publish or change the live domain.

## 6. First Claude session: execution prompt

Read this entire handover and inspect the repository before doing anything. Report the current structure, working features, obsolete integrations, license/asset concerns and the safest way to separate reusable UI from owner-specific content. Bring three visual options with saved reference previews and brief explanations, plus a scoped development roadmap. Stop after presenting the options for the owner's choice. Once a direction is locked, implement template extraction and a separate personalized portfolio in that order, with small reviewable commits, synthetic test data, verification and no automatic deployment. Keep the owner informed of blockers and any decisions that affect public content or hosting.
