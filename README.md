# Elite Masquerade – Event & Membership Website

**Live demo:** [elite-masquerade.vercel.app](https://elite-masquerade.vercel.app)

Website for a private masquerade society in Lavington, Nairobi: weekly themed event nights, tickets, memberships, a boutique and an **AI concierge** that answers questions and adds items to the visitor's order.

## Features
- **Event calendar** that rotates themes weekly (with a fixed Halloween night) and live countdowns computed in Nairobi time, so static pages never go stale
- **Tickets, memberships and boutique** sharing one order bag and a checkout (test mode in phase 1)
- **AI concierge** (Claude API) with read-only tools over the site data, rate limiting and safe fallbacks; it can suggest **Add to order** buttons but never takes payment
- **Ticket pages** with unique codes, private-event enquiries, house rules, FAQ and legal pages
- Motion-rich, responsive UI with SEO metadata, sitemap and Open Graph image

## Tech stack
Next.js 16 (App Router, Turbopack) · React 19 · TypeScript · Tailwind CSS v4 · motion · Anthropic Claude API · Vercel

---

## Developer guide

### Run it

```bash
cp .env.example .env.local   # add ANTHROPIC_API_KEY for the concierge
npm install
npm run dev                  # http://localhost:3000 (or: npx next dev -p 3200)
npm run build && npm start
```

### Where things live

| What | File |
|---|---|
| Brand tokens, fonts, keyframes | `src/app/globals.css`, `src/app/layout.tsx` |
| Site name, contact, partner link, `samplePricing` flag | `src/lib/site.ts` |
| Theme nights (copy, programme, dress code) | `src/lib/themes.ts` |
| Weekly rotation + Halloween rule, countdown maths | `src/lib/calendar.ts` |
| Ticket tiers + memberships (**sample prices**) | `src/lib/packages.ts` |
| Boutique catalogue (**sample items**) | `src/lib/boutique.ts` |
| Experiences, house rules, FAQ, private events | `src/lib/content.ts` |
| Video slots (placeholders until `src` is set) | `src/lib/videos.ts` + `video-plan.md` |
| Concierge: prompt, tools, API route | `src/lib/concierge/*`, `src/app/api/concierge/route.ts` |
| Order bag (tickets, boutique, membership) | `src/components/bag/*` |

### How the calendar works

Every Saturday is an event night. Themes follow `rotation` in `calendar.ts` week by week from
7 Nov 2026 and loop forever. The last Saturday of October is always the Halloween Masquerade.
All dates and countdowns are computed in the browser (Nairobi time, doors 19:30), so static
pages never go stale.

### Concierge

`POST /api/concierge` runs Claude (`claude-opus-5-5`, low effort, server-side refusal fallback)
with read-only tools over the site data. It can put **Add to order** and page-link buttons under
its replies. It never takes payment; checkout does. Simple per-IP rate limit, 1,500 characters per
message, last 30 turns.

### Demo limitations (phase 1)

- **Payments are not connected.** Checkout runs in a clearly labelled test mode, stores the order in
  the browser and shows a test ticket. Phase 2: Supabase orders + Paystack (M-Pesa + cards) +
  webhook confirmation + signed QR tickets + admin (events, prices, stock, door check-in).
- Prices, boutique items, the domain, contact details and the games-site URL are placeholders
  (marked `TODO` in `src/lib/site.ts`).
- Videos are animated placeholders; see `video-plan.md`.
- Legal pages are drafts for the client to approve.
