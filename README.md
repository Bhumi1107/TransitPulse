# TransitPulse

**Route reliability analytics with a browser dashboard and Python + SQLite CLI.**

Explore punctuality, cancellations and signed arrival delays. The included records are fictional and do not represent a real transport agency.

## Try the dashboard

Download the repository and open `index.html` in a modern browser. The sample loads automatically. Filter a route, adjust the latest acceptable arrival delay, and download the displayed aggregate report as JSON.

To use your own data, upload a simple, unquoted CSV (maximum 1 MB or 10,000 rows):

```csv
route,delay_minutes
R1,0
R1,3
R1,8
R1,
```

A blank delay denotes a cancelled trip; otherwise the delay must be a whole number between -1440 and 1440. Route names support letters, digits, spaces, underscores, periods and hyphens.

## Python + SQLite

```sh
python transitpulse.py
```

The standard-library CLI uses SQLite aggregation on the same fictional sample. The browser implementation is independent JavaScript; it does not run Python or SQLite. The default on-time window in both is -1 to +5 minutes, inclusive. The dashboard permits a different upper threshold.

| Measure | Denominator |
| --- | --- |
| On-time rate | Completed trips |
| Cancellation rate | Scheduled trips |
| Mean signed delay | Completed trips |

All-cancelled routes have an unavailable on-time rate and mean delay, not zero. The initial 10-trip sample contains 7 completed trips, of which 4 are on time, and 3 cancellations.

Fourteen focused calculation and simulated UI checks passed during dashboard development. Real-browser interactions, deployment, and a persistent regression suite remain unverified. Avoid confidential data: processing is local, but downloaded aggregate reports may still reveal route identifiers.

## Files

- `index.html`: interactive route filter, threshold control, comparison bars, CSV upload and JSON export.
- `transitpulse.py`: SQLite query and CLI demonstration.

## Next milestones

Add independent fixture datasets, automated Python/JavaScript consistency tests, and browser verification. No live transit feed or prediction model is implemented.
