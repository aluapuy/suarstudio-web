# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary Users & Decision-Makers:** Senior Pastors / Church Elders (*Gembala / Majelis*) and Church Multimedia / Creative Leads in Indonesian churches and Indonesian diaspora churches (`AU`, `CA`, `US`/Global).
- **Situation & Job:** After Sunday service ends, small or volunteer-run church media teams spend 6–10+ hours manually scrubbing long sermon recordings to produce social clips, while pastors worry that automated AI tools will misquote Scripture or distort theology. They want Sunday's message to disciple the congregation Monday through Friday with zero editing burnout and 100% pastoral control.

## Product Purpose

Suar Studio (`https://suarstudio.com`) turns 1 Sunday sermon YouTube link (or video recording) into a complete week of digital discipleship assets—vertical 9:16 sermon clips, ready-to-share captions, Komsel/COOL A4 PDF discussion guides, and 5x daily WhatsApp devotionals—culminating in a friction-free 2-Week Free Trial claim (`TRIAL PASS #0001`) directly on WhatsApp (`+62 819-4959-0814`).

## Positioning

- **Human-Stewarded, AI-Accelerated:** Unlike generic automated video clippers that slice sentences mid-thought or paraphrase theology, Suar Studio uses AI only behind the scenes for technical speed (verbatim transcript mapping, speaker tracking, layout) while human ministry editors curate complete thoughts.
- **100% Verbatim & Timecoded:** Every clip and Small Group prompt uses the preacher's exact original words paired with exact sermon timestamps (`[MM:SS - MM:SS]`).
- **Monday 09:00 WhatsApp Approval SOP:** No video is posted or used by the church before the church's designated representative reviews the quotes/previews on WhatsApp and replies `"OK"`.

## Operating Context

- **Weekly Ministry Rhythm:**
  1. **Sunday Night:** Church shares 1 YouTube livestream link (or video recording).
  2. **Monday 09:00 AM:** Suar Studio sends verbatim quote selections with timestamps and previews via WhatsApp; church team replies `"OK"` to approve.
  3. **Tuesday Morning:** Finished vertical 9:16 clips, social captions, and Komsel/COOL materials are delivered for the week.
- **Languages & Channels:** Bilingual (`id` and `en`), mobile-first WhatsApp workflow with zero complex dashboards or new software for church volunteers to learn.

## Capabilities and Constraints

- **Active Services:**
  - **Sunday Echo:** 1 service (Adult/Ibadah Raya), 3–6 vertical clips/week (count adapted to sermon substance), ready-to-share captions, Komsel/COOL A4 PDF discussion guide, and 5x daily WhatsApp devotionals (Mon–Fri).
  - **NextGen:** 2 weekly services (Adult + Youth), 6–10 vertical clips/week with kinetic typography and bilingual `ID & EN` subtitles, plus all Sunday Echo deliverables.
  - **Founding Partner Trial (`TRIAL PASS #0001`):** 2-Week Free Trial (2 Sundays) limited to the first 5 Founding Partner Churches, with no long-term contract.
- **Waitlist / Coming Soon (Not Yet Active):**
  - **Full Generations:** 2x weekly animated Kids Bible story videos + parent-child bedtime discussion guide (currently waitlist / in development).
  - **Near-Future Automation Roadmap:** Sermon Archive WhatsApp RAG, Newcomer & Care-Cell Follow-Up, Multilingual Church Announcements, Sermon Series to Devotional Book Compilation.
- **Regional Geo-Pricing (`api/geo.ts`, `useGeoPricing.ts`):**
  - Indonesia (`ID`) visitors see IDR (`Rp 2.000.000` / `Rp 3.200.000` / `Rp 4.200.000` Founding Partner rates) with foreign currency tabs hidden.
  - Non-Indonesia visitors (`AU`, `CA`, `GLOBAL`) see `AUD`, `CAD`, or `USD` rates with domestic IDR pricing hidden (unless `?geo=`/`?country=` admin override is used).
- **Analytics:** Google Analytics 4 (`G-TTJ9YGEFNS`) in `index.html`.

## Brand Commitments

- **Official Name & Handle:** Suar Studio (`@suarstudio.co`)
- **Tagline:** *Studio Pemuridan Digital & Mitra Otomasi Media Gereja* / *Digital Discipleship Studio & Church Media Automation Partner*
- **Official Contact Channels:** WhatsApp `+62 819-4959-0814` (`https://wa.me/6281949590814`), Instagram `@suarstudio.co`
- **Voice & Tone:** Pastoral, editorial, warm, transparent, and trustworthy—avoiding generic AI-hype claims.

## Evidence on Hand

- 46-second vertical profile video: `public/video/suar-studio-promo.mp4` (`1080×1920`, H.264/AAC, 60fps).
- Carousel visual mockups for Adult, Youth, and Kids clips (`src/components/CylinderPhoneCarousel.tsx`).
- Interactive Monday 09:00 WhatsApp approval simulator (`src/components/WhatsAppDemo.tsx`).
- Existing design system documentation: `DESIGN.md` (authoritative for existing tokens/components).
- **Confirmed Absences (Do Not Fabricate):** No published church testimonials, named partner church logos, or live conversion benchmarks exist yet.

## Product Principles

1. **Pulpit Fidelity First:** Never paraphrase Scripture or sermon theology; anchor every clip and prompt to verbatim quotes and timestamps.
2. **Zero-Friction Church Sign-Off:** Keep weekly approval inside a single Monday 09:00 WhatsApp `"OK"` reply rather than requiring new tools.
3. **Honest Deliverable Boundaries:** Clearly separate active weekly deliverables (clips, Komsel A4 PDF, 5x WA devotionals) from Coming Soon/Waitlist items (Kids animation and future automations).
4. **Fair Regional Pricing:** Enforce IP-based separation between Indonesian domestic rates and international diaspora rates.
