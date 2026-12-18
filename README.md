<a id="top"></a>

<div align="center">

<!-- 배너 이미지 자리: docs/images/banner.png 를 추가한 뒤 아래 주석을 해제하세요 -->
<!-- <img src="docs/images/banner.png" alt="ChargeSolution 배너" width="100%"> -->

# ChargeSolution : 차지해

**강남구 전기차 충전소 입지·충전기 대수 최적화 모델**

![기간](https://img.shields.io/badge/기간-2026.03.12~2026.06.18-1f6feb)
![팀](https://img.shields.io/badge/팀-4인_대학_캡스톤-2ea44f)
![역할](https://img.shields.io/badge/역할-데이터_전처리_및_모델_적용-8250df)
![언어](https://img.shields.io/badge/언어-Python-3776AB?logo=python&logoColor=white)

</div>

<details>
<summary><b>📑 목차</b></summary>

1. [📊 한눈에 보기](#overview)
2. [🖥️ 화면](#screens)
3. [✨ 주요 기능](#features)
4. [🏗️ 시스템 구조](#architecture)
5. [🧭 입지 선정은 이렇게 동작합니다](#how-it-works)
6. [🙋 내가 맡은 부분](#my-part)
7. [🛠️ 트러블슈팅](#troubleshooting)
8. [🗂️ 데이터](#data)
9. [🧰 기술 스택](#tech-stack)
10. [▶️ 실행 방법](#run)
11. [📁 폴더 구조](#folders)
12. [🤝 협업 방식](#collaboration)
13. [👥 팀](#team)
14. [🚧 한계와 다음 단계](#limits)
15. [💭 회고](#retrospective)

</details>

---

<a id="overview"></a>

## 📊 한눈에 보기

<table>
<tr>
<td align="center" width="33%">
<h3>9,191개</h3>
강남구 일대를 나눈<br>100m × 100m 분석 격자
</td>
<td align="center" width="33%">
<h3>3,606개</h3>
설치 조건을 통과한<br>후보 격자
</td>
<td align="center" width="33%">
<h3>15곳 · 급속 35 · 완속 60대</h3>
예산 10억 원으로<br>최적화한 설치안
</td>
</tr>
</table>

| 항목 | 내용 |
| --- | --- |
| 사용자 | [확인 필요] |
| 해결하려는 문제 | 한정된 예산으로 **어느 거점에 어떤 충전기(급속·완속)를 몇 대** 먼저 설치해야 기존 시설로 채우지 못한 수요를 가장 많이 흡수할 수 있는가 |
| 해결 방법 | 인구·시설·전기차 데이터를 100m 격자로 통합 → KDE·PCA로 주간·야간 수요 지수 산출 → MILP로 입지와 급속·완속 대수를 동시에 결정 → 대시보드로 시각화 |
| 내가 맡은 일 | 데이터 전처리 및 모델 적용 |

전기차 수요가 충전 인프라 공급보다 빠르게 늘면서 지역 간 불균형이 생기고 있습니다. 충전 수요는 위치와 시간대에 따라 달라 **주간과 야간을 나눠서** 봐야 하고, 예산과 설치 한도 안에서 급속·완속 충전기를 몇 대씩 놓을지 정하기도 어렵습니다. 전국 단위 분석은 현실적으로 어려워서, 인구가 많은 **서울 강남구**를 대상으로 정했습니다.

**목표**
- 기존 시설로 채우기 어려운 충전 수요 파악
- 한정된 예산으로 어느 거점에 어떤 유형의 충전기를 먼저 설치할지 배치안 제시
- 배치안이 미충족 수요를 얼마나 흡수하는지 평가

[⬆️ 맨 위로](#top)

---

<a id="screens"></a>

## 🖥️ 화면

대시보드 **EV.Ops**는 종합 요약 / 1단계 잠재 수요 히트맵 / 2단계 최적 입지 솔루션 / 3단계 서비스 품질 검증 / 4단계 Baseline 성능 비교 메뉴로 구성됩니다.

<table>
<tr>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/ee151679-8ef3-42c0-9f64-3280448c3bfa" alt="대시보드 종합" width="100%"><br>
<b>종합 요약</b> — 선정 거점과 급속·완속 대수, 사용 예산을 한 화면에 요약 (Chart.js)
</td>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/34f85fb7-dc68-4804-bd63-d20512caeba1" alt="1단계 수요 히트맵" width="100%"><br>
<b>1단계 잠재 수요 히트맵</b> — 100m 격자의 KDE 수요를 주간·야간으로![Uploading 수요히트맵.png…]()
 바꿔 보는 지도 (Leaflet.heat)
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/b3d96c85-c87c-43d4-b71c-073916a0dd81" alt="2단계 최적 입지" width="100%"><br>
<b>2단계 최적 입지</b> — MILP가 고른 거점별 급속·완속 구성과 기존 충전소 위치 (Leaflet + PuLP)
</td>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/92ad70b8-36be-4874-a0a1-27146df24001" alt="3단계 서비스 품질 검증" width="100%"><br>
<b>3단계 서비스 품질 검증</b> — 충전기 대수를 바꾸며 M/M/c 대기시간·가동률 확인 (JS 시뮬레이터)
</td>
</tr>
</table>

[⬆️ 맨 위로](#top)

---

<a id="features"></a>

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| 100m 격자 통합 | 생활인구·시설(POI)·아파트·전기차 등록 데이터처럼 단위가 다른 데이터를 강남구 100m × 100m 공통 격자로 통합합니다. 좌표계는 EPSG:5179(미터 단위)로 통일합니다. |
| 주·야간 수요 분석 | 09~17시를 주간, 나머지를 야간으로 나누고, KDE·PCA로 급속(주간)·완속(야간) 수요 지수를 산출합니다. |
| 후보지 선별 | 공영주차장·대형 상업/공공시설·가로변으로 후보지를 나누고 거점별 설치 한도를 정합니다. 학교 반경 50m와 녹지 위주 격자는 제외합니다. |
| 입지·충전기 구성 최적화 | MILP로 입지와 급속·완속 대수를 동시에 결정합니다. 예산, 급속 비율, 거점 수, 설치 한도를 제약으로 둡니다. |
| 서비스 품질 검증 | M/M/c(Erlang-C) 대기행렬로 급속 충전 대기시간을 계산하고, 15분을 넘으면 급속을 증설합니다. |
| 대시보드 | 주·야간 수요 지도 전환, 거점별 충전기 구성, 기존 충전소 위치를 지도에서 확인합니다. |

[⬆️ 맨 위로](#top)

---

<a id="architecture"></a>

## 🏗️ 시스템 구조

설치 여건·수요·공급 데이터를 강남구 100m 공통 격자로 모은 뒤 후보 격자를 고르고, 최적화로 최종 거점을 선정합니다.

```mermaid
flowchart LR
  subgraph A["설치 여건"]
    a1["주차면수"]
    a2["공시지가"]
  end
  subgraph B["수요"]
    b1["생활인구 250m"]
    b2["시설 POI"]
    b3["아파트 세대·주차"]
    b4["동별 EV 등록"]
  end
  subgraph C["공급"]
    c1["기존 충전소 위치"]
  end
  B --> G["100m 공통 격자 9,191개"]
  G --> K["후보 격자 3,606개"]
  A --> K
  c1 -. "캡스톤: within 버그로 0건 반영 / v2: 반경 300m로 수정" .-> K
  K --> S["선정 15곳"]
```

### 데이터 통합 (캡스톤 이후 고도화)

서로 다른 해상도의 데이터를 하나의 격자로 합칠 때 **인구 총량이 그대로 유지되도록** 통합 방식을 고쳤습니다.

| 단계 | 방법 | 결과 |
| --- | --- | --- |
| 격자 변환 | 250m 원본 격자 1칸을 50m 격자 25칸으로 면적 비율(1/25)로 나눈 뒤 100m 격자로 다시 합산 | 100m 격자 주간 인구 합 **5,751,516명 → 1,001,630명** (중복 제거) |
| 경계 격자 처리 | 행정동 경계에 걸친 격자는 같은 시간의 동별 값을 평균하던 것을 **합산**으로 변경 | 강남구 주간 생활인구 **863,728명 → 1,001,803명 (+16%)** |
| 분석 범위 | 강남구 행정경계로 격자를 잘라냄 | 격자 **9,191개 → 3,851개** |

> [!NOTE]
> 생활인구는 주민등록 인구가 아니라 출퇴근·방문자를 포함해 그 시간에 그 지역에 있는 인구라서, 강남구 주민등록 인구보다 크게 나옵니다.

[⬆️ 맨 위로](#top)

---

<a id="how-it-works"></a>

## 🧭 입지 선정은 이렇게 동작합니다

전체 분석은 **`pipeline/gangnam_ev_siting_pipeline.py`** 하나로 실행됩니다.

```mermaid
flowchart TD
  subgraph S1["1단계 · 시간대별 수요 분석"]
    R1["생활인구 250m CSV 28개"] --> P1
    R2["아파트·EV 등록"] --> P1
    R3["시설 POI<br/>collect_gangnam_poi.py"] --> P1
    P1["100m 격자 생성·집계<br/>EPSG:5179"] --> O1[("gangnam_grid_preprocessed.csv")]
    O1 --> P2["KDE → Min-Max → PCA<br/>주간·야간 수요 지수"] --> O2[("gangnam_demand_index.csv")]
    O2 --> H["heatmap.json → 1단계 히트맵"]
  end
  subgraph S2["2단계 · 입지·대수 결정"]
    O2 --> C1["후보지 선별<br/>학교·녹지 제외"]
    C1 --> C2["설치 여건 비교<br/>주차면수·지가·기존 공급"] --> O3[("final_candidates_pool.csv")]
    O3 --> M["MILP 최적화<br/>PuLP / CBC"] --> Q["M/M/c 대기시간 검증"] --> O4[("data.json → 2단계 지도")]
    O3 --> B["baseline_comparison.py"] --> O5[("baseline_data.js → 4단계")]
  end
```

### 1단계: 100m 격자로 나눠 시간대별 충전 수요 분석

원자료 수집 → 데이터 정제(결측값·좌표 점검) → 100m 격자 생성(EPSG:5179) → 격자별 집계(인구·시설·전기차) → 수요 지수 산출(KDE·스케일링·PCA) → 수요 지도 작성

| 순서 | 하는 일 | 쉬운 설명 |
| --- | --- | --- |
| 1 | 주간·야간 나누기 | 09~17시는 주간, 나머지는 야간. 2026년 2월 28일치의 격자별 평균을 냅니다. |
| 2 | **KDE** (가우시안 커널 밀도 추정) | 한 칸에 몰린 값을 주변으로 부드럽게 퍼뜨려 "주변까지 고려한 수요"로 바꿉니다. |
| 3 | **Min-Max 정규화** | 단위가 다른 변수를 0~1로 맞춥니다. 급속 = [주간 인구, 시설 수], 완속 = [야간 인구, 전기차 대수, 아파트 세대수] |
| 4 | **PCA** | 여러 변수를 하나의 점수로 묶고 0~100으로 스케일링합니다. |
| 5 | 주간·야간 섞기 | **주간 수요 = 급속 × 1.0 + 완속 × 0.2**, **야간 수요 = 완속 × 1.0 + 급속 × 0.2** |

### 2단계: 후보지별 충전기 유형과 설치 대수 결정

수요 격자 추출 → 후보지 선별(학교·녹지 제외) → 설치 여건 비교(주차면수·지가·기존 공급) → 최적 조합 탐색(예산 안에서 급속·완속 배분) → 설치 계획 확정 → 지도에 표시

예산 10억 원, 거점 최대 15곳 안에서 미충족 수요를 최대한 채우도록 설치 장소와 대수를 고릅니다.

$$\max\ Z=\sum_{j\in J}\Big[\alpha\,(c^{D}_j+c^{N}_j)\;-\;\beta\,L_j\,x_j\;-\;\delta\,(C_F\,n^F_j+C_S\,n^S_j)\Big]$$

| 기호 / 제약 | 의미 | 값 |
| --- | --- | --- |
| $x_j$ | 후보지 $j$에 설치하는지 (0 또는 1) | 결정변수 |
| $n^F_j,\ n^S_j$ | 후보지 $j$의 급속·완속 충전기 대수 | 결정변수 |
| $c^D_j,\ c^N_j$ | 후보지 $j$가 채우는 주간·야간 수요 | 결정변수 |
| $\alpha,\ \beta,\ \delta$ | 수요 커버 가중치, 지가 패널티, 비용 패널티 | 10, 50, 1/1,000,000 |
| $L_j$ | 지가 지수 (공시지가를 0~1로 정규화) | 데이터 |
| $C_F,\ C_S$ | 급속·완속 충전기 단가 | 2,000만 원 / 500만 원 |
| 예산 | 급속 ≤ 70%, 완속 ≤ 30%, 합계 ≤ 예산 | 10억 원 |
| 급속 비율 | 급속 ≥ 전체 대수의 10% | — |
| 거점 수 | 설치 장소 ≤ 15곳 | — |
| 설치 한도 | $n^F_j+n^S_j \le P_j\,x_j$ | 공영주차장 = 주차면수의 10%, 대형시설 = 10대, 가로변 = 2대 |
| 커버 상한 | 미충족 수요 이내, 급속 1대당 20점·완속 1대당 10점 이내 | — |

<details>
<summary><b>서비스 품질 검증(M/M/c)은 어떻게 하나요?</b></summary>

- 강남구 하루 급속 충전 수요를 후보지별 주간 수요 비율로 나눠 시간당 도착 대수를 구합니다.
- 급속 충전기 1대가 1시간에 1.5대를 충전한다고 보고, Erlang-C 공식으로 평균 대기시간을 계산합니다.
- 평균 대기가 15분을 넘으면 설치 한도 안에서 급속 충전기를 1대씩 늘립니다.

</details>

[⬆️ 맨 위로](#top)

---

<a id="my-part"></a>

## 🙋 내가 맡은 부분

### 내가 맡은 부분 1: [확인 필요]

> [!NOTE]
> [확인 필요]

### 내가 맡은 부분 2: [확인 필요]

> [!NOTE]
> [확인 필요]

[⬆️ 맨 위로](#top)

---

<a id="troubleshooting"></a>

## 🛠️ 트러블슈팅

| 날짜 | 문제 | 원인 | 해결 |
| --- | --- | --- | --- |
| 2026.11 (캡스톤 이후 고도화) | 후보 격자 3,606곳 **모두** 주변 기존 충전소가 0건으로 집계되어, 기존 공급을 뺀 미충족 수요가 계산되지 않음 | 충전소(점)가 후보지(점) **안에** 있는지 `within`으로 검사함. 점이 다른 점 안에 있으려면 좌표가 완전히 같아야 해서 항상 0건 | 후보지마다 **반경 300m 안의 기존 충전기 대수를 합산**하도록 변경 (KD-tree로 가까운 충전소를 빠르게 탐색) |
| 2026.11 (캡스톤 이후 고도화) | 강남구 주간 생활인구 합계가 실제보다 작게 나옴 | 행정동 경계에 걸친 250m 격자는 동별로 나뉘어 기록되는데, 이를 **평균**함 | 같은 시간의 동별 값을 **합산**한 뒤 시간 평균을 내도록 수정 → **863,728명 → 1,001,803명 (+16%)** |

<details>
<summary><b>첫 번째 문제의 수정 전·후 코드</b></summary>

수정 전: 충전소 점과 후보지 점으로 `within` 검사

```python
infra_joined = gpd.sjoin(infra_gdf, cand_gdf[['grid_id', 'geometry']], how='inner', predicate='within')
```

수정 후: 후보지 중심에서 반경 300m 안의 충전기 대수 합산

```python
tree = cKDTree(sites[["x", "y"]].to_numpy())
lists = tree.query_ball_point(cand[["x", "y"]].to_numpy(), r=cfg.existing_radius_m)  # 300m
cand["existing_chargers"] = [float(w[l].sum()) for l in lists]
```

</details>

[⬆️ 맨 위로](#top)

---

<a id="data"></a>

## 🗂️ 데이터

> [!NOTE]
> 별도의 데이터베이스 없이, CSV·XLSX 원자료를 읽어 분석하고 결과를 JSON 파일로 내보내는 **파일 기반 분석 파이프라인**입니다.

| 데이터셋 | 주요 내용 | 출처 |
| --- | --- | --- |
| 서울 생활인구 (250m, 2026.02) | 일자, 시간, 행정동코드, 250m 격자, 생활인구 합계 | [서울 열린데이터광장 OA-22784](https://data.seoul.go.kr/dataList/OA-22784/S/1/datasetView.do) |
| 서울시 공동주택 아파트 정보 | 주소, 세대수, 주차대수, 좌표 | [서울 열린데이터광장 OA-15818](https://data.seoul.go.kr/dataList/OA-15818/S/1/datasetView.do) |
| 강남구 전기차 충전소 | 주소, 위도·경도, 충전기 대수, 주차면수, 공영/민영 | [서울 열린데이터광장 OA-15007](https://data.seoul.go.kr/dataList/OA-15007/S/1/datasetView.do) |
| 강남구 공시지가 | 법정동, 지번, 공시지가 | [확인 필요] |
| 강남구 동별 친환경차 등록현황 | 행정동별 연료별 등록 대수 | [확인 필요] |
| 강남구 시설 POI | 대형마트·백화점·지하철역·공공기관 | [카카오 로컬 API](https://developers.kakao.com/docs/latest/ko/local/common) |
| 서울 행정경계 | 구 경계 GeoJSON (대시보드 지도) | [southkorea/seoul-maps](https://github.com/southkorea/seoul-maps) |

[⬆️ 맨 위로](#top)

---

<a id="tech-stack"></a>

## 🧰 기술 스택

| 분야 | 사용 기술 |
| --- | --- |
| 언어 | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) |
| 데이터 처리 | ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) |
| 공간 분석 | ![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A) ![Shapely](https://img.shields.io/badge/Shapely-4B8BBE) ![pyproj](https://img.shields.io/badge/pyproj-555555) |
| 수요 모델링 | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) (KDE, PCA) |
| 최적화 | ![PuLP](https://img.shields.io/badge/PuLP_(CBC)-0A66C2) |
| 데이터 수집 | ![Kakao Local API](https://img.shields.io/badge/Kakao_Local_API-FFCD00?logo=kakao&logoColor=black) |
| 대시보드 | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white) |

[⬆️ 맨 위로](#top)

---

<a id="run"></a>

## ▶️ 실행 방법

> [!WARNING]
> 데이터는 저장소에 포함되어 있지 않습니다. [데이터](#data) 표의 출처에서 내려받아 `DataSet/` 폴더에 넣어 주세요.

**1. 폴더 배치** — `DataSet/`은 저장소와 같은 상위 폴더에 둡니다.

```text
작업 폴더/
├─ ChargeSolution/   ← 이 저장소
└─ DataSet/
   └─ 분석용_정리데이터/
      ├─ 2602_유동인구데이터/*.csv                         생활인구
      ├─ *아파트*.xlsx                                     공동주택 정보
      ├─ *공시지가*.xlsx                                   공시지가
      ├─ *친환경차*.xlsx                                   친환경차 등록현황
      └─ 라벨링_강남구_전기차충전소_위치_공영민영.xlsx       기존 충전소
```

**2. 라이브러리 설치**

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install pandas==3.1.1 numpy==2.5.4 geopandas==1.2.0 shapely==2.2.0 scikit-learn==1.9.1 pulp==2.9.0 pyproj==3.8.0 openpyxl==3.1.5
```

**3. 분석 실행**

```powershell
python pipeline/gangnam_ev_siting_pipeline.py
```

결과는 `outputs/`에 `data.json`(최적 입지), `heatmap.json`(수요 지도), `existing_stations.json`(기존 충전소)으로 저장됩니다.

**4. 대시보드 실행**

```powershell
python run_dashboard.py
```

> [!TIP]
> 대시보드는 지도·차트 라이브러리를 CDN에서 불러오므로 인터넷 연결이 필요합니다.

[⬆️ 맨 위로](#top)

---

<a id="folders"></a>

## 📁 폴더 구조

```text
ChargeSolution/
├─ pipeline/
│  └─ gangnam_ev_siting_pipeline.py   전체 분석 실행 (격자 → 수요 → 후보지 → MILP → 결과)
├─ collection/
│  └─ collect_gangnam_poi.py          카카오 로컬 API로 시설 POI 수집
├─ preprocessing/                     격자·공간 데이터 전처리
├─ modeling/                          KDE·PCA 수요 지수
├─ optimization/                      후보지 선별·MILP 최적화
├─ evaluation/                        Baseline 비교·성능 지표
├─ resources/                         시설 POI, 충전소 목록
├─ outputs/                           분석 결과 (JSON·JS)
├─ project_paths.py                   공통 경로 설정
└─ run_dashboard.py                   대시보드 실행
```

<details>
<summary><b>archive/, diagnostics/</b></summary>

```text
├─ archive/
│  ├─ experiments/   과거 실험 스크립트
│  └─ logs/          과거 실행 로그
└─ diagnostics/      데이터 구조 확인·최적화 디버깅 스크립트
```

</details>

[⬆️ 맨 위로](#top)

---

<a id="collaboration"></a>

## 🤝 협업 방식

| 항목 | 내용 |
| --- | --- |
| 일정 관리 | [확인 필요] |
| 역할 분담 | [확인 필요] |
| 코드·자료 공유 | [확인 필요] |
| 회의 | [확인 필요] |

[⬆️ 맨 위로](#top)

---

<a id="team"></a>

## 👥 팀

| 이름 | 역할 |
| --- | --- |
| [확인 필요] | 데이터 전처리 및 모델 적용 |
| [확인 필요] | [확인 필요] |
| [확인 필요] | [확인 필요] |
| [확인 필요] | [확인 필요] |

[⬆️ 맨 위로](#top)

---

<a id="limits"></a>

## 🚧 한계와 다음 단계

| 한계 | 내용 | 다음 단계 |
| --- | --- | --- |
| 결과 재현성 | 같은 조건으로 다시 실행하면 15곳 중 6곳만 같은 입지가 나옴. 비슷한 점수의 해가 많은데 솔버가 시간 제한에서 멈추기 때문 | 수요를 후보지에 한 번만 배정하도록 모델을 다시 세우고, 최적성을 증명한 뒤 종료 |
| 학교 제외 | 사용한 POI 데이터에 학교가 없어 학교 반경 제외가 실제로는 적용되지 않음 | 학교 등 제외 대상 POI를 추가 수집 |
| 분석 범위 | 행정경계 없이 사각형 범위로 격자를 만들어 격자의 58%가 강남구 밖이었음 | 행정경계로 격자를 잘라 3,851개로 정리 (캡스톤 이후 고도화) |
| 대시보드 지표 | 커버율·대기시간 카드는 계산 결과가 아닌 시연용 값 | 최적화 결과에서 직접 계산한 지표로 교체 |

[⬆️ 맨 위로](#top)

---

<a id="retrospective"></a>

## 💭 회고

### 잘한 점

[확인 필요]

### 아쉬운 점

[확인 필요]

### 배운 점

[확인 필요]

[⬆️ 맨 위로](#top)
