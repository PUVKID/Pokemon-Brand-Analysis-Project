<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Pokemon-Brand-Analysis-Project&view=level&level=5)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · **5 Expert**

<!-- portfolio-doc-nav:end -->

# Pokémon Brand Analysis · Level 5 — Expert

Compare proportions with their sample sizes and collection periods.

Differences in the source mix can change the overall result.

[Full project guide](../../README.md) · [Korean level 5](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

## Report the proxy and the sample separately

The food-brand notebook’s social NPS proxy subtracts the rounded detractor share from the rounded promoter share. It uses ratings or sentiment scores. A recorded rating still takes priority in the aggregate. An API fallback affects the score only when the review has no rating. The console reports final failures, but the CSV has no field that identifies failed rows. Formal NPS uses a 0–10 recommendation question.

The Pokémon tables count automated classifications in the archived sample. Report the channel and denominator with each proportion. Consumer-wide or causal conclusions and human agreement require separate evidence.

## Stages at this reading level

All human annotation columns are blank in the three public review-sample CSVs. The files contain 100 comment rows, 28 social-post rows, and 35 homepage rows. In the current code, n counts rows with a nonmissing human label. Raw agreement compares string values across all rows of the file. Cohen’s κ uses only pairs where both values are present and nonempty. The three denominators can differ when annotation is incomplete, and two missing values may compare equal after conversion to strings. The report skips fields with no human labels, as in the public samples.

- [Revision 1 · Food-brand review analysis](../revisions/step-1.md#user-content-reading-level-5)
- [Revision 2 · Pokémon channels in Korea, China and Japan](../revisions/step-2.md#user-content-reading-level-5)
