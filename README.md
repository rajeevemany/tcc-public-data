# tcc-public-data

Public event data for the Trading Command Center research project. Data only: every value is derived from the
SEC's public Insider Transactions Data Sets (Form 4). No code, no signals, no results.

## s2/s2_events_discovery.csv
S2 insider-purchase events, discovery period only (2006-2012), built by spec S2 v1.1 (hash 080bc89b2301bf6d).
One row per event. `known_date` is the SEC filing date: an event is tradeable at the open of the first session after it.
`s2/s2_build_discovery.json` lists the source files' SHA-256 hashes and the build counts.
