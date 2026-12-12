<!-- ky-reader:start -->
<p align="center"><a href="../README.md"><img src="../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="VERSIONS.md">한국어</a> &nbsp; · &nbsp; <a href="../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Pokemon-Brand-Analysis-Project&amp;view=doc&amp;file=docs%2FVERSIONS.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="️-현재-공개-자료"></a>

# 현재 공개 자료

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

| 차수·위치 | 파일 수 | 자료 |
| :---: | ---: | :---: |
| **1차** | 1 | [열기](../1%EC%B0%A8) |
| **2차** | 49 | [열기](../2%EC%B0%A8) |

[모든 차수·파일별 차이](REVISION_INDEX.md)를 함께 확인할 수 있습니다. 표의 파일 수는 각 경로의 전체 공개 파일입니다.

<a id="-차수별-의미와-근거"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 차수별 의미와 근거

| 차수 | 실제 경로 | 목적과 내용 | 근거 |
| :---: | :--- | :--- | :---: |
| **[1차](versions/first.md)** | `1차` | 식품 브랜드 리뷰의 실제 별점 또는 추정 점수를 집계하는 선행 분석입니다. | [자료](../1%EC%B0%A8/brand_nps_auto_pipeline_v2.ipynb) |
| **[2차](versions/latest.md)** | `2차` | 한·중·일 포켓몬 채널의 목적·메시지·감성·행동의도·토픽을 비교합니다. | [자료](../2%EC%B0%A8/%ED%8F%AC%EC%BC%93%EB%AA%AC30%EC%A3%BC%EB%85%84_%EC%98%AC%EC%9D%B8%EC%9B%90.ipynb) |

각 안내는 자료의 역할과 실행·평가 범위를 설명합니다. 새 실험은 수행하지 않았습니다.

<a id="️-분석-방식-비교"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 분석 방식 비교

| 항목 | 1차 리뷰 선행 실험 | 2차 포켓몬 콘텐츠 분석 |
| :---: | :--- | :--- |
| **입력** | 식품 브랜드 리뷰·별점 또는 수동 CSV | 한·중·일 채널 Excel·홈페이지·YouTube·수동 CSV |
| **처리** | 실제 별점 우선, 없으면 키워드 또는 선택한 API로 점수 추정 | 목적·메시지·감성·행동 의도·토픽을 분류하고 수동 값 우선 |
| **출력과 해석** | 추천·중립·비추천 비율과 소셜 지표; 0~10점 추천 의향 설문은 아님 | CSV·Excel 사본·비교 그래프; 인기 댓글과 공식 채널 중심의 표본 |

[1차 노트북](../1차/brand_nps_auto_pipeline_v2.ipynb) · [2차 노트북](../2차/포켓몬30주년_올인원.ipynb) · [이전 Docker 사본](../2차/포켓몬30주년_올인원_이전도커버전.ipynb).

두 2차 사본의 확인된 코드 차이는 기본 파일의 선택적 `YOUTUBE_API_KEY`와 이전 사본의 필수 `GOOGLE_API_KEY`, 그리고 시작일 중복 선언입니다.

홈페이지 수집에는 시작일 필터가 적용되지 않습니다.

<a id="-연구개발-자료"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구·개발 자료

| 자료와 안내 | 자료의 성격 | 구체적인 차이와 연결 |
| :---: | :--- | :--- |
| <a id="layout18-table-4-row-1"></a> [1차](versions/first.md) | 리뷰 선행 분석 | 2차와 분석 대상·입력 단위가 달라 수치 증감을 같은 실험의 성능 향상으로 비교할 수 없습니다. |
| <a id="layout18-table-4-row-2"></a> [2차](versions/latest.md) | 콘텐츠 분석 확장 | 1차의 리뷰 점수 집계에서 다 국가 콘텐츠 속성 비교로 목적이 바뀝니다.<br>기본 2차와 이전 Docker 사본은 인증 조건이 다릅니다. |


각 안내에는 해당 주장의 파일·함수·노트북 셀 또는 원고 쪽수를 연결했습니다. 위 파일 수 표의 경로 비교와 이 표의 의미 비교는 집계 단위가 다릅니다.
