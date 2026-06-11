# East End Student Window Cleaning — Build Plan

**Business:** Student-run D2D exterior window & eave cleaning, Toronto East End  
**Audience:** Homeowners (customers) + student salespeople (field app)  
**Constraint:** Must be maintainable by teenagers with minimal technical overhead

---

## Architecture Decision: One Codebase, Two Experiences

Recommend a **single repository, single domain** approach:

- `eastendwindows.ca` → customer-facing landing page
- `eastendwindows.ca/app` → D2D sales companion (no app store, works on iPhone & Android)

**Why combined:**
- One domain to manage (DNS, SSL, hosting)
- Shared assets (branding, photos, pricing data stored once)
- Simpler future upgrades — one place to edit prices
- The `/app` path is obscure enough to not need a password in MVP phase

---

## Hosting & Infrastructure

| Layer | Tool | Cost | Why |
|---|---|---|---|
| Hosting | **Cloudflare Pages** | Free | Global CDN, instant deploys from GitHub, free SSL |
| Code storage | **GitHub** (private repo) | Free | Version history, easy rollback, drag-and-drop file edits via web UI |
| Domain | `.ca` via Cloudflare Registrar | ~$14/yr | Canadians trust `.ca`; Cloudflare has cheapest renewal |
| Forms / data | **Google Sheets** (via Google Forms) | Free | No backend needed; founders can view leads instantly |
| Images / video | Cloudflare Pages (committed to repo) | Free | Keep under 25MB total for fast loads |

**Deployment:** Push to GitHub → Cloudflare Pages auto-deploys in ~30 seconds. No command line required once set up — founders can edit HTML files directly in GitHub's web editor.

---

## Tech Stack

**Plain HTML + CSS + vanilla JavaScript.** No frameworks, no build step, no `npm install`.

Why this matters:
- Any teenager can open a `.html` file and edit text
- No build tools to break or update
- Loads instantly on mobile (no React bundle)
- Easy to hand off to a new student in 10 minutes

When the business is ready to scale, migrating to a framework is straightforward — but there's no need until then.

---

## Phase 1: Customer Website (MVP — 1–2 days to build)

**Goal:** Look professional, generate WhatsApp leads, capture quote requests to Google Sheets.

### File Structure
```
/
  index.html          ← customer landing page
  style.css
  app/
    index.html        ← D2D sales app (Phase 2)
    app.js
  assets/
    photos/           ← before/after crew photos
    logo.svg
```

### Page Sections (top to bottom)

**1. Header / Hero**
- Headline: *"Clear Glass, Bright Futures."*
- Subheadline: *Toronto East End Student Window & Eave Cleaning — 100% of profits fund our university tuitions.*
- Two CTAs: `[💬 WhatsApp Quote]` (primary, green) + `[📋 Request a Time]` (secondary, outlined)
- Background: a crisp before/after photo of local Leslieville brick & windows

**2. Trust Bar**
- Three icons in a horizontal strip: 🏘️ Local Student Business | 💧 Eco Pure-Water Tech | ✅ 100% Satisfaction Guarantee

**3. Services & Pricing**
Simple card layout, three tiers:

| Package | What's included | Starting price |
|---|---|---|
| Exterior Refresh | All exterior glass + sill wipe | $TBD |
| Full Deep Clean | Interior + exterior, tracks, screens | $TBD |
| Full Premium | Deep clean + eaves/gutter flush | $TBD |

*Prices shown as "From $X" — exact quote via WhatsApp based on window count.*

**4. Social Proof**
- Before/after photo pair (local brick home)
- 2–3 short testimonials with first name + street (e.g., *"—Maria, Waverley Rd, The Beaches"*)
- Optional: embed a 30-second YouTube Short of the crew in action

**5. Service Area Map**
- Static image or embedded Google Map showing The Beaches, Leslieville, Riverside, East York, Leaside, The Kingsway
- "Serving Toronto East End — we come to you"

**6. Quote Request Form**
- Fields: Name, Phone/Email, Address, Window count estimate, Preferred timing
- Submits to a **Google Form** (pre-built, zero code) → saves to Google Sheets
- Founders get an email notification on every submission

**7. Floating WhatsApp Button**
- Sticky to bottom-right on mobile
- Links to `https://wa.me/1XXXXXXXXXX?text=Hi! I'd like a window cleaning quote.`
- Most leads will come through this — it's the fastest path to cash

**8. Footer**
- Instagram link (post crew photos + before/afters)
- WhatsApp
- "East End Toronto, ON | eastendwindows.ca"

### Mobile Optimization
- Single-column layout below 768px
- All tap targets ≥ 48px
- Hero image compressed to <200KB (use squoosh.app)
- Lighthouse mobile score target: >90

---

## Phase 2: D2D Sales Companion App (MVP — 2–3 days to build)

**Goal:** Give student salespeople everything they need in the field, eliminating WhatsApp back-and-forth with founders.

**Access:** `eastendwindows.ca/app` — bookmark on home screen. Works offline once loaded (add a service worker in Phase 2.1).

### Core Screens

**Home / Dashboard**
- "Today's pitch count: X" (stored in browser localStorage)
- Quick-access buttons: [Calculator] [FAQ] [Log a House] [Photo Capture]

**Pricing Calculator**
Interactive window counter:
- Tap + / − buttons for: Standard windows, Large/picture windows, Third-floor/ladder windows, Screens
- Auto-calculates three quotes (Exterior / Full / Premium) in real time
- Large "flip screen to show customer" button → fullscreen quote display
- Prices defined in a single `pricing.js` config file so founders can update one number

**FAQ Reference**
Searchable list of common objections and answers, e.g.:
- *"How long does it take?"* → 1.5–3 hrs depending on home size
- *"Do you go inside?"* → Only if customer requests Full package; we wear shoe covers
- *"Are you insured?"* → [founders to confirm and fill in]
- *"What's pure water tech?"* → Water filtered to 0 TDS so no spots or streaks
- *"Can I pay by e-transfer?"* → Yes, also cash. E-transfer to [address]

**Lead Logger**
Lightweight form to record each door knocked:
- Address (type or use GPS auto-fill)
- Outcome: [No answer] [Not interested] [Callback] [Booked!]
- Notes (free text)
- Photo capture (uses device camera via `<input type="file" capture="environment">`)
- Submit → posts to Google Sheets via a **Google Apps Script web hook** (a ~10-line script that accepts a JSON POST and appends a row — no server needed)

**Script & Pitch Cards**
- Swipeable cards with the door opener, objection responses, and the "anchor close" script
- Founders can update by editing a JSON file in GitHub

### Data Flow (Phase 2 MVP)
```
Salesperson fills lead form 
  → fetch() POST to Google Apps Script URL
  → Script appends row to "Leads" Google Sheet
  → Founders see leads in real time on phone/laptop
```
No database, no backend server, no monthly cost.

---

## Phase 3: Back-Office Expansion (Future — when you're ready)

These are not required now. Add them when Google Sheets feels cramped.

### 3A: Replace Google Sheets with Supabase (~1 week)
- **Supabase** (free tier) gives a real PostgreSQL database + REST API
- Same simplicity as Sheets for founders, but queryable and scalable
- Add a simple `/admin` dashboard (HTML + fetch calls to Supabase API)
- Shows: leads, booked jobs, revenue by week, neighbourhood heatmap

### 3B: Online Booking
- Embed **Calendly** (free tier) or **Cal.com** (open source, free)
- Customer picks a time slot → gets confirmation SMS/email
- Founders see bookings in a shared calendar

### 3C: Instant Digital Quotes & Receipts
- After D2D calculator generates a quote, salesperson taps "Send to Customer"
- App generates a simple PDF receipt (using jsPDF library) or a pre-formatted WhatsApp message
- Customer gets proof of the quote/booking on the spot

### 3D: Job Map for Crew
- Simple shared map (Google MyMaps, free) pinned with booked addresses
- Crew opens on phone to navigate to next job
- Later: upgrade to Supabase-backed map with status (pending / in progress / done)

### 3E: Customer Login Portal (longer term)
- Customers create an account to view job history, re-book, refer friends
- Built on Supabase Auth (free for small scale)

---

## What Needs to Be Decided Before Building

1. **Domain name** — `eastendwindows.ca`, `torontostudentwindows.ca`, or something else?
2. **Pricing** — exact numbers for the three service tiers (or use "From $X" placeholders for now)
3. **WhatsApp number** — which phone number do leads go to?
4. **Business name** — is it "East End Student Window Cleaning" or something shorter/branded?
5. **Photos** — any before/after shots yet, or should the site launch with a placeholder?
6. **Legal/insurance note** — what should the site say about liability coverage?

---

## Suggested Build Order

| Step | Time | Who |
|---|---|---|
| 1. Register domain + set up Cloudflare Pages + GitHub repo | 1–2 hrs | Founder (one-time setup) |
| 2. Build Phase 1 customer site | 1–2 days | Claude + founder review |
| 3. Set up Google Form + Sheet for leads | 30 min | Founder |
| 4. Build Phase 2 D2D app (calculator + FAQ + logger) | 2–3 days | Claude + founder review |
| 5. Set up Google Apps Script webhook | 1 hr | Claude writes it, founder pastes it |
| 6. Test on actual iPhones + Androids in the field | 1 weekend | Student team |
| 7. Iterate based on field feedback | Ongoing | — |

**Total to first usable version: roughly one week of part-time effort.**

---

## Content Needed From You

To start building Phase 1, the minimum needed is:
- Business name (confirmed)
- WhatsApp number
- At least one crew photo (even a selfie is fine for now)
- Price range for the three packages (even rough estimates)

Everything else (copywriting, layout, FAQ content) Claude can draft and you review.
