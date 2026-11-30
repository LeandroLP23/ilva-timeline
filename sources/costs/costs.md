# Public cost of the ex Ilva: method and totals (26/11/2026)

`costs.csv` lists every amount with its legal basis, source and page. The five research reports behind it are in `reports/` (loans, equity, workers, territory, history); downloads are in `raw/` (gitignored).

## Tiers

Amounts are never summed across tiers.

| Tier | Meaning | In the headline total |
|---|---|---|
| `paid` | taxpayer money paid out; the 2024 bridge loan rests on the government's statement, without a payment date | yes |
| `repaid` | the 236 M returned in 2017-18, out of the 266 M lent in 2016 | shown, not subtracted |
| `authorized` | amounts set by law or decree, payment not documented | no |
| `area` | clean-up commissioner: the whole Taranto area, not the plant | no |
| `other_public` | Fintecna's 156 M settlement of state-era liabilities | no |
| `private` | bank loans with a State guarantee; no call of the guarantee was found | no |
| `riva` | money seized from the Riva family and its uses | no |
| `history` | state-owned era, in lire, never converted | no |
| `unconfirmed` | source too weak, or the law does not name Ilva | not on the site |
| `estimate` | model estimates (SVIMEZ GDP loss) | not on the site |

## Totals from `costs.csv`

- **Paid, 2015-2026: 2,279.7 M EUR**, gross: loans 1,086 M (300 in 2015, 266 in 2016, 320 in 2024, 200 in 2025); Invitalia 1,193.7 M (400 equity, 35 Dri d'Italia, 680 shareholder loan, 75.3 guarantees called, 3.4 arbitration).
- **Returned:** 236 M (2017-18), of the 266 M of 2016.
- **Authorized, payment not documented:** 1,039.1 M, including amounts for 2027 and later.
- **Riva money:** 1,157 M received; 400 M passed to AdI for operations; at least 312 M spent on clean-up; 58 M left at 30/06/2026.

## Corrections (30/11/2026)

The first version (26/11/2026) gave 2,238.1 M and said every figure was confirmed by an official source. It was not. DVNS checked the table independently (PR #913) and found 2,010.3 M. Differences at that point:

- 266 M lent in 2016 and the 236 M returned: out of the total (−30.0 M). The first correction said the 266 M existed only in a press release copied on a union site: that was wrong, the Corte dei conti documents them (rendiconto 2017, Doc. XIV n. 1 vol. II p. 79);
- 149 M of 2026: granted by decree, arrival known from the press only, now `authorized`;
- clean-up commissioner, 45.5 M: area-wide, now `area`;
- arbitration interest, 3.4 M: kept, because Invitalia's 2025 report (p. 95) says it was paid in January 2026. DVNS has counted it since PR #914;
- generic short-time work for strategic firms: the laws do not name Ilva, now `unconfirmed`.

Since PR #914 (merged 30/11/2026) DVNS gives 2,279.7 M, counting the 266 M of 2016 gross. This table did not
(2,013.7 M); it now does, with the same rows. Net of the 236 M returned the total would be 2,043.7 M.

## Rules

- A loan later converted, re-used or raised counts once (320 → 420 M is one loan; 100.5 → 141 M is one loan; the 108 M of D.L. 180/2025 is part of the 200 M; the 149 M passes ILVA → AdI once).
- An EU ceiling (390.8 M, C(2026) 891) is not money.
- The 320 M bridge loan is funded by unspent Invitalia residues: it is counted, the residues are not.
- Umbrella programmes are excluded because they re-label money already counted or not tied to the plant: CIS Taranto (863.8 M in 2015, ~1,507-1,577 M later), Just Transition Fund (795.6 M for the province), the San Cataldo hospital.
- Riva money is private: shown, never added to taxpayer money. Items paid from Riva-origin repayments (70 M health equipment, 30 M families plan) stay in that story.
- GDP loss is not spending.

## Reconciliation with published totals

No institution publishes a total. The government (MIMIT, Camera 24/01/2025) lists items without a sum.

| Who | Total | Why it differs from ours |
|---|---|---|
| Il Foglio, 15/11/2026 | 2,779 M | unsourced |
| L'Espresso, 29/01/2026 | 2,850 M direct; 3,850 M with guaranteed and bridge loans | counts the 400 M bank loans as cost |
| Il Sole 24 Ore, 20/01/2026 | 3,600 M | includes a ≥750 M CIG estimate |
| Milano Finanza, 28/06/2024 | ~40,000 M | mixes GDP loss and ceilings |

## Open questions

1. "300 M with D.L. 83/2012" (government, 24/01/2025): no such loan found; the EU decision lists only the 300 M of Dec 2015. Not in the table.
2. The 800 M of D.L. 191/2015 c. 6-bis: about 266 M paid in 2016 (rendiconto 2017 p. 79), 236 M returned. The other 30 M match what D.L. 243/2016 leaves to Ilva for the families plan, but no document says so. The Corte dei conti (rendiconto 2018, Doc. XIV n. 2 vol. II p. 89, https://documenti.camera.it/_dati/leg18/lavori/documentiparlamentari/indiceetesti/014/002v02_RS/00000006.pdf) also says 534 M were paid in 2018: not counted, because c. 6-bis makes undisbursed loans lapse when the Riva bonds are subscribed (June 2017), 764.8 − 266 is 498.8, and the Corte's tables leave loans out. With the 534 M the gross total would be about 2,814 M.
3. Payment dates of the 320 M and of the 2026 loans; repayment of the 149 M (due about mid-October 2026).
4. Whether the ~84 M EU recovery was paid (only inferred from the DPE lists).
5. Real cost of CIGS: INPS does not publish it by company; only ceilings are in the table.
6. Clean-up commissioner spending after 2018; the H2 2023 and H1 2024 accounts of the patrimonio destinato (senato.it blocks automated download).
7. State era: no official lire cost for the 1970s doubling; ECSC loans not found.
