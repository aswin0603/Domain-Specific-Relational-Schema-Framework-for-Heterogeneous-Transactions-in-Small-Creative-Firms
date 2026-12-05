## A Domain-Specific Relational Schema Framework for Heterogeneous Transaction Modelling in Small-Scale Creative Enterprises

A hybrid PostgreSQL schema, with a Flask demonstration application ("Creative Ledger"), for storing the many kinds of income that small creative businesses receive, with integrity enforced inside the database.

## About

Independent artists, illustrators, musicians and designers earn through commissions, direct sales, royalties, subscriptions, grants, barter exchanges and platform payouts. These events share an amount, date, currency, counterparty and status, but each carries different details. A single wide table, a fully generic EAV layout and separate subtype tables each solve only part of the problem.

This project designs and verifies a hybrid PostgreSQL schema: a normalized transaction core, Class Table Inheritance (CTI) subtype tables guarded by composite foreign keys, a constrained JSONB metadata column, an EAV-lite structure for runtime-defined fields, a decoupled many-to-many settlement model, and a derived materialized view for reads. CTI is compared with Single Table Inheritance (STI) and Entity-Attribute-Value (EAV) on synthetic datasets of 0.1M, 0.5M and 1M transactions.

## Features

- Seven transaction types with typed, subtype-specific attributes.
- Integrity rules (CHECK, NOT NULL, composite foreign keys, triggers) enforced by PostgreSQL, whichever client writes the data.
- Settlements modelled separately from transactions; allocations checked against settlement value, transaction net value and currency.
- Concurrency-safe allocation using deterministic row locking (a race that over-allocated 1,200.00 against a 1,000.00 settlement is fixed).
- Flask web application: transaction entry, settlements, income dashboard, integrity-test page and benchmark page.
- Repeatable integrity suite (15 invalid inputs) and a two-session concurrency test.

## Requirements

- Operating System: Windows 10/11 (tested on Windows 11).
- Database: PostgreSQL 14 or later (demo tested on PostgreSQL 15; benchmark on 16.15).
- Language and framework: Python 3 with psycopg2, Flask 3.x and Jinja2 (see `code/requirements.txt`).
- Charts: Chart.js (benchmark page).
- Version Control: Git.

### How to run

```
psql -v ON_ERROR_STOP=1 -d creative -f code/sql/schema.sql
pip install -r code/requirements.txt
set DATABASE_URL=postgresql://postgres:<password>@localhost:5432/creative
python code/app/app.py
```

Then open http://127.0.0.1:5000. To run the concurrency test: `python code/tests/concurrency_test.py`.

## System Architecture

![System architecture](img/architecture.png)

![Entity relationship diagram](img/er-diagram.png)

## Output

#### Output1 - Dashboard

![Dashboard](img/dashboard.png)

#### Output2 - Settlements

![Settlements](img/settlements.png)

#### Output3 - Integrity tests (15 of 15 invalid inputs rejected)

![Integrity tests](img/integrity-tests.png)

#### Output4 - Add transaction

![Add transaction](img/add-transaction.png)

#### Output5 - Concurrency test

![Concurrency test](img/concurrency-test.png)

#### Output6 - Benchmark results at 1M transactions

![Benchmark results](img/benchmark.png)

## Results and Impact

- CTI rejected all seven applicable invalid-input classes declaratively; naive STI rejected 2 of 6 and EAV 3 of 7.
- Subtype aggregation at 1M transactions: CTI 129.0 ms, STI 192.1 ms, EAV 538.6 ms.
- Total storage at 1M transactions: STI 254.9 MB, CTI 362.5 MB, EAV 601.2 MB. STI is fastest for generic whole-row reads.
- Four integrity gaps were found and fixed, including the concurrent allocation race; after the fix, only one of two simultaneous 600.00 allocations is accepted against a 1,000.00 settlement.

The work shows that CTI is a strong foundation when integrity-critical operations and subtype analytics matter, while EAV is best confined to genuinely runtime-defined fields.

## Articles published / References

1. E. F. Codd, "A relational model of data for large shared data banks," Commun. ACM, vol. 13, no. 6, pp. 377-387, 1970.
2. M. Fowler, Patterns of Enterprise Application Architecture. Addison-Wesley, 2002.
3. V. Dinu and P. Nadkarni, "Guidelines for the effective use of entity-attribute-value modeling for biomedical databases," Int. J. Med. Inform., vol. 76, no. 11-12, pp. 769-779, 2007.
4. PostgreSQL Global Development Group, "PostgreSQL 16 documentation: JSON types." https://www.postgresql.org/docs/16/datatype-json.html
