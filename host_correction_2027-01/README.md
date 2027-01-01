# 주최 측 데이터 수정본 (2027-01-01)

이 폴더는 원작자의 응모 이후에 주최 측이 더한 것이다. 원작자 김명래의 작업과 결과에는 포함되지 않는다. 이 폴더 밖의 파일은 [원래 저장소](https://github.com/kimmyungrae80/k18-21-kvalue-verification) 그대로이며, 그 결과는 고치기 전의 데이터로 계산된 것이다.

김명래의 검증은 주최 측 공개 데이터에서 공식 결과와 맞지 않는 세 가지를 찾았다. 주최 측이 원본으로 확인해 보니 세 가지 모두 맞는 지적이었고, 아래처럼 고쳤다.

*English summary: this folder was added by the host after the entry and is not part of the author's work. It holds the host data corrected from original records, following the three mismatches this repository found. Everything outside this folder is unchanged and was computed from the data before the correction.*

| 선거 | 지적한 불일치 | 수정 결과 |
|---|---|---|
| 19대 | 봉화군 소계가 2,159표 적음 | 개표단위 31곳 합계 22,808표로 고침 |
| 20대 | 249곳 가운데 119곳이 공식 득표와 다름 | 103곳을 고쳐 233곳이 일치. 16곳은 원본이 없거나 일부 빠져 남김 |
| 21대 | 울릉군이 빠짐 | 모두 손으로 개표해 분류·재확인 값이 없음. 제외 행 14개로 더함 |

20대 K(윤석열/이재명, 제천 제외 248곳)는 다음과 같이 바뀐다.

| | 이전 | 새 값 |
|---|---|---|
| 전국 합산 | 1.1978 | 1.2010 |
| 구·시·군 평균 | 1.2808 | 1.2768 |
| 구·시·군 중앙값 | 1.2783 | 1.2779 |

비율로 늘리거나 추정해 넣은 값은 없다. 원본 이미지 가운데 공개 판독값이 없거나 맞지 않는 표는 AI로 읽었고, 시군구 합계가 공식 득표와 정확히 같을 때만 반영했다.

## 파일

| 파일 | 내용 |
|---|---|
| `corrected_data/` | 고친 데이터 파일 4개. 20대 파일의 `공식대조` 열이 일치 여부를 보여 준다 |
| `change_log.csv` | 고친 252칸의 이전값, 새값, 근거 |
| `k20_district_check.csv` | 20대 249곳의 수정 전후 차이와 남은 까닭 |
| `k20_K_by_district.csv` | 20대 시군구별 K의 이전 값과 새 값 |
| `published_figures_before_after.csv` | 주최 측 보고서와 대시보드에서 바뀌는 수치 |
| `evidence/` | 개표상황표별 값과 원본 위치 |

계산 스크립트와 자세한 설명은 주최 측 저장소의 [수정 요청 22번](https://github.com/sechan9999/K18to21Election2/pull/22)에 있다. 이 글을 쓴 때에는 주최 측 저장소의 main에 아직 합치지 않았다.
