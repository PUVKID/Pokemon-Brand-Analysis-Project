<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Pokemon-Brand-Analysis-Project&view=level&level=1)

**Reading levels** · **1 Beginner** · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Pokémon Brand Analysis · Level 1 — Beginner

The project examines how people express opinions about a brand in reviews and other content.

<div align="center">

[Full project guide](../../README.md) · [Korean level 1](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)

</div>

## Two stages, two sources

Revision 1 uses food-brand review ratings, or sentiment scores when ratings are missing, to group reviews. The archived Pokémon sample in Revision 2 contains YouTube posts and comments from Korea and Japan, plus homepage posts from Korea, China and Japan.

In Revision 1, choosing the Gemini option sends every review body to the API, including reviews with a rating. The aggregate still uses the recorded rating first. For unrated reviews, a failed API call can enter the neutral group as a fallback score of 3. The CSV has no separate failure field.

## Stages at this reading level

The two archived social CSVs cover YouTube in Korea and Japan. The homepage CSV also includes China. The human annotation columns in the review samples are blank.

- [Revision 1 · Food-brand review analysis](../revisions/step-1.md#user-content-reading-level-1)
- [Revision 2 · Pokémon channels in Korea, China and Japan](../revisions/step-2.md#user-content-reading-level-1)
