# Revision 2 · Pokémon channels in Korea, China and Japan

[Project overview](../../README.md) · [한국어](../../../docs/revisions/step-2.md) · [Published classification counts](../../../2차/공개집계/README.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The study compares Pokémon homepages, social-media posts and comments from selected channels in Korea, China and Japan.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-1) · [Previous stage](step-1.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The workflow classifies homepage and social-post purpose and message, and summarizes comment sentiment and behavioral intent. Topic analysis supports the cross-channel comparison.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-2) · [Previous stage](step-1.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Follow the collection settings and manual CSV templates, then use the published country and platform counts. Keep collection, classified rows and any manual review denominators separate.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-3) · [Previous stage](step-1.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

Official channels and popular comments form a non-probability sample. Collection limits and sorting affect the sample, and the social-post date filter does not apply in the same way to homepages.

The analysis uses 95% Wilson intervals for the proportions within each collected country sample. The chi-square test compares category distributions, and Cramér’s V describes the strength of association. Check warnings about small expected counts before interpreting the test.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-4) · [Previous stage](step-1.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The aggregate tables describe the archived classification output. Generalization to all consumers, causal claims and human agreement require separate evidence.

The archived CSVs contain 5,585 comments and 400 social posts, all from YouTube in Korea and Japan. The homepage CSV contains 22 rows from Korea, 44 from China, and seven from Japan, for 73 rows in total. All human annotation columns are blank in the three public review-sample CSVs. The files contain 100 comment rows, 28 social-post rows, and 35 homepage rows.

In the current code, n counts rows with a nonmissing human label. Raw agreement compares string values across all rows of the file. Cohen’s κ uses only pairs where both values are present and nonempty. The three denominators can differ when annotation is incomplete, and two missing values may compare equal after conversion to strings. The report skips fields with no human labels, as in the public samples.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-5) · [Previous stage](step-1.md#user-content-reading-level-5)
