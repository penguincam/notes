# notes

Technical notes on two subjects. The first is the size of a solar panel and
a battery for a camera that runs through a Maine December with no mains
power. The second is what UniFi Protect takes from a third-party ONVIF
camera. The pages are for people who build or size such a setup.

These notes are not affiliated with Ubiquiti. UniFi and UniFi Protect are
Ubiquiti's product names.

## Pages

| Page | What it covers |
|---|---|
| [Solar sizing for a Maine December](docs/solar-sizing.md) | Panel and battery size for a load that runs all day and night, the PVGIS method and the cold limits |
| [UniFi Protect and third-party ONVIF cameras](docs/protect-onvif.md) | What Protect is reported to take from a third-party ONVIF camera, the reported traps and a test order |

## How to read a claim

Figures and claims about how a product behaves carry one of these marks.
Method and advice carry none.

| Mark | Meaning |
|---|---|
| Calculated | Worked from the inputs on the page. The arithmetic is shown |
| Reported | From a named outside source: a data set, a reference page, a maker's guide, a help article, a release post, a review or another project. The claim links to the source, and each page lists its sources at the end |
| Assumption | An input chosen for the arithmetic. The page gives no source for it |
| Unverified | Leaned on, not checked. The open checks table on the page says how to check it |

A reported claim is only as good as its source. Check the source before you
build on it. The pages hold no test results of their own.

## Corrections

Open an issue or a pull request and name the source for any figure you add
or change.

## Reuse

Copyright (c) 2026 Jess Sullivan

Anyone may copy, share and adapt these pages, for any purpose, under the
Creative Commons Attribution 4.0 International License, CC-BY-4.0. Give
credit, link to the licence and say what you changed. The full terms are in
[LICENSE](LICENSE).

The licence covers the text written for these pages. It does not cover text
taken from other projects. The Protect page quotes one sentence from
[danielwoz/ubiquiti-protect-onvif-event-listener](https://github.com/danielwoz/ubiquiti-protect-onvif-event-listener)
and restates one passage of its main page. Both are marked where they stand.
That project is under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and its
text stays under that licence.
