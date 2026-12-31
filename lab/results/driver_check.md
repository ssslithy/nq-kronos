# Driver check: did the morning snapshot catch what moved NQ by the close?

27 trading days with a morning snapshot (2pm London; 1pm until 13 Nov 2026) and closing wraps (2026-11-10 – 2026-12-30). Drivers = companies and themes named in the day's closing market wraps; caught = also named in the snapshot's news items, the morning brief, or a Since-US-close cell. For review only: no rule is changed automatically.

**Caught by the snapshot: 107 of 163 drivers (66%).**

| driver | named at the close (days) | caught by the snapshot | missed |
|---|--:|--:|--:|
| Nvidia | 26 | 26 | 0 |
| ai_chips | 25 | 24 | 1 |
| earnings | 13 | 9 | 4 |
| inflation | 9 | 5 | 4 |
| china | 8 | 8 | 0 |
| fed | 7 | 5 | 2 |
| Tesla | 7 | 4 | 3 |
| amd | 5 | 2 | 3 |
| Alphabet | 5 | 1 | 4 |
| Amazon | 5 | 2 | 3 |
| Broadcom | 5 | 1 | 4 |
| tariffs | 5 | 4 | 1 |
| micron | 5 | 2 | 3 |
| yields | 4 | 2 | 2 |
| Apple | 4 | 1 | 3 |
| Microsoft | 3 | 3 | 0 |
| vix | 3 | 3 | 0 |
| Meta | 3 | 2 | 1 |
| advanced micro devices | 2 | 0 | 2 |
| intel | 2 | 0 | 2 |
| cisco | 2 | 0 | 2 |
| oil | 2 | 2 | 0 |
| intc | 2 | 0 | 2 |
| costco | 1 | 0 | 1 |
| analog devices | 1 | 0 | 1 |
| on semiconductor | 1 | 0 | 1 |
| palo alto networks | 1 | 0 | 1 |
| jobs | 1 | 1 | 0 |
| lam research | 1 | 0 | 1 |
| lrcx | 1 | 0 | 1 |
| charter communications | 1 | 0 | 1 |
| adbe | 1 | 0 | 1 |
| asml | 1 | 0 | 1 |
| csco | 1 | 0 | 1 |

Most common misses: earnings (4), Alphabet (4), Broadcom (4), inflation (4), amd (3).

Run: `python lab/driver_check.py` (the evening workflow does it).
