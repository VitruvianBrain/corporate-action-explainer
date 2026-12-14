> Test run on official filings with the skill as of commit 4be039e. The skill was improved after this run, using the gaps listed at the end. Figures are as read by AI and spot-checked; check each one against the cited page before you use it.

# Corporate Action Explainer test: Tech Mahindra 1:1 bonus (and ₹15 interim dividend), 100 shares bought at ₹1,500

Source used (official Tech Mahindra Ltd filings on BSE, scrip 532755):
- **[Board]** Outcome of Board Meeting, 15-Oct-2026 (61 PDF pages; also has Q2 FY27 results and the interim dividend): https://www.bseindia.com/xml-data/corpfiling/AttachHis/a49efa51-f08b-4b61-8273-6c8e45af9b76.pdf
- **[Notice]** Postal Ballot Notice, filed 22-Oct-2026 (notice dated 15-Oct-2026): https://www.bseindia.com/xml-data/corpfiling/AttachHis/7f40f78b-5e8b-489e-a396-e8b3ad8933bf.pdf
- **[Outcome]** Postal Ballot voting results, 21-Nov-2026: https://www.bseindia.com/xml-data/corpfiling/AttachHis/1a95ef84-743c-4a0c-9e48-576c2988f441.pdf
- **[RD]** Record Date intimation, 23-Nov-2026: https://www.bseindia.com/xml-data/corpfiling/AttachHis/0c928116-6b3c-4d8f-bf24-abe0f8c77870.pdf

Skill version: as in the repo today (after commit 4be039e)

User request: "I hold 100 Tech Mahindra shares bought at ₹1,500 each. What does the bonus do to my holding?"
Test-run date: 13-Dec-2026.

**Pages read.** Board: PDF pp. 1-5 (covering letter and Annexure A), p. 20 and p. 28 (results notes), p. 30 and pp. 42-43 (press release, presentation); all 61 pages searched for "bonus", "dividend" and "record date". The rest (financial results and audit reports) was not used. Notice: PDF pp. 1-2 (covering letter), 6-7 (bonus resolution), 16-17 (explanatory statement); all pages searched. Outcome: PDF pp. 1-5; pp. 4-5 are images (vote tables), read from the page images rendered with macOS PDFKit; PDF pp. 6-9 (Scrutinizer's report) have no text layer and were not read. RD: 1 page, read in full.
**Page numbers.** Board pp. 1-5: printed "Page n of 5" = PDF page; for other Board pages the PDF page is cited. Notice: printed page = PDF page − 2 (from PDF p. 4 on). Outcome: printed page = PDF page.

---

## 1. Watch-outs first
- **The bonus is already done.** The record date was **Monday, 30-Nov-2026** [RD p. 1]. The deemed allotment date was **Tuesday, 01-Dec-2026**, and the bonus shares could be traded from **Wednesday, 02-Dec-2026** [RD p. 1]. Today is 13-Dec-2026, so buying now does not give bonus shares.
- **Did you qualify?** You get the bonus only if the 100 shares were in your demat account on the record date. Under T+1 settlement, that means you bought them by **Friday, 27-Nov-2026** at the latest (calculated: one trading day before 30-Nov-2026). Your buy date is not given. If you bought before then, check that your demat account now shows 200 shares. If you bought on or after 30-Nov-2026, you do not get these bonus shares.
- **Record date on a weekend or holiday?** 30-Nov-2026 is a Monday (calculated by calendar), so it is not a weekend. The filings do not list exchange holidays, so whether 27-Nov-2026 and 30-Nov-2026 were trading days **needs a check** against the NSE/BSE 2026 holiday list.
- **Ex-date: not given in the filings.** The filings give only the record date. Under T+1 the ex-date is usually the same day as the record date, so 30-Nov-2026 (calculated, not stated in the filing).
- **Approvals: all done.** Shareholders passed the bonus resolution on 21-Nov-2026 [Outcome p. 1]. Votes for were 96.0760% of the votes cast and votes against were 3.9240% [Outcome p. 5, read from the page image]. The authorised capital was raised to ₹1,000 crore on 21-Nov-2026 [Outcome p. 1].
- **Tax point: check the current rule.** Bonus shares have special tax rules for their cost and holding period. I searched incometaxindia.gov.in, but the text of the Income-tax Act, 2025 (as amended by the Finance Act, 2026) was blocked for automated reading (HTTP 403). So the rule is not confirmed. **Tax: check the current rule with the Income Tax Department or a tax adviser.** No rate or cost figure is given here.
- **Second action in the same filing:** a ₹15 interim dividend with an earlier record date (23-Oct-2026). It is explained in Block A below.

## 2. What it is, in one line
For every 1 Tech Mahindra share you held on the record date, the company gave you 1 new fully paid share of face value ₹5, free [Board p. 2, p. 4 item 5; RD p. 1]. The company pays for these shares from its own reserves, not from your money [Board p. 4 item 4].

---

## Block A: Interim dividend (earlier date)

**What it is:** an interim dividend of ₹15 per share of face value ₹5 (300%) for FY 2026-27 [Board p. 1].

| Date | Event | Source | What you do |
|---|---|---|---|
| 15-Oct-2026 (Thu) | Board declares the dividend | Board p. 1 | Nothing |
| 23-Oct-2026 (Fri) | Record date | Board p. 1 | Have the shares in your demat account at the end of the day (under T+1, bought by 22-Oct-2026: calculated) |
| By 13-Nov-2026 | Paid electronically | Board p. 1 | Check your bank account |

**Your amount, if you held the 100 shares on 23-Oct-2026:** 100 × ₹15 = **₹1,500** (calculated). The bonus shares came after this record date, so they did not get this dividend.
**Choice:** none. Tax may be deducted at source. Check the current rule; the filing gives no TDS details.

---

## Block B: 1:1 bonus issue (the user's question)

### 3. Timeline
| Date | Event | Source | What you do |
|---|---|---|---|
| 15-Oct-2026 (Thu) | Board recommends the 1:1 bonus, subject to shareholder approval | Board p. 2; results note PDF p. 20 | Nothing |
| 16-Oct-2026 (Fri) | Cut-off date: only holders on this date can vote | Notice p. 1 (PDF); Outcome p. 3 | Nothing |
| 23-Oct-2026 (Fri) 9:00 a.m. to 21-Nov-2026 (Sat) 5:00 p.m. | Remote e-voting | Notice p. 1 (PDF); Outcome p. 3 | Vote, if you held shares on 16-Oct-2026 |
| 21-Nov-2026 (Sat) | Resolution passed; authorised capital raised to ₹1,000 crore | Outcome p. 1 | Nothing |
| 23-Nov-2026 (Mon) | Record date fixed | RD p. 1 | Nothing |
| 27-Nov-2026 (Fri) | Last day to buy and still qualify (calculated, T+1; holiday status needs a check) | calculated | Buy by this day if you want the bonus |
| **30-Nov-2026 (Mon)** | **Record date** (ex-date usually the same day: calculated) | RD p. 1 | Hold the shares at end of day |
| 01-Dec-2026 (Tue) | Deemed allotment date | RD p. 1 | Nothing |
| 02-Dec-2026 (Wed) | Bonus shares can be traded | RD p. 1 | Check your demat account for the new shares |
| By 15-Dec-2026 | The Board's estimate for the credit date (made on 15-Oct-2026) | Board p. 5 item 10 | If the shares are still missing after this date, ask your broker (DP) or the RTA |

### 4. Before vs after (your 100 shares)
The filings do not give a market price. I use your buy price of ₹1,500 **only as an illustration** of how the price adjusts. The real ex-date price was set by the market.

| | Before (up to 27-Nov-2026) | After (from 30-Nov-2026 ex-date) |
|---|---|---|
| Number of shares | 100 | **200** (calculated: 100 + 100 × 1 ÷ 1) |
| Price per share (illustration) | ₹1,500 | about ₹750 (calculated: 1,500 × 1 ÷ (1 + 1)) |
| Total value (illustration) | ₹1,50,000 (calculated: 100 × 1,500) | about ₹1,50,000 (calculated: 200 × 750) |
| Face value per share | ₹5 [Board p. 4 item 1] | ₹5 [RD p. 1] |
| Total amount you paid | ₹1,50,000 (calculated) | ₹1,50,000 (you paid nothing more) |

- **Fractions:** none for you. A 1:1 ratio on 100 shares gives a whole number. The filings do not describe how fractions are handled: not given in the document.
- **The new shares rank pari passu**, which means they are equal in every way to your old shares [Notice p. 4 (PDF p. 6)].
- **Physical shares:** bonus shares are issued in demat form only. If you hold paper certificates, your bonus shares go to a demat suspense account and their votes are frozen until you open a demat account [Notice p. 4 (PDF p. 6); Notice p. 15 (PDF p. 17)].

**Company level, for context:**
- Paid-up shares before the bonus: 98,02,05,040 of ₹5 each (₹4,90,10,25,200) [Board p. 4 item 6; Notice p. 15 (PDF p. 17)]. The same number appears as total shares in the vote table [Outcome p. 5].
- Bonus shares (estimate): 98,02,05,040 [Board p. 4 item 3]. Shares after the bonus: 1,96,04,10,080 (₹9,80,20,50,400) [Board p. 5]. Check: 98,02,05,040 × 2 = 1,96,04,10,080 (calculated, matches).
- Reserves moved into share capital: ₹490.10 crore [Board p. 5 item 7]. Check: 98,02,05,040 × ₹5 = ₹490.10 crore (calculated, matches). Reserves available on 31-Mar-2026: Securities Premium ₹2,831.1 crore, Capital Redemption Reserve ₹10.3 crore, Retained Earnings ₹18,372.6 crore [Board p. 5 item 8].
- The final number of bonus shares depends on the shares on the record date [Board p. 4 item 3]. No filing here gives the final allotment figure: not given in the document.

**Cost basis: check the current tax rule.** The current rule (Income-tax Act, 2025, as amended) could not be opened on an official site in this run, and the company's filings give no cost-split note. So I do not calculate a cost per share. What is certain: you paid ₹1,50,000 in total for the original 100 shares. How that cost is split between the old and new shares for tax is set by the tax law, not by this filing.

### 5. Choices
None. The bonus was given automatically to every eligible holder on the record date [Notice p. 4 (PDF p. 6)]. There was no form to fill and nothing to pay.

### 6. Common mistakes
1. **"I got ₹1,50,000 of free shares."** No. The total value stays about the same. The company is now cut into twice as many pieces.
2. **"The share price halved, so I lost 50%."** No. You now hold 200 shares, so the total is about the same (see the table).
3. **Spreading your ₹1,50,000 cost evenly over 200 shares (₹750 each) for tax.** This may be wrong. The tax rules for the cost and holding period of bonus shares are special. Check the current rule before you sell any shares.

### 7. Disclaimer
Educational explanation, not tax, legal or investment advice, or a research recommendation.

---

## Items marked "needs a check"
1. **Reserves source.** The Board letter and the Notice say the bonus may come from the Securities Premium, General Reserves, Retained Earnings or other permitted reserves [Board p. 2; Notice p. 4 (PDF p. 6)]. But the table of available reserves lists only Securities Premium, Capital Redemption Reserve and Retained Earnings, with no General Reserve figure [Board p. 5 item 8]. Both can be correct: the resolution may use standard wording that covers any reserve, while the company has no General Reserve balance. Needs a check.
2. **"Recommended" vs "approved".** The Board letter says the Board "recommended" the bonus [Board p. 2]. The results note says the Board "approved the issue ... subject to approval of the shareholders" [Board PDF p. 20, p. 28]. Both can be correct: the Board approved the proposal and recommended it to shareholders. Needs a check (wording only).
3. **Credit date.** The Board estimated credit "by 15 December 2026" [Board p. 5 item 10]. The later record-date letter gives deemed allotment on 01-Dec-2026 and trading from 02-Dec-2026 [RD p. 1]. Not a conflict: the later filing gives the exact dates, and they fall within the earlier estimate.
4. **Holiday status of 27-Nov-2026 and 30-Nov-2026:** not in the filings. Needs a check against the exchange holiday list.

---

## Test verdict

**Pass with gaps.**

What worked: every ratio, date and share count came from the four BSE filings, each with a page. The two actions were split into two blocks in date order. The user's numbers were used. Cost basis was not calculated. No verdict was given. Every calculated figure was recomputed in python3 and matched the filings (98,02,05,040 × 2 = 1,96,04,10,080; × ₹5 = ₹490.10 crore; promoter + institution + non-institution shares 34,26,99,332 + 55,54,12,753 + 8,20,92,955 = 98,02,05,040; votes 81,79,01,914 + 3,34,05,022 = 85,13,06,936, so 96.0760% for and 3.9240% against).

Gaps:
1. **Tax not confirmed.** incometaxindia.gov.in returned HTTP 403 for the Income-tax Act, 2025 PDF and the section page. Search snippets pointed to older (1961-Act era) department guidance, which the skill forbids citing for later transfers. So the "check the current rule" path was followed for both the bonus cost basis and dividend TDS. The answer cannot tell the user their tax cost, which is the most useful number for them.
2. **No market price.** The filings give no share price, so the before/after price is an illustration based on the user's buy price.
3. **Eligibility depends on the user's buy date, which was not given.** The answer shows both cases.
4. **Holiday check** was by weekday only. No exchange holiday list was allowed as a source.
5. **The Scrutinizer's report** (Outcome PDF pp. 6-9) is image-only and was not read. The vote results on pp. 4-5 were read from page images.

### Spot check (cited page re-opened)
| # | Figure / date | Cited page | Re-opened text | Result |
|---|---|---|---|---|
| 1 | Bonus ratio 1:1 | Board p. 2 | "in the ratio of 1:1" | Match |
| 2 | Interim dividend ₹15 per share | Board p. 1 | "Rs. 15/- per equity share" | Match |
| 3 | Dividend record date 23-Oct-2026 (Fri); paid by 13-Nov-2026 | Board p. 1 | "Friday, 23 October 2026"; "paid by 13 November 2026" | Match |
| 4 | Pre-bonus shares 98,02,05,040 | Board p. 4 | "98,02,05,040" | Match |
| 5 | Post-bonus shares 1,96,04,10,080; reserves ₹490.10 crore | Board p. 5 | "1,96,04,10,080"; "Rs. 490.10 crore" | Match |
| 6 | Estimated credit by 15-Dec-2026 | Board p. 5 | "by 15 December 2026" | Match |
| 7 | Bonus shares rank pari passu | Notice PDF p. 6 | "rank pari-passu" | Match |
| 8 | Voting cut-off date 16-Oct-2026 | Notice PDF p. 1 | "Friday, 16 October 2026" | Match |
| 9 | Resolution passed 21-Nov-2026; e-voting ended Sat 21-Nov-2026 | Outcome p. 1, p. 3 | "approved and passed"; "Saturday, 21 November 2026" | Match |
| 10 | 96.0760% for, 3.9240% against | Outcome p. 5 (image) | 96.0760 / 3.9240 | Match |
| 11 | Record date Mon 30-Nov-2026 | RD p. 1 | "Monday, 30 November 2026" | Match |
| 12 | Deemed allotment Tue 01-Dec-2026; trading Wed 02-Dec-2026 | RD p. 1 | "Tuesday, 1 December 2026"; "Wednesday, 2 December, 2026" | Match |

All 12 match. Weekdays were also checked by calendar (python3): every weekday printed in the filings is correct.

### Differences vs the old draft example (`examples/corporate-action-explainer.md`, which used news)
| Item | Old draft (news) | This run (filings) |
|---|---|---|
| Source | News sites (Angel One, DSIJ, PSU Connect) | Four BSE filings, with page citations |
| Record date 30-Nov-2026, allotment 01-Dec-2026, trading 02-Dec-2026 | Same | Same [RD p. 1]: no date conflict |
| Ex-date | Shown as a fact ("Record date / ex-date") | Not in the filings; shown as calculated (T+1) |
| Bonus size | "about 98.02 crore new shares", "about ₹490 crore" | 98,02,05,040 shares; ₹490.10 crore [Board pp. 4-5]: consistent, more exact |
| Voting | "approved" | 96.0760% for, 3.9240% against [Outcome p. 5]; cut-off 16-Oct-2026 (old draft said "Vote if you want" without saying only holders on 16-Oct-2026 could vote) |
| Interim dividend | One mention in the timeline only | Own block: ₹15, record date 23-Oct-2026, paid by 13-Nov-2026 [Board p. 1] |
| Estimated credit date 15-Dec-2026 | Missing | Added [Board p. 5] |
| Buy-by date (27-Nov-2026) | Missing | Added (calculated) |
| Holding | Made-up 100 shares at price P / X | User's 100 shares at ₹1,500 (as an illustration) |
| Physical holders / suspense account | Missing | Added [Notice PDF pp. 6, 17] |
| Disclaimer | Missing "or a research recommendation" | Full skill wording |

No figure or date in the old draft conflicts with the filings. The differences are omissions and one item shown as fact (ex-date) that the filings do not state.
