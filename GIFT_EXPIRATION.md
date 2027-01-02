# Gift expiration: facts and unresolved requirements (DRAFT, 2 Jan 2027)

**Status: internal review document. Not published, not deployed, not legal advice.** Prepared by CLD for the CEO's request of
2 Jan 2027 ("Identify any unresolved gift-expiration requirements separately, distinguishing paid, complimentary and charitable
gifts"). No gift expiry was changed. The CEO's ten decisions of 2 Jan 2027 don't set any gift expiry, so everything below
that is a requirement or a question is **open**.

Production values were read on 2 Jan 2027 with the read-only query tool
(`remediation-letter/scrapcasion-v3/gatherings/production/readonly_query.py`). Code references are to `v2-dev`
(worktree `remediation-v2dev`). Legal sources were fetched on 2 Jan 2027; anything not fetched is marked **to verify**.

## 0. How the three kinds are stored (production)

- Every gift code is a row in `public.complimentary_gifts` with `expires_at`, plus its Gathering
  (`gatherings.join_closes_at`). `source` is one of `complimentary`, `corporate` or `consumer_purchase` (migration
  `20261230090000_consumer_gifting`, line 146). **No value or field marks a charitable (donated) gift.** It is an ordinary
  `complimentary` row. Only the free-text `reference` / `note` show it ("Bully Ball 18" / "Silent Auction").
- 8 rows today, all `source = complimentary`. 0 rows in `consumer_gift_purchases` (paid gifts have never been sold).
- **Redeeming is blocked after `expires_at`.** `dc_comp_gift_join_error` returns `gift_code_expired` ("This gift code expired on
  <date>") when `now() >= expires_at`; `dc_gathering_join` and `dc_gathering_code_check` call it. The Gathering's
  `join_closes_at` is checked too, so extending a code means extending both (29 Dec record `comp_gift_extension_2026-12-29`).
- **The 45-day window is enforced after redemption.** `gatherings.gifting.access_days` = 45, anchored on
  `verified_registration`, with reminder emails on days 30, 38 and 44. If the book isn't ordered in time, the gift is forfeited:
  the Studio says "the gift expires: it can't be redeemed again or replaced" (`studio/js/formats.js:51-55`), and the staff
  page shows "Expired (book not ordered in time)". Staff can reopen editing for 1–30 days with a reason, for complimentary
  gifts only (`dc_admin_comp_gift_extend_editing`, migration 20270102025641).

## 1. PAID consumer gifts ($77.98)

| Topic | Fact |
|---|---|
| Current validity (config) | `consumer_gifts.gift_validity_years` = **5** (production; the page is off: `enabled` false, `live_payments` false). At the verified payment, `expires_at` = issue time + `validity_years` (`v2_corrections` line 261). Then **45 days** after redemption to order the book. |
| What the draft terms say | Purchase Terms §8: "valid for five years from purchase, subject to applicable law (the date is in the gift email). After redeeming it, the recipient has 45 days to make and order the book." Final sale (decision 1). |
| What customers see | Gift page (`giftbuy.js:84`): "The recipient has 5 years to redeem the gift code, then 45 days to make and order the book". Checkbox (`:97`): "the code is valid for five years from purchase, subject to applicable law". Recipient email (`consumer_gift_recipient`): "Your gift code: … Redeem it by <date>." and "After you redeem your gift, you have 45 days…". Purchaser email: "can redeem it until <date>". Stripe line: "Redeemable within 5 years". Studio redeem step (`onboard.js:271`): "Redeem by: this gift code is valid until <date>. After you redeem it, the 45 days … begin." |
| Enforcement | Redemption refused after `expires_at` (above). 45-day window enforced (forfeiture). The staff "reopen editing" tool is for complimentary gifts only (decision of 2 Jan). |
| Federal (Reg E 12 CFR §1005.20; CARD Act, 15 U.S.C. 1693l-1) | A "gift certificate" is issued "in a specified amount" (§1005.20(a)(1)). Official comment **20(a)-3**: a code redeemable "for a specific good or service" is "generally … not subject to" §1005.20 because it isn't issued "in a specified amount", **but** a code that "states a specific monetary value, such as 'a $50 value'" is covered. If it is covered: at least **5 years** to expiry (§1005.20(e)); expiry and fees disclosed before purchase and on the certificate; terms "may not be changed after purchase". Source: Cornell LII copy of §1005.20 and Supplement I (eCFR and CFPB pages couldn't be loaded, so **verify against eCFR**). |
| States (fetched) | **NY** GBL §396-i: a non-promotional certificate may not expire earlier than **nine years** after issuance; no fees (nysenate.gov, paraphrased by the fetch tool). **FL** §501.95: a certificate "purchased for monetary consideration" may not have an expiration date or period (leg.state.fl.us). **WA** RCW 19.240.020: expiry dates unlawful; "valid until redeemed" (app.leg.wa.gov). **TN** Tenn. Code 47-18-127: no expiry in less than 2 years (TN Treasury reporting guide, April 2022). **WY**: no consumer expiry rule found in Title 34 (other titles **to verify**). **CA** Civ. Code §1749.5, **MA** c.200A §5D, **CT** §42-460 / §3-65c, **ME / RI / NH**: **to verify** (fetch failed or not attempted). |
| Unclaimed property | **TN** (Treasury guide): a gift certificate is exempt only if it doesn't expire (and other conditions); otherwise reportable after **5 years** of dormancy. **WY** W.S. 34-24-102 / -114: deemed abandoned if unredeemed for more than 5 years **and** the balance is over $100 (a $77.98 code is under it); exempt only with no expiry and no fee. **NY** §396-i: abandoned-property law still applies. **WA** RCW 19.240.005: the intent is to relieve businesses of reporting gift certificates. |
| **Unresolved** | (P1) Is a code for "one hardcover of up to 80 pages" outside Reg E (comment 20(a)-3), given that the gift page, Stripe and the purchaser email state **$77.98**? If it's covered, the 5-year term meets §1005.20(e), but the card and pre-purchase disclosures must be checked. (P2) **NY 9-year minimum and the FL / WA no-expiry rules vs. the 5-year expiry.** Nationwide sales (48 states + DC) make the strictest state relevant; consider "no expiry", or an expiry only where the law allows it. (P3) Does the **45-day forfeiture** after redemption act as an expiry or "expiration period" (Reg E (e), FL §501.95, WA "valid until redeemed")? None of the fetched sources addresses a deadline that starts after redemption. (P4) Unclaimed property: TN 5-year dormancy for expiring certificates, and which state takes custody (WY uses the purchaser's last known address). Who reports, and when the code expires at the same 5 years. (P5) Cash-back of small balances (CA, etc.) doesn't fit a single-book code: **to verify**. (P6) "subject to applicable law" in the terms doesn't tell a NY / FL / WA customer what applies. |

## 2. COMPLIMENTARY gifts (free; issued by DayCasion)

| Topic | Fact |
|---|---|
| Current validity (config) | `complimentary.code_valid_months` = **12**, `gift_validity_days` = **365** (production; `dc_gift_validity_days('complimentary')`). Rows issued before the `validity_days` column have it null but carry `expires_at` = issue + 1 year (6 rows, Dec 2026). The 2 Jan QA row has `validity_days` 365. Then **45 days** after redemption. |
| What the draft terms say | Purchase Terms §9: "valid for one year from issue (the date is shown with the code) … 45 days … Existing codes keep the terms they were issued with … no cash value". |
| What customers see | No complimentary email template exists: staff hand the code over. The staff page (`compgifts.js:249`) shows "Valid until <date>". The Studio redeem step (`onboard.js:271`) shows "Redeem by: this gift code is valid until <date>", then the 45 days. The DayCasion.com gift panel states no dates. |
| Enforcement | Same as above: redemption refused after `expires_at` / `join_closes_at`. 45-day forfeiture, with staff able to reopen editing for 1–30 days (complimentary only). |
| Federal | §1005.20(b)(3) excludes "a loyalty, award, or promotional gift card" — **but** the definition in §1005.20(a)(4) appears to require disclosures **on the card** (front: "issued for loyalty, award, or promotional purposes" and the expiration date; fees; a toll-free number) (§1005.20(a)(4)(iii), LII copy). And, as for paid gifts, a code for a specific product may be outside §1005.20 anyway (comment 20(a)-3). |
| States (fetched) | **NY** §396-i: a promotional certificate ("issued for no consideration") is exempt from the 9-year rule but must say it is promotional and show its expiry. **FL** §501.95 covers certificates "purchased for monetary consideration", so free codes are probably outside it, or within its loyalty / promotional exception. **TN** 47-18-127 exempts award / loyalty / promotional certificates given "without any money or anything of value in exchange". **WA** RCW 19.240.020 allows expiry only for "awards or loyalty" programs and donated charitable certificates: **there is no "promotional" exception** (possible gap). **CA / MA / CT / others: to verify.** |
| Unclaimed property | Nothing was purchased. The WY provisions concern purchased stored value. TN exempts from 47-18-127 but 66-29 reporting needs **verifying** for free codes. |
| **Unresolved** | (C1) Do the code cards / staff-issued codes carry the promotional disclosures (the word "promotional" or "complimentary", the expiry date, no fees, a contact) that the Reg E exclusion and NY §396-i expect? Today the expiry appears only in the Studio and on the staff page. (C2) **WA has no promotional exception**: is a 1-year expiry on a free code allowed there? (C3) The 45-day forfeiture (same question as P3). (C4) Corporate Gifting credits ("unredeemed credits never expire" on ScrapCasion.com) are a separate contract (`source = corporate`) and outside this document. |

## 3. CHARITABLE / donated gifts (e.g. the Bully Ball 18 silent-auction code)

| Topic | Fact |
|---|---|
| Current validity | There's no charitable rule or config. The Bully Ball 18 code (Gathering `a7d141fc`, issued 29 Dec 2026 04:20 UTC) is `source = complimentary`, reference "Bully Ball 18", note "Silent Auction". It was extended **individually** to `expires_at` = `join_closes_at` = **2028-02-28 05:59:59 UTC** (27 Feb 2028, 23:59:59 Central), about 26 months (owner-authorized, record `comp_gift_extension_2026-12-29`). There's no admin UI for extensions. Then 45 days. |
| Distinguishing field | **None.** Only the free text in `reference` / `note`. Reports and the staff filters can't separate charitable from complimentary. |
| What the draft terms say | Nothing specific. §9 (complimentary: one year; "existing codes keep the terms they were issued with") would cover it, but its actual date is about 26 months. |
| What customers see | The Studio redeem step shows its own date ("valid until February 27, 2028"). Whatever the charity told bidders is outside DayCasion's systems: **to verify** with the owner. |
| Enforcement | As complimentary. Both dates were extended, so redemption works until 27 Feb 2028. |
| Federal | Comment **20(a)(4)-1.vii** (LII copy) lists as promotional: "Charitable or community relations programs through which a company provides cards … for their fundraising purposes, for example, … as a prize in a charitable event." So a donated auction code fits the (b)(3) exclusion's example, subject to the on-card disclosures (C1). |
| States (fetched) | **FL** §501.95: a charitable-contribution certificate may expire, but **"not less than 3 years"**, with disclosure. About 26 months is **less than 3 years**, if that exception is the one that applies (the auction winner paid the charity, not DayCasion: to verify). **WA** RCW 19.240.020: expiry allowed for a certificate "donated to a charitable organization without any money … in exchange … used … solely to provide charitable services", with the expiry "disclosed clearly and legibly" (.030(2)). Whether an auction prize is "solely … charitable services" is unclear. **NY** §396-i(3-b): certificates sold below face value to nonprofits are exempt from the 9-year rule; a code given free may be "promotional" instead (to verify). **TN** 47-18-127: exempts certificates sold below face value to charities, and promotional ones given without value. **CA / MA / CT: to verify.** |
| Unclaimed property | Probably none (nothing was purchased from DayCasion). The winner's payment to the charity is **to verify**. |
| **Unresolved** | (D1) There's no charitable category, so no policy, config, terms sentence or report for donated codes. Decide whether to add a `source` value (a code change) or keep them as complimentary with a documented rule. (D2) **FL's 3-year minimum vs. about 26 months**, if FL applies to a recipient there. (D3) The on-code disclosures (the expiry date, "donated" / "promotional", no cash value). (D4) What the charity's auction listing promised (dates, terms). (D5) The 45-day window, as P3. |

## 4. What needs a decision (none is settled by the 2 Jan decisions)

1. **Paid gift expiry:** keep five years "subject to applicable law", or no expiry, or state-by-state. The NY 9-year and
   FL / WA no-expiry rules are the main conflicts (counsel).
2. **Complimentary gift expiry (one year)** and the promotional disclosures it needs on the code (counsel; the copy on the
   code card and in the Studio).
3. **Charitable codes:** a category and rule (at least 3 years, if FL's rule applies), disclosures, and the current Bully
   Ball 18 date (CEO / counsel).
4. **The 45-day completion window** after redemption: is it compatible with the expiry laws for each type (counsel)?
5. **Unclaimed property** for paid codes (TN 5-year dormancy; WY custody rule) (CPA / counsel).
6. **Verify the sources not fetched:** eCFR text of §1005.20 and its comments (the LII copy was used), CA Civ. Code
   §1749.5, MA c.200A §5D, CT §42-460 / §3-65c, ME, RI, NH, and the current Tenn. Code 66-29 numbering.

## 5. Sources fetched (2 Jan 2027)

| Source | URL | Fetch |
|---|---|---|
| 12 CFR §1005.20 (unofficial copy) | https://www.law.cornell.edu/cfr/text/12/1005.20 | OK (eCFR and CFPB failed) |
| Reg E Supplement I, comments 20(a)-3, 20(a)(4)-1.vii, 20(b)(5)-1 | https://www.law.cornell.edu/cfr/text/12/appendix-Supplement_I_to_part_1005 | OK |
| WA RCW 19.240 | https://app.leg.wa.gov/RCW/default.aspx?cite=19.240&full=true | OK |
| NY GBL §396-i | https://www.nysenate.gov/legislation/laws/GBS/396-I | OK (paraphrased by the fetch tool) |
| FL §501.95 | leg.state.fl.us (Florida Statutes 501.95) | OK |
| TN 47-18-127 and unclaimed property | TN Treasury "Complete Reporting Guide" (April 2022), copy at mtas.tennessee.edu; the treasury.tn.gov Laws page | OK (statute PDF timed out) |
| WY W.S. 34-24-102, 34-24-114 | https://wyoleg.gov/statutes/compress/title34.pdf | OK |
| CA Civ. Code §1749.5 | leginfo.legislature.ca.gov | FAILED (403): to verify |
| MA c.200A §5D | malegislature.gov | FAILED (timeout): to verify |
| CT §42-460 / §3-65c | cga.ct.gov | FAILED: to verify |
