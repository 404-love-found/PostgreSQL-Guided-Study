# PostgreSQL Guided Study — Foreign Keys Mind Map (v3)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

> [!IMPORTANT]
> **For learning purposes only. Commercial use is not permitted.**
> These are personal study notes on PostgreSQL, released under [CC BY-NC-SA 4.0](LICENSE). You may read, copy, adapt and share them with attribution, **for non-commercial purposes only**, and any adaptation you share must use the same license.

![Sheet 00 — concept map](docs/preview.png)

## What's inside

| File | Description |
| --- | --- |
| [`PostgreSQL-Guided-Study-v3.xmind`](PostgreSQL-Guided-Study-v3.xmind) | The mind map itself (v3). Open it with [Xmind](https://xmind.com). |
| [`docs/outline.md`](docs/outline.md) | Text outline exported from the map, including every SQL example, readable directly on GitHub. |
| [`docs/preview.png`](docs/preview.png) | Preview image of sheet 00 (concept map). |
| [`LICENSE`](LICENSE) | Full text of the CC BY-NC-SA 4.0 license. |

## Map structure

Topic: **PostgreSQL foreign keys** — foreign keys keep references between rows valid, and joins follow those references to retrieve related data.
Reading order: sheets 01–03 for concepts, then sheets 04–05 for SQL practice.

| Sheet | Content |
| --- | --- |
| 00 Concept map | How the ideas connect |
| 01 Keys | Primary, logical, foreign and surrogate keys |
| 02 Design & joins | Third normal form (3NF), one-to-many relationships, integer references, `JOIN … ON` |
| 03 Delete rules | The five `ON DELETE` actions: NO ACTION, RESTRICT, CASCADE, SET NULL, SET DEFAULT |
| 04 Example · JOIN | Worked example: albums and artists |
| 05 Example · DELETE | Worked example: tracks and genres, comparing delete policies |

Branches on sheets 01–02 go Purpose → Rule → Design → SQL → table diagram. Branches on sheet 03 go Effect → Condition → SQL → before/after diagram.

### Running the SQL

- **Sheets 01–02**: run the blocks top to bottom in one empty database. Two `INSERT` statements are rejected on purpose to show the constraints at work.
- **Sheet 03**: each block is a separate example and needs a fresh `track` table, with genres Rock (1) and Metal (2).
- **Sheets 04–05**: each has a complete script in the notes of its "Write the JOIN" / "Run both policies" step. Run it in a fresh session; it uses temporary tables and ends with `ROLLBACK`.

The notes refer to a file named `PostgreSQL-Practice.sql`. That file is not included; the complete scripts are in the notes and in [`docs/outline.md`](docs/outline.md).

## How to open

- **Xmind**: download `PostgreSQL-Guided-Study-v3.xmind` and open it in Xmind (desktop or web).
- **No software needed**: read [`docs/outline.md`](docs/outline.md).

## Attribution and references

Parts of the concept structure and the example music database (artist / album / genre / track) are adapted from Charles R. Severance, ["Relational Database Design" slides](https://www.pg4e.com/lectures/02-Database-Design-Many-to-Many.ppt), [PostgreSQL for Everybody](https://www.pg4e.com/), © Charles R. Severance, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). These are the "Source slides" cited in the map (Three Kinds of Keys, Primary Key Rules, Foreign Keys, Database Normalization (3NF), Integer Reference Pattern, The JOIN Operation, ON DELETE CASCADE, ON DELETE Choices). Changes: the notes were paraphrased and reorganised, the SQL rewritten and the diagrams redrawn.

Other material referenced in the map:

- [PostgreSQL 18 Documentation](https://www.postgresql.org/docs/18/) — constraints, identity columns, joins
- [CSCI 4380 lecture notes (lecture 5)](https://www.cs.rpi.edu/~sibel/csci4380/fall2026/lecture_notes/lecture5.html) — normalization

Referenced third-party material belongs to its respective owners and is not covered by this repository's license.

## License

© 2026 404-love-found. This work is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [`LICENSE`](LICENSE) for the full text. Material adapted from PostgreSQL for Everybody remains available under its original CC BY 4.0 license.
