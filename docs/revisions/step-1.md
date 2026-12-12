<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="step-1.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Pokemon-Brand-Analysis-Project&amp;view=doc&amp;file=docs%2Frevisions%2Fstep-1.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-1차--리뷰-감성과-소셜-nps-파이프라인"></a>

# 1차·리뷰 감성과 소셜 NPS 파이프라인

<!-- reading-levels17:start -->
읽기 수준 · [LEVEL 1](#user-content-reading-level-1) · [LEVEL 2](#user-content-reading-level-2) · [LEVEL 3](#user-content-reading-level-3) · [LEVEL 4](#user-content-reading-level-4) · [LEVEL 5](#user-content-reading-level-5)

<details open>
<summary><strong>LEVEL 1 · Beginner — 목적과 동작부터</strong></summary>

<a id="reading-level-1"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 1 - Beginner

<a id="semantic-review-level-1"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 브랜드 리뷰를 수집하고 별점 또는 감성 점수로 추천·중립·비추천 비율을 계산하는 선행 분석 노트북입니다.<br>식품 브랜드 리뷰를 입력으로 사용한 실험 흐름을 담았습니다. |
| **변경** | 브랜드 리뷰 수집·감성 점수·소셜 NPS를 연결한 1차입니다. |
| **조건** | 글을 모은 뒤 키워드나 선택한 언어 모델로 점수를 붙이고, 결과를 표로 정리합니다. 2차에서는 댓글·게시물·홈페이지 자료를 모아 분류·시트·통계로 연결합니다.<br>같은 행이 여러 의미의 완료 건수를 뜻하는 것은 아닙니다. |
| **동작** | 1.<br>노트북에서 수집 대상 URL·페이지 구조와 입력 파일 위치를 확인합니다. |
| **결과** | 키워드 함수의 점수 구간은 노트북 앞부분의 이전 설명표와 다른 부분이 있어 실제 함수 기준으로 읽어야 합니다.<br>반복 키워드 전체 횟수가 아니라 처음 찾은 위치를 중심으로 가중치를 적용합니다. |

### LEVEL 1·1차 식품 리뷰의 점수와 소셜 NPS

**리뷰의 별점이 있으면 그 점수를 먼저 읽고 없을 때만 문장으로 점수를 추정합니다. 3점 안에는 실제 중립뿐 아니라 API 실패도 들어갈 수 있습니다.**

추천 비율에서 비추천 비율을 뺀 값이 어떤 입력과 규칙에서 나왔는지 먼저 확인하세요.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-1-row-1"></a> 1차 입력과 점수 우선순위 | 선행 실험의 입력은 식품 브랜드 리뷰입니다.<br>실제 별점이 있으면 우선 쓰고 없으면 키워드 또는 선택 Gemini API로 1~5점을 추정합니다. 2차 포켓몬 콘텐츠와 다른 대상입니다. |
| <a id="layout18-table-1-row-2"></a> 키워드 함수의 구간 | 가중치 합계 ≥5 →5점,2~4 →4점,-1~1 →3점,-4~-2 →2점, 그 밖 →1점입니다.<br>앞의 이전 설명 표와 달라 실제 함수를 기준으로 읽습니다.<br>처음 찾은 위치 중심 가중치·간단한 부정 어 규칙이며 모든 반복 횟수를 세는 방식은 아닙니다. |
| <a id="layout18-table-1-row-3"></a> 추천·중립·비추천 집계 | 4~5점은 추천,3점은 중립,1~2점은 비추천입니다.<br>반올림한 추천 비율과 비 추천 비율의 차를 계산합니다. 0~10점 추천 의향 설문을 직접 받아 계산한 정식 NPS와 측정 방법이 다릅니다. |
| <a id="layout18-table-1-row-4"></a> 선택 LLM 경로 | google-genai·GOOGLE_API_KEY가 필요하고 모든 리뷰 본문을 외부 API에 보냅니다.<br>재시도·배치 분할 후에도 실패하면 3점을 넣으므로 실패 대체 값이 실제 중립 반응에 섞입니다.<br>로그에서 실패 건수를 구분해야 합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

<a id="semantic-review-level-2"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 브랜드 리뷰를 수집하고 별점 또는 감성 점수로 추천·중립·비추천 비율을 계산하는 선행 분석 노트북입니다.<br>식품 브랜드 리뷰를 입력으로 사용한 실험 흐름을 담았습니다. |
| **변경** | 브랜드 리뷰 수집·감성 점수·소셜 NPS를 연결한 1차입니다. |
| **조건** | 1차는 수집 →1~5점 추정 →추천 범주 →비율 차이입니다. 2차는 채널별 수집 →정규화 →콘텐츠 분류 →검수 표본·비교표입니다.<br>원문과 분류 값, 집계 단위를 연결해 읽습니다. |
| **동작** | 1.<br>노트북에서 수집 대상 URL·페이지 구조와 입력 파일 위치를 확인합니다. |
| **결과** | 키워드 함수의 점수 구간은 노트북 앞부분의 이전 설명표와 다른 부분이 있어 실제 함수 기준으로 읽어야 합니다.<br>반복 키워드 전체 횟수가 아니라 처음 찾은 위치를 중심으로 가중치를 적용합니다. |

### LEVEL 2·1차 식품 리뷰의 점수와 소셜 NPS

**별점/추정 점수 →세 집단 →비율 차의 순서입니다.**

키워드 방식과 외부 모델 방식은 점수를 만드는 근거가 다르지만 집계에서는 합쳐질 수 있습니다. 따라서 수집 경로와 실패 대체를 함께 봐야 소셜 NPS의 의미가 유지됩니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-6-row-1"></a> 1차 입력과 점수 우선순위 | 선행 실험의 입력은 식품 브랜드 리뷰입니다.<br>실제 별점이 있으면 우선 쓰고 없으면 키워드 또는 선택 Gemini API로 1~5점을 추정합니다. 2차 포켓몬 콘텐츠와 다른 대상입니다. |
| <a id="layout18-table-6-row-2"></a> 키워드 함수의 구간 | 가중치 합계 ≥5 →5점,2~4 →4점,-1~1 →3점,-4~-2 →2점, 그 밖 →1점입니다.<br>앞의 이전 설명 표와 달라 실제 함수를 기준으로 읽습니다.<br>처음 찾은 위치 중심 가중치·간단한 부정 어 규칙이며 모든 반복 횟수를 세는 방식은 아닙니다. |
| <a id="layout18-table-6-row-3"></a> 추천·중립·비추천 집계 | 4~5점은 추천,3점은 중립,1~2점은 비추천입니다.<br>반올림한 추천 비율과 비 추천 비율의 차를 계산합니다. 0~10점 추천 의향 설문을 직접 받아 계산한 정식 NPS와 측정 방법이 다릅니다. |
| <a id="layout18-table-6-row-4"></a> 선택 LLM 경로 | google-genai·GOOGLE_API_KEY가 필요하고 모든 리뷰 본문을 외부 API에 보냅니다.<br>재시도·배치 분할 후에도 실패하면 3점을 넣으므로 실패 대체 값이 실제 중립 반응에 섞입니다.<br>로그에서 실패 건수를 구분해야 합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

<a id="semantic-review-level-3"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 브랜드 리뷰를 수집하고 별점 또는 감성 점수로 추천·중립·비추천 비율을 계산하는 선행 분석 노트북입니다.<br>식품 브랜드 리뷰를 입력으로 사용한 실험 흐름을 담았습니다. |
| **변경** | 브랜드 리뷰 수집·감성 점수·소셜 NPS를 연결한 1차입니다. |
| **조건** | 키워드 함수 기준은 점수 5 이상 →5점, 2~4 →4점, -1~1 →3점, -4~-2 →2점, 나머지 →1점입니다.<br>노트북 앞 부분의 예전 설명 표와 차이가 있습니다.<br>실제 함수의 기준을 확인하세요. |
| **동작** | 1.<br>노트북에서 수집 대상 URL·페이지 구조와 입력 파일 위치를 확인합니다. |
| **결과** | 키워드 함수의 점수 구간은 노트북 앞부분의 이전 설명표와 다른 부분이 있어 실제 함수 기준으로 읽어야 합니다.<br>반복 키워드 전체 횟수가 아니라 처음 찾은 위치를 중심으로 가중치를 적용합니다. |

### LEVEL 3·1차 식품 리뷰의 점수와 소셜 NPS

**1차 리뷰 입력을 지정하고 별점 존재 여부, 실제 점수 함수 구간, 외부 요청 사용 여부를 확인하세요.**

GOOGLE_API_KEY와 설치 셀은 새 요청 전에 점검합니다. 예전 설명 표 대신 실행 함수와 로그의 최종 실패 3점을 기준으로 계산을 읽습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-11-row-1"></a> 1차 입력과 점수 우선순위 | 선행 실험의 입력은 식품 브랜드 리뷰입니다.<br>실제 별점이 있으면 우선 쓰고 없으면 키워드 또는 선택 Gemini API로 1~5점을 추정합니다. 2차 포켓몬 콘텐츠와 다른 대상입니다. |
| <a id="layout18-table-11-row-2"></a> 키워드 함수의 구간 | 가중치 합계 ≥5 →5점,2~4 →4점,-1~1 →3점,-4~-2 →2점, 그 밖 →1점입니다.<br>앞의 이전 설명 표와 달라 실제 함수를 기준으로 읽습니다.<br>처음 찾은 위치 중심 가중치·간단한 부정 어 규칙이며 모든 반복 횟수를 세는 방식은 아닙니다. |
| <a id="layout18-table-11-row-3"></a> 추천·중립·비추천 집계 | 4~5점은 추천,3점은 중립,1~2점은 비추천입니다.<br>반올림한 추천 비율과 비 추천 비율의 차를 계산합니다. 0~10점 추천 의향 설문을 직접 받아 계산한 정식 NPS와 측정 방법이 다릅니다. |
| <a id="layout18-table-11-row-4"></a> 선택 LLM 경로 | google-genai·GOOGLE_API_KEY가 필요하고 모든 리뷰 본문을 외부 API에 보냅니다.<br>재시도·배치 분할 후에도 실패하면 3점을 넣으므로 실패 대체 값이 실제 중립 반응에 섞입니다.<br>로그에서 실패 건수를 구분해야 합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

<a id="semantic-review-level-4"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 브랜드 리뷰를 수집하고 별점 또는 감성 점수로 추천·중립·비추천 비율을 계산하는 선행 분석 노트북입니다.<br>식품 브랜드 리뷰를 입력으로 사용한 실험 흐름을 담았습니다. |
| **변경** | 브랜드 리뷰 수집·감성 점수·소셜 NPS를 연결한 1차입니다. |
| **조건** | LLM 경로는 리뷰 본문을 외부 API로 보냅니다.<br>재시도·배치 분할 뒤에도 실패한 한 건은 3점으로 처리해 집계에 포함됩니다.<br>정규화에서 URL 대소 문자를 바꾸는 정책과 robots.txt 조회 실패를 허용으로 처리하는 코드도 검토 지점입니다. |
| **동작** | 1.<br>노트북에서 수집 대상 URL·페이지 구조와 입력 파일 위치를 확인합니다. |
| **결과** | 키워드 함수의 점수 구간은 노트북 앞부분의 이전 설명표와 다른 부분이 있어 실제 함수 기준으로 읽어야 합니다.<br>반복 키워드 전체 횟수가 아니라 처음 찾은 위치를 중심으로 가중치를 적용합니다. |

### LEVEL 4·1차 식품 리뷰의 점수와 소셜 NPS

**첫 발견 위치 기반 가중치는 반복 빈도 분석과 다르며 부정어 규칙은 제한적입니다.**

점수 변환 경로가 다른 자료를 같은 추천/비추천으로 압축할 때 측정 오차가 전파됩니다. 반올림한 비율을 먼저 뺀다는 계산 순서도 보존해야 합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-16-row-1"></a> 1차 입력과 점수 우선순위 | 선행 실험의 입력은 식품 브랜드 리뷰입니다.<br>실제 별점이 있으면 우선 쓰고 없으면 키워드 또는 선택 Gemini API로 1~5점을 추정합니다. 2차 포켓몬 콘텐츠와 다른 대상입니다. |
| <a id="layout18-table-16-row-2"></a> 키워드 함수의 구간 | 가중치 합계 ≥5 →5점,2~4 →4점,-1~1 →3점,-4~-2 →2점, 그 밖 →1점입니다.<br>앞의 이전 설명 표와 달라 실제 함수를 기준으로 읽습니다.<br>처음 찾은 위치 중심 가중치·간단한 부정 어 규칙이며 모든 반복 횟수를 세는 방식은 아닙니다. |
| <a id="layout18-table-16-row-3"></a> 추천·중립·비추천 집계 | 4~5점은 추천,3점은 중립,1~2점은 비추천입니다.<br>반올림한 추천 비율과 비 추천 비율의 차를 계산합니다. 0~10점 추천 의향 설문을 직접 받아 계산한 정식 NPS와 측정 방법이 다릅니다. |
| <a id="layout18-table-16-row-4"></a> 선택 LLM 경로 | google-genai·GOOGLE_API_KEY가 필요하고 모든 리뷰 본문을 외부 API에 보냅니다.<br>재시도·배치 분할 후에도 실패하면 3점을 넣으므로 실패 대체 값이 실제 중립 반응에 섞입니다.<br>로그에서 실패 건수를 구분해야 합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)


</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

<a id="semantic-review-level-5"></a>

### LEVEL 5·1차 식품 리뷰의 점수와 소셜 NPS

**실제 별점 우선·키워드 구간·LLM 실패 3점·비율 반올림 후 차를 계산하는 구현을 측정 정의로 고정합니다.**

설문형 NPS와 동치로 간주할 수 없고 중립 비율에는 실패 대체가 섞일 수 있으므로 원 로그·분모·점수 출처를 함께 검토합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-21-row-1"></a> 1차 입력과 점수 우선순위 | 선행 실험의 입력은 식품 브랜드 리뷰입니다.<br>실제 별점이 있으면 우선 쓰고 없으면 키워드 또는 선택 Gemini API로 1~5점을 추정합니다. 2차 포켓몬 콘텐츠와 다른 대상입니다. |
| <a id="layout18-table-21-row-2"></a> 키워드 함수의 구간 | 가중치 합계 ≥5 →5점,2~4 →4점,-1~1 →3점,-4~-2 →2점, 그 밖 →1점입니다.<br>앞의 이전 설명 표와 달라 실제 함수를 기준으로 읽습니다.<br>처음 찾은 위치 중심 가중치·간단한 부정 어 규칙이며 모든 반복 횟수를 세는 방식은 아닙니다. |
| <a id="layout18-table-21-row-3"></a> 추천·중립·비추천 집계 | 4~5점은 추천,3점은 중립,1~2점은 비추천입니다.<br>반올림한 추천 비율과 비 추천 비율의 차를 계산합니다. 0~10점 추천 의향 설문을 직접 받아 계산한 정식 NPS와 측정 방법이 다릅니다. |
| <a id="layout18-table-21-row-4"></a> 선택 LLM 경로 | google-genai·GOOGLE_API_KEY가 필요하고 모든 리뷰 본문을 외부 API에 보냅니다.<br>재시도·배치 분할 후에도 실패하면 3점을 넣으므로 실패 대체 값이 실제 중립 반응에 섞입니다.<br>로그에서 실패 건수를 구분해야 합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- reading-levels17:end -->

브랜드 리뷰를 수집하고 별점 또는 감성 점수로 추천·중립·비추천 비율을 계산하는 선행 분석 노트북입니다. 식품 브랜드 리뷰를 입력으로 사용한 실험 흐름을 담았습니다.

분야: 자연어 처리 › 리뷰 감성 점수화 › 키워드·선택 LLM과 소셜 NPS

[목적](#purpose) · [기능](#features) · [입출력](#flow) · [구성](#files) · [준비](#setup) · [사용법](#usage) · [결과](#results) · [제약](#limits) · [변경](#changes)

<a name="purpose"></a>

<a id="-이-단계에서-하는-일"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구 목적

**실제 별점이 있으면 먼저 이용하고, 없으면 키워드 또는 선택한 Gemini API로 1~5점을 추정합니다.**

리뷰 기반 소셜 NPS와 0~10점 추천 의향 설문 기반 NPS를 구분해 읽습니다.

<a name="features"></a>

<a id="-주요-기능과-처리-방식"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 방법과 구현

| 구성 | 실제 역할 |
| :---: | :--- |
| **리뷰 수집** | requests·BeautifulSoup과 페이지 규칙으로 리뷰·별점을 찾습니다. |
| **키워드 점수** | 키워드 가중치 합계와 간단한 부정 어 규칙을 이용해 1~5점으로 나눕니다. |
| **선택 LLM** | Gemini 배치 요청·재시도·배치 분할로 감성 점수를 구하는 별도 경로가 있습니다. |
| **소셜 NPS** | 4~5점 추천·3점 중립·1~2점 비 추천으로 분류해 비율 차를 계산합니다. |

<a name="flow"></a>

<a id="-입력--처리--출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 입력 | 처리 | 출력 |
| :---: | :--- | :--- |
| **리뷰·실제 별점** | 수집·텍스트 정리 | 리뷰 표 |
| **별점 없는 리뷰** | 키워드 또는 LLM 점수화 | 1~5점과 감성 단서 |
| **리뷰 점수** | 추천·중립·비추천 집계 | 소셜 NPS와 그래프 |

<a name="files"></a>

<a id="-파일과-핵심-처리"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 파일별 역할

| 파일 | 이용 방법 |
| :--- | :--- |
| **[1차/brand_nps_auto_pipeline_v2.ipynb](../../1%EC%B0%A8/brand_nps_auto_pipeline_v2.ipynb)** | 설정·함수·실행 셀 |

<a id="-함수셀로-찾아가기"></a>

### 관련 함수와 셀

**관련 함수와 셀을 파일별로 정리했습니다.**

실행 전 설정과 호출 순서, 출력 경로를 확인하세요.

| 파일 | 핵심 정의 |
| :--- | :--- |
| <a id="layout18-table-25-row-1"></a> [1차/brand_nps_auto_pipeline_v2.ipynb](../../1%EC%B0%A8/brand_nps_auto_pipeline_v2.ipynb) | 셀 5: `setup_nanumgothic_style`<br>셀 9: `fetch_html` · `is_allowed_by_robots` · `build_page_url` · `extract_rating_from_row` · `extract_cafe24_review_rows` · `guess_review_elements` · `collect_reviews_auto`<br>셀 16: `_is_negated` · `score_review_keyword` · `classify_nps`<br>셀 17: `get_gemini_client` · `build_keyword_reference_block` · `_build_batch_prompt` · `score_reviews_llm_batch`<br>셀 27: `parse_keyword_field` |


<a name="setup"></a>

<a id="️-환경과-설정"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실행 환경과 설정

| 항목 | 조건·기본값 |
| :---: | :--- |
| **기본 환경** | pandas·requests·BeautifulSoup·Matplotlib·Jupyter |
| **선택 모델** | google-genai와 본인의 GOOGLE_API_KEY |
| **점수 구간** | 합계 ≥5 →5점,2~4 →4점,-1~1 →3점,-4~-2 →2점, 나머지 1점 |
| **분류** | 4~5 추천·3 중립·1~2 비추천 |

<a name="usage"></a>

<a id="-준비와-사용-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실행 순서

1.

노트북에서 수집 대상 URL·페이지 구조와 입력 파일 위치를 확인합니다.
2. 별점 우선 경로와 텍스트 추정 경로 중 사용할 방식을 정합니다.
3. 키워드 사전·부정어 처리와 점수 구간을 확인하고 필요한 셀을 순서대로 읽습니다.
4. 추천·중립·비추천의 분모와 수집·분류 실패 건수를 확인한 뒤 집계 결과를 해석합니다.

<a name="results"></a>

<a id="-결과를-읽는-방법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 결과와 해석

**키워드 함수의 점수 구간은 노트북 앞부분의 이전 설명표와 다른 부분이 있어 실제 함수 기준으로 읽어야 합니다.**

반복 키워드 전체 횟수가 아니라 처음 찾은 위치를 중심으로 가중치를 적용합니다.

LLM 경로는 리뷰 본문을 외부 API로 보내며, 재시도·배치 분할 후에도 실패한 건은 3점으로 처리합니다. 이 대체 값이 중립 반응에 섞이는 점과 반올림 한 비율 차로 지표를 계산하는 방식을 함께 확인합니다.

<a name="limits"></a>

<a id="️-알려진-제약과-확인-지점"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 확인 사항

| 상황 | 확인할 내용 |
| :---: | :--- |
| **지표 정의** | 정식 추천 의향 설문을 직접 받은 NPS가 아닙니다. |
| **대체값** | API 실패 3점을 실제 중립 평가와 구분합니다. |
| **수집 조건** | 페이지 구조·선택 표본·별점 유무가 결과에 영향을 줍니다. |
| **설치 셀** | 패키지 설치와 외부 API 셀을 실행 전에 구분합니다. |

<a name="changes"></a>

<a id="-이전-단계와의-변화"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 단계와 비교

브랜드 리뷰 수집·감성 점수·소셜 NPS를 연결한 1차입니다.

2차는 이 입력을 그대로 확장한 국가 대표성 조사가 아니라 한·중·일 채널 콘텐츠의 분류·비교로 목적이 달라집니다.

[직전 단계 전체 비교·구성](step-1.patch)

<details>
<summary><strong>이 단계의 파일 기록과 전체 해시</strong></summary>

아래 표는 해당 단계가 기록될 당시의 파일 정보입니다. 현재 첨부는 [프로젝트 자료 안내](../../README.md)에서 확인할 수 있습니다.

| 구분 | 파일 |
| :---: | :--- |
| **추가** | `brand_nps_auto_pipeline_v2.ipynb` |

</details>

---

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [자료 폴더](../../1%EC%B0%A8) · [2차](step-2.md)

</details>

