# Datasets

MariaDB provides three datasets from Finnish Wikipedia. They are not the same data in three sizes. Each one is made for a different kind of project.

Repository: https://github.com/MariaDB/mariadb-wikipedia-datasets

## Which one to use

| Goal | Dataset | Track |
|---|---|---|
| Ask questions and get answers with sources (RAG, vector search) | **S** | RAG |
| Show how articles changed over time (system-versioned tables) | **M** | SVT |
| Show that the idea scales to a whole Wikipedia | **L** (build on S first) | RAG, scale |

Two terms are easy to mix up. *History of Finland* is the **topic** of the articles. *Every version* is the **edit history** of an article. S has the topic. M has the topic and the edit history. L has every topic, without history.

## Comparison

| | S: History of Finland, now | M: History of Finland, every version | L: All of Finnish Wikipedia, now |
|---|---|---|---|
| Articles | 19,285 fi, 4,921 sv, 5,254 en | 19,742 fi | 568,416 fi |
| Versions | Current only | Every saved version, 2003 to 1 Oct 2026: 862,076 (12.2 GB of text) | Current only |
| Text | Clean Markdown (from rendered pages) | Raw wikitext (the only form old versions exist in) | Clean Markdown |
| Snapshot | August 2025 (FineWiki) | 1 October 2026 (Wikimedia dumps) | August 2025 (FineWiki) |
| Vectors | Yes: bge-m3, 1024 dimensions, one per article, all three languages | No | No (a GPU job) |
| Extras | Categories and the category tree | Editor, edit summary, text hash (for reverts) | None |
| Download | 156 MB | 315 MB | 495 MB |
| Good for | `VECTOR`, vector index, hybrid search, cross-language search | `WITH SYSTEM VERSIONING`, `FOR SYSTEM_TIME`, partitioning by time | Scale: full-text search, vector indexes, partitioning |
| MariaDB example | [mariadb-vector-wikipedia-rag](https://github.com/MariaDB/mariadb-vector-wikipedia-rag) | [mariadb-system-versioning-wikipedia](https://github.com/MariaDB/mariadb-system-versioning-wikipedia) | None |
| Release | [s-2026-10](https://github.com/MariaDB/mariadb-wikipedia-datasets/releases/tag/s-2026-10) | [m-2026-10](https://github.com/MariaDB/mariadb-wikipedia-datasets/releases/tag/m-2026-10) | [l-2026-10](https://github.com/MariaDB/mariadb-wikipedia-datasets/releases/tag/l-2026-10) |

Every release includes a `SHA256SUMS` file. No dataset needs an account or an API key.

## S: History of Finland, now

Every Wikipedia article about the history of Finland, in Finnish, Swedish and English, with one vector per article.

| File | Rows | Columns |
|---|---|---|
| `articles-fi.parquet`, `-sv`, `-en` | 19,285 / 4,921 / 5,254 | `lang`, `page_id`, `rev_id`, `wikidata_id`, `title`, `url`, `date_modified`, `text` |
| `vectors-bge-m3-fi.parquet`, `-sv`, `-en` | One per article | `lang`, `page_id`, `model`, `truncated`, `embedding` (1024 x float32) |
| `category-links-fi.tsv` | 1,760 | `parent`, `child` (the category tree) |
| `article-categories-fi.tsv` | 25,720 | `page_id`, `category` (categories of the Finnish articles) |

| Fact | Value |
|---|---|
| Article selection | Category [Luokka:Suomen historia](https://fi.wikipedia.org/wiki/Luokka:Suomen_historia) and three levels of subcategories (19,296), plus the main article of each named category one level deeper (458). 19,285 of the 19,754 listed are in FineWiki. |
| Swedish and English | Articles on the same topics, linked by `wikidata_id`. 2,919 topics exist in all three languages. |
| Embedding model | [BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3), run by Ollama. Multilingual: an English question finds Finnish text. |
| Input limit | bge-m3 reads 8,192 tokens. 290 longer articles (1%) were cut (`truncated`). |
| Rule | Embed your questions with the same model. |

## M: History of Finland, every version

Every saved version of every Finnish article in S, with who saved it, when and why.

| File | Rows | Columns |
|---|---|---|
| `versions-01.parquet` to `versions-16.parquet` | 862,076 versions of 19,742 articles | `page_id`, `title`, `rev_id`, `parent_id`, `timestamp` (UTC), `user`, `anonymous`, `comment`, `minor`, `sha1`, `bytes`, `text` |

| Fact | Value |
|---|---|
| Article selection | The Finnish articles of S (same list). 19,742 of the 19,754 listed are in the dumps. |
| Versions | All of them, oldest first per article, up to 1 October 2026 |
| Text | Raw wikitext. No clean Markdown exists for old versions. |
| `anonymous` | 19% of versions. Saved by an IP address, or since 2025 by a temporary account (named like `~2026-33532-4`). |
| `sha1` | Same hash means same text. A version whose text equals an earlier one, but not the one just before it, is a **revert**. |
| Not included | Versions that an administrator has hidden |
| Size in MariaDB | The SVT demo stored 2 GB of text for 50 articles in 1.2 GB with `COMPRESSED` columns. The dataset README says to plan about 5–7 GB for all of M. |
| Most edited | Suomen sisällissota (3,357 versions), Tarja Halonen (3,078), Mannerheim (2,400) |

## L: All of Finnish Wikipedia, now

Every Finnish Wikipedia article, current text, to show that an idea scales.

| File | Rows | Columns |
|---|---|---|
| `articles-fi.parquet` | 568,416 | Same as S: `lang`, `page_id`, `rev_id`, `wikidata_id`, `title`, `url`, `date_modified`, `text` |

| Fact | Value |
|---|---|
| Text | Clean Markdown from FineWiki, August 2025, 1.4 GB. All 19,285 Finnish articles of S are in L, in the same version. |
| Vectors | None. At about 100 articles a minute on a laptop, embedding all of L takes days: a GPU job, or a sample. |
| Other vectors | Cohere publishes ready-made vectors for 2.4 million paragraphs of Finnish Wikipedia (November 2023). Searching them needs a Cohere API key. |
| Categories | None. Wikipedia's category tables are in the SQL dumps (`categorylinks`, `linktarget`, `page`). |
| Same columns as S | Code written on S runs on L. |

## Links back to Wikipedia

Every row keeps Wikipedia's own ids:

| Link to | URL pattern |
|---|---|
| The article | `https://fi.wikipedia.org/?curid=<page_id>` |
| One version | `https://fi.wikipedia.org/?oldid=<rev_id>` |

## Licence

| Content | Licence |
|---|---|
| Wikipedia text, and what is made from it (including the vectors in S) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Credit Wikipedia and its authors, and share what you make from the text under the same licence. |
| Scripts and documentation in the dataset repository | MIT |

Sources of the data: [FineWiki](https://huggingface.co/datasets/HuggingFaceFW/finewiki) (Hugging Face), [Wikimedia dumps](https://dumps.wikimedia.org/), and the Finnish Wikipedia API.

## Build from scratch

Each dataset can also be built with one Python script (`dataset_s.py`, `dataset_m.py`, `dataset_l.py`). The downloads are faster for the hackathon.

| | S | M | L |
|---|---|---|---|
| Build time | About 2 h; plus about 5 h to compute the vectors yourself | About 25 min, plus a 4.5 GB dump download | About 4 min |
| Free disk | About 0.5 GB | 0.3 GB plus 4.5 GB of dumps | About 1 GB |
| Extra tools | Ollama with bge-m3, only for `--vectors embed` | 7-Zip (`7zz`) | None |
| Python | 3.11+ | 3.11+ | 3.11+ |
