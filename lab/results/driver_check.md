# Driver check: did the morning snapshot catch what moved NQ by the close?

16 trading days with a morning snapshot (2pm London; 1pm until 13 Nov 2026) and closing wraps (2026-11-10 – 2026-12-07). Drivers = companies and themes named in the day's closing market wraps; caught = also named in the snapshot's news items, the morning brief, or a Since-US-close cell. For review only: no rule is changed automatically.

**Caught by the snapshot: 64 of 96 drivers (67%).**

| driver | named at the close (days) | caught by the snapshot | missed |
|---|--:|--:|--:|
| Nvidia | 16 | 16 | 0 |
| ai_chips | 15 | 15 | 0 |
| earnings | 8 | 7 | 1 |
| Tesla | 7 | 4 | 3 |
| amd | 5 | 2 | 3 |
| inflation | 5 | 4 | 1 |
| fed | 4 | 2 | 2 |
| china | 4 | 4 | 0 |
| Alphabet | 3 | 0 | 3 |
| Amazon | 3 | 1 | 2 |
| tariffs | 3 | 2 | 1 |
| yields | 2 | 1 | 1 |
| advanced micro devices | 2 | 0 | 2 |
| intel | 2 | 0 | 2 |
| Microsoft | 2 | 2 | 0 |
| vix | 2 | 2 | 0 |
| costco | 1 | 0 | 1 |
| cisco | 1 | 0 | 1 |
| oil | 1 | 1 | 0 |
| analog devices | 1 | 0 | 1 |
| Apple | 1 | 0 | 1 |
| Broadcom | 1 | 0 | 1 |
| Meta | 1 | 0 | 1 |
| on semiconductor | 1 | 0 | 1 |
| palo alto networks | 1 | 0 | 1 |
| jobs | 1 | 1 | 0 |
| intc | 1 | 0 | 1 |
| lam research | 1 | 0 | 1 |
| lrcx | 1 | 0 | 1 |

Most common misses: amd (3), Alphabet (3), Tesla (3), advanced micro devices (2), intel (2).

Run: `python lab/driver_check.py` (the evening workflow does it).
