# Purchase Terms + Refunds & Returns: CEO review pack (DRAFT, 2 Jan 2027)

**Status: DRAFT. Not published, not deployed, not pushed. Not legal advice.** Prepared by CLD for the CEO's request of 2 Jan 2027
("Prepare the updated purchase terms and refund pages for my review. Do not publish them yet."), then for counsel.
Branch `v2-terms-review` (local only), from `v2-terms-hc125` 179cf56 (itself from `v2-terms-draft` bd6786c).
The live site (`main` d497dab = legal.daycasion.com, verified byte-identical by HTTP GET on 2 Jan) is untouched.
No Stripe setting, production data or live page was changed.

**Update 2 Jan 2027 (later): the CEO's ten final decisions of 2 Jan 2027 are applied** (section 0). The Option A/B boxes and
the CEO notes they resolve are removed; everything they don't settle stays flagged in red and is listed in section 3.
Gift expiration facts and the unresolved legal requirements per gift type are in `GIFT_EXPIRATION.md` (not for publication).

**Update 2 Jan 2027 (final): the CEO's final decisions recorded as established product contracts are applied** (section 0b).
They are settled: no re-confirmation of previously approved pricing or policies is requested. The open items they settle
are removed from section 3; what remains there is genuinely undecided (mostly counsel / CPA) or an operational check.

## 0. CEO decisions of 2 Jan 2027: where each is applied

| # | Decision (summary) | Where |
|---|---|---|
| 1 | Paid gifts final sale, except where legally required or DayCasion can't fulfill the gift | Purchase Terms §8; Refunds §4 (Option A/B box removed) |
| 2 | No change-of-mind cancellations or refunds after final approval and submission to RPI | Refunds summary + §1 (N2 option box removed; "before submission" left open) |
| 3 | Governing law Wyoming | Purchase Terms §13 points to Terms §15 (Wyoming); Tennessee flag removed; notes P5 closed |
| 4 | Damage: 3 days from delivery, photos; not 14 days; consumer rights preserved | Refunds summary + §2 (non-waivable-rights sentence added) |
| 5 | Lost shipments: evidence-based investigation (tracking + shipping records); free replacement or refund for verified fulfillment failures; staff approval; no automatic replacement on a claim alone | Refunds summary + §3 (60-day window kept: existing configured value, 31 Dec item 6) |
| 6 | No change-of-mind returns for personalized books; remedies preserved | Refunds §1 |
| 7 | January Launch Special $59.99 through 31 Jan 2027; $69.99 from 1 Feb; identified on every surface | Purchase Terms §3 (exact wording; checkout-start rule kept); activation step 3 label "January Launch Special" (v2-dev `fb109f86`, not applied) |
| 8 | eBooks final sale upon delivery, legal exceptions; customers keep their PDF | Purchase Terms §11, §12; Refunds §5 (access-ends-on-refund sentence removed; online access after refund left open) |
| 9 | Corporate: 50% non-refundable deposit contract, $45.99 per sponsored book, min 10, max 80 pages | Purchase Terms §2, §10; Refunds §6 |
| 10 | Paid gift $77.98 incl. standard shipping, excluded from the launch special; other prices unchanged | Purchase Terms §2, §3, §8 ($67.98 removed); activation step 3 on v2-dev (gift = fixed $69.99 + $7.99, no promotion; `fb109f86`, not applied) |

## 0b. CEO final decisions of 2 Jan 2027 (established product contracts): where each is applied

Verbatim: "ScrapCasion hardcover: $59.99 January Launch Special through January 31; regular price $69.99 beginning
February 1, 2027. Life Story hardcover: $69.99, excluded from the January promotion. Life Story softcover: $29.99.
Shipping: $7.99. Paid gifts: $77.98 including shipping, excluded from the promotion. All other approved pricing and
purchase contracts remain unchanged. Sales tax is additional where applicable. Gift purchases are final unless DayCasion
cannot fulfill the gift or a refund is legally required. Once a customer submits their approved book, no cancellation or
change-of-mind refund is permitted, regardless of whether RPI has received the order. Existing lost, damaged and
unfulfilled order protections remain unchanged."

| Decision | Where |
|---|---|
| ScrapCasion hardcover $59.99 January Launch Special through Jan 31 (11:59 PM ET); $69.99 from Feb 1, 2027 (Keepsakes Year in Review follows it: established) | Purchase Terms §2 table (price cells now state both), §3 |
| Life Story hardcover $69.99, excluded from the promotion | §2 table (flag removed), §3 scope and "Not included" (flag removed). Engineering: v2-dev gives the Life Story hardcover its own promotion product so the special can never apply to it (not applied) |
| Life Story softcover $29.99 ($0.15 per page above 100, up to 600: the configured values, unchanged) | §2 table (flag removed) |
| Shipping $7.99 per copy | §2 (provisional flag removed); §10 corporate shipping flag removed |
| Paid gifts $77.98 incl. shipping, excluded from the promotion (one hardcover up to 80 pages) | §2, §3, §8 (80-page flag removed) |
| Sales tax additional where applicable | §2 intro, §3, §5 first sentence, §11 |
| Gift purchases final unless DayCasion cannot fulfill the gift or a refund is legally required | Purchase Terms §8 "Final sale"; Refunds summary + §4 (exact sentence) |
| No cancellation / change-of-mind refund once the customer submits the approved book, regardless of RPI receipt | Refunds summary + §1 (replaces "after final approval and submission to the printer"; the before-submission box removed); Terms 6A.1 wording given in the §1 box for the Section 4 Terms draft |
| Existing lost, damaged, unfulfilled protections unchanged | Refunds §2 (3 days from delivery with photos; 14 days from shipment without a delivery date: the existing step 4 value, confirmation flag removed), §3 (60 days, evidence, staff approval), §7 |
| All other approved pricing and contracts unchanged | Corporate (50% non-refundable deposit, $45.99, min 10, max 80 pages), personal Gatherings ($34.99 up to 50 pages + $0.80, max 80: flag removed), eBooks ($9.99, final on delivery, PDF kept; D-6 flag removed), Wyoming, complimentary gifts as implemented |
| Scope: printed Keepsakes paid through Stripe are covered by these terms (the CEO set their prices as purchase contracts) | Purchase Terms intro (flag removed) |

Gift expiry is **not** decided: §8 "Validity" and §9 now carry the `GIFT_EXPIRATION.md` §5.1 / §5.2 wording as a visibly
marked **DRAFT FOR COUNSEL**, and §8 is marked "applies when gift purchases open". The five-year sentence is removed, so the
page no longer promises any paid-gift term as settled.

| File | What |
|---|---|
| `purchase-terms.html` | Purchase Terms (website / Stripe purchases). Drop-in page in the live site's HTML and styling, with a DRAFT banner and `noindex` |
| `refund.html` | Refunds, Returns & Replacements. Same format |
| `REVIEW.md` | This file (not for publication) |
| `purchase-terms-draft.html` | The earlier draft (hc125). Superseded by `purchase-terms.html`. Kept in history; don't carry it into the publication commit |

Previews (PDF + PNG) are saved outside the repository so they can never be deployed:
`~/DayCasion/legal-review/v2-terms-final_2027-01-02b/` (after the final decisions of 2 Jan 2027; the earlier sets
`~/DayCasion/legal-review/v2-terms-final_2027-01-02/` and `~/DayCasion/legal-review/v2-terms-review_2027-01-02/` are kept).

| `GIFT_EXPIRATION.md` | Gift expiration facts and unresolved requirements: paid, complimentary, charitable (not for publication) |

## 1. Summary of each page

**Purchase Terms** (`purchase-terms.html`):
- **Scope:** purchases paid to DayCasion LLC through Stripe: ScrapCasion books and copies, family Gathering books, gifts,
  printed Keepsakes, eBooks (at launch) and company invoices. App Store / Google Play purchases stay under Subscriptions.
- **§1** No subscription needed: a free account is enough to buy a book; gift buyers need no account.
- **§2** Product and price table:
  - hardcover 12.5 × 10.625 landscape, 80 pages included, 20–300 pages, +$0.80 per page: $69.99 regular from
    Feb 1, 2027, $59.99 January Launch Special (standalone ScrapCasion, Year in Review);
  - Life Story hardcover $69.99, never in the special;
  - Life Story softcover $29.99;
  - family Gathering $34.99 up to 50 pages, +$0.80 per page, up to 80 pages;
  - gift $77.98 including standard shipping (no launch special);
  - corporate $45.99 per sponsored book, minimum 10, up to 80 pages;
  - eBook $9.99;
  - shipping $7.99 per copy. Sales tax is additional where applicable.
- **§3** "January Launch Special: $59.99 through January 31, 2027 (11:59 PM ET). Regular price $69.99 beginning February 1,
  2027." From commercial go-live.
  - Checkout-start rule, with the roughly 30-minute session.
  - Excludes Life Story hardcovers ($69.99), gifts ($77.98), Gathering books, company books, softcovers and eBooks.
- **§4** US only: books to the contiguous 48 states + DC; eBooks need a US billing address; invoices a US bill-to.
  Delivery estimates only.
- **§5** Sales tax is calculated at checkout where DayCasion must collect it (delivery address for books, billing address
  for eBooks). No tax on a gift purchase: DayCasion pays at redemption.
- **§6** Payment:
  - Stripe: card, Apple Pay, Google Pay and Link;
  - statement descriptor DAYCASION;
  - Stripe receipt;
  - companies pay by Stripe card invoice or bank transfer.
- **§7** Made to order from the approved preview. Approved-content errors aren't defects. Print-variation sentence.
- **§8** Purchased gifts:
  - 80 pages plus shipping;
  - marked "applies when gift purchases open";
  - validity: DRAFT FOR COUNSEL (`GIFT_EXPIRATION.md` §5.1: no expiry, 45 days after redemption as a pause, comparable
    book or refund, no cash value); not decided;
  - final: unless DayCasion cannot fulfill the gift or a refund is legally required (→ Refunds page §4).
- **§9** Complimentary gifts: DRAFT FOR COUNSEL (`GIFT_EXPIRATION.md` §5.2), describing today's implementation: code expires
  on its stated date (normally 1 year), 45 days after redemption, staff may reopen editing.
- **§10** Companies:
  - eligible organizations;
  - $45.99 per book, minimum 10 ($459.90), $7.99 shipping per book;
  - 80 pages, no extras;
  - separate hosting fee (corporate Gatherings only);
  - corporate Gathering: 50% non-refundable deposit (existing contract), subject to law; Corporate Gifting paid in full in
    advance; paid in full before books are available;
  - the signed agreement prevails.
- **§11** eBooks (effective at launch): $9.99, website only, watermarked preview, PDF, personal use; final sale upon delivery
  subject to legal exceptions; the customer keeps the PDF.
- **§12** Disputes: contact us first; online eBook access or an unredeemed gift code may be paused during a dispute (never a
  PDF the customer has).
- **§13** Governing law: Wyoming, via Terms of Use §15 (CEO decision 3; no arbitration, no class waiver).
- **§14** Privacy pointer: printer, Stripe, gift data.
- **§15** Changes.
- **§16** Contact.

**Refunds, Returns & Replacements** (`refund.html`):
- Summary box.
- **§1** No change-of-mind returns; once the customer submits the approved book, no cancellation or change-of-mind refund,
  regardless of whether the printer has received it; gifts final (two exceptions) and delivered eBooks final sale; remedies
  in §2, §3, §7, §10 preserved. Terms 6A.1 wording for the Section 4 Terms draft given in the §1 box.
- **§2** Damaged or defective printed books (every printed book):
  - email info@ with photos within 3 days from the carrier's delivery date (14 days from shipment without a delivery date:
    the existing protection); non-waivable consumer rights preserved;
  - no return; keep the book and packaging until the review ends;
  - staff review; free reprint from the approved files; refund if a reprint isn't possible or the law requires it;
  - exclusions: approved-content errors and normal print variation.
- **§3** Never arrived: report within 60 days of shipping; investigation using carrier tracking and shipping records; staff
  approval; free replacement or refund for a verified fulfillment failure; no automatic replacement on a claim alone.
- **§4** Purchased gifts: "Gift purchases are final unless DayCasion cannot fulfill the gift or a refund is legally
  required."; non-redemption isn't a reason; payment errors corrected.
- **§5** eBooks (at launch):
  - final sale upon delivery, subject to legal exceptions; the customer keeps the PDF;
  - correct and re-deliver a defective eBook; refund if correction isn't possible, or if the eBook can't be made.
- **§6** Company programs: per the agreement; the corporate Gathering 50% deposit non-refundable (subject to law); allocations
  prepaid; damaged books replaced.
- **§7** Payment errors and orders DayCasion can't fulfil: refunded.
- **§8** How refunds are paid: original method, tax included, bank timing.
- **§9** App Store / Google Play purchases → Subscriptions policy.
- **§10** Non-waivable rights; FTC Mail Order Rule cancellation right.
- **§11** Contact.

## 2. Facts verified against the sources (and where they differ from the request)

| Fact | Source | Note |
|---|---|---|
| Hardcover format, 80 pages included, 20–300 pages, $0.80 per page, $69.99 | DECISIONS.md §1–2; `hardcover_standard/commerce` activation step 3 | matches |
| Promotion $59.99, start at go-live, end 31 Jan 2027, 11:59 PM ET | DECISIONS addendum (31 Dec) item 2; addendum 2 §4; addendum 9 §2 | matches. The Stripe session may expire up to 31 minutes after the end (`session_grace_minutes`). A preview doesn't lock the price |
| Promotion scope: Keepsakes hardcover and standalone; **not** the consumer gift, Gathering, corporate, softcover or eBooks | CEO decision 10 (2 Jan); activation step 3 changed on v2-dev `fb109f86` (not applied) | the commerce README (30 Dec) included the gift; superseded |
| Corporate $45.99, minimum 10 / $459.90, **capped at 80 pages** | DECISIONS §3; addendum (31 Dec) item 3 | the request didn't mention the 80-page cap; included |
| Personal Gatherings $34.99 **up to 50 pages + $0.80 per page above 50**, max 80 pages, $7.99 per copy | Section 8 README (owner, 18 Dec); commerce README §5; established contract (2 Jan) | **closed** |
| Softcover $29.99 / 100 pages / $0.15 per page / 600 pages | CEO final decision 2 Jan ($29.99); commerce README (page figures unchanged) | **closed** |
| Shipping $7.99 per copy | CEO final decision 2 Jan | **closed** |
| Life Story hardcover $69.99, excluded from the special | CEO final decision 2 Jan; v2-dev engineering change (own promotion product, not applied) | **closed** |
| US only; contiguous 48 + DC; Canada deferred | PRODUCT_READINESS D-3, P-6; memory 30 Dec | matches |
| Tax: exclusive prices, Stripe Tax Basic, TN registration | Stripe LIVE_ACCOUNT §1; sales-tax design | TN effective date (Q10) unknown |
| Gift purchase untaxed; DayCasion pays at redemption | Stripe audit §2 row "Paid consumer gift"; gifting design (A) | matches |
| Purchased gifts 5 years (31 Dec config); complimentary 365 days; 45-day window | addendum (31 Dec) item 5; consumer-gifting README; hc125 draft | the page no longer states 5 years: paid-gift validity is DRAFT FOR COUNSEL (`GIFT_EXPIRATION.md` §5.1 Option A); complimentary as implemented |
| Gift refund rule | CEO final decision (2 Jan): "Gift purchases are final unless DayCasion cannot fulfill the gift or a refund is legally required."; step 4 `refund_rule = legal_only` | **closed**; gift-page checkbox and purchaser email being aligned on v2-dev (not deployed) |
| Damage window | CEO decisions (2 Jan): 3 days from delivery, photos, consumer rights preserved; existing protections unchanged (14 days from shipment without a delivery date = step 4 value); production still 30 days (2 Jan read) | **closed**; never arrived 60 days from shipping kept |
| Cancellation | CEO final decision (2 Jan): no cancellation or change-of-mind refund once the customer submits the approved book, regardless of RPI receipt | **closed**; Section 4 Terms draft 6A.1 must match when published |
| eBooks $9.99, website only, at launch; messaging hidden until launch | addendum (31 Dec) item 4 (D-6 confirmed); addendum 9 §3 | section marked "effective at eBook launch" |
| Payment methods: card, Apple Pay, Google Pay, Link | STRIPE_AUDIT row 8 / C4 (target configuration) | live setting not verified |
| Descriptor DAYCASION | STRIPE_AUDIT row 4 / C2; CEO decision 29 Dec | CEO-reported; not API-verified |
| Corporate invoices: card only in Stripe, or bank transfer | STRIPE_AUDIT row 22; Section 8 README | the draft says "bank transfer if its signed agreement allows it" |
| Governing law | CEO decision 3 (2 Jan): Wyoming; live Terms §15 | **closed** |
| Gift = $77.98 incl. standard shipping, 80 pages | CEO decisions (price; excluded from promotion); step 3 (`consumer_gifts.pages` 80, `book_cents` 6999 = the regular hardcover, `consumer_gift.price = config`) | **closed** |

## 3. Open items the 2 Jan decisions don't settle (genuinely undecided only)

Closed by the CEO's final decisions of 2 Jan 2027 and removed from this list: cancellation before submission, the damage
fallback, the gift page count, the Life Story hardcover in the special, the promotion start/delay revisit, the family
Gathering / softcover figures, shipping $7.99, the Keepsakes scope, the eBook D-6 web price, the replacement details (R3).
The lost-shipment edge cases (wrong address, "tracking says delivered") are staff guidance under the evidence-based,
staff-approved process, not a policy decision.

**CEO** (small, genuinely undecided)
1. **Shipping on a partial refund** (Refunds §8): whether shipping is refunded when only one book of an order is refunded.
2. **eBooks:** whether online reading / share links continue after a legally required refund or a lost dispute (the
   PDF is settled; the build ends online access); publish Purchase Terms §11 / Refunds §5 at launch or as "coming soon".
3. **Corporate hosting-fee amount** per program (only the $499 planning figure exists; C-3) and the family-Gathering
   hosting fee (P-4).
4. **Gift expiration** for paid gifts (Option A, no expiry, recommended; G-1) before paid gifts launch; the charitable
   code (Bully Ball 18) before 27 Feb 2027 (`GIFT_EXPIRATION.md` §5.3). Not a standalone-launch item.

**Operational checks (CEO Stripe Dashboard; not decisions):** payment methods (C4), descriptor (C2), Refunds email (C5),
policy links after publication (C11).

**Counsel**
1. Conspicuous no-refund / final-sale disclosure for made-to-order online sales in every state served (CA Civ. Code §1723,
   NY GBL §218-a), including the new "no cancellation once submitted" rule.
2. The 3-day damage window with the consumer-rights sentence; the 14-day no-delivery-date rule.
3. FTC Mail Order Rule: no shipping time is stated, so the 30-day default applies. Whether to state an estimate.
4. Gift certificates: the DRAFT FOR COUNSEL §8 / §9 wording and `GIFT_EXPIRATION.md` §7 (Reg E coverage, NY 9-year,
   FL / WA no-expiry, FL 3-year charitable minimum, WA no promotional exception, NY §396-i disclosures, 45-day window).
5. Digital content: eBook final sale upon delivery; access during a dispute; PDF licence.
6. Print-variation sentence and "approved-content errors aren't defects".
7. Corporate deposit (OD-8), the Corporate Gathering Agreement and Gifting Order Form (C-4, OD-7, OD-9).

**CPA / tax**
1. TNTAP effective date (Q10). The Stripe registration start date must match it.
2. Company-invoice tax (Q18 hosting fee; fix C-1 deposit/balance) before promising tax on invoices. Exemption-certificate process.
3. Unclaimed property for paid gift codes (`GIFT_EXPIRATION.md` P4 / G-6).

**Engineering prerequisites before these promises can be published** (not legal wording; v2-dev / FF Dev 3 work of
2 Jan 2027 is being prepared in parallel and is not deployed):
- Activation steps 3 + 4 run: prices, promotion, 3-day window, gift rule. Before that, production still shows
  30 / 60 days and the old prices ($39.99 / 50 pages; 2 Jan read).
- The Life Story hardcover excluded from the promotion in code (own promotion product; migration + step 3 change on v2-dev).
- `replacements.production.enabled` on, so damaged *paid* books can be reprinted in production.
- eBook redelivery tool on at eBook launch.
- The V2 app Keepsakes checkout sentence: "30 days" → "3 days" (FF Dev 3, `releases/v2/app_terms`).
- Gift page checkbox and purchaser email: "Gift purchases are final unless DayCasion cannot fulfill the gift or a refund
  is legally required."
- The standalone purchase acknowledgment ("after final approval and payment") aligned to "once you submit your approved book".
- "Regular price $69.99 beginning February 1, 2027" on every checkout surface; "Sales tax is additional where applicable."
- A purchase-terms link at each checkout (Studio standalone, Gathering order, gift page, eBook card, app Keepsakes),
  live only together with this page.
- Section 4 Terms draft 6A.1 / 6A.8 aligned to the submission rule before it is published.

## 4. Live pages that must change when these are published (aligned edits, not made)

| Live page | Current wording | Aligned edit needed |
|---|---|---|
| `terms.html` §6 | "Paid features are sold through the Apple App Store or Google Play." | Add: purchases paid to DayCasion on our websites (and printed books paid by Stripe) are governed by the Purchase Terms and the Refunds & Returns page, which form part of these Terms (the proposed sentence from the hc125 draft) |
| `terms.html` intro | lists the policies that form part of the Terms | add the Purchase Terms and Refunds & Returns |
| `terms.html` §2 | "a full-resolution original, which counts toward your storage" | wrong once step 4 runs (originals are outside the allowance, with a 100 GB ceiling) |
| `terms.html` §15 / §19, `index.html`, `privacy.html` operator line | Wyoming law / "Wyoming limited liability company" | none (CEO decision 3 = Wyoming) |
| `subscriptions.html` intro | "All purchases are made through the Apple App Store or Google Play" | scope it to in-app purchases; point to the Purchase Terms for website / Stripe purchases |
| `subscriptions.html` §8 | "Purchases are billed through Apple or Google." | same scoping; link the Refunds & Returns page |
| `subscriptions.html` §2 | originals count toward storage | as `terms.html` §2 |
| `subscriptions.html` §10 | "Products not yet available" | review (eBooks and printed books are now sold on the web) |
| `privacy.html` | "Payment itself is handled by Apple or Google"; covered sites omit books.daycasion.com; providers omit Stripe / Stripe Tax and the printing partner; no gift purchaser/recipient data; no order or tax-record retention | add all of these (the Section 4 Privacy draft in the backend repository is the base) |
| `support.html` "Plans and purchases" | "Refunds are handled by Apple or Google." | add: website purchases → Refunds & Returns; damaged books: email info@ with photos within 3 days after delivery |
| `index.html` | policy cards; "what you can buy" blurb | add cards for Purchase Terms and Refunds & Returns |
| every page's `<nav>` | 8 links | add "Purchase Terms" and "Refunds & Returns" (as in the drafts) |
| `ai.html` | covers only the YIR movie and the Eulogy | Keepsakes YIR book Story Director / introductions and eBooks (release policy check row 13) |
| `delete-account.html` | no book orders or gifts | what happens to open orders, gifts and tax records on deletion (Section 4 drafts) |

Outside legal.daycasion.com (for the same publication):
- books.daycasion.com checkout links;
- the gift-page checkbox;
- the ScrapCasion.com copy (corporate "up to 50 pages" → 80; "Sales tax is additional where applicable."; "January launch price" → "January Launch Special … Regular price $69.99 beginning February 1, 2027");
- the V2 app sentence;
- the MC / HR playbooks, already updated to 3 days on 31 Dec.

## 5. Stripe Checkout policy links (set only after counsel approval and publication; CEO Dashboard, audit C11)

Cloudflare Pages serves the pages without `.html` (a `.html` URL redirects with a 308), so use the canonical URLs:

| Stripe setting (Settings → Checkout and Payment Links → Policies, or Public details) | URL |
|---|---|
| Terms of service | `https://legal.daycasion.com/purchase-terms` |
| Refund and return policy | `https://legal.daycasion.com/refund` |
| Privacy policy | `https://legal.daycasion.com/privacy` (the updated version) |
| Support URL (Public details, C2) | `https://legal.daycasion.com/support` |

Then turn on "display policies" in Checkout. Optional code change (L7, separate authorization):
`consent_collection.terms_of_service = required`.

**Today** `https://legal.daycasion.com/purchase-terms` and `/refund` return the legal index page (a soft 200).
Don't link them before publication.

## 6. Publication checklist (when authorized; not now)

1. Counsel approves (including the DRAFT FOR COUNSEL gift wording, or §8 is published without any expiry language); the
   small §3 CEO items are answered; the text is finalized.
2. Remove the DRAFT banner, the red and dashed boxes and the notes tables.
3. `robots` → `index,follow`; set the effective dates.
4. Apply the §4 live-page edits in the same commit.
5. Leave `purchase-terms-draft.html` and `REVIEW.md` out of `main`.
6. Publish only together with activation steps 3 + 4 and the replacements switch.
7. Deploy with `deploy_site.sh legal`, with separate CEO authorization.
8. Set the Stripe links (§5).
