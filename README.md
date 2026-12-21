# Bible Reading Plans

![Historical Source](https://img.shields.io/badge/M'Cheyne%20plan-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A curated collection of four complete, year-long Bible reading plans written in lightweight, Hugo-ready Markdown by LyteWord. Designed to be embedded in static websites (such as Hugo, Jekyll, or MkDocs), read directly in any Markdown viewer, or converted to print formats (PDF, DOCX) via tools like Pandoc, every plan links directly to LyteWord's Berean Standard Bible (`/bible/bsb/...`) and covers all 66 books (`1,189` chapters) of the Protestant canon:

* **One Year Bible Reading Plan ([`one-year.md`](./one-year.md)):** A 52-week, Monday–Saturday schedule (`312` reading days, leaving Sundays open for worship, reflection, or catch-up) pairing daily selections from the Psalms, Old Testament, New Testament, and Saturday Proverbs (covering the OT, NT, and Proverbs once and the Psalms twice).
* **Canonical Bible Reading Plan ([`canonical.md`](./canonical.md)):** A 365-day sequential schedule reading through Scripture in traditional book order from Genesis to Revelation.
* **Chronological Bible Reading Plan ([`chronological.md`](./chronological.md)):** A 365-day schedule arranging all 66 books in the historical sequence of biblical events—interleaving Job with the patriarchs, Psalms and prophets with the monarchy and exile, the four Gospels in harmony, and the Epistles alongside Acts through Revelation.
* **Robert Murray M'Cheyne Bible Reading Plan ([`m-cheyne.md`](./m-cheyne.md)):** The classic 365-day four-track schedule (*Family Morning*, *Family Evening*, *Private Morning*, and *Private Evening*) guiding readers through the Old Testament once and the New Testament and Psalms twice in a year.

To convert any plan to PDF with Pandoc:

```bash
pandoc one-year.md -o one-year.pdf
```

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Robert Murray M'Cheyne (1813–1843) for [`m-cheyne.md`](./m-cheyne.md); LyteWord (original / common-knowledge arrangements) for [`one-year.md`](./one-year.md), [`canonical.md`](./canonical.md), and [`chronological.md`](./chronological.md) |
| **Composition Date** | December 30, 1842 (M'Cheyne Plan, for 1843); modern original arrangements (One Year, Canonical, and Chronological plans) |
| **Original Language** | English |
| **Linked Translation** | Berean Standard Bible (BSB) via `/bible/bsb/...` |
| **Repository Type** | Collection (Bible Reading Schedules) |

## File Structure

All four reading plans are stored as Markdown files at the repository root alongside Hugo section metadata:

```text
.
├── .gitattributes
├── LICENSE
├── README.md
├── _index.md                    # Hugo collection overview and metadata
├── one-year.md                  # 52-week, 6-day/week multi-track plan (312 reading days)
├── canonical.md                 # 365-day Genesis-to-Revelation sequential plan
├── chronological.md             # 365-day historical-order plan (all 1,189 chapters)
└── m-cheyne.md                  # 365-day M'Cheyne four-track plan (OT 1×; NT & Psalms 2×)
```

## Original Sources

* **M'Cheyne Plan ([`m-cheyne.md`](./m-cheyne.md)):**
  * **Primary Historical Source:** Robert Murray M'Cheyne, *Daily Bread: Being a Calendar for Reading Through the Word of God in a Year*, composed for his congregation at St. Peter's Church, Dundee, Scotland, and dated December 30, 1842 (for the year 1843). Widely preserved in Andrew A. Bonar, *Memoir and Remains of the Rev. Robert Murray M'Cheyne* (Dundee: William Middleton, 1844).
  * **Online Reference:** [mcheyne.info](https://mcheyne.info/).
* **Chronological Plan ([`chronological.md`](./chronological.md)):**
  * **Historical & Scholarly Basis:** Original/common-knowledge schedule grounded in the classic tradition of biblical chronology and chronological Scripture harmonization, notably:
    * James Ussher, *Annales Veteris Testamenti* (1650; English ed., *The Annals of the World*, London: E. Tyler, 1658) — foundational historical synchronization of biblical genealogies and reigns with ancient Near Eastern history.
    * George Townsend, *The Old Testament, Arranged in Historical and Chronological Order* (London: F. C. & J. Rivington, 1821; *New Testament*, 1825), building on John Lightfoot's harmony framework — the landmark model for interleaving Psalms, prophetic books, and Gospel parallels directly into a continuous historical narrative.
    * Edwin R. Thiele, *The Mysterious Numbers of the Hebrew Kings* (Chicago: University of Chicago Press, 1951; 3rd ed., Grand Rapids: Zondervan, 1983) — modern scholarly reconstruction of the divided monarchy chronology of Israel and Judah.
* **One Year Plan ([`one-year.md`](./one-year.md)) & Canonical Plan ([`canonical.md`](./canonical.md)):**
  * Original / common-knowledge schedules compiled by LyteWord (following the traditional 66-book Protestant canonical order in `canonical.md` and a 52-week, six-day multi-track cadence in `one-year.md`), with no single historical print source.

## Licensing & Public Domain Status

* **Historical Plan:** Robert Murray M'Cheyne's 1842 *Daily Bread* reading calendar (author deceased 1843) is in the **Public Domain** worldwide.
* **Repository Contributions:** All original reading schedules, Markdown formatting, Hugo metadata, and hyperlinks created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, missing chapter, or broken link?
* Open an **Issue** with the file path, day/week number, the incorrect text or link, and the expected passage reference.
