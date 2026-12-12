<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="first.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Pokemon-Brand-Analysis-Project&amp;view=doc&amp;file=docs%2Fversions%2Ffirst.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-1차"></a>

# 1차

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

브랜드 리뷰를 수집하고 별점 또는 감성 점수로 추천·중립·비추천 비율을 계산하는 선행 분석 노트북입니다. 식품 브랜드 리뷰를 입력으로 사용한 실험 흐름을 담았습니다.

[목적·구성·사용법·결과의 상세 안내](../revisions/step-1.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

노트북에서 수집 대상 URL·페이지 구조와 입력 파일 위치를 확인합니다.
2. 별점 우선 경로와 텍스트 추정 경로 중 사용할 방식을 정합니다.
3. 키워드 사전·부정어 처리와 점수 구간을 확인하고 필요한 셀을 순서대로 읽습니다.
4. 추천·중립·비추천의 분모와 수집·분류 실패 건수를 확인한 뒤 집계 결과를 해석합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| **리뷰 수집** | requests·BeautifulSoup과 페이지 규칙으로 리뷰·별점을 찾습니다. |
| **키워드 점수** | 키워드 가중치 합계와 간단한 부정 어 규칙을 이용해 1~5점으로 나눕니다. |
| **선택 LLM** | Gemini 배치 요청·재시도·배치 분할로 감성 점수를 구하는 별도 경로가 있습니다. |
| **소셜 NPS** | 4~5점 추천·3점 중립·1~2점 비 추천으로 분류해 비율 차를 계산합니다. |

<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

키워드 함수의 점수 구간은 노트북 앞부분의 이전 설명표와 다른 부분이 있어 실제 함수 기준으로 읽어야 합니다.  
반복 키워드 전체 횟수가 아니라 처음 찾은 위치를 중심으로 가중치를 적용합니다.

[전체 설명으로 이동](../revisions/step-1.md)
