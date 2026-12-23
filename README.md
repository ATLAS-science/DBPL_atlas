# DBPL Authors Atlas

**Open the atlas: https://atlas-science.github.io/DBPL_atlas/**

A map of the people of **DBPL, the International Symposium on Database Programming Languages**: a meeting on the languages in which people ask questions to databases.

- Every circle is a person who took part in DBPL.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at DBPL.
Type a name or a word of a title in the search box.

## Where it was held

DBPL has its own organizers. It meets every second year. The first meetings were held alone, later ones with VLDB (a conference on very large databases) and others; the meeting of 2019 was held with PLDI.

| Host | Conference | Years in this atlas |
|---|---|---|
| VLDB | The International Conference on Very Large Data Bases | 2005, 2007, 2009, 2011, 2017, 2021 |
| SPLASH | The ACM SIGPLAN Conference on Systems, Programming, Languages, and Applications: Software for Humanity | 2015 |
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2019 |
| SIGMOD | The ACM International Conference on Management of Data | 2025 |
| none | held on its own | 1987, 1989, 1991, 1993, 1995, 1997, 1999, 2001, 2003 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/dbpl/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the meetings of 2013 and 2023, the chairs of 2025, and the talks without a paper.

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
