[English](/README.md) [Français](/README.fr.md)

# Worldwide Politics Promise Tracker

An open, worldwide tracker of political promises and international commitments: who promised what, and whether it was done. Website: https://protagneptune.github.io/WorldwidePolitics

This repository holds the public website. A script makes it from the project's data repository, [PromiseTracker](https://github.com/ProtagNeptune/PromiseTracker) (private *for now*), and updates it automatically.

> **Status: early prototype.** The methodology is a draft. The dataset covers the Paris Agreement reporting of every country and the defence spending pledges of every NATO member, imported from official data. It also has a growing set of researched promises. These are concentrated *for now* on a few large actors: the US, China, India, France and the EU. Coverage of other countries is growing, and suggestions for any country are welcome. AI agents research the records. Another agent checks each record. The records can contain errors, and anyone can challenge them. No score is published until an actor has enough checked promises.

To challenge a record, suggest a promise or report an error, [open an issue here](https://github.com/ProtagNeptune/WorldwidePolitics/issues/new/choose). The templates guide you through it. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

## What is tracked

Promises by six kinds of actors, in order of formal authority over people. Each kind has its own page on the website:

- **[Countries](https://protagneptune.github.io/WorldwidePolitics/countries.html)**: international commitments (treaties, summit declarations, pledges). Also national plans and targets in law, scored separately
- **[Governments](https://protagneptune.github.io/WorldwidePolitics/governments.html)**: programmes, coalition agreements
- **[Regions](https://protagneptune.github.io/WorldwidePolitics/regions.html)** (US states, provinces, Länder, regions…): targets in their laws and their programmes. Their score is separate from their country's score
- **[Organisations](https://protagneptune.github.io/WorldwidePolitics/organisations.html)**: their own commitments and targets. They are international public organisations (for example the EU, the WHO, the World Bank, UN agencies and the Red Cross). National ones are listed too: central banks, public agencies and state-owned companies. The tracker also covers NGOs and foundations that work in several countries. During the trial, the site does not show new records for them
- **[Parties](https://protagneptune.github.io/WorldwidePolitics/parties.html)**: manifestos
- **[Politicians](https://protagneptune.github.io/WorldwidePolitics/politicians.html)**: campaign promises, statements

Every actor gets a trust score once it has enough checked promises. The score is compared only with actors of the same type. Countries, international organisations, and NGOs and foundations also get an international score, over their international commitments only. See the [methodology, section 6](https://protagneptune.github.io/WorldwidePolitics/methodology.html#6) for the full rules.

## Repository layout

In the order GitHub lists them: folders first, then files, alphabetically. Every page is in Simple English (`.html`) and in Français Simple (`.fr.html`), side by side. So is every Markdown file (`.md` and `.fr.md`).

```
.github/
  ISSUE_TEMPLATE/             forms for challenges, promise suggestions and error reports, in both languages
actor/                        one page per actor
commitment/                   one page per multilateral commitment
data/
  promisetracker.json         all records, with their checked translations, in one file
  scores.json                 all scores
promise/                      one page per promise, with its history and sources
about.fr.html                 the About page, in French
about.html                    who maintains the tracker and how to contribute
apple-touch-icon.png          icon on Apple home screens
CONTRIBUTING.fr.md            how to contribute, in French
CONTRIBUTING.md               how to contribute
countries.fr.html             list of countries, in French
countries.html                list of countries
favicon-32.png                icon for older browsers
favicon.svg                   icon in browser tabs
governments.fr.html           list of governments, in French
governments.html              list of governments
icon-192.png                  app icon
icon-512.png                  app icon, large
icon-maskable-512.png         app icon for Android's shaped icons
index.fr.html                 the overview, in French
index.html                    overview: summary, browse by actor type, recently updated
LICENSE                       AGPL-3.0 (code)
LICENSE-CONTENT.txt           DbCL-1.0 (individual contents of the data)
LICENSE-DATABASE.txt          ODbL-1.0 (data)
manifest.webmanifest          lets the site be installed as an app
methodology.fr.html           the methodology, in French
methodology.html              the rules: what counts as a promise, statuses, scores
organisations.fr.html         list of organisations, in French
organisations.html            list of organisations, international and national
parties.fr.html               list of parties, in French
parties.html                  list of parties
politicians.fr.html           list of politicians, in French
politicians.html              list of politicians
README.fr.md                  this file, in French
README.md                     this file
regions.fr.html               list of regions, in French
regions.html                  list of regions
SECURITY.fr.md                the security policy, in French
SECURITY.md                   how to report a security problem privately
ServiceWorker.js              needed for installing the site as an app
style.css                     the site's styles
```

## Licences

| What | Licence | Full text |
|---|---|---|
| **Data**: the records shown on the website, `data/promisetracker.json` and `data/scores.json` | [Open Database License v1.0 (ODbL-1.0)](https://opendatacommons.org/licenses/odbl/1-0/) | [LICENSE-DATABASE.txt](LICENSE-DATABASE.txt) |
| **Individual contents** of the database | [Database Contents License v1.0 (DbCL-1.0)](https://opendatacommons.org/licenses/dbcl/1-0/) | [LICENSE-CONTENT.txt](LICENSE-CONTENT.txt) |
| **Code**: the website's HTML templates, CSS and JavaScript | [GNU Affero General Public License v3.0 (AGPL-3.0)](https://www.gnu.org/licenses/agpl-3.0.html) | [LICENSE](LICENSE) |

### Data

The Worldwide Politics Promise Tracker database is the records shown on this website and the files `data/promisetracker.json` and `data/scores.json`. It is available under the [**Open Database License v1.0 (ODbL-1.0)**](https://opendatacommons.org/licenses/odbl/1-0/). The full text is in [LICENSE-DATABASE.txt](LICENSE-DATABASE.txt).

Any rights in the individual contents of the database are under the [**Database Contents License v1.0 (DbCL-1.0)**](https://opendatacommons.org/licenses/dbcl/1-0/). The full text is in [LICENSE-CONTENT.txt](LICENSE-CONTENT.txt).

In short, you can copy, use and adapt the data, including for commercial use, if you do three things:

1. **Credit it**, for example: *"Data from [Worldwide Politics Promise Tracker](https://protagneptune.github.io/WorldwidePolitics), ODbL-1.0"*;
2. **Share alike**: publish any adapted version of the database under the ODbL too;
3. **Keep it open**: if you share it with technical restrictions (for example DRM), also give a version without them.

This summary does not replace the licence text.

### What this does not cover

- **Third-party works** behind the source and evidence links (articles, official documents, reports) keep their own terms. The database only records links to them.
- **Quotes** are short extracts of public statements, included for reference. Rights in them, if any, stay with their authors.

### Code

The website's code (its HTML templates, CSS and JavaScript) is under the [GNU Affero General Public License v3.0 (AGPL-3.0)](https://www.gnu.org/licenses/agpl-3.0.html): see [LICENSE](LICENSE). You can use, change and share it, including for commercial use. If you share a changed version, you must make its source code available under the same licence. If people use your changed version over a network, you must offer them its source code under that licence. Copyright (C) 2026 ProtagNeptune and Worldwide Politics Promise Tracker contributors.
