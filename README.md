# SOAP Authors Atlas

**Open the atlas: https://atlas-science.github.io/SOAP_atlas/**

A map of the people of **SOAP, the International Workshop on the State Of the Art in Program Analysis**: a workshop on program analysis: tools that read a program and tell something about it without running it; until 2014 it was about programs in Java.

- Every circle is a person who took part in SOAP.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at SOAP.
Type a name or a word of a title in the search box.

## Where it was held

SOAP has its own organizers. It has met with PLDI since 2012; only the seventh meeting, in 2018, was held with the conferences ISSTA and ECOOP.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2012, 2013, 2014, 2015, 2016, 2017, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/pldi/), the talks and other organizers from the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the meeting of 2018, and the invited talks of 2012 to 2019.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
