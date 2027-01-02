# Purchase Terms + Refunds & Returns: CEO review pack (DRAFT, 2 Jan 2027)

**Status: DRAFT. Not published, not deployed, not pushed. Not legal advice.** Prepared by CLD for the CEO's request of 2 Jan 2027
("Prepare the updated purchase terms and refund pages for my review. Do not publish them yet."), then for counsel.
Branch `v2-terms-review` (local only), from `v2-terms-hc125` 179cf56 (itself from `v2-terms-draft` bd6786c).
The live site (`main` d497dab = legal.daycasion.com, verified byte-identical by HTTP GET on 2 Jan) is untouched.
No Stripe setting, production data or live page was changed.

**Update 2 Jan 2027 (later): the CEO's ten final decisions of 2 Jan 2027 are applied** (section 0). The Option A/B boxes and
the CEO notes they resolve are removed; everything they don't settle stays flagged in red and is listed in section 3.
Gift expiration facts and the unresolved legal requirements per gift type are in `GIFT_EXPIRATION.md` (not for publication).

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

| File | What |
|---|---|
| `purchase-terms.html` | Purchase Terms (website / Stripe purchases). Drop-in page in the live site's HTML and styling, with a DRAFT banner and `noindex` |
| `refund.html` | Refunds, Returns & Replacements. Same format |
| `REVIEW.md` | This file (not for publication) |
| `purchase-terms-draft.html` | The earlier draft (hc125). Superseded by `purchase-terms.html`. Kept in history; don't carry it into the publication commit |

Previews (PDF + PNG) are saved outside the repository so they can never be deployed:
`~/DayCasion/legal-review/v2-terms-final_2027-01-02/` (after the CEO decisions; the earlier set
`~/DayCasion/legal-review/v2-terms-review_2027-01-02/` is kept).

| `GIFT_EXPIRATION.md` | Gift expiration facts and unresolved requirements: paid, complimentary, charitable (not for publication) |

## 1. Summary of each page

**Purchase Terms** (`purchase-terms.html`):
- **Scope:** purchases paid to DayCasion LLC through Stripe: ScrapCasion books and copies, family Gathering books, gifts,
  printed Keepsakes, eBooks (at launch) and company invoices. App Store / Google Play purchases stay under Subscriptions.
- **§1** No subscription needed: a free account is enough to buy a book; gift buyers need no account.
- **§2** Product and price table:
  - hardcover 12.5 × 10.625 landscape, 80 pages included, 20–300 pages, +$0.80 per page: $69.99
    (standalone ScrapCasion, Year in Review, Life Story hardcover);
  - Life Story softcover $29.99 (unchanged);
  - family Gathering $34.99 up to 50 pages, +$0.80 per page;
  - gift $77.98 including standard shipping (no launch special);
  - corporate $45.99 per sponsored book, minimum 10, up to 80 pages;
  - eBook $9.99;
  - shipping $7.99 per copy. Prices exclude tax.
- **§3** "January Launch Special: $59.99 through January 31, 2027 (11:59 PM ET). Regular price $69.99 beginning February 1,
  2027." From commercial go-live.
  - Checkout-start rule, with the roughly 30-minute session.
  - Excludes gifts ($77.98), Gathering books, company books, softcovers and eBooks.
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
  - 5 years (subject to law), then 45 days;
  - single use, no cash value;
  - final sale, except where legally required or DayCasion can't fulfill it (→ Refunds page §4);
  - expiry flagged for counsel (`GIFT_EXPIRATION.md`).
- **§9** Complimentary gifts: 1 year plus 45 days.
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
- **§1** No change-of-mind returns; no change-of-mind cancellation or refund after final approval and submission to the
  printer; gifts and delivered eBooks final sale; remedies in §2, §3, §7, §10 preserved. Before-submission case flagged.
- **§2** Damaged or defective printed books (every printed book):
  - email info@ with photos within 3 days from the carrier's delivery date (14 days from shipment without a delivery date:
    flagged for confirmation); non-waivable consumer rights preserved;
  - no return; keep the book and packaging until the review ends;
  - staff review; free reprint from the approved files; refund if a reprint isn't possible or the law requires it;
  - exclusions: approved-content errors and normal print variation.
- **§3** Never arrived: report within 60 days of shipping; investigation using carrier tracking and shipping records; staff
  approval; free replacement or refund for a verified fulfillment failure; no automatic replacement on a claim alone.
- **§4** Purchased gifts: final sale except where legally required or DayCasion can't fulfill the gift; non-redemption isn't
  a reason; payment errors corrected.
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
| Personal Gatherings $34.99 **up to 50 pages + $0.80 per page above 50**, $7.99 per copy | Section 8 README (owner, 18 Dec); commerce README §5 | the request said "$34.99 (check current page rules)". The maximum page count is flagged |
| Softcover $29.99 / 100 pages / $0.15 per page / 600 pages | commerce README (activation "unchanged") | flagged for confirmation |
| Shipping $7.99 per copy | DECISIONS §4 ("provisionally retained") | flagged |
| US only; contiguous 48 + DC; Canada deferred | PRODUCT_READINESS D-3, P-6; memory 30 Dec | matches |
| Tax: exclusive prices, Stripe Tax Basic, TN registration | Stripe LIVE_ACCOUNT §1; sales-tax design | TN effective date (Q10) unknown |
| Gift purchase untaxed; DayCasion pays at redemption | Stripe audit §2 row "Paid consumer gift"; gifting design (A) | matches |
| Purchased gifts 5 years; complimentary 365 days; 45-day window | addendum (31 Dec) item 5; consumer-gifting README; hc125 draft | matches |
| Gift refund rule | CEO decision 1 (2 Jan): final sale except where legally required or DayCasion can't fulfill the gift; step 4 `refund_rule = legal_only` | **closed**; gift-page checkbox and purchaser email still lack the "can't fulfill" exception (alignment item) |
| Damage window | CEO decision 4 (2 Jan): 3 days from delivery, photos, not 14 days, consumer rights preserved; step 4 → 3 days; production still 30 days (2 Jan read) | 14-days-from-shipment fallback (no delivery date) flagged for confirmation; never arrived 60 days from shipping kept (configured `print_file_retention.days` 60) |
| eBooks $9.99, website only, at launch; messaging hidden until launch | addendum (31 Dec) item 4; addendum 9 §3 | section marked "effective at eBook launch". The CEO still has to confirm D-6 for the web channel (E-1) |
| Payment methods: card, Apple Pay, Google Pay, Link | STRIPE_AUDIT row 8 / C4 (target configuration) | live setting not verified |
| Descriptor DAYCASION | STRIPE_AUDIT row 4 / C2; CEO decision 29 Dec | CEO-reported; not API-verified |
| Corporate invoices: card only in Stripe, or bank transfer | STRIPE_AUDIT row 22; Section 8 README | the draft says "bank transfer if its signed agreement allows it" |
| Governing law | CEO decision 3 (2 Jan): Wyoming; live Terms §15 | **closed** |
| Gift = $77.98 incl. standard shipping, 80 pages | CEO decision 10 (price); step 3 (`consumer_gifts.pages` 80, `book_cents` 6999, `consumer_gift.price = config` after `fb109f86`) | page count 80 not named in decision 10: confirm |

## 3. Open items the 2 Jan decisions don't settle

**CEO**
1. **Cancellation before submission to the printer** (Refunds §1): decision 2 covers after final approval + submission; the
   Section 4 Terms draft (OD-5, Terms 6A.1) lets the administrator cancel before submission with a full refund. Decide; Terms
   6A.1 must match.
2. **Damage fallback:** keep "14 days from shipment when there's no recorded delivery date" (step 4
   `damage_claim_undelivered_days`)? Decision 4 keeps 3 days from delivery; most RPI books have no delivery event.
3. **Lost shipments:** the wrong-address rule, and staff guidance for "tracking says delivered" claims. Decision 5 sets the
   process, not these cases.
4. **eBooks:** whether online reading / share links continue after a legally required refund or a lost dispute (decision 8
   settles the PDF only; the build ends access); whether "retain" means DayCasion keeps offering the download; D-6 price
   for the web; publish §11 / §5 at launch or as "coming soon".
5. **Gift page count** 80 (step 3 value; decision 10 sets only the price).
6. **Life Story hardcover** in the January Launch Special and at $69.99 (configuration includes it; decision 7 doesn't name it).
7. **Promotion start** = commercial go-live (step 4 sets it when it runs) and a revisit if the launch is delayed; remove §3
   after 31 Jan 2027.
8. **Gift expiration** (paid, complimentary, charitable) and the 45-day window: `GIFT_EXPIRATION.md` §4.
9. **Family Gathering** maximum page count and $34.99 up to 50 pages + $0.80 per page; **softcover** figures; **shipping
   $7.99** (provisional).
10. **Shipping on a partial refund** (Refunds §8) and replacement details (free shipping, same address; R3).
11. **Corporate hosting-fee amount**, corporate shipping rule, family-Gathering hosting fee (P-4).
12. **Scope:** printed Keepsakes ordered in the app (paid by Stripe) covered by these terms.
13. **Stripe Dashboard** items these pages state: payment methods (C4; Google Pay off), descriptor (C2), Refunds email (C5),
    policy links after publication (C11).

**Counsel**
1. Conspicuous no-refund / final-sale disclosure for made-to-order online sales in every state served (CA Civ. Code §1723,
   NY GBL §218-a).
2. The 3-day damage window with the consumer-rights sentence; the 14-day no-delivery-date rule.
3. FTC Mail Order Rule: no shipping time is stated, so the 30-day default applies. Whether to state an estimate.
4. Gift certificates: `GIFT_EXPIRATION.md` (Reg E comment 20(a)-3 coverage, NY 9-year, FL / WA no-expiry, FL 3-year
   charitable minimum, WA no promotional exception, promotional disclosures, 45-day window, TN / WY unclaimed property).
5. Digital content: eBook final sale upon delivery; access during a dispute; PDF licence.
6. Print-variation sentence and "approved-content errors aren't defects".
7. Corporate deposit (OD-8), the Corporate Gathering Agreement and Gifting Order Form (C-4, OD-7, OD-9).

**CPA / tax**
1. TNTAP effective date (Q10). The Stripe registration start date must match it.
2. Company-invoice tax (Q18 hosting fee; fix C-1 deposit/balance) before promising tax on invoices. Exemption-certificate process.
3. Unclaimed property for paid gift codes (`GIFT_EXPIRATION.md` P4).

**Engineering prerequisites before these promises can be published** (not legal wording):
- Activation steps 3 + 4 run: prices, promotion, 3-day window, gift rule. Before that, production still shows
  30 / 60 days and the old prices ($39.99 / 50 pages; 2 Jan read).
- Step 3 as changed on v2-dev `fb109f86` (gift excluded, label "January Launch Special"); its HGIFT / edge / e2e tests must be
  updated and re-run first.
- `replacements.production.enabled` on, so damaged *paid* books can be reprinted in production.
- eBook redelivery tool on at eBook launch.
- The V2 app Keepsakes checkout sentence: "30 days" → "3 days" (FF Dev 3, `releases/v2/app_terms`).
- Gift page checkbox and purchaser email: add "or DayCasion can't fulfill the gift" (decision 1).
- "Regular price $69.99 beginning February 1, 2027" isn't shown on any checkout surface yet (they show "(regular $69.99)").
- A purchase-terms link at each checkout (Studio standalone, Gathering order, gift page, eBook card, app Keepsakes).
  Today none links to terms.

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
- the ScrapCasion.com copy (corporate "up to 50 pages" → 80; "plus sales tax"; "January launch price" → "January Launch Special … Regular price $69.99 beginning February 1, 2027");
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

1. The CEO decides the §3 open items; counsel approves; the text is finalized.
2. Remove the DRAFT banner, the red and dashed boxes and the notes tables.
3. `robots` → `index,follow`; set the effective dates.
4. Apply the §4 live-page edits in the same commit.
5. Leave `purchase-terms-draft.html` and `REVIEW.md` out of `main`.
6. Publish only together with activation steps 3 + 4 and the replacements switch.
7. Deploy with `deploy_site.sh legal`, with separate CEO authorization.
8. Set the Stripe links (§5).
