# Notes / Doc — appended entry (after approval)

```json
{
  "date": "2026-12-22",
  "scope": "Overall Groww investing app (widened from Milestone 4 mutual-fund FAQ; app-level reviews)",
  "top_themes": [
    "Ease for beginners vs advanced gaps (10)",
    "Support resolution & trust (9)",
    "Trading reliability & execution (9)"
  ],
  "weekly_pulse": "Groww Weekly Product Pulse — 22 Dec 2026\n\nScope: overall Groww investing app (Milestone 4 was mutual-fund FAQ; app-level reviews cannot be segmented to mutual funds only). Sample: 37 public Google Play reviews, 2026-10-06 to 2026-12-19 (most-relevant ordering; skews critical, so read as signal, not prevalence).\n\nTop themes: (1) Ease for beginners vs advanced gaps (10); (2) Support resolution & trust (9); (3) Trading reliability & execution (9). Next: Money movement & account access (7).\n\nQuotes: “great app with an excellent user experience. However, the F&O lot purchase limit is a major drawback” “extremely disappointed with Groww's customer support... my shares are now missing from my portfolio” “app is getting slow in execution... lag has not just happened for 1 days but few days together”\n\nKey observation: beginners praise simplicity; trust drops when money, orders or support answers do not move. Fee evidence is low-volume: 1 direct brokerage mention(s), 1 unexplained deduction(s) with cause unknown, 0 mutual-fund fee mention(s).\n\nActions: 1) Show estimated brokerage plus taxes before order confirmation, buy/sell separately. 2) Add a money-movement tracker with owner, stage and ETA. 3) Give support tickets continuity: one owner, visible next step, proactive update.",
  "identified_fee_issue": "Brokerage charged per executed order (buy and sell separately); separate unexplained-deduction reports have unknown cause and are not attributed to brokerage",
  "explanation_bullets": [
    "Stock brokerage on Groww is ₹20 or 0.1% of trade value per executed order, whichever is lower; if that is below ₹5, the minimum is the lower of ₹5 or 2.5% of trade value.",
    "A buy and a sell are separate executed orders, so an intraday round trip can attract brokerage twice; splitting into more orders can increase total brokerage.",
    "F&O brokerage is ₹20 per executed order.",
    "Brokerage is not the full cost: GST, securities transaction tax, exchange/SEBI charges, stamp duty and, on delivery sells, DP charges may also apply depending on the trade.",
    "Direct mutual fund investing is a different product line: no stock/F&O brokerage applies, and any exit load is scheme/AMC-set in scheme documents.",
    "To verify a deduction, match each contract-note line to the order, then check the pricing/brokerage calculator; if a line still does not reconcile, raise a ticket quoting that exact line."
  ],
  "source_links": [
    "https://groww.in/help/stocks/searchable/how-much-is-the-brokerage",
    "https://groww.in/pricing"
  ]
}
```
