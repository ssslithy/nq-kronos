# Driver check: did the morning snapshot catch what moved NQ by the close?

25 trading days with a morning snapshot (2pm London; 1pm until 13 Nov 2026) and closing wraps (2026-11-10 – 2026-12-28). Drivers = companies and themes named in the day's closing market wraps; caught = also named in the snapshot's news items, the morning brief, or a Since-US-close cell. For review only: no rule is changed automatically.

**Caught by the snapshot: 100 of 150 drivers (67%).**

| driver | named at the close (days) | caught by the snapshot | missed |
|---|--:|--:|--:|
| Nvidia | 24 | 24 | 0 |
| ai_chips | 24 | 23 | 1 |
| earnings | 13 | 9 | 4 |
| inflation | 8 | 5 | 3 |
| china | 8 | 8 | 0 |
| Tesla | 7 | 4 | 3 |
| fed | 6 | 4 | 2 |
| amd | 5 | 2 | 3 |
| Amazon | 5 | 2 | 3 |
| Broadcom | 5 | 1 | 4 |
| tariffs | 5 | 4 | 1 |
| Alphabet | 4 | 1 | 3 |
| Apple | 4 | 1 | 3 |
| micron | 4 | 2 | 2 |
| yields | 3 | 1 | 2 |
| Microsoft | 3 | 3 | 0 |
| vix | 3 | 3 | 0 |
| advanced micro devices | 2 | 0 | 2 |
| intel | 2 | 0 | 2 |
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
| asml | 1 | 0 | 1 |

Most common misses: earnings (4), Broadcom (4), amd (3), Alphabet (3), Tesla (3).

Run: `python lab/driver_check.py` (the evening workflow does it).
