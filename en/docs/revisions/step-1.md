# Revision 1 · Food-brand review analysis

[Project overview](../../README.md) · [한국어](../../../docs/revisions/step-1.md) · [Original review notebook](../../../1차/brand_nps_auto_pipeline_v2.ipynb)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The precursor notebook uses food-brand reviews to test an analysis workflow. Revision 2 has a separate Pokémon content collection.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-1) · [Next stage](step-2.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The notebook brings together review collection, available ratings or sentiment-based scoring, and comparison charts.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-2) · [Next stage](step-2.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

The optional Gemini workflow sends every review body to the API for scoring, including reviews with a rating. A recorded rating still takes priority in the aggregate. An API fallback affects the score only when the review has no rating. The console reports final failures, but the CSV has no field that identifies failed rows. Scores of 4–5 enter the promoter group, 3 enters neutral, and 1–2 enters the detractor group.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-3) · [Next stage](step-2.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

Keyword scoring weights the first match position. Repeated occurrences do not add frequency weights. The optional model and rating paths can lead to scores through different mechanisms.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-4) · [Next stage](step-2.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The social NPS proxy subtracts the rounded detractor share from the rounded promoter share. The source is rating and sentiment classification. A formal NPS score requires a 0–10 recommendation survey.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-5) · [Next stage](step-2.md#user-content-reading-level-5)
