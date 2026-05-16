# 주간 리포트 (2026.05.11 ~ 05.16)

> 대상: 기획, 디자인, 백엔드 팀원 전원
> 작성일: 2026-05-16

---

## 한눈에 보기

| 분류 | 작업 | 상태 |
|------|------|------|
| 새 기능 | 유세 경로 추천 (도로 기반) | 완료 |
| 새 기능 | 공동주택 상세 모달 | 완료 |
| 새 기능 | 상권활력 업종 바차트·KPI | 완료 |
| 새 기능 | 상권활력 업소수 추이 지역 필터 | 완료 |
| 새 기능 | 상권활력 신규개업 업종 강조 | 완료 |
| 개선 | 지역 분석 / 역대선거 초기 로딩 속도 | 완료 |
| 개선 | MiniSparkline 디자인 피그마 반영 | 완료 |
| 버그 수정 | 상권활력 차트·테이블 피그마 정합성 | 완료 |
| 버그 수정 | Vercel 배포 SPA 라우팅 | 완료 |
| 문서 | AGENTS·아키텍처 문서 정리 | 완료 |

---

## 1. 유세 경로 추천 (신규 기능)

> 📍 페이지: [/campaign-route](https://www.sepan.kr/campaign-route)

**무엇이 바뀌었나요?**

후보가 방문해야 할 행정동을 입력하면, 실제 도로 데이터를 활용해 최적 방문 순서와 경로를 지도 위에 보여주는 기능이 새로 생겼습니다.

- 시/도 → 시/군/구 → 선거구 단위로 유세 범위를 자유롭게 설정 가능
- 출발지와 필수 방문지를 설정하면, 나머지 추천 방문지까지 자동 제안
- 결과는 지도에 경로선과 순서 번호로 시각화
- 이전에 입력한 값이 자동 저장되어 다시 방문해도 복원됨

| PR | 설명 |
|----|------|
| [#296](https://github.com/WhatShouldWeDo/SePan-FE/pull/296) | 유세 경로 추천 도로 안내 프로토타입 |
| [#302](https://github.com/WhatShouldWeDo/SePan-FE/pull/302) | 유세 범위를 시도·시군구까지 확장 |

### 시스템 구조 (백엔드 참고)

현재 도로 경로 계산은 **프론트엔드에서 직접 외부 OSRM 서비스를 호출**하는 구조입니다. 자체 서버를 경유하도록 변경하거나, 자체 OSRM 인스턴스를 운영하려면 별도 논의가 필요합니다.

#### 전체 데이터 흐름

```mermaid
flowchart TD
    subgraph 사용자_입력["사용자 입력"]
        A[유세 범위 선택<br/>시도 / 시군구 / 선거구]
        B[출발지 행정동 선택]
        C[필수 방문 행정동 선택]
        D[전략 선택<br/>접촉우선 / 이동시간우선 / 균형]
    end

    subgraph 프론트엔드["프론트엔드 (브라우저)"]
        E[후보 풀 생성<br/>필수 + 추천 optional 행정동]
        F[OSRM Table API 호출<br/>이동시간 행렬 요청]
        G[방문 순서 결정<br/>전략별 가중치 스코어링]
        H[OSRM Route API 호출<br/>실제 도로 경로선 요청]
        I[결과 조립<br/>타임라인 + 지도 경로]
    end

    subgraph 외부_서비스["외부 서비스 (OSRM)"]
        J["router.project-osrm.org<br/>/table/v1/driving/{좌표}"]
        K["router.project-osrm.org<br/>/route/v1/driving/{좌표}"]
    end

    subgraph 출력["화면 출력"]
        L[요약 카드<br/>총 시간·정류장 수·경고]
        M[타임라인<br/>방문 순서·도착 시각·체류 시간]
        N[지도<br/>도로 경로선 + 순서 마커]
    end

    A --> E
    B --> E
    C --> E
    D --> G
    E --> F
    F -->|좌표 배열| J
    J -->|duration 행렬<br/>초 단위| G
    G --> H
    H -->|정렬된 좌표| K
    K -->|GeoJSON polyline<br/>+ leg별 거리/시간| I
    I --> L
    I --> M
    I --> N
```

#### 실패 시 Fallback 전략

```mermaid
flowchart TD
    subgraph 정상["✅ 정상 (도로 기반)"]
        T1[Table API 성공] --> R1[도로 시간으로 순서 결정]
        R1 --> RT1[Route API 성공]
        RT1 --> OUT1[도로 경로선 표시]
    end

    subgraph fallback1["⚠️ Fallback 1 (경로선 실패)"]
        T2[Table API 성공] --> R2[도로 시간으로 순서 결정]
        R2 --> RT2[Route API 실패]
        RT2 --> OUT2[중심점 직선 연결]
    end

    subgraph fallback2["❌ Fallback 2 (전체 실패)"]
        T3[Table API 실패] --> R3[직선거리로 순서 결정]
        R3 --> RT3[Route API 실패]
        RT3 --> OUT3[중심점 직선 연결]
    end

    정상 ~~~ fallback1 ~~~ fallback2
```

#### API 호출 상세

| 단계 | 엔드포인트 | 요청 | 응답 | 타임아웃 |
|------|-----------|------|------|---------|
| 1단계: 이동시간 행렬 | `GET /table/v1/driving/{좌표}` | 출발지 + 필수 + optional 행정동 중심 좌표 (최대 17개) | N×N 초 단위 duration 행렬 | 8초 |
| 2단계: 도로 경로선 | `GET /route/v1/driving/{좌표}` | 결정된 방문 순서대로 좌표 나열 | GeoJSON LineString + leg별 거리/시간 | 8초 |

> **향후 자체 서버 연동 시**: 위 두 엔드포인트만 동일 스펙으로 프록시하면 `VITE_CAMPAIGN_ROUTE_ROUTING_BASE_URL` 환경변수 교체만으로 전환 가능합니다.

---

## 2. 공동주택 상세 모달

> 📍 페이지: [/region](https://www.sepan.kr/region) → 공동주택 카테고리 → 테이블 행 클릭

**무엇이 바뀌었나요?**

공동주택 목록에서 행(row)을 클릭하면 해당 단지의 상세 정보를 모달로 확인할 수 있습니다.

- 1페이지: 행정동 요약 (KPI 카드 형태)
- 2페이지: 단지별 상세 테이블
- 접근성(키보드 조작) 지원

| PR | 설명 |
|----|------|
| [#276](https://github.com/WhatShouldWeDo/SePan-FE/pull/276) | 공동주택 상세 모달 구현 |

---

## 3. 상권활력 탭 고도화

> 📍 페이지: [/region](https://www.sepan.kr/region) → 상권활력 카테고리

**무엇이 바뀌었나요?**

상권활력 분석 화면이 크게 보강되었습니다.

### 3-1. 주요 상권 사이드패널 KPI + 업종 바차트
- 상권을 선택하면 점포 수와 업종별 구성 비율을 가로 바차트로 바로 확인 가능
- API 3.10 버전의 새 데이터 형식에 맞춰 연동 완료

### 3-2. 업소수 추이 지역 필터 동기화
- 현재 분석 중인 지역의 하위 행정동별로 필터가 자동 연결됨
- 선택한 행정동이 차트와 테이블에서 동시에 강조 표시

### 3-3. 신규개업 업소 업종 강조
- 지도의 히트맵 데이터와 테이블의 업종 컬럼 강조가 연동
- 특정 업종을 선택하면 해당 업종의 분포가 지도+테이블에서 동시에 강조

| PR | 설명 |
|----|------|
| [#278](https://github.com/WhatShouldWeDo/SePan-FE/pull/278) | 주요 상권 sidepanel KPI·업종 바차트 |
| [#282](https://github.com/WhatShouldWeDo/SePan-FE/pull/282) | 상권활력 차트·테이블 피그마 정합성 수정 |
| [#292](https://github.com/WhatShouldWeDo/SePan-FE/pull/292) | 업소수 추이 지역 필터 동기화 |
| [#294](https://github.com/WhatShouldWeDo/SePan-FE/pull/294) | 신규개업 업소 업종 강조 |

**디자인 참고**: #282에서 피그마 시안과의 차이점을 전부 맞췄습니다. 추가 수정이 필요하면 알려주세요.

---

## 4. 성능 개선

> 📍 해당 페이지: [/region](https://www.sepan.kr/region) (지역 분석), [/pledges](https://www.sepan.kr/pledges) (역대선거 분석)

**무엇이 바뀌었나요?**

두 주요 페이지의 첫 로딩 속도가 개선되었습니다. 하위 섹션과 지도 선택기를 지연 로드(필요할 때만 불러옴) 방식으로 분리해서, 페이지에 처음 진입할 때 내려받아야 하는 파일 크기를 줄였습니다.

#### 번들 크기 비교 (gzip 기준)

| 페이지 청크 | 개선 전 | 개선 후 | 감소량 |
|------------|--------|--------|--------|
| **RegionResultPage** | 211.4 kB (gzip 54.0 kB) | 72.8 kB (gzip 21.4 kB) | **-138.6 kB (-60.3%)** |
| **PledgesOverviewPage** | 70.9 kB (gzip 19.7 kB) | 46.9 kB (gzip 13.4 kB) | **-24.0 kB (-32.0%)** |

> "청크"란 사용자가 해당 페이지에 진입할 때 네트워크로 내려받는 JS 파일 하나를 의미합니다.
> 분리된 하위 섹션들(상권활력, 지도 선택기 등)은 사용자가 해당 탭을 클릭할 때 별도로 로드됩니다.

| PR | 설명 |
|----|------|
| [#284](https://github.com/WhatShouldWeDo/SePan-FE/pull/284) | 지역 분석 초기 로드 성능 개선 |
| [#286](https://github.com/WhatShouldWeDo/SePan-FE/pull/286) | 역대선거분석 초기 로드 최적화 |

---

## 5. 디자인 정합성

> 📍 해당 페이지: [/region](https://www.sepan.kr/region) → 상권활력 카테고리 (스파크라인·차트·테이블)

| PR | 설명 |
|----|------|
| [#280](https://github.com/WhatShouldWeDo/SePan-FE/pull/280) | MiniSparkline 디자인 개선 (업종 추이 스파크라인 정렬 등) |
| [#282](https://github.com/WhatShouldWeDo/SePan-FE/pull/282) | 상권활력 Y축 동적 축척, hover 강조, 테이블 구조 피그마 반영 |

---

## 6. 배포·인프라

| PR | 설명 |
|----|------|
| [#298](https://github.com/WhatShouldWeDo/SePan-FE/pull/298) | Vercel SPA 라우트 rewrite 추가 |
| [#300](https://github.com/WhatShouldWeDo/SePan-FE/pull/300) | vercel.json 위치 수정으로 mirror 배포 정상화 |

**쉽게 말하면**: 배포된 사이트에서 새로고침하거나 URL을 직접 입력했을 때 404가 뜨던 문제를 해결했습니다.

---

## 7. 문서 정리

| PR | 설명 |
|----|------|
| [#288](https://github.com/WhatShouldWeDo/SePan-FE/pull/288) | AGENTS 계층·아키텍처 문서 동기화 |

---

## 다음 주 예정 / 논의 필요 사항

- 지역분석 카테고리별 디자인, 기획, api 추가되는대로 프론트엔드도 팔로우 업
- 성능: 지도 렌더링 최적화 추가 검토 가능
- 유세 경로 추천: UX 피드백 수렴 후 진행 우선순위나 개선 방향 결정


---

## 용어 설명

| 용어 | 뜻 |
|------|-----|
| SPA | Single Page Application. 페이지 전체를 새로 불러오지 않고 필요한 부분만 바꾸는 방식 |
| KPI | 핵심 성과 지표. 여기서는 점포 수 같은 요약 숫자를 카드 형태로 보여주는 것 |
| OSRM | 도로 네트워크 기반 경로 계산 오픈소스 서비스 |
| 지연 로드 | 화면에 당장 필요 없는 부분은 나중에 불러와서 초기 속도를 높이는 기법 |
| 히트맵 | 데이터 밀도를 색상 농도로 표현하는 지도 시각화 |
| 피그마 정합성 | 디자이너가 Figma에서 설계한 시안과 실제 구현 화면이 일치하는 정도 |
