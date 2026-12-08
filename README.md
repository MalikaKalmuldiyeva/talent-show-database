# Talent Show Database

Our team designed a SQLite database for a talent show. It connects participants and performances with competition rounds, judges' scores, and audience votes so those records can be queried together.

## Database design

The coursework database has **16 related tables** covering two seasons. The sample data contain **120 participants** and **244 performances**. Each row in the Performance table represents one performance and stores its performance ID, participant ID, and round ID.

We documented the schema in third normal form and used primary and foreign keys to define relationships. Judges' scores and audience votes are stored separately. When summarizing both, aggregating each to performance level before joining helps avoid multiplying rows and inflating totals.

## Example result

| Act type | Performances |
| --- | ---: |
| Singing | 107 |
| Dancing | 74 |
| Acting | 63 |

## Team

I worked on the database project and documentation with Kurmanbekova Aisana and Abylay Bexultan.

## Explore the project

- [Entity–relationship diagram](final_erd.png) and [relational schema](rel_schema_proj.pdf)
- [SQLite database](project_db.db) and [DB Browser for SQLite project](project_sql.sqbpro)
- [Normalization notes](normalization.pdf) and [project documentation](Part%202_%20Midterm%20Project%28all%20in%29.pdf)

Download the database and open it in DB Browser for SQLite to inspect the tables or try your own queries.
