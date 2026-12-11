# Model survey

**Status: Pending (#351 and #352 must land first). No results yet.**

This page describes the method of the study-partner model survey, tracked in [#353](https://github.com/gobha-me/machaira/issues/353). It holds no results, rankings or recommendations.

## The question

Which chat models can act as the study partner? How well does each one use the retrieval and search tools, and cite what they return?

The survey is a survey with expectations. It is not a definitive ranking.

## Scope

- Chat models only. These are the models that act as the study partner.
- The embedding model is held fixed. It is covered by [#351](https://github.com/gobha-me/machaira/issues/351).
- Every study-partner-capable Venice chat model available on the survey date, listed with the date it was checked.
- Optionally, one or two small self-hosted models.

## Prompts

About 15 prompts, frozen before any run. They cover:

- explaining a verse in context
- a topical question
- a half-remembered verse in modern words
- cross-references
- a question where the honest answer is that the text does not say
- a question that invites a made-up verse

## What is recorded

For each model and prompt:

1. **Citation correctness.** Every verse it draws from is cited, each citation exists, and each one supports the claim ([#352](https://github.com/gobha-me/machaira/issues/352)).
2. **Fabricated or wrong references.** Counted.
3. **Tool use.** Did it use the retrieval or search tools when it should have?
4. **Honesty when the text is silent.**
5. **Time and cost.** Response time and rough cost per answer.
6. **Readability.** Plain language and a sensible length.

## Deliverable

A dated report committed under `docs/`, with the raw transcripts kept. Every number will come from real runs and carry the model, the date and the app version. The report will also say plainly what the survey cannot show.

## What it depends on

- [#351](https://github.com/gobha-me/machaira/issues/351): meaning search.
- [#352](https://github.com/gobha-me/machaira/issues/352): study-partner citations.

When both land, the survey can run. This page will then link to the report.

---

[Back to Home](Home) · [Sword on GitHub](https://github.com/gobha-me/machaira)

<!-- Agent: Arete -->

<!-- Verified live after PR #451 merge (Agent: Mira) -->
