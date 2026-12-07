# Brief: Attendee hub for "Standing out when products look the same"

## 1. What to build

A single web page for the workshop attendees. It has **two modes**, and they share **one URL**:

- **During** (before the switch time): a light support space attendees glance at in the room.
- **After** (from the switch time): an archive and thank-you page they come back to.

The page switches mode by itself, based on the clock.

- **Workshop:** Thursday 3 December 2026, 15:00–17:00, Brussels (Europe/Brussels, UTC+01:00)
- **Switch to After:** `2026-12-03T17:30:00+01:00`
- **Audience:** about 7 founders and product people (B2B, most building with AI), in English, in person
- **Owner:** Alexis, Otto Creatives (design studio, Brussels)

The link is shared as a **QR code in the room** and again in the **thank-you email**. Attendees should only ever need this one link.

## 2. Principles

- **Less screen time.** The workshop is about stepping away from screens. During mode is something people glance at, not a place they work in. Keep it short, calm and quick to scan.
- **Mobile first.** Most attendees will open it on their phone from the QR code. It must also work well on a laptop.
- **Attendee-facing only.** Never show facilitator material: no script, no speaker notes, no timing tool, no "Key choices and why".
- **Same style as Alexis's existing hubs** (Otto branding, see section 6).

## 3. Mode logic

- Compare the device clock with the switch time: before = During, after = After.
- Add a URL override for testing and previewing: `?mode=during` and `?mode=after`.
- Re-check the time every minute so a page left open switches without a reload.
- No live "current step", no facilitator controls, no backend.

## 4. Content: During mode

Order, top to bottom:

1. **Welcome header.** Workshop title, date, one line saying this page is there when needed: "Keep this page for when you need it. The rest happens on paper and around the table."
2. **Program.** The full program as a simple list (start time, title, duration, Learn/Work/Break tag), with no live highlighting. Show real clock times starting at 15:00.
   > ⚠️ **To confirm with Alexis before building:** the last saved program is a 4-hour version (12 blocks). The workshop is now 2 hours (15:00–17:00). Ask Alexis for the 2-hour program. Don't reuse the 4-hour one.
3. **Assets.** Four tiles, each opening a full-screen view (a dialog on mobile) with a download button:
   - Product Personality Sheet: blank plus the Slack example
   - Journey map: blank plus the Slack example
   - Principle cards: 10 double-sided cards that can be flipped
   - Prompt for AI tools, with a **Copy** button
4. **Concepts in 1 minute.** Short explainers, which can be expanded (accordion). Use the 8 "Learnings" from the existing After page (see section 8). Attendees should be able to read one in under a minute.

## 5. Content: After mode

Order, top to bottom:

1. **Thank-you message** (draft below; Alexis can edit it).
2. **What you leave with:** a Product Personality Sheet, **the full deck of design principles and knowing how to use it**, an improved product moment, and a method to repeat with your team.
   - Don't say attendees leave with "2–3 cards" or "an assumption to validate". Alexis explicitly corrected both.
3. **Learnings:** the same 8 concepts.
4. **Repeat it with your team:** the 4-step method (from the existing After page).
5. **Tools:** the same 4 assets as During mode, with blank versions to download.
6. **Slides:** a placeholder ("The slides are on their way. We'll add them here shortly.") that's easy to swap for a PDF or a link later.
7. **Go further:** the curated sources list from the existing After page, unchanged.
8. **Feedback:** an embedded **Tally** form, currently a placeholder (see section 7).

Draft thank-you message:
> Thanks for spending the afternoon with us. Everything from the workshop is here: the ideas, the tools you used, and good sources to go further. And if you have two minutes, tell us how it went. It really helps us make the next one better.

## 6. Visual style (Otto)

Match the existing pages exactly:

- **Fonts:** headings in `'Roc Grotesk', 'Archivo Narrow', Archivo, sans-serif` (h1/h2 weight 700, h3/h4 weight 600). Body in `'Source Sans 3'`, 18px, line-height 1.55. Load Source Sans 3, Archivo and Archivo Narrow from Google Fonts.
- **Light tokens:** `--bg #FFFFFF`, `--surface #F7F7F7`, `--surface-2 #EEEEEC`, `--ink #1A1A1A`, `--body #3A3A37`, `--muted #6B6B68`, `--line #E6E6E3`, `--blue #A0D5F7`, `--blue-ink #1A5A85`, `--blue-soft #E8F4FD`
- **Dark tokens** (follow `prefers-color-scheme`): `--bg #161616`, `--surface #202020`, `--surface-2 #2A2A28`, `--ink #F2F2F0`, `--body #D2D2CE`, `--muted #A3A39F`, `--line #30302E`, `--blue-ink #A0D5F7`, `--blue-soft #1C2A34`
- **Shapes:** large rounded cards (radius 18–28px) on `--surface`, pill buttons (radius 999px) in `--blue` with `#1A1A1A` text, ghost buttons with a 1px `--line` border, and a light-blue pill "eyebrow" above the hero title
- **Layout:** sticky top bar with the Otto logo on the left and section links as pills on the right. Max width 1080px. Big hero h1 (`clamp(44px, 7vw, 84px)`). Sections separated by 1px lines.
- **Logo:** Otto wordmark SVG, fill `#A0D5F7`. Copy it from the existing After page.
- **Accessibility:** visible focus rings, 44px minimum touch targets, `prefers-reduced-motion` respected, safe-area insets for iOS

## 7. Integrations and placeholders

- **Tally (placeholder):** build the embed so Alexis only has to paste a form ID. Use Tally's standard embed (`<iframe data-tally-src="https://tally.so/embed/FORM_ID?alignLeft=1&hideTitle=1&transparentBackground=1&dynamicHeight=1">` plus `https://tally.so/widgets/embed.js`). Until there's an ID, show a friendly "Feedback form coming soon" block. Make sure the host allows the iframe and script (CSP).
- **Slides:** placeholder (see section 5).
- **Downloads:** the PDFs are ready in `assets/pdf/` (see section 8). Link the download buttons to them. The existing After page still shows "PDF coming soon": replace those with the real files.

## 8. Source material (all in this package)

Everything needed is in this folder. You don't need to open any claude.ai link.

| File | Use it for |
|---|---|
| `reference/after-the-workshop.html` | **Main base.** Full style, header, hero, the 8 Learnings, 4-step method, Slack examples for the sheet and journey map, the 10 cards with flip behaviour, prompt with copy, Go further sources, logo SVG |
| `reference/presenter-hub-DO-NOT-PUBLISH.html` | Facilitator page. Use **only** the program list layout (Learn/Work/Break dots). Never copy its script, "Key choices" or timing content, and never deploy this file. |
| `assets/pdf/personality-sheet-blank.pdf` | A4, blank Product Personality Sheet (download) |
| `assets/pdf/personality-sheet-slack-example.pdf` | A4, filled-in Slack example |
| `assets/pdf/journey-map-blank.pdf` | A3 landscape, blank journey map (download) |
| `assets/pdf/journey-map-slack-example.pdf` | A3 landscape, filled-in Slack example |
| `assets/pdf/principle-cards.pdf` | A6, 20 pages: the 10 cards, side A then side B for each |
| `assets/img/*.png`, `assets/img/cards/card-01-a.png` … `card-10-b.png` | Preview images (2x) of the sheets and every card face, for thumbnails or the card viewer |
| `assets/logo/otto-blue.svg`, `otto-black.svg` | Otto logo |

Note: the Slack journey example PDF marks **step 2** as the moment to improve, while the After page text says **step 3**. Ask Alexis which one is right and align both.

Fonts: headings use Roc Grotesk, a licensed font that isn't included. If the studio's website already loads it, use it; otherwise the Archivo fallback is fine.

**AI prompt (exact wording):**
> Here's a photo of my Product Personality Sheet. Turn it into a Markdown file I can reuse as context. Keep my words, and don't add traits or examples I didn't write.

**The 10 cards (side A / side B):** Guide every step / Let them explore · Explain as you go / Stay out of the way · Quiet by default / Expressive by default · Careful over fast / Fast over careful · Show only what matters now / Show everything at a glance · Do it for them / Keep them in control · Speak like an expert / Speak like a friend · Follow familiar patterns / Do it our own way · Exact numbers / Human numbers · Celebrate the wins / Keep it understated

**Slack examples** must always be labelled as "our reading of what anyone can observe in Slack, not Slack's official guidelines".

## 9. Delivery and hosting

- **Hosted on the studio's own subdomain:** `workshop.ottocreatives.com`
- **Suggested structure:** one folder per workshop, e.g. `workshop.ottocreatives.com/standing-out/`, so future workshops can live alongside it. The root can stay empty or later become an index. Confirm the slug with Alexis.
- **Build:** a static page (HTML, CSS, JS, assets folder for PDFs and images). No backend, no framework required. Keep the workshop content (program, concepts, cards, sources) in one clearly separated data block or JSON file, so the hub can later become a template for other workshops.
- **Before deploying, ask Alexis:** where ottocreatives.com is hosted (Webflow, Netlify, Vercel, other), who manages the DNS, and whether a repo already exists. Set up the subdomain (DNS record and HTTPS) accordingly.
- **No indexing:** add `<meta name="robots" content="noindex">`; the page is for attendees, not search engines.
- **Deadline:** it must be live and tested on a phone before **Thursday 3 December, 15:00**.
- After deploying, generate a **QR code** (PNG and SVG) for the final URL, for a slide or a printed card.

## 10. Before handing back, check

- [ ] `?mode=during` and `?mode=after` both render correctly; with no parameter, the mode matches the Brussels time
- [ ] Works at 375px wide (phone) and on desktop, in light and dark mode
- [ ] Dialogs open and close (including with Esc), cards flip, prompt copies
- [ ] No facilitator content anywhere
- [ ] Program shows the confirmed 2-hour version starting at 15:00
- [ ] Placeholders (Tally, slides, PDFs) are clearly marked and easy to replace

## Open items for Alexis

1. The 2-hour program (titles, durations, Learn/Work/Break)
2. Step 2 or step 3 as the moment in the Slack journey example
3. Where ottocreatives.com is hosted, who manages the DNS, and the URL slug
4. Tally form ID (can come later)
5. Slides (can come later)
