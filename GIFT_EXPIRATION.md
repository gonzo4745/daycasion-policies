# Gift expiration: research and recommended resolution by gift type (DRAFT rev. 2, 2 Jan 2027)

**Status: internal review document. Not published, not deployed, not legal advice.** DayCasion LLC needs counsel to
confirm the conclusions below before any of this wording is published. Prepared by CLD for the CEO directive of 2 Jan 2027:
"Complete the outstanding gift-expiration research and present your recommended resolution by gift type. Do not reopen
settled purchase contracts or change approved pricing. Keep commercial activation disabled and V1 untouched. Separate
genuine launch blockers from optional improvements."

What this revision does **not** do: it changes no price ($77.98 gift, $69.99 / $59.99 books, and the rest are untouched).
It doesn't reopen decision 1 (paid gifts are final sale, except where the law requires a refund or DayCasion can't fulfil
the gift). It doesn't shorten or change any code that has already been issued. It makes no production write, no code
change and no change to `purchase-terms.html` / `refund.html`. Commercial activation stays off and V1 is untouched. The
wording in §5 is a proposal for the CEO and counsel.

**Status update (2 Jan 2027, final decisions):** the §5.1 / §5.2 wording is now in `purchase-terms.html` §8 / §9 as a
visibly marked DRAFT FOR COUNSEL; gift expiry remains undecided (G-1, counsel G-5). The five-year sentence is removed from the page.

Rev. 1 (commit 1ec3485) listed the facts and open questions. Rev. 2 adds the verified federal text (eCFR), nine more
state statutes, the analysis, the recommendation for each gift type with draft wording, and the blocker classification.
Rev. 1's question IDs (P1–P6, C1–C4, D1–D5) are answered in §5.

---

## Summary

| Gift type | Recommendation | Why | Blocks |
|---|---|---|---|
| **Paid** ($77.98; none sold) | **The code doesn't expire.** Keep the 45 days after redemption as a production schedule with reminders. An unfinished paid gift is **paused, not forfeited**: editing reopens when the recipient asks. Final sale and the price are unchanged. | A 5-year expiry is unlawful or too short in several states DayCasion ships to: CA, CT, FL, ME, NH, RI and WA ban an expiry, NY requires 9 years, MA requires 7. CT and RI also forbid any *language suggesting* an expiry. "No expiry" satisfies federal law and all of these states with one nationwide rule. It also removes the Reg E on-code expiry disclosures and the TN and WY unclaimed-property reporting. | **Standalone launch:** the published §8 must not say "five years" (text only). **Paid-gift launch:** config/code, copy, no-forfeit handling, disclosures, counsel and CPA. |
| **Complimentary** (free; 8 issued) | **Keep the 365-day expiry.** Label the code "PROMOTIONAL GIFT — EXPIRES <DATE>" wherever the code is handed over. State no dollar value. Keep the 45 days, with staff reopening editing. | Free codes fall outside, or within an express promotional exception of, federal law, FL, NY, CA, CT, RI, TN, MA, NH and probably ME. Federal law and CA require the on-code wording for the promotional exception. WA has no "promotional" exception (residual risk, mitigated by showing no value). | **Standalone launch:** only the published §9 wording. The handover disclosure is pre-existing hygiene: do it before issuing more codes, but it doesn't gate the launch. |
| **Charitable** (Bully Ball 18 code; auction **27 Feb 2027**) | **Before the auction,** give the charity certificate text with the disclosures. **Extend the expiry to at least 27 Feb 2030, 23:59:59 Central** (3 years from the auction). This is a consumer-favourable extension and needs owner authorization. Record it as charitable in a register now; add a DB marker later (optional). | FL §501.95 allows a charitable-contribution certificate to expire only after **at least 3 years**, with written disclosure. The current date (27 Feb 2028) is 1 year after the auction, or about 26 months after issue. Federal law treats a charity-prize code as promotional only with the on-code wording. | **Not a launch blocker.** It is time-bound: it must be done before **27 Feb 2027**. |

**Genuine standalone-launch blocker: one, text only.** The Purchase Terms published at the standalone launch must not state
a 5-year paid-gift expiry (§8). Complimentary §9 must use the promotional wording. Everything else is either a blocker for
the later paid-gift launch or an optional improvement (§6).

---

## 1. Production facts (read 2 Jan 2027, read-only; unchanged since rev. 1)

- Every gift code is a row in `public.complimentary_gifts`, with `expires_at` and a Gathering `join_closes_at`.
  `source` ∈ {`complimentary`, `corporate`, `consumer_purchase`}. **No value marks a charitable gift.** The 8 rows are all
  `complimentary`: 5 unredeemed real gifts, 2 fulfilled test prints and 1 QA row. `consumer_gift_purchases` has 0 rows.
- **Redemption is refused after `expires_at`** (`dc_comp_gift_join_error` → `gift_code_expired`) and after `join_closes_at`.
- **The 45-day window is enforced after redemption.** `gatherings.gifting.access_days` = 45 from `verified_registration`,
  with reminders on days 30, 38 and 44. After that the gift is **forfeited**: the Studio says "the gift expires: it can't be
  redeemed again or replaced" (`studio/js/formats.js:51-55`). Staff can reopen editing for 1–30 days, but for
  **complimentary gifts only** (`dc_admin_comp_gift_extend_editing`).
- **Paid:** `consumer_gifts.gift_validity_years` = 5 (the gift page is off). The copy says 5 years in: `giftbuy.js:84` and
  `:97` (checkbox), the recipient email ("Redeem it by <date>"), the purchaser email, the Stripe line ("Redeemable within
  5 years") and `onboard.js:271`. The gift page, Stripe and the purchaser email state **$77.98**.
- **Complimentary:** `complimentary.code_valid_months` = 12 (365 days). There's no email template: staff hand over the
  code. The staff page shows "Valid until <date>" (`compgifts.js:249`), and the Studio redeem step shows "Redeem by …".
- **Charitable:** the Bully Ball 18 code (Gathering `a7d141fc`; reference "Bully Ball 18", note "Silent Auction") was issued
  29 Dec 2026. It was extended to **2028-02-28 05:59:59 UTC = 27 Feb 2028, 23:59:59 Central** (record
  `remediation-letter/scrapcasion-v3/gatherings/production/comp_gift_extension_2026-12-29/RECORD.md`). The record says the
  **auction is on 27 Feb 2027** and that "the winning bidder gets one full year to redeem". The code is unredeemed and the
  winner isn't known yet. The event's location and what the charity's listing says: **unknown (owner)**.

## 2. Federal law: CARD Act / Regulation E, 12 CFR §1005.20 (verified: eCFR, current through 30 Dec 2026)

| Point | Text (eCFR) | Effect for DayCasion |
|---|---|---|
| Definition | "Gift certificate" = a "card, code, or other device" "(i) Issued on a prepaid basis primarily for personal, family, or household purposes to a consumer **in a specified amount** that may not be increased or reloaded in exchange for payment; and (ii) Redeemable upon presentation at a single merchant … for goods or services" (§1005.20(a)(1)). An emailed code is covered (comment 20(a)-1, -2). | A code redeemable online is a "code" under the rule. |
| Single-product codes | Comment **20(a)-3**: a code "redeemable upon presentation for a specific good or service … generally [is] not subject to the requirements of this section because [it is] not issued to a consumer 'in a specified amount' … However, if [it] is issued in a specified or denominated amount … such as … up to $50 … [or] **states a specific monetary value, such as 'a $50 value,'** [it] is subject to this section, unless an exclusion … applies." | **Paid:** "one 80-page hardcover" would be outside the rule, **but** the purchase flow and emails state $77.98, so treat it as covered. **Complimentary / charitable:** they state no amount, so they are probably outside §1005.20 altogether. |
| Expiry | No sale or issue with an expiration date unless the funds last **at least 5 years** from issue, with reasonable-opportunity procedures and on-card disclosures (§1005.20(e)(1)–(3)). "If the certificate or card and underlying funds do not expire, the disclosure … need not be stated" (comment 20(e)-4). No toll-free number or website is needed if there are no fees and no expiry (comments 20(e)-5, 20(f)-1, -2). | A 5-year paid code meets the federal floor but triggers the on-code disclosures. **A non-expiring, fee-free code needs none.** |
| Pre-purchase | The §(d)(2), (e)(3) and (f)(1) disclosures must be given before purchase. "The fees and terms and conditions of expiration … **may not be changed after purchase**" (§1005.20(c)(3)). Online, they must be shown after the purchase starts and before it's completed; a website page the buyer may not open doesn't count (comment 20(c)(3)-2). | Choose the paid expiry rule **before the first sale**. None have been sold, so nothing settled is reopened. |
| On-code | Disclosures must be "on the certificate or card": for an emailed code, "on the code, confirmation, or other written or electronic document" (§1005.20(c)(4); comment 20(c)(4)-1). A separate terms document doesn't count. | Applies to the gift email, the staff handover text and the charity certificate. |
| Exclusions | §1005.20(b): (3) "A loyalty, award, or promotional gift card"; (4) "Not marketed to the general public"; (5) "Issued in paper form only". Any one exclusion is enough (comment 20(b)-2). (b)(4) looks at the channel, eligibility and whether it is "advertised or otherwise promoted" (comment 20(b)(4)-1). (b)(5) doesn't apply to a code issued electronically, even if printed (comment 20(b)(5)-1). | **Complimentary** codes aren't offered or advertised to the public: (b)(4) likely applies, and (b)(3) can too. **Paid** codes are marketed to the public, so no exclusion applies. |
| Promotional definition | §1005.20(a)(4): issued "in connection with a loyalty, award, or promotional program", **and** it "(iii) Sets forth … (A) A statement indicating that the card, code, or other device is issued for loyalty, award, or promotional purposes, … **on the front** …; (B) The expiration date …, **on the front** …; (C) [any fees] …; (D) A toll-free telephone number … [for fee information]". "Reward" or "Promotional" on the front is enough (comment 20(a)(4)-2). (D) isn't needed if there are no fees (comment 20(a)(4)-3). | Complimentary and charitable codes need the words **"Promotional"** and the **expiry date** on the code itself. No phone number is needed (no fees). |
| Charitable prize | Comment **20(a)(4)-1.vii** lists as promotional: "Charitable or community relations programs through which a company provides cards … to a charity or community group for their fundraising purposes, for example, … **as a prize in a charitable event**." | The Bully Ball code fits, **if** it carries the (a)(4)(iii) statements. |
| State law | Comment 12(b)-1: state gift-card laws on expiration are preempted only if "inconsistent". The CFPB's 2013 determinations found Maine's indefinite-honour rule **not** inconsistent, and Tennessee's provision letting issuers decline abandoned cards **inconsistent** (CFPB blog). | **More protective state rules (no expiry, 7 or 9 years) still apply.** |

## 3. State law (purchaser or recipient in the contiguous 48 + DC)

"Verified" means the statute text was read at the official site, or at a copy of the official text where noted. Nothing
here was found on the **45-day post-redemption deadline**: no statute fetched addresses a deadline that starts *after*
redemption (see §4.2).

| State | Rule for purchased certificates | Covers a code for one product? | Free / promotional | Charitable / donated | Status |
|---|---|---|---|---|---|
| **CA** Civ. Code §1749.45, 1749.5, 1749.6 | Unlawful to **sell** a certificate with an expiration date or service fee (§1749.5(a)). "Valid until redeemed or replaced" (d). Redeemable "in cash … or subject to replacement … at no cost" (b)(1). Under $15: cash (b)(2), operative 1 Apr 2026. Value held in trust (§1749.6). | "Gift certificate" includes gift and electronic gift cards (§1749.45), with no amount requirement. Likely covered (counsel). | Exempt if distributed under an "awards, loyalty, or promotional program without any money or other thing of value being given in exchange … **if the expiration date appears in capital letters in at least 10-point font on the front**" (e)(1). | (e)(2): donated or sold below face value to a nonprofit "for fundraising purposes if the expiration date … is not more than 30 days after the date of sale". The fetched copy reads "not more than"; **check the wording on leginfo** (leginfo returned 403). (c): a donated certificate may carry a 10-point "not redeemable for cash under California state law" disclaimer. | Verified, **secondary copy** (california.public.law, "updated Jan 1, 2026") |
| **CT** §42-460; §3-56a(5); §3-65c | "No person may sell or issue a gift certificate … that is subject to an expiration date. **No gift certificate or any agreement … may contain language suggesting that an expiration date may apply.**" §3-65c bars inactivity fees. | §3-56a(5): a promise "made for consideration … to the value shown in the record". Covered if a value is shown. | Not "made for consideration", so **outside**. | No exception. Nothing was paid to DayCasion, so probably outside. | Verified (cga.ct.gov) |
| **FL** §501.95 | A certificate "purchased … in this state may not have an expiration date, expiration period, or any type of postsale charge or fee". | "purchased for monetary consideration … redeemable for merchandise, food, or services". No amount requirement: **covered.** | May expire "as part of a loyalty or promotional program when the recipient does not pay a separate identifiable charge". Free codes are also not "purchased". | "may have an expiration date of **not less than 3 years** if it is provided as a charitable contribution, … and the expiration date is **prominently disclosed in writing** to the consumer at the time it is provided". | Verified (leg.state.fl.us) |
| **MA** c.200A §5D; c.266 §75C | A certificate "sold or offered to be sold shall be valid for **not less than 7 years**". Issue and expiry dates "clearly identified on its face". If not marked, "redeemable in perpetuity". Cash election after 90 % use. §75C: a fine for selling one with less than 7 years. | Defined in c.255D §1 (fetch **failed, 404**: unverified). | Not sold, so probably outside. | If the charity **sells** it at auction in MA, possibly 7 years (unverified). | §5D and §75C verified (malegislature.gov); c.255D §1 unverified |
| **ME** 33 M.R.S. §2052, §2067 | "**A period of limitation may not be imposed** on the owner's right to redeem the gift obligation" (§2067(4)). No fees except a disclosed issuance fee (5). Under $5 cash in person (6). | "Gift obligation" = an obligation "arising from a transaction between the business association and a consumer to provide goods or services … **for a specified amount shown in the record**" (§2052). Covered if an amount is shown. | No consumer transaction and no amount, so likely outside. | No exception found. | Verified (legislature.maine.gov) |
| **NH** RSA 358-A:2, XIII | Unlawful: "Selling gift certificates having a **face value of $250 or less** to purchasers which contain expiration dates". No dormancy or administrative fees. | "face value": a $77.98 code is covered. | "Selling … to purchasers", so free codes are outside. | Not sold by DayCasion, so probably outside. | Verified (gc.nh.gov) |
| **NY** GBL §396-i | A non-promotional certificate may expire no earlier than **9 years** after issue; the terms must be "clearly and conspicuously stated on such gift certificate" (5-a). No fees of any kind (5). Before an electronic purchase, state "TERMS AND CONDITIONS ARE APPLIED TO GIFT CERTIFICATES/GIFT CARDS" (2-a(b)). A scam-caution notice (2-b). Terms on the certificate, or on packaging or a document with a toll-free number on the certificate (3). No change of terms after issue (2). | "issued in a **specified amount**" and "purchased … on a prepaid basis" (1(a)(1)). Same question as Reg E; treat as covered. | "Promotional gift certificate" = "issued for no consideration" with "on the front … (i) a statement … issued for promotional purposes and (ii) the expiration date" (1(a)(3)): exempt from 5-a. A free code is probably not a "gift certificate" at all (not purchased or pre-funded). | 3-b: 5-a doesn't apply to certificates "sold below face value … to nonprofit and charitable organizations … for fundraising purposes". A donated code is arguably included. | Verified, **secondary copy** of the official text (newyork.public.law; nysenate.gov returned 403 today) |
| **RI** §6-13-12 | Unlawful "to limit the time for the redemption of a gift certificate or to place an expiration date upon" it. "**No gift certificate or any agreement … may contain language suggesting that an expiration date may apply.**" Sales records; a written numbered receipt over $50. Under $1: cash. | "made for **monetary consideration** … to the value shown in the record". Covered if a value is shown. | Excluded (i): "awards, loyalty, or promotional program without any money … given in exchange"; restrictions must be "disclosed … in writing, at the time … distributed". | No exception. Not purchased from DayCasion, so probably outside. | Verified (webserver.rilegislature.gov) |
| **TN** §47-18-127 | No expiry **less than 2 years** after issue; no issuance fee; no fees in the first 2 years. "Sold without an expiration date is valid until redeemed or replaced". | Undefined in the section; unclear. | Exempt (d)(1): "awards, loyalty, or promotional program without any money or anything of value being given in exchange". | Exempt (d)(2): "given or sold below face value to nonprofit or charitable organizations for fundraising purposes"; (d)(3): "Sold by a nonprofit … for fundraising". | Verified, **secondary copy** (legalfix.com) + TN Treasury guide (Apr 2022) |
| **WA** RCW 19.240 | "unlawful for any person … to **issue, or to enforce against a bearer**, a gift certificate that contains: (a) An expiration date; (b) Any fee". "A gift certificate is valid until redeemed or replaced." Under $5: cash. An agreement in violation is "void and unenforceable against the bearer" (.110). | "a promise … that consumer goods or services will be provided … **to the value or credit shown** in the record". Covered if a value is shown. "Issue" = "to sell **or otherwise provide**". | **No promotional exception.** Only (a) "awards or loyalty program". The expiry must be "disclosed clearly and legibly" (.030). | (b) "donated to a charitable organization without any money … in exchange … **if** … used by a charitable organization solely to provide charitable services". Whether an auction prize qualifies is unclear. | Verified (app.leg.wa.gov) |
| **WY** (governing-law state) | **No consumer gift-certificate expiry statute found.** Title 40 (Trade and Commerce) contains no "gift certificate" or "gift card" text; Title 34 has only unclaimed property (below). | n/a | n/a | n/a | Verified by full-text search of the official Title 34 and 40 PDFs (absence of a provision) |
| Other states (48 + DC) | **Not researched.** Many states have rules (e.g. IL, MN, NJ, CO, HI, VT, DC). "No expiry" is the only rule that is safe without a state-by-state survey. | | | | Unverified |

**Unclaimed property** (relevant to paid codes only; CPA / counsel):

| State | Rule | Status |
|---|---|---|
| **TN** (treasury guide for §66-29-102(9)) | Exempt if "The value does not expire", it "Decreases in value only by redemption", and it isn't convertible into money "unless required by law". **Otherwise not exempt: 5-year dormancy.** | Verified (TN Treasury Complete Reporting Guide, Apr 2022, p. 15) |
| **WY** W.S. 34-24-114 | Abandoned if the balance is over $100 and unredeemed for 5 years (a $77.98 code is under the threshold). Custody goes by the purchaser's last known address, else to WY as the issuer's domicile. "(e) A gift certificate … which **has no expiration date** and does not impose a fee … **is exempt**". | Verified (wyoleg.gov Title 34) |
| **NY** Aband. Prop. Law §1315 | (1) Unredeemed gift certificates, "including gift certificates for merchandise only in which case the face value … shall be deemed the amount", unclaimed **5 years** → abandoned. (1-b) Amounts "for goods not delivered", **3 years**. GBL §396-i(3-c) keeps this. | Verified, secondary copy (newyork.public.law) |
| **ME** §2067(3) | Not presumed abandoned if the issuer sold no more than $250,000 of gift obligations in the past calendar year. | Verified |
| **RI** §6-13-12 | "Due to the unlimited redemption period, the division of taxation shall not escheat the funds". | Verified |
| **WA** RCW 19.240.005 | The intent is to relieve businesses of reporting gift certificates as unclaimed property. | Verified |

## 4. Cross-cutting analysis

### 4.1 Is a paid "one book" code a gift certificate?
Federally, probably not on its own terms (comment 20(a)-3). But the gift page, Stripe line and purchaser email state $77.98,
and the comment treats a stated value ("a $50 value") as bringing the code back in. FL's definition has no amount
requirement, and CA's doesn't either. WA, CT, RI, ME, NH and NY turn on a value, face value or specified amount being
shown. Removing the price from every surface isn't realistic, because the receipt must show it. **Plan on paid codes being
gift certificates everywhere.** With "no expiry", the classification no longer matters for the expiry question (it still
matters for the disclosures in §5.1).

### 4.2 The 45-day window after redemption (rev. 1 P3, C3, D5)
No statute or commentary fetched mentions a completion deadline that starts after redemption. The risk is in how
"redeemed" would be read. Today, entering a paid code only opens a project; no goods or services have been delivered yet.
If the recipient doesn't order within 45 days, the value is lost. A regulator or court applying "valid until redeemed"
(CA (d), WA .020(3), TN (c)), "no expiration period" (FL) or "period of limitation" (ME §2067(4)) could treat that
forfeiture as an expiry of value the customer paid for. NY §1315(1-b) also treats money for "goods not delivered" as
unclaimed property after 3 years. **For paid gifts, remove the forfeiture.** The 45 days stays as the production schedule,
with reminders, and editing pauses, not the gift. For free gifts the forfeiture is low risk: promotional exemptions allow
an expiry, and staff can reopen editing. Counsel should confirm both.

### 4.3 Which state's law applies (rev. 1 P6)
The statutes attach to different acts: FL to a certificate "purchased … in this state"; CA, MA and NH to selling to a
purchaser; WA to issuing to, **or enforcing against, a bearer** (the recipient); NY to selling or issuing. A paid gift
therefore touches the purchaser's state and the recipient's state, and DayCasion knows the second only when the book ships.
The Wyoming governing-law clause (decision 3) is a contract term. WA declares a non-compliant agreement "void and
unenforceable against the bearer" (RCW 19.240.110), and the other statutes are consumer-protection rules that a
choice-of-law clause is generally not expected to displace. **This choice-of-law analysis is CLD's reading, not a fetched
authority; counsel must confirm it.** It is the main reason to prefer one nationwide "no expiry" rule over a
state-by-state rule.

### 4.4 Small balances and cash-back (rev. 1 P5)
The paid gift is a flat product: one hardcover of **up to** 80 pages for $77.98 (the Purchase Terms §8 draft; how pages
beyond 80 are charged wasn't checked here). A shorter book leaves no "remaining value", so the cash-back rules (CA under $15, WA under $5, MA 90 %, ME under $5, NY
under $5, RI under $1) shouldn't arise. CA §1749.5(b)(1) ("redeemable in cash … **or** subject to replacement") is
satisfied by replacing a lost code, i.e. resending it to the recipient's email. The terms shouldn't say "no cash value" without "except where the law
requires".

## 5. Recommendation per gift type, with draft wording and residual risk

### 5.1 PAID gifts: no expiration; pause, don't forfeit

**Decision needed (CEO):** replace "valid for five years from purchase, subject to applicable law" (31 Dec correction)
with "doesn't expire". None have been sold, so no customer contract changes. The price ($77.98) and decision 1 (final sale,
with the two exceptions) are unchanged.

Options considered:

| Option | Legal position | Verdict |
|---|---|---|
| **A. No expiry; 45 days after redemption = schedule, pause not forfeit** | Meets Reg E (no expiry disclosure needed; comments 20(e)-4, 20(f)-2) and CA, CT, FL, MA, ME, NH, NY, RI, TN and WA. TN and WY unclaimed property: exempt. | **Recommended** |
| B. 5 years "except where the law requires longer" | Needs the purchaser's and recipient's states. The clause itself is "language suggesting that an expiration date may apply", which CT and RI forbid. MA needs 7 years, NY 9, and CA, CT, FL, ME, NH, RI and WA none. Engineering needs a per-state expiry. In practice it means honouring indefinitely anyway. | Not recommended |
| C. 9 years (or 7) | Meets federal, NY, MA and TN. Still unlawful in CA, CT, FL, ME, NH, RI and WA. | Not recommended |

**Proposed Purchase Terms §8 "Validity" paragraph** (replaces the current validity paragraph and the "single use" sentence;
the "What you buy", "How it works" and "Final sale" paragraphs stay as drafted):

> **Validity:** a purchased gift code doesn't expire and has no fees. The recipient can redeem it once, at any time.
> After redeeming it, the recipient has 45 days to make and order the book, and we send reminders. If they need more time,
> they can email info@daycasion.com and we'll reopen editing. An unfinished gift isn't cancelled or lost.
>
> If the book described above is no longer offered when the gift is redeemed, we'll provide a comparable ScrapCasion
> hardcover at no extra cost. If we can't, we'll refund the purchase price (Refunds & Returns, section 4).
>
> A gift code has no cash value, except where the law requires it. It can't be resold. If the code is lost, we'll resend it to the
> recipient's email address.

(The "comparable book" sentence doesn't change the price. It applies decision 1's "DayCasion can't fulfil" exception to
a format change, which a non-expiring code makes more likely over time.)

**Refunds & Returns §4:** no change needed. "We don't refund a gift because the code wasn't redeemed" stays true.

**Surfaces to change at the paid-gift launch** (copy drafts; code and config changes need separate authorization):

| Surface | Today | Proposed |
|---|---|---|
| Gift page summary (`giftbuy.js:84`) | "The recipient has 5 years to redeem the gift code, then 45 days to make and order the book" | "The gift code doesn't expire. After redeeming it, the recipient has 45 days to make and order the book, and can ask us for more time." |
| Gift page, before the Pay button (new; NY GBL §396-i(2-a)(b)) | none | "TERMS AND CONDITIONS ARE APPLIED TO GIFT CERTIFICATES/GIFT CARDS. [Purchase Terms, section 8]" |
| Checkbox (`giftbuy.js:97`) | "… valid for five years from purchase, subject to applicable law …" | "I understand this gift is final sale, except where a refund is required by law or DayCasion can't fulfill the gift. The code doesn't expire and has no fees." (This also closes REVIEW.md's "can't fulfill" alignment item.) |
| Scam caution near the gift offer (NY §396-i(2-b); use the NY Division of Consumer Protection's model notice if one exists: **not fetched**) | none | "Only buy a DayCasion gift for someone you know. DayCasion will never ask you to pay a bill, fine or debt with a gift code. If someone does, it's a scam: stop, and report it at ReportFraud.ftc.gov." |
| Stripe line item | "Redeemable within 5 years" | "ScrapCasion gift: one hardcover book with standard shipping. Code doesn't expire." |
| Recipient email: **this is "the certificate"** (Reg E (c)(4); NY §396-i(3); MA "on its face") | "Your gift code: … Redeem it by <date>." | "Your gift code: **XXXX** · Issued <Month D, YYYY> · **Doesn't expire** · No fees · Good for one personalized ScrapCasion hardcover (up to 80 pages) with standard shipping to the contiguous US or DC. Redeem once at <link>. After you redeem it, you have 45 days to make and order your book; we'll remind you, and if you need more time just email info@daycasion.com. Final sale (except where the law requires a refund or we can't fulfill the gift); no cash value except where the law requires; can't be resold; a lost code can be resent to this email address. Full terms: legal.daycasion.com/purchase-terms (section 8)." |
| Purchaser email | "can redeem it until <date>" | "The code doesn't expire. After redeeming it, [name] has 45 days to make and order the book and can ask us for more time." + the same terms line. |
| Studio redeem step (`onboard.js:271`, paid) | "Redeem by: this gift code is valid until <date>. After you redeem it, the 45 days … begin." | "This gift doesn't expire. After you redeem it, you have 45 days to make and order your book. Need more time? Email info@daycasion.com and we'll reopen it." |
| Studio after day 45 (`formats.js:51-55`, **paid only**) | "the gift expires: it can't be redeemed again or replaced" | "Editing is paused. Your gift is still yours: email info@daycasion.com and we'll reopen it so you can finish and order your book." |

**Engineering needed at the paid-gift launch** (not now): `expires_at` = null or "no expiry" for `consumer_purchase`
(redemption checks, the Gathering `join_closes_at` and the admin "expired" views must accept it); no forfeiture for paid
gifts after day 45, with the staff reopen tool (today complimentary-only) extended to paid gifts or a self-serve resume;
and the copy above.

**Residual risk (Option A):** low for the expiry rules. What remains:
1. An open-ended fulfilment liability. Cost increases on a fixed-price code fall on DayCasion, which is a business risk,
   not a legal one.
2. Unclaimed property for non-expiring codes in states without an exemption. NY §1315(1) (5 years, face value for
   merchandise-only certificates) is verified; others aren't researched. The reporting state generally follows the
   purchaser's address. CPA to confirm.
3. The NY §396-i(3) placement rules: terms "on the gift certificate", or on an accompanying document **with a toll-free
   number**. DayCasion has no toll-free number, so the key terms must sit in the email itself, as drafted. Counsel to
   confirm.
4. States not researched (§3, last row).

### 5.2 COMPLIMENTARY gifts: keep 365 days; disclose "PROMOTIONAL" and the expiry on the code

**Decision needed (CEO):** keep `code_valid_months` = 12 (no change) and adopt the disclosure below. Existing codes keep
their dates; adding a disclosure changes no term.

**Why 365 days is defensible:** the codes are free, state no dollar value and aren't marketed to the public.
- Federal: probably outside §1005.20 (comment 20(a)-3; exclusion (b)(4)), and within (b)(3) if the on-code wording is added.
- FL: not "purchased", and its promotional exception applies.
- NY: not purchased or pre-funded, and its promotional definition applies.
- CT ("for consideration"), RI ("monetary consideration", with a promotional exclusion) and NH ("selling"): outside.
- TN: (d)(1) exemption. CA: (e)(1) exemption with the capitals rule. MA: not "sold". ME: no transaction or amount.
- The only gap is **WA**: "issue" includes "otherwise provide", and there's no promotional exception. The mitigation is
  that WA's definition needs a "value or credit shown", so the code should never show a dollar value.

**Proposed Purchase Terms §9:**

> A complimentary ScrapCasion gift is a promotional gift from DayCasion. It costs the recipient nothing and isn't a
> purchase. Its code expires on the date given with the code, normally one year after it's issued. After redeeming it,
> the recipient has 45 days to make and order the book; if more time is needed, email info@daycasion.com and we may reopen
> editing. A complimentary gift has no cash value and no fees, and it can't be refunded, sold or transferred. Codes we
> donate to a charity follow the terms and expiration date on the certificate given to the charity. Existing codes keep
> the terms they were issued with.

**Handover text** (staff message, card or future email; put the first line first, in capitals, at 10-point or larger,
for CA §1749.5(e)(1) and Reg E (a)(4)(iii)(A)–(B)):

> **PROMOTIONAL GIFT — EXPIRES <MONTH D, YYYY>**
> DayCasion complimentary gift code: **XXXX**
> Good for one ScrapCasion hardcover book with standard shipping to the contiguous US or DC. Redeem it at <link> by the
> date above; then you have 45 days to make and order your book. No cash value. No fees. Terms:
> legal.daycasion.com/purchase-terms (section 9).

Don't state a dollar value ("$77.98 value"). That would bring the code within Reg E comment 20(a)-3 and the WA, CT and RI
definitions.

**Studio redeem step (`onboard.js:271`, complimentary):** "Promotional gift: this code expires on <date>. After you
redeem it, you have 45 days to make and order your book." **Staff page (`compgifts.js:249`):** add a reminder to "give the
code with the PROMOTIONAL GIFT — EXPIRES line".

**The 5 unredeemed friends-and-family codes:** recommended but not required. Staff send each holder a short note with the
handover text, using their existing date. This changes no term.

**Residual risk:** low.
1. WA's missing promotional exception (mitigated: no value shown; the Studio already states the date).
2. Codes handed over before the disclosure is adopted don't meet the Reg E (a)(4)(iii) wording. They rely on "no specified
   amount" / (b)(4) instead, which is also likely sufficient.
3. The 45-day forfeiture of a free gift: no authority found against it, and the promotional exemptions permit an expiry.

### 5.3 CHARITABLE gift (Bully Ball 18): 3-year minimum and a disclosed certificate before 27 Feb 2027

**Decisions needed (owner / CEO), before the auction on 27 Feb 2027:**
1. **Expiry:** extend the code and its Gathering to **27 Feb 2030, 23:59:59 Central (2030-02-28 05:59:59 UTC)**, three years
   from the auction. This meets FL's "not less than 3 years" however it is measured (from donation or from the auction).
   It exceeds TN's 2-year floor (TN exempts it anyway), and it only lengthens what bidders were told ("one full year"),
   so it reopens nothing. It is a production write, using the same method and guards as the 29 Dec record, under
   **separate owner authorization**. It is **not done here**.
   - Alternative: honour it with no expiry. This covers even MA's 7 years if the event or winner is in MA (location
     unknown).
   - Not recommended: keeping 27 Feb 2028. It falls short of FL's 3 years if the winner is in FL, and the winner isn't
     known yet.
2. **Certificate text for the charity** (Reg E (a)(4)(iii) + comment 20(a)(4)-1.vii; FL "prominently disclosed in
   writing … at the time it is provided"; WA .030(2) "clearly and legibly"; CA (e) capitals, 10-point):

> **DONATED PROMOTIONAL GIFT — EXPIRES FEBRUARY 27, 2030**
> Donated by DayCasion LLC to <charity> for Bully Ball 18. Gift code: **XXXX**
> Good for one ScrapCasion hardcover book with standard shipping to the contiguous US or DC. Redeem at <link> by the date
> above; after redeeming you have 45 days to make and order your book, and we'll reopen editing if you ask for more time.
> No fees. No cash value; not redeemable for cash under California law. Questions: info@daycasion.com. Terms:
> legal.daycasion.com/purchase-terms (section 9).

3. **Marker:** record the code as charitable now in a register outside the DB (for example a `CHARITABLE_GIFTS.md` beside
   the extension record: code hint, charity, event date, expiry, certificate text, what the listing promised). Adding a
   `source = 'charitable'` value, or a flag, with a staff filter is a later code change (§6, optional).
4. **Check with the charity what its listing says** (rev. 1 D4), and where the event is held (FL / MA relevance).

**Residual risk:** low if items 1 and 2 are done before the auction.
1. WA's charitable exception ("solely to provide charitable services") may not fit an auction prize. A 3-year date
   disclosed on the certificate, and staff honouring late redemptions on request, reduce this.
2. MA's 7 years, if the charity's sale in MA counts as "sold". Only the no-expiry alternative closes this.
3. CA (e)(2)'s "30 days" wording needs checking on leginfo. The certificate also qualifies under (e)(1) (promotional,
   nothing paid to the issuer) only if the winner's bid isn't treated as "money … given in exchange", which is uncertain.
   The 3-year disclosed date is the practical answer.

### 5.4 Rev. 1 questions: where each landed

| ID | Resolution |
|---|---|
| P1 coverage of a one-book code | §4.1: treat as covered. Moot for expiry under Option A; the disclosures in §5.1 still apply |
| P2 NY 9-year, FL / WA no-expiry vs 5 years | Option A (no expiry) |
| P3 / C3 / D5 45-day window | §4.2: paid = pause, not forfeit; free = keep, with reopen on request |
| P4 unclaimed property | No expiry → TN and WY exempt; NY §1315 and others → CPA (§7) |
| P5 cash-back | §4.4: not applicable to a flat one-book code; "except where the law requires" wording |
| P6 "subject to applicable law" | Removed; replaced by a definite rule |
| C1 promotional disclosures | §5.2 handover text |
| C2 WA has no promotional exception | Residual risk; no value shown |
| C4 corporate credits | Out of scope (a separate contract; "never expire" already) |
| D1 no charitable category | Register now; DB value optional later |
| D2 FL 3-year | Extend to 27 Feb 2030 |
| D3 on-code disclosures | §5.3 certificate text |
| D4 charity listing | Owner to check |

## 6. Blockers vs optional improvements

**A. Genuine blockers for the standalone ScrapCasion launch** (paid gifts are not sold at that launch):

| # | Item | Type | Owner |
|---|---|---|---|
| S-1 | The Purchase Terms published at launch must not state a 5-year paid-gift expiry. CT §42-460(a) and RI §6-13-12 forbid even "language suggesting that an expiration date may apply". Either publish the §5.1 §8 wording, or mark §8 "[applies when gift purchases open]" with no expiry language. §9 uses the §5.2 wording. | Text only, no code. Part of the counsel review already required before publication | CEO + counsel |

Nothing else in this document gates the standalone launch. Complimentary gifts already exist, and the launch doesn't
change how they work.

**B. Blockers for the later paid-gift launch:**

| # | Item | Type |
|---|---|---|
| G-1 | CEO decision: paid codes don't expire (replaces the 31 Dec "five years, subject to law") | Decision |
| G-2 | Config and code: no `expires_at` for `consumer_purchase`; redemption, `join_closes_at` and admin views accept it | Code (separate authorization) |
| G-3 | No forfeiture of paid gifts after day 45 (pause plus reopen on request or self-serve); the Studio day-45 copy for paid gifts | Code + copy |
| G-4 | Disclosures: the recipient email as the certificate (issue date, doesn't expire, no fees, key terms), the purchaser email, the Stripe line, the NY "TERMS AND CONDITIONS …" statement and scam caution, and the checkbox with the "can't fulfill" exception (§5.1 table) | Copy (code deploy) |
| G-5 | Counsel sign-off: coverage (§4.1), choice of law (§4.3), the 45-day pause (§4.2), NY §396-i(3) term placement without a toll-free number, the CA / MA items left unverified, and the states not researched | Counsel |
| G-6 | CPA: unclaimed property for non-expiring codes (NY §1315 5-year; purchaser-address priority; the TN / WY exemptions), and the accounting for unredeemed codes | CPA |

**C. Required follow-ups that don't gate a launch:**

| # | Item | Deadline |
|---|---|---|
| F-1 | Bully Ball 18: extend to 27 Feb 2030 (owner-authorized production write) and give the charity the certificate text; check its listing and the event location | **Before 27 Feb 2027** |
| F-2 | Complimentary codes from now on: hand over with the "PROMOTIONAL GIFT — EXPIRES <DATE>" text, and never state a dollar value | Before the next code is issued |

**D. Optional improvements:**

| # | Item |
|---|---|
| O-1 | A `source = 'charitable'` value (or flag) with a staff filter and reporting (migration + code) |
| O-2 | A complimentary gift email template that adds the disclosure automatically |
| O-3 | Send the disclosure note to the 5 unredeemed friends-and-family holders |
| O-4 | Self-serve "resume editing" for complimentary gifts (today staff-only, 1–30 days) |
| O-5 | Record the purchaser's and recipient's states on paid gifts (unclaimed-property priority; state-specific questions) |
| O-6 | A courtesy rule: staff honour a recently expired complimentary code on request (reduces the WA residual risk) |
| O-7 | A 50-state survey beyond the 11 states here (only needed if DayCasion ever wants any paid-gift expiry) |

## 7. What truly needs counsel (and CPA)

1. **Confirm Option A** and the §8 wording, including whether the 45-day *pause* (not forfeiture) is enough under the
   "valid until redeemed" and "no expiration period" statutes (§4.2).
2. **Choice of law** (§4.3): confirm the Wyoming clause doesn't displace the purchaser's or recipient's state gift laws.
3. **NY §396-i(3) placement:** are the terms in the email "on the gift certificate" without a toll-free number? And the
   2-a / 2-b notices for an online-only seller.
4. **Complimentary:** confirm the §9 wording, the handover disclosure and the WA position.
5. **Charitable:** confirm 3 years plus the certificate text, and whether a charity-auction sale brings in MA's 7 years or
   California's (e)(2).
6. **CPA:** unclaimed property for non-expiring paid codes (NY §1315; others), and the accounting and tax treatment of
   unredeemed codes. The sales-tax treatment at redemption is already designed separately.
7. **Unverified sources to read before sign-off:** MA c.255D §1 (definition); CA §1749.5 on leginfo (the (e)(2) "30 days"
   wording); the current NY text on nysenate.gov; TN §47-18-127 and §66-29 on an official site; states not researched.

## 8. Sources fetched (2 Jan 2027)

| Source | URL | Result |
|---|---|---|
| 12 CFR §1005.20 (official eCFR, up to date as of 30 Dec 2026) | https://www.ecfr.gov/api/versioner/v1/full/2026-12-30/title-12.xml?part=1005&section=1005.20 (web page https://www.ecfr.gov/current/title-12/chapter-X/part-1005/subpart-A/section-1005.20 redirects to a bot check) | OK: full text read |
| Reg E Supplement I (official interpretations, incl. comments 12(b)-1, 20(a)-1 to -3, 20(a)(4)-1 to -3, 20(b)-1, -2, 20(b)(4)-1, 20(b)(5)-1, 20(c)(3)-2, 20(c)(4)-1, 20(e)-1, -3 to -5, 20(f)-1, -2) | https://www.ecfr.gov/api/versioner/v1/full/2026-12-30/title-12.xml?part=1005&appendix=Supplement%20I%20to%20Part%201005 | OK |
| CFPB, "Gift cards: clarifying the laws in Maine and Tennessee" (2013 determinations) | https://www.consumerfinance.gov/about-us/blog/gift-cards-clarifying-the-laws-in-maine-and-tennessee | OK |
| CA Civ. Code §1749.45, §1749.5, §1749.6 (copy of the official text) | https://california.public.law/codes/ca_civ_code_section_1749.45 · …_1749.5 · …_1749.6 | OK (leginfo.legislature.ca.gov: 403) |
| CT Gen. Stat. §42-460 (ch. 743cc) | https://www.cga.ct.gov/current/pub/chap_743cc.htm | OK |
| CT Gen. Stat. §3-56a(5), §3-65c (ch. 32) | https://www.cga.ct.gov/current/pub/chap_032.htm | OK |
| CT Judicial Branch Law Library, gift certificates | https://jud.ct.gov/LawLib/Law/gift_cert.htm | OK (index only) |
| FL Stat. §501.95 | http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599/0501/Sections/0501.95.html | OK |
| MA G.L. c.200A §5D | https://malegislature.gov/Laws/GeneralLaws/PartII/TitleII/Chapter200A/Section5D | OK |
| MA G.L. c.266 §75C | https://malegislature.gov/Laws/GeneralLaws/PartIV/TitleI/Chapter266/Section75c | OK |
| MA G.L. c.255D §1 | https://malegislature.gov/Laws/GeneralLaws/PartI/TitleXV/Chapter255D/Section1 (and …/TitleXX/…) | **FAILED (404): unverified** |
| ME 33 M.R.S. §2067 | https://legislature.maine.gov/statutes/33/title33sec2067.html | OK |
| ME 33 M.R.S. §2052 (definitions) | https://legislature.maine.gov/statutes/33/title33sec2052.html | OK |
| NH RSA 358-A:2 | https://gc.nh.gov/rsa/html/XXXI/358-A/358-A-2.htm | OK |
| NY GBL §396-i (copy of the official text, "updated Jun 23, 2023") | https://newyork.public.law/laws/n.y._general_business_law_section_396-i | OK (nysenate.gov: 403; legislation API: 401) |
| NY Aband. Prop. Law §1315 (copy) | https://newyork.public.law/laws/n.y._abandoned_property_law_section_1315 | OK |
| RI Gen. Laws §6-13-12 | https://webserver.rilegislature.gov/Statutes/TITLE6/6-13/6-13-12.htm | OK |
| TN Code §47-18-127 (copy) | https://www.legalfix.com/statutes/state-codes/tennessee/title-47/chapter-18/part-1/section-47-18-127 | OK (Justia / FindLaw: 403) |
| TN Treasury, Unclaimed Property Complete Reporting Guide (Apr 2022), p. 15 | https://mtas.tennessee.edu/system/files/mrln/books/main/TNReporting-CompleteReportingGuide.pdf | OK |
| WA RCW 19.240 | https://app.leg.wa.gov/RCW/default.aspx?cite=19.240&full=true | OK |
| WY Title 34 (W.S. 34-24-114) | https://wyoleg.gov/statutes/compress/title34.pdf | OK |
| WY Title 40 (Trade and Commerce), full-text search for "gift certificate" / "gift card" | https://wyoleg.gov/statutes/compress/title40.pdf | OK (no match) |
| Bully Ball 18 event location | web search | **Not found: owner to confirm** |

Not legal advice. The wording above is a proposal for the CEO and counsel, and nothing here has been published, deployed
or written to production.
