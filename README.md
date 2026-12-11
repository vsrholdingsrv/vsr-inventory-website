# VSR Inventory — client website (standalone)

Public brochure site for VSR Inventory. Static only: one `index.html`, no build step,
no server, no data collection. The enquiry form opens the visitor's email app
(mailto: vsrholdingsrv@gmail.com) — nothing is sent from the page itself.

Content is the Dec 9, 2026 refresh of the Muse-hosted site (build e463ceaa):
hero + Jan 5, 2027 Verifone discovery-call status, simulated live demo, How it works,
9-step launch playbook, 6 core + 8 December 2026 features, Commander status timeline,
BNK Oil pilot, pricing (Core $49–$79 / Pro $99–$149, launch hypothesis), contact.

Honest lines preserved throughout: the live Commander connection is still in
progress, the demo runs on a simulated feed, BNK Oil is a pilot, not a paying
customer, and pricing is a hypothesis confirmed in writing before switch-on.

## Hosting: GitHub Pages (live since Dec 9, 2026)

Public repo `vsrholdingsrv/vsr-inventory-website`, Pages enabled (Deploy from
branch, main, root). Public link: `https://vsrholdingsrv.github.io/vsr-inventory-website/`.
Anyone with the link can read the page — and anyone can also read the site's code.
Render was skipped (sign-in card unanswered Dec 9); the app repo also holds a
copy of the site in its `website/` folder (commit 9b8125c).

## Images

`images/hero-aisle.jpg` — bright store aisle (Pexels), used as the hero
background under a dark overlay. `images/pilot-store.webp` — generic gas
station + convenience store (stock), shown in the pilot section as an
illustrative photo, captioned as not a photo of BNK Oil. Both are stock
imagery for illustration; the footer says so.

## Updating it

Edit `index.html` and re-push. Keep the Commander-status language, the pricing
disclaimer, the BNK Oil facts, and the contact details exactly as written unless
Rudrasaiprasad approves a change.
