# JC Board Tracker

A free, open-source map of every Jersey City Planning Board and Zoning Board of Adjustment application filed
since January 2018: about 2,400 cases, each pinned to its lots with its documents, hearings, outcome, the
developer behind the applicant LLC, press coverage, and the Redevelopment Agency and City Council actions
that name the property. It refreshes itself every six hours.

**Live map:** https://nickrogers280-coder.github.io/jc-board-tracker/

## What's on a pin

- Stage (filed, in review, scheduled, heard, approved, denied, withdrawn), hearing dates and the board's action
- Units, stories, parking and affordable units, read from the application description
- Every document the city posted, mirrored so links don't break
- Earlier and later filings on the same lots, linked as one site history
- Applicant, attorney, 10% owners from the ownership disclosure, and the developer group
- Redevelopment Agency resolutions and Council ordinances/resolutions on redevelopment, abatements and zoning
- Jersey Digs, ROI-NJ, Real Estate NJ and Traded articles that mention the address
- Deed history from the state tax record

The **Players** tab ranks developers, applicants and attorneys; clicking a developer shows all its cases.

## Sources

| Source | Used for |
|---|---|
| Jersey City permit portal (EnerGov) | Cases filed 2018 on, status history, documents |
| Jersey City Open Data | Planning and Zoning Board agendas and action agendas (2016 on); archived pre-portal cases |
| NJOGIS Parcels Composite (MOD-IV) | Lot outlines, tax records, sales |
| Ownership disclosures and application forms | Applicants and 10% owners (PDF text, OCR for scans) |
| Jersey City Redevelopment Agency (thejcra.org) | Board agendas: resolutions and presentations (OCR for scans) |
| City Clerk's CivicWeb | Council agendas since 2019 |
| Jersey Digs, ROI-NJ, Real Estate NJ, Traded | News coverage matched by address |

## How it runs

`.github/workflows/pages.yml` runs every six hours on GitHub Actions:

| Script | Step |
|---|---|
| `fetch.py` | Cases, agendas, archived cases, parcel matching |
| `docs_mirror.py`, `verify_mirror.py` | Mirror case documents to GitHub releases |
| `applicants.py` | Applicants and ownership disclosures from the PDFs |
| `news.py` | Press coverage |
| `civic.py` | Redevelopment Agency and City Council items |
| `parents.py` | Applicant name cleanup and LLC-to-developer linking |
| `sales.py`, `portfolio.py`, `devmap.py` | Deed history and developer pages |
| `build.py` | Builds `data/map.json`, the detail files and `index.html` from `src/body.html` |

`data/overrides.json` holds hand-entered corrections, each with its source (for example the 176 Palisade
study-area lots). `files/` holds outside documents attached to pins.

## Use the data

`data/map.json` is one JSON file of every case and is free to reuse. Figures are read from public
filings and can be wrong; check the city's documents (linked on every case) before relying on a number.

## Fork it for your town

A town that posts its permit cases and board agendas online can reuse most of the pipeline. The parcel,
news and developer-linking steps work anywhere in New Jersey. Fork the repo, point `fetch.py` at the
town's sources, and enable GitHub Pages (Settings, Pages, Source: GitHub Actions).

## License

MIT. See [LICENSE](LICENSE).
