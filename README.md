# LLM Wiki on DynamoDB — Design Document

A design document for running an LLM Wiki — a knowledge base read and written by several AI agents at the same time — on AWS DynamoDB. Single-table design + adjacency list, link strength baked into the sort key, one GSI for backlinks, and cost-aware model routing on top.

**Source:** a Threads thread by Bear_DBA ([@bear_dba](https://www.threads.com/@bear_dba)), Dec 4, 2026 — [read the thread](https://www.threads.com/@bear_dba/post/DgjiuzxGOrd).

## The idea in 30 seconds

- Obsidian + local Markdown is the best setup for one person, but it breaks when several AI agents read, edit, and follow links at the same time: no concurrency control, slow link traversal.
- Move the wiki backend to DynamoDB. One table (`LLM_Wiki_Core`) holds documents, links, and tags as items. Link strength goes into the sort key, so a single query returns the strongest links first.
- One GSI powers backlinks in score order.
- Cheap models (Haiku / Sonnet) traverse only links with score ≥ 0.7 to gather context; only the filtered, high-value context reaches a flagship model for final reasoning. One well-designed schema cuts token cost and response latency at the same time.

## What's in this repo

- `docs/llm-wiki-dynamodb-design.md` — the full design document (Korean).
- This README — overview and how to read the design.

## Status

**Design document only — not implemented.** The schema and the numbers in it come from the author's thread. Claims the author makes (single-digit-millisecond lookups at 100,000 documents, near-zero idle cost) are labeled as the author's in the doc, not independently verified. Open questions are listed in §11 of the design doc.

## How to use this

1. Read the design document first — §5 (data model) and §6 (access patterns) are the core.
2. Phase 0 runs on DynamoDB Local in Docker, so verification costs nothing on AWS.
3. When the open questions in §11 are settled (especially: who assigns link scores, and how), Phase 1 builds the real table and seeds it.

## The schema at a glance

Table: `LLM_Wiki_Core`

| PK | SK | What it holds |
|----|----|---------------|
| `DOC#<docId>` | `META` | Title, AI guidance, body, summary |
| `DOC#<docId>` | `LINK#<score>#<targetDocId>` | Link + strength (score first, so strongest first) |
| `DOC#<docId>` | `TAG#<tag>` | Topic classification |
| GSI1 PK `TARGET#<docId>` | GSI1 SK `SCORE#<score>#<sourceDocId>` | Backlinks, strongest first |

Full key design, access patterns, write paths, and the model-routing flow are in the design doc.

## Cost

On-Demand, verified Dec 5, 2026 (us-east-1, Standard): **$0.625 per million writes, $0.125 per million reads, storage $0.25/GB-month with the first 25 GB free.** At wiki scale (10,000 docs, 100K reads/day) that's roughly **$0.56/month**. Full rate table and worked example: design doc §10.

## Korean — 빠른 시작

이 레포는 **설계 문서**입니다. 코드가 아니라, 스레드의 아이디어를 실행 가능한 설계로 정리한 문서입니다.

- 전체 설계: [`docs/llm-wiki-dynamodb-design.md`](docs/llm-wiki-dynamodb-design.md) (한국어)
- 핵심만 보려면: §5 데이터 모델, §6 접근 패턴, §8 모델 라우팅
- 아직 구현된 것은 없습니다. 0단계는 DynamoDB Local(Docker)로 무료 검증합니다.
- 비용: 온디맨드 기준 월 1달러 안팎 (설계문서 §10에 단가표 + 예시 계산 있음).
- 출처: Bear_DBA(@bear_dba) 스레드, 2026-12-04 — [스레드 보기](https://www.threads.com/@bear_dba/post/DgjiuzxGOrd)
