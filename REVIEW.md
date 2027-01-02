# Purchase Terms + Refunds & Returns: CEO review pack (DRAFT, 2 Jan 2027)

**Status: DRAFT. Not published, not deployed, not pushed. Not legal advice.** Prepared by CLD for the CEO's request of 2 Jan 2027
("Prepare the updated purchase terms and refund pages for my review. Do not publish them yet."), then for counsel.
Branch `v2-terms-review` (local only), from `v2-terms-hc125` 179cf56 (itself from `v2-terms-draft` bd6786c).
The live site (`main` d497dab = legal.daycasion.com, verified byte-identical by HTTP GET on 2 Jan) is untouched.
No Stripe setting, production data or live page was changed.

| File | What |
|---|---|
| `purchase-terms.html` | Purchase Terms (website / Stripe purchases). Drop-in page in the live site's HTML and styling, with a DRAFT banner and `noindex` |
| `refund.html` | Refunds, Returns & Replacements. Same format |
| `REVIEW.md` | This file (not for publication) |
| `purchase-terms-draft.html` | The earlier draft (hc125). Superseded by `purchase-terms.html`. Kept in history; don't carry it into the publication commit |

Previews (PDF + PNG) are saved outside the repository so they can never be deployed:
`~/DayCasion/legal-review/v2-terms-review_2027-01-02/`.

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
  - gift $77.98;
  - corporate $45.99, minimum 10;
  - eBook $9.99;
  - shipping $7.99 per copy. Prices exclude tax.
- **§3** January launch price: $59.99 (gift $67.98), from commercial go-live through 31 Jan 2027, 11:59 PM ET.
  - Checkout-start rule, with the roughly 30-minute session.
  - Excludes Gathering books, company books, softcovers and eBooks.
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
  - refunds → Refunds page §4.
- **§9** Complimentary gifts: 1 year plus 45 days.
- **§10** Companies:
  - eligible organizations;
  - $45.99 per book, minimum 10 ($459.90), $7.99 shipping per book;
  - 80 pages, no extras;
  - separate hosting fee (corporate Gatherings only);
  - paid in full before books are available; deposit non-refundable subject to law;
  - the signed agreement prevails.
- **§11** eBooks (effective at launch): $9.99, website only, watermarked preview, PDF, personal use.
- **§12** Disputes: contact us first; access or an unredeemed gift code may be paused during a dispute.
- **§13** Governing law: points to Terms of Use §15 (Wyoming today; no arbitration, no class waiver). **Flagged**
  (Tennessee was requested).
- **§14** Privacy pointer: printer, Stripe, gift data.
- **§15** Changes.
- **§16** Contact.

**Refunds, Returns & Replacements** (`refund.html`):
- Summary box.
- **§1** No change-of-mind returns, refunds or cancellations. Option box on administrator cancellation before printing (N2).
- **§2** Damaged or defective printed books (every printed book):
  - email info@ with photos within 3 days after the carrier's delivery date (14 days from shipment without a delivery date);
  - no return; keep the book and packaging until the review ends;
  - staff review; free reprint from the approved files; refund if a reprint isn't possible or the law requires it;
  - exclusions: approved-content errors and normal print variation.
- **§3** Never arrived: report within 60 days of shipping; tracking reviewed (outcome flagged).
- **§4** Purchased gifts: nonrefundable except where the law requires; non-redemption isn't a reason; payment errors
  corrected. **Option A / Option B** box.
- **§5** eBooks (at launch):
  - correct and re-deliver;
  - refund if correction isn't possible, or if the eBook can't be made;
  - a refund or a dispute lost by DayCasion ends access.
- **§6** Company programs: per the agreement; deposit and allocations non-refundable, subject to law; damaged books replaced.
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
| Promotion scope: Keepsakes hardcover, standalone, consumer gift; not Gathering, corporate or softcover | commerce README §2 | eBooks are not in scope either |
| Corporate $45.99, minimum 10 / $459.90, **capped at 80 pages** | DECISIONS §3; addendum (31 Dec) item 3 | the request didn't mention the 80-page cap; included |
| Personal Gatherings $34.99 **up to 50 pages + $0.80 per page above 50**, $7.99 per copy | Section 8 README (owner, 18 Dec); commerce README §5 | the request said "$34.99 (check current page rules)". The maximum page count is flagged |
| Softcover $29.99 / 100 pages / $0.15 per page / 600 pages | commerce README (activation "unchanged") | flagged for confirmation |
| Shipping $7.99 per copy | DECISIONS §4 ("provisionally retained") | flagged |
| US only; contiguous 48 + DC; Canada deferred | PRODUCT_READINESS D-3, P-6; memory 30 Dec | matches |
| Tax: exclusive prices, Stripe Tax Basic, TN registration | Stripe LIVE_ACCOUNT §1; sales-tax design | TN effective date (Q10) unknown |
| Gift purchase untaxed; DayCasion pays at redemption | Stripe audit §2 row "Paid consumer gift"; gifting design (A) | matches |
| Purchased gifts 5 years; complimentary 365 days; 45-day window | addendum (31 Dec) item 5; consumer-gifting README; hc125 draft | matches |
| **Gift refund rule** | addendum (31 Dec) item 5: nonrefundable except where legally required; the 28 Dec rule is removed; step 4 sets `refund_rule = legal_only` | **DIFFERS from the request**, which called it an open CEO decision. Both options are drafted (refund.html §4); Option A = the 31 Dec decision |
| **Damage window** | production `damage_claim_days = 30` (1 Jan read); step 4 → **3** days after delivery; without a delivery date **14** days from shipment; never arrived **60** days from shipping; photos required, no return, email only | the request said "30, may change". The draft uses the step-4 values, flagged |
| eBooks $9.99, website only, at launch; messaging hidden until launch | addendum (31 Dec) item 4; addendum 9 §3 | section marked "effective at eBook launch". The CEO still has to confirm D-6 for the web channel (E-1) |
| Payment methods: card, Apple Pay, Google Pay, Link | STRIPE_AUDIT row 8 / C4 (target configuration) | live setting not verified |
| Descriptor DAYCASION | STRIPE_AUDIT row 4 / C2; CEO decision 29 Dec | CEO-reported; not API-verified |
| Corporate invoices: card only in Stripe, or bank transfer | STRIPE_AUDIT row 22; Section 8 README | the draft says "bank transfer if its signed agreement allows it" |
| **Governing law** | live Terms §15: **Wyoming**; index and Privacy: "a Wyoming limited liability company"; OD-9: keep Wyoming for individuals | **DIFFERS from the request** ("Tennessee"). The draft points to Terms §15 and flags it |
| Gift = 80 pages at the standalone price | commerce step 3 (`consumer_gift.price = standalone`, `consumer_gifts.pages` 80); release README "gift 80 pages" | DECISIONS open point 4 isn't recorded as decided. Flagged |

## 3. Open decisions

**CEO**
1. **Gift refund rule** (refund.html §4): Option A, the 31 Dec decision (nonrefundable except where the law requires), or
   Option B, the 28 Dec rule (refund on request before redemption). The sources say A was decided; the request says it's open.
2. **Administrator cancellation before printing with a full refund** (refund.html §1, N2 / OD-5): Option A (no promise) or
   Option B.
3. **Governing law:** Wyoming (live Terms, OD-9) or Tennessee (the request). If Tennessee, Terms §15, the index and the
   Privacy operator line change together (counsel).
4. **Paid gift:** 80 pages at the standalone price (DECISIONS open point 4, as implemented in step 3).
5. **Life Story hardcover:** same format and price (open point 5), including the launch price.
6. **Family Gathering maximum page count**, and confirmation of $34.99 up to 50 pages + $0.80 per page.
7. **Softcover figures** ($29.99 / 100 / $0.15 / 600) and **shipping $7.99** (provisional).
8. **Promotion dates:** the go-live date to print, and a revisit if the launch is delayed. Remove §3 after 31 Jan 2027.
9. **Never-arrived outcome** (replace if lost?), the wrong-address rule, and whether shipping is refunded on a partial
   refund (refund.html §3, §8).
10. **Replacement details** (free shipping, same address) (refund.html R3).
11. **Corporate hosting-fee amount** (only the $499 planning figure exists), the corporate shipping rule, and the
    family-Gathering hosting fee (P-4).
12. **Scope:** printed Keepsakes ordered in the app (paid by Stripe) are covered by these terms.
13. **eBook price D-6 for the web**, and whether §11 / §5 are published at launch or as "coming soon".
14. **Stripe Dashboard** items these pages state:
    - payment methods (C4);
    - descriptor (C2);
    - the Refunds email (C5);
    - the policy links after publication (C11).

**Counsel**
1. Conspicuous no-refund disclosure for made-to-order online sales in every state served (CA Civ. Code §1723, NY GBL §218-a).
2. **3-day damage window** enforceability vs implied warranties; the 14-day no-delivery-date rule.
3. FTC Mail Order Rule: no shipping time is stated, so the 30-day default applies. Whether to state an estimate.
4. Gift certificates: state expiry and cash-back rules, nonrefundable wording; Tennessee unclaimed property for unredeemed
   five-year codes.
5. Digital content: access ends on refund or lost chargeback; access paused during a dispute; PDF licence.
6. Print-variation sentence and "approved-content errors aren't defects".
7. Corporate deposit (OD-8), the Corporate Gathering Agreement and Gifting Order Form (C-4, OD-7, OD-9).
8. Governing law (with CEO decision 3).

**CPA / tax**
1. TNTAP effective date (Q10). The Stripe registration start date must match it.
2. Company-invoice tax (Q18 hosting fee; fix C-1 deposit/balance) before promising tax on invoices. Exemption-certificate process.

**Engineering prerequisites before these promises can be published** (not legal wording):
- Activation steps 3 + 4 run: prices, promotion, 3-day window, gift rule. Before that, production still shows
  30 / 60 days and the old prices.
- `replacements.production.enabled` on, so damaged *paid* books can be reprinted in production.
- eBook redelivery tool on at eBook launch.
- The V2 app Keepsakes checkout sentence: "30 days" → "3 days" (FF Dev 3, `releases/v2/app_terms`).
- A purchase-terms link at each checkout (Studio standalone, Gathering order, gift page, eBook card, app Keepsakes).
  Today none links to terms.

## 4. Live pages that must change when these are published (aligned edits, not made)

| Live page | Current wording | Aligned edit needed |
|---|---|---|
| `terms.html` §6 | "Paid features are sold through the Apple App Store or Google Play." | Add: purchases paid to DayCasion on our websites (and printed books paid by Stripe) are governed by the Purchase Terms and the Refunds & Returns page, which form part of these Terms (the proposed sentence from the hc125 draft) |
| `terms.html` intro | lists the policies that form part of the Terms | add the Purchase Terms and Refunds & Returns |
| `terms.html` §2 | "a full-resolution original, which counts toward your storage" | wrong once step 4 runs (originals are outside the allowance, with a 100 GB ceiling) |
| `terms.html` §15 / §19, `index.html`, `privacy.html` operator line | Wyoming law / "Wyoming limited liability company" | only if CEO decision 3 = Tennessee |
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
- the ScrapCasion.com copy (corporate "up to 50 pages" → 80; "plus sales tax");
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

1. The CEO decides §3; counsel approves; the text is finalized.
2. Remove the DRAFT banner, the red and dashed boxes and the notes tables.
3. `robots` → `index,follow`; set the effective dates.
4. Apply the §4 live-page edits in the same commit.
5. Leave `purchase-terms-draft.html` and `REVIEW.md` out of `main`.
6. Publish only together with activation steps 3 + 4 and the replacements switch.
7. Deploy with `deploy_site.sh legal`, with separate CEO authorization.
8. Set the Stripe links (§5).
