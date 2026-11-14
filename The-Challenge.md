# The Challenge

This page gives the MariaDB challenge as Junction published it on the hacker dashboard. The wording stays close to the original. Only the structure is new.

| Item | Value |
|---|---|
| Name | Wikipedia Through Time. |
| By | MariaDB |
| Junction track | Data Track |
| Company website | https://mariadb.org/ |

## The Challenge

> Build the tools Wikipedia is missing, powered by MariaDB's vector search (RAG) and system-versioned tables.

## Introduction

Every time you open a Wikipedia article, MariaDB is working behind the scenes. It is the open-source database that stores and serves the world's largest encyclopedia. Yet much of Wikipedia's potential remains untapped:

- Search is still largely keyword-based.
- The full edit history behind every article, a record of how human knowledge evolves, is rarely explored.

AI and modern database features now make it possible to ask Wikipedia questions in plain language and to travel back in time through its content. MariaDB is bringing this challenge to Junction to see what the next generation of builders can create when these capabilities meet real Wikipedia data.

## Challenge description

Your mission: build a tool for Wikipedia that doesn't exist yet, or that exists but is badly underused, with MariaDB at the core of your stack. The challenge has two tracks, and you pick the one that matches your ambition.

| Track | Recommended for | Task | Example from the challenge |
|---|---|---|---|
| RAG track | Most teams | Use MariaDB's native vector search to build retrieval-augmented generation (RAG) functionality that lets people ask questions of Wikipedia and get grounded, source-cited answers. | A research assistant for the history of Finland |
| SVT track | Advanced teams | Use MariaDB system-versioned tables (SVT) to build tools that query how knowledge changes over time. | Show what an article said on any given date; surface edit wars; trace how the story of a historical event has been rewritten |
| Both | Very advanced teams | Combine the two. | A RAG assistant that can answer "what did Wikipedia say about this in 2015, and what has changed since?" |

## Judging criteria (summary text)

> We're looking for the most useful and original tool for Wikipedia built on MariaDB.

Judges will focus on:

- effective and creative use of MariaDB RAG and/or system-versioned tables,
- technical execution and scalability across the provided datasets,
- real-world usefulness for Wikipedia readers or editors,
- design and demo quality.

Teams taking on the SVT track, or combining both tracks, will be recognized for the added technical ambition.

The weighted criteria are on [[Judging and Prizes]].

## Prizes

| Place | Prize |
|---|---|
| 1st place | €1,000 in cash, €1,000 in UpCloud credits, and a MariaDB certification for every team member (5 vouchers at learn.mariadb.com, value 750 USD) |
| 2nd place | €500 in cash |
| 3rd place | €250 in cash |
| All winners | All winning teams to be credited in blog on mariadb.org |

## Insights and focus areas

| Topic | What MariaDB wrote |
|---|---|
| LLM world view | LLMs in general have a particular world view based on their training data. It may differ from Wikipedia's world view, which strives for NPOV (Neutral Point of View). |
| User groups | There are two different user groups and perspectives: Wikipedia readers, or active Wikipedians that edit articles. You may choose either, or both. |
| Wanted tools | Tools that make Wikipedia's knowledge easier to digest, verify and trust, such as source-grounded Q&A, fact-checking assistants, or detecting gaps and weak spots in article coverage. |
| Languages | Comparing the same article between languages can reveal surprising insights, too. |
| SVT side | "We're especially excited by 'time-travel' tools that reveal how articles evolve": point-in-time views, change visualizations, edit wars or bias detection, and edit-history analytics. |

## Extra details

- MariaDB was born in Finland. Michael "Monty" Widenius, the original author of MySQL, created it. This makes Junction a natural home for this challenge.
- The source articles are in Finnish. A multilingual embedding model is recommended for the RAG track. No Finnish language skills are needed to compete.
- MariaDB offers three datasets of various sizes and characteristics. See [[Datasets]].

## What MariaDB brings

During the event, participants build on MariaDB, the open-source database powering Wikipedia, with real Wikipedia data prepared especially for this challenge. The preliminary datasets come in three sizes (small, medium and large). They are drawn from Finnish Wikipedia articles on the history of Finland, so teams can prototype fast and then prove that their tool scales.

| Technology or support | Use |
|---|---|
| MariaDB Server (open source) with native vector search | RAG track |
| MariaDB system-versioned tables | SVT track |
| Small, medium and large Wikipedia datasets (Finnish Wikipedia, history of Finland) | Both tracks |
| Starter documentation and examples | Both tracks |
| MariaDB mentors on site throughout the hackathon | Both tracks |

Teams are free to pair MariaDB with any LLM, embedding model or frontend framework of their choice.

## Starter documentation and examples

| Repository | What it is |
|---|---|
| https://github.com/MariaDB/mariadb-wikipedia-datasets | The S, M and L datasets and the scripts that build them. See [[Datasets]]. |
| https://github.com/MariaDB/mariadb-vector-wikipedia-rag | RAG example: vector search over the S dataset. See [[MariaDB Features]]. |
| https://github.com/MariaDB/mariadb-system-versioning-wikipedia | SVT example: a Wikipedia "time machine" with system-versioned tables. See [[MariaDB Features]]. |

## Mentors

Mentors from MariaDB have hands-on expertise in MariaDB Vector and RAG pipelines, system-versioned (temporal) tables, and work with large-scale Wikipedia data. They are available throughout the hackathon to help teams with data modeling, query design and scaling.

| Mentor | Role |
|---|---|
| Kaj Arnö | MariaDB Foundation, Executive Chairman |
| Robert Silén | MariaDB Foundation, AI Lead |

The sources give no contact details for the mentors. The Junction guide says that mentors are in the challenge-specific Discord channels.

## Company info

| Item | Value |
|---|---|
| Company | MariaDB |
| Website | https://mariadb.org/ |
