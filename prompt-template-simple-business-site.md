# Prompt Template: Build a Simple Business Website + Field App

Use this with Claude (claude.ai or Cowork). Fill in the bracketed sections, then paste the whole thing as your first message.

---

## The Prompt

I run a [type of business — e.g. window cleaning, lawn care, tutoring] called **[Business Name]**.

**Who we serve:** [Describe your customers in 1–2 sentences — e.g. homeowners in affluent Toronto neighbourhoods who want their windows cleaned]

**How we operate:** [Describe how the business runs — e.g. door-to-door student team, evenings and weekends, 5–6 people, WhatsApp for communication]

**Target area:** [City + specific neighbourhoods if relevant]

**Our situation right now:** [What tools/setup you currently use — e.g. just WhatsApp and phone, no website yet]

---

I need two things built:

### 1. A customer-facing website
- Start as a **static site** (no backend, no database) so it's cheap and easy to host
- Host on **Cloudflare Pages or GitHub Pages** (free)
- **Mobile-optimized** — most visitors will be on phones
- Sections to include: [list the sections you want, e.g. hero with tagline, services/pricing, testimonials, contact/quote form, service area]
- For now, use **placeholders** for: [list what you don't have yet — e.g. real photos, exact prices]
- The quote form should save to **Google Sheets** (via Google Forms or a simple webhook) — no paid backend
- Include a floating **WhatsApp button** linking to: [your WhatsApp number, or just say "placeholder for now"]
- Built in **plain HTML + CSS + JavaScript** — no frameworks, no build tools, so anyone can edit it

### 2. A field tool for my team (web app, not native app)
- Accessible at `[domain]/app` — no app store, works on iPhone and Android by bookmarking
- My team needs: [describe what they need in the field — e.g. pricing calculator, FAQ for common questions, lead logger, pitch scripts]
- Data from the field should save to **Google Sheets** — no paid backend
- Built in plain HTML/CSS/JS — self-contained single file

---

**Technical constraints:**
- Must be maintainable by [describe who will maintain it — e.g. two teenagers with no coding experience]
- Editable directly in GitHub's web UI (no terminal required after initial setup)
- Zero monthly cost to start
- Should be able to grow into [describe future needs — e.g. online booking, customer accounts, scheduling]

**Business name:** [Name]
**Tagline:** [Your tagline, or ask Claude to suggest one]
**WhatsApp number:** [digits only, e.g. 14161234567 — or say "placeholder"]
**Pricing:** [your prices, or say "use placeholder $TBD"]
**Photos:** [say "use placeholder" if you don't have them yet]

Please build the files and save them to my project folder. Also include a setup-notes file explaining how to deploy to Cloudflare Pages and connect the Google Sheets backend.

---

## Tips for Getting the Best Result

**The more context you give upfront, the less back-and-forth you'll need.** The sections above are the minimum — anything extra helps:

- Share any competitor sites you like ("I want something similar in feel to X")
- Mention your colour preferences or brand if you have one
- List specific objections or FAQs your field team gets — Claude will write them into the app
- Name the specific neighbourhoods or communities you serve — Claude will use real local references
- If you have a chat transcript with context (like a previous AI brainstorm), paste it in with the prompt

**What to say if you don't have something yet:**
- Photos → "use a placeholder with instructions for where to add the real image"
- Prices → "use $TBD with a TODO comment"
- Logo → "use text logo for now"

**After Claude builds it:**
- Open the HTML files directly in your browser to preview — no server needed
- Ask Claude to "tweak the colours," "change the hero text," or "add a section about X" and it'll edit the files in place
- When ready to go live, follow the setup-notes file it generates

---

## What You'll Get

- `site/index.html` — customer landing page
- `site/style.css` — all styles (edit variables at the top to retheme)
- `site/app/index.html` — field web app (self-contained)
- `site/setup-notes.md` — step-by-step deployment instructions + a checklist of TODOs before launch
