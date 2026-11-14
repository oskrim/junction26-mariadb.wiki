# MariaDB Features

This page lists the MariaDB features for each track. The SQL comes from the two starter repositories by the MariaDB Foundation.

| Track | Starter repository | Minimum MariaDB version |
|---|---|---|
| RAG | [mariadb-vector-wikipedia-rag](https://github.com/MariaDB/mariadb-vector-wikipedia-rag) | 11.7 (vector search) |
| SVT | [mariadb-system-versioning-wikipedia](https://github.com/MariaDB/mariadb-system-versioning-wikipedia) | 10.11 (`system_versioning_insert_history`) |

Both repositories were developed against MariaDB 12.2.2 and tested with `mariadb:lts` in Docker (12.3.3 in October 2026). Both need no accounts and no API keys.

## RAG starter: what it demonstrates

Ask a question in English, Finnish or Swedish and find the Wikipedia articles that answer it, also when the answer is only written in another language. MariaDB stores the articles and their vectors in the same database. One SQL statement does the semantic search.

| Item | Value |
|---|---|
| Data | 29,460 articles of the S dataset (19,285 fi, 5,254 en, 4,921 sv) |
| Embedding model | bge-m3 via Ollama, 1024 dimensions, one vector per article |
| Interface | Flask search page with Vector and Keyword modes, filters for language and category, and the SQL shown |
| Status (from its README) | Search works. Hybrid search, chunks and "Ask" (the LLM answer) are still to do. |

### RAG features

| Feature | Use in the starter |
|---|---|
| `VECTOR(n)` column type | `embedding VECTOR(1024) NOT NULL` |
| `VECTOR INDEX ... M=... DISTANCE=...` | `VECTOR INDEX (embedding) M=16 DISTANCE=cosine`. A column with a vector index must be `NOT NULL`. |
| `VEC_DISTANCE_COSINE()`, `VEC_FromText()` | Distance between a stored vector and the question vector |
| `mhnsw_ef_search` | Session setting: how many candidates one search looks at |
| `FULLTEXT` and `MATCH ... AGAINST` | Keyword search, to compare with vector search |
| `WITH RECURSIVE` | Walk the category tree to filter by category |
| Hybrid search with RRF | Planned. Combine full-text and vector ranks with Reciprocal Rank Fusion in one SQL statement. |

### Table with a vector index

```sql
CREATE TABLE article_vector (
  lang       CHAR(2)      NOT NULL,
  page_id    INT UNSIGNED NOT NULL,
  model      VARCHAR(50)  NOT NULL,         -- which model made this vector
  truncated  BOOL         NOT NULL,         -- article was longer than the model reads
  embedding  VECTOR(1024) NOT NULL,
  PRIMARY KEY (lang, page_id),
  VECTOR INDEX (embedding) M=16 DISTANCE=cosine
);
```

`DISTANCE=cosine` is used because bge-m3 is trained for cosine similarity. `M=16` replaces the default 6 (see the measurements below).

### Vector search

```sql
SET mhnsw_ef_search = 80;

SELECT a.lang, a.title, a.url, v.distance
FROM (SELECT lang, page_id, VEC_DISTANCE_COSINE(embedding, VEC_FromText(?)) AS distance
      FROM article_vector
      ORDER BY distance
      LIMIT 10) AS v
JOIN article a USING (lang, page_id)
ORDER BY v.distance;
```

MariaDB uses the vector index when `ORDER BY VEC_DISTANCE_...(column, vector) LIMIT n` stands directly on the table with the index. A flat join with the same `ORDER BY ... LIMIT` read 22,000 rows and took 50 ms. The subquery form took about 1 ms.

### Vector search with a category filter

```sql
WITH RECURSIVE cats AS (
  SELECT CAST('Suomen sisällissota' AS VARCHAR(255)) AS name
  UNION
  SELECT l.child FROM category_link l JOIN cats ON l.parent = cats.name)
SELECT a.lang, a.title, VEC_DISTANCE_COSINE(v.embedding, VEC_FromText(?)) AS distance
FROM article_vector v
JOIN article a USING (lang, page_id)
WHERE EXISTS (SELECT 1 FROM article_category c JOIN cats ON c.category = cats.name
              WHERE c.lang = a.lang AND c.page_id = a.page_id)
ORDER BY distance
LIMIT 10;
```

### RAG measurements from the starter

| Finding | Number |
|---|---|
| Vector search, 37 test questions in fi, sv, en | Right article in top 5: 76%; in top 10: 86% |
| Keyword search (`FULLTEXT`), same questions | Top 5: 16%; top 10: 41% |
| Default index (`M=6`, `ef_search=20`) | Recall@10 79% |
| `M=16`, `ef_search=80` | Recall@10 100%, about 5 ms |
| Category filter | 10–14 ms for a small category; about 2 s for a category with every article |
| `FULLTEXT` and Finnish | No Finnish stemming: each word form is a separate search |
| Known weakness | One vector per article finds the topic, not the fact. Questions about one fact in a long biography miss. |

## SVT starter: what it demonstrates

Pick a Wikipedia article and a moment, and read the article as it stood then. See its whole life on a timeline, find reverts and edit wars, and compare two moments. MariaDB keeps every earlier version itself; the application writes one row per article.

| Item | Value |
|---|---|
| Data | 31,848 versions of 50 articles (2003–2026), read from the Wikimedia history dumps. Loading all of M is "to do" in the starter. |
| Interface | Flask "time machine" page: timeline of edits per month, reverts, the article as of a date, a compare view, and the SQL |
| Status (from its README) | Built, measured and tested |

### SVT features

| Feature | Use in the starter |
|---|---|
| `WITH SYSTEM VERSIONING` | MariaDB keeps every earlier version of a row as a history row |
| `row_start`, `row_end` with `PERIOD FOR SYSTEM_TIME` | Period columns, declared `INVISIBLE` so `SELECT *` does not show them |
| `FOR SYSTEM_TIME AS OF` | The table as it was at one moment |
| `FOR SYSTEM_TIME ALL` | The current row and every history row |
| `system_versioning_insert_history` | Lets the loader write `row_start` and `row_end` itself, so history gets Wikipedia's real edit times. Works for an ordinary user if `secure_timestamp` allows it (the default does). |
| `PARTITION BY SYSTEM_TIME INTERVAL ... AUTO` | One partition per year of system time; MariaDB adds partitions as needed |
| `COMPRESSED` columns | `MEDIUMTEXT COMPRESSED`: zlib per value. 2,049 MB of wikitext stored in 1,202 MB. |
| Window functions (`LAG`, `MIN ... OVER`) | Find reverts by `sha1` in one pass |

### System-versioned table

```sql
CREATE TABLE article (
  page_id     INT UNSIGNED NOT NULL,
  title       VARCHAR(255) NOT NULL,
  rev_id      INT UNSIGNED NOT NULL,
  user        VARCHAR(255),
  comment     TEXT,
  minor       BOOL NOT NULL DEFAULT 0,
  sha1        CHAR(31),
  len         INT UNSIGNED,
  text        MEDIUMTEXT COMPRESSED NOT NULL,
  row_start   TIMESTAMP(6) GENERATED ALWAYS AS ROW START INVISIBLE,
  row_end     TIMESTAMP(6) GENERATED ALWAYS AS ROW END INVISIBLE,
  PERIOD FOR SYSTEM_TIME (row_start, row_end),
  PRIMARY KEY (page_id),
  KEY (sha1)
) WITH SYSTEM VERSIONING
  PARTITION BY SYSTEM_TIME INTERVAL 1 YEAR STARTS '2002-01-01 00:00:00' AUTO PARTITIONS 26;
```

### Load history with real timestamps

```sql
SET time_zone = '+00:00';
SET system_versioning_insert_history = 1;
-- every earlier version, with both ends
INSERT INTO article (page_id, title, rev_id, ..., text, row_start, row_end) VALUES (...);
-- the current version: only a start
INSERT INTO article (page_id, title, rev_id, ..., text, row_start) VALUES (...);
```

The loader sets both ends of every version: a version ends when the next one starts. Two edits in the same second are moved one microsecond apart. Wikipedia times are UTC, so every script sets `time_zone = '+00:00'`.

### Time travel and reverts

```sql
-- The article as it stood on 1 June 2015
SELECT title, rev_id, user, text
FROM article FOR SYSTEM_TIME AS OF TIMESTAMP '2015-06-01 00:00:00'
WHERE page_id = 1256;

-- Every version, oldest first, and which ones were reverts
SELECT rev_id, row_start, user, comment,
       sha1 <> LAG(sha1) OVER (ORDER BY row_start)
         AND MIN(row_start) OVER (PARTITION BY sha1) < row_start AS is_revert
FROM article FOR SYSTEM_TIME ALL
WHERE page_id = 1256
ORDER BY row_start;
```

`AS OF` returns the version where `row_start <= moment < row_end`. A revert is a version whose text differs from the one before it but equals an earlier one (same `sha1`).

### SVT measurements and limits from the starter

| Finding | Detail |
|---|---|
| "As of" speed | 0.04–0.65 ms per query. Old dates were slow until `KEY (page_id, row_start)` was added; then 0.04–0.28 ms. |
| Plain revision table | Just as fast or faster. Choose SVT for simplicity and safety, not speed. |
| Partitioning by year | No speed gain at this size. A version is filed under the year it stopped being current. 25% bigger on disk. Real use: drop or archive old years. |
| Compression | Use `COMPRESSED` columns. InnoDB page compression saved no disk on macOS (no punch-hole support). |
| Reverts | Most are cleanup, not edit wars. *Talvisota* has 328 reverts; 240 undo an anonymous edit. The page counts only reverts between named users toward an edit war. |
| No temporary tables | `CREATE TEMPORARY TABLE` with system versioning is not possible. |
| Prepared statements | `TIMESTAMP ?` needs a full date and time; a bare date is refused. |
| Packet size | Batches of long versions exceed the default 16 MB `max_allowed_packet`; the loader batches by size (8 MB). |
| `ALTER TABLE` | Needs `system_versioning_alter_history = KEEP` on a versioned table. |
| Editing history | Works against the grain (`DELETE HISTORY`, or `system_versioning_insert_history`). |

## Both tracks together

The two starters use the same subject (History of Finland), so they can be combined. The SVT README lists this as a later step: vector search finds the article, and system versioning shows what it said in 2015. Embedding old versions is a choice; the README suggests one vector per year per article, not per version.
