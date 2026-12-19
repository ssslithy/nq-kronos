# Driver check: did the morning snapshot catch what moved NQ by the close?

21 trading days with a morning snapshot (2pm London; 1pm until 13 Nov 2026) and closing wraps (2026-11-10 – 2026-12-18). Drivers = companies and themes named in the day's closing market wraps; caught = also named in the snapshot's news items, the morning brief, or a Since-US-close cell. For review only: no rule is changed automatically.

**Caught by the snapshot: 84 of 130 drivers (65%).**

| driver | named at the close (days) | caught by the snapshot | missed |
|---|--:|--:|--:|
| Nvidia | 20 | 20 | 0 |
| ai_chips | 20 | 19 | 1 |
| earnings | 13 | 9 | 4 |
| inflation | 7 | 5 | 2 |
| Tesla | 7 | 4 | 3 |
| fed | 6 | 4 | 2 |
| amd | 5 | 2 | 3 |
| china | 5 | 5 | 0 |
| Broadcom | 5 | 1 | 4 |
| micron | 4 | 2 | 2 |
| yields | 3 | 1 | 2 |
| Alphabet | 3 | 0 | 3 |
| Microsoft | 3 | 3 | 0 |
| Amazon | 3 | 1 | 2 |
| Apple | 3 | 1 | 2 |
| tariffs | 3 | 2 | 1 |
| advanced micro devices | 2 | 0 | 2 |
| intel | 2 | 0 | 2 |
| vix | 2 | 2 | 0 |
| Meta | 2 | 1 | 1 |
| costco | 1 | 0 | 1 |
| cisco | 1 | 0 | 1 |
| oil | 1 | 1 | 0 |
| analog devices | 1 | 0 | 1 |
| on semiconductor | 1 | 0 | 1 |
| palo alto networks | 1 | 0 | 1 |
| jobs | 1 | 1 | 0 |
| intc | 1 | 0 | 1 |
| lam research | 1 | 0 | 1 |
| lrcx | 1 | 0 | 1 |
| charter communications | 1 | 0 | 1 |
| adbe | 1 | 0 | 1 |

Most common misses: earnings (4), Broadcom (4), amd (3), Alphabet (3), Tesla (3).

Run: `python lab/driver_check.py` (the evening workflow does it).
