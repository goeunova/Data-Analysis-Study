# 📊 Data Analysis Study

SQL부터 Python, 통계 분석, 공간 분석까지 데이터 분석을 공부하며 정리한 학습 기록입니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white)

## 📚 학습 내용

| 과정 | 다룬 내용 |
|---|---|
| [01. SQL](01_SQL) | 데이터 조회, 함수, 그룹 집계, 윈도우 함수, JOIN, 서브쿼리, 트랜잭션, ERD 설계 |
| [02. Python](02_Python) | 기초 문법, 자료구조, 객체지향, DB 연동, OpenAPI 및 웹 데이터 수집 |
| [03. 통계 분석](03_Statistic%20Basic) | 전처리, 시각화, 가설검정, EDA, 선형·로지스틱 회귀, 시계열 분석 |
| [05. QGIS](05_QGIS%20%ED%99%9C%EC%9A%A9) | 단계 구분도, 좌표계, 공간 연산, 네트워크 분석, 지오코딩 |

## 🔍 주요 분석 실습

| 주제 | 분석 방법 | 결과 |
|---|---|---|
| [다이아몬드 가격 예측](03_Statistic%20Basic/%5BLAB-09%5D%20%EC%84%A0%ED%98%95%ED%9A%8C%EA%B7%80/07_%5BPBT%5D%20%EC%84%A0%ED%98%95%ED%9A%8C%EA%B7%80%20%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8.ipynb) | 다중선형회귀 | 로그 변환, 이상치 대체, 변수 선택으로 RMSE 1,131.5 → 796.9 |
| [보스턴 주택 가격 분석](03_Statistic%20Basic/%5BLAB-09%5D%20%EC%84%A0%ED%98%95%ED%9A%8C%EA%B7%80/06_%5BPBT%5D%20%ED%9A%8C%EA%B7%80%EB%AA%A8%ED%98%95%20%ED%8F%89%EA%B0%80%EC%99%80%20%EC%A7%84%EB%8B%A8.ipynb) | 다중선형회귀 | 전처리 단계별 5개 모형 비교, RMSE 4.68 → 4.34 |
| [사과 품질 분류](03_Statistic%20Basic/%5BLAB-10%5D%20%EB%A1%9C%EC%A7%80%EC%8A%A4%ED%8B%B1%20%ED%9A%8C%EA%B7%80/06_%5BPBT%5D%20Apple%20Quality.ipynb) | 로지스틱 회귀 | 가정 위배를 제곱항으로 보완, 정확도 0.749 → 0.792, AUC 0.868 |
| [항공 승객 수 시계열 분석](03_Statistic%20Basic/%5BLAB-11%5D%20%EC%8B%9C%EA%B3%84%EC%97%B4%20%EB%B6%84%EC%84%9D/06_ARIMA%20%EC%A7%84%EB%8B%A8%20%EB%B0%8F%20%ED%8F%89%EA%B0%80.ipynb) | SARIMA | MAPE 2.9% (계절 나이브 기준선 11.3%) |
| [가계대출과 아파트 가격의 관계](03_Statistic%20Basic/%5BLAB-11%5D%20%EC%8B%9C%EA%B3%84%EC%97%B4%20%EB%B6%84%EC%84%9D/07_%EA%B7%B8%EB%9E%9C%EC%A0%80%20%EC%9D%B8%EA%B3%BC%EC%84%B1%20%EA%B2%80%EC%A0%95.ipynb) | 그랜저 인과성 검정 | 4분기 시차에서 가계대출의 예측력 확인 (p = 0.013, 관측치 29개) |

> 성능 지표는 학습에 사용한 데이터로 계산한 값입니다. 새로운 데이터에서는 성능이 더 낮을 수 있습니다.

## 🗺️ 공간 분석 결과

<table>
<tr>
<td align="center" width="50%"><img src="assets/map_bike_station.png" alt="서울시 구별 따릉이 정류소 분포"><br>서울시 구별 따릉이 정류소 분포</td>
<td align="center" width="50%"><img src="assets/map_emergency_room.png" alt="서울시 구별 응급실 분포"><br>서울시 구별 응급실 분포</td>
</tr>
<tr>
<td align="center" width="50%"><img src="assets/map_delivery_area.png" alt="매장 기준 5분 내 배달 가능 구역"><br>매장 기준 5분 내 배달 가능 구역</td>
<td align="center" width="50%"><img src="assets/map_delivery_route.png" alt="배달 최적 경로"><br>배달 최적 경로</td>
</tr>
</table>

## 🗂️ 전체 목차

<details>
<summary><b>01. SQL</b></summary>

| LAB | 주제 |
|---|---|
| LAB-01 | [DB 시작하기](01_SQL/%5BLAB-01%5D%20DB%20%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0) |
| LAB-02 | [데이터 조회하기](01_SQL/%5BLAB-02%5D%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) |
| LAB-03 | [SQL 함수](01_SQL/%5BLAB-03%5D%20SQL%20%ED%95%A8%EC%88%98) |
| LAB-04 | [그룹조회](01_SQL/%5BLAB-04%5D%20%EA%B7%B8%EB%A3%B9%EC%A1%B0%ED%9A%8C) |
| LAB-05 | [데이터 입력, 수정, 삭제](01_SQL/%5BLAB-05%5D%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%9E%85%EB%A0%A5%2C%20%EC%88%98%EC%A0%95%2C%20%EC%82%AD%EC%A0%9C) |
| LAB-06 | [고급 데이터 조회](01_SQL/%5BLAB-06%5D%20%EA%B3%A0%EA%B8%89%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%A1%B0%ED%9A%8C) |
| LAB-07 | [DB 구축, 관리](01_SQL/%5BLAB-07%5D%20DB%20%EA%B5%AC%EC%B6%95%2C%20%EA%B4%80%EB%A6%AC) |

</details>

<details>
<summary><b>02. Python</b></summary>

| LAB | 주제 |
|---|---|
| LAB-02 | [변수와 함수](02_Python/%5BLAB-02%5D%20%EB%B3%80%EC%88%98%EC%99%80%20%ED%95%A8%EC%88%98) |
| LAB-03 | [프로그램 흐름제어](02_Python/%5BLAB-03%5D%20%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%20%ED%9D%90%EB%A6%84%EC%A0%9C%EC%96%B4) |
| LAB-04 | [리스트](02_Python/%5BLAB-04%5D%20%EB%A6%AC%EC%8A%A4%ED%8A%B8) |
| LAB-05 | [문자열](02_Python/%5BLAB-05%5D%20%EB%AC%B8%EC%9E%90%EC%97%B4) |
| LAB-06 | [딕셔너리](02_Python/%5BLAB-06%5D%20%EB%94%95%EC%85%94%EB%84%88%EB%A6%AC) |
| LAB-07 | [예외처리](02_Python/%5BLAB-07%5D%20%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC) |
| LAB-08 | [파일 입출력](02_Python/%5BLAB-08%5D%20%ED%8C%8C%EC%9D%BC%20%EC%9E%85%EC%B6%9C%EB%A0%A5) |
| LAB-09 | [객체지향의 이해](02_Python/%5BLAB-09%5D%20%EA%B0%9D%EC%B2%B4%EC%A7%80%ED%96%A5%EC%9D%98%20%EC%9D%B4%ED%95%B4) |
| LAB-10 | [파이썬 라이브러리](02_Python/%5BLAB-10%5D%20%ED%8C%8C%EC%9D%B4%EC%8D%AC%20%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC) |
| LAB-11 | [데이터베이스 프로그래밍](02_Python/%5BLAB-11%5D%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%20%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D) |
| LAB-12 | [OpenAPI 데이터 수집](02_Python/%5BLAB-12%5D%20OpenAPI%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91) |
| LAB-13 | [웹 데이터 수집하기](02_Python/%5BLAB-13%5D%20%EC%9B%B9%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91%ED%95%98%EA%B8%B0) |

</details>

<details>
<summary><b>03. 통계 분석</b></summary>

| LAB | 주제 |
|---|---|
| LAB-02 | [NumPy](03_Statistic%20Basic/%5BLAB-02%5D%20NumPy) |
| LAB-03 | [Pandas](03_Statistic%20Basic/%5BLAB-03%5D%20Pandas) |
| LAB-04 | [데이터 다루기](03_Statistic%20Basic/%5BLAB-04%5D%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EB%8B%A4%EB%A3%A8%EA%B8%B0) |
| LAB-05 | [데이터 품질 점검](03_Statistic%20Basic/%5BLAB-05%5D%20%5BPBT%5D%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%ED%92%88%EC%A7%88%20%EC%A0%90%EA%B2%80) |
| LAB-06 | [데이터 시각화](03_Statistic%20Basic/%5BLAB-06%5D%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94) |
| LAB-07 | [추론통계](03_Statistic%20Basic/%5BLAB-07%5D%20%EC%B6%94%EB%A1%A0%ED%86%B5%EA%B3%84) |
| LAB-08 | [탐색적 데이터 분석](03_Statistic%20Basic/%5BLAB-08%5D%20%5BPBT%5D%20%ED%83%90%EC%83%89%EC%A0%81%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EB%B6%84%EC%84%9D) |
| LAB-09 | [선형회귀](03_Statistic%20Basic/%5BLAB-09%5D%20%EC%84%A0%ED%98%95%ED%9A%8C%EA%B7%80) |
| LAB-10 | [로지스틱 회귀](03_Statistic%20Basic/%5BLAB-10%5D%20%EB%A1%9C%EC%A7%80%EC%8A%A4%ED%8B%B1%20%ED%9A%8C%EA%B7%80) |
| LAB-11 | [시계열 분석](03_Statistic%20Basic/%5BLAB-11%5D%20%EC%8B%9C%EA%B3%84%EC%97%B4%20%EB%B6%84%EC%84%9D) |

</details>

<details>
<summary><b>05. QGIS</b></summary>

| LAB | 주제 |
|---|---|
| LAB-01 | [GIS 분석 시작하기](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-01%5D%20GIS%20%EB%B6%84%EC%84%9D%20%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0) |
| LAB-02 | [공간정보 데이터의 이해](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-02%5D%20%EA%B3%B5%EA%B0%84%EC%A0%95%EB%B3%B4%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%20%EC%9D%B4%ED%95%B4) |
| LAB-03 | [속성 데이터의 이해](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-03%5D%20%EC%86%8D%EC%84%B1%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%20%EC%9D%B4%ED%95%B4) |
| LAB-04 | [좌표계의 이해](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-04%5D%20%EC%A2%8C%ED%91%9C%EA%B3%84%EC%9D%98%20%EC%9D%B4%ED%95%B4) |
| LAB-05 | [Geo Processing (1)](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-05%5D%20Geo%20Processing%20%281%29) |
| LAB-06 | [Geo Processing (2)](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-06%5D%20Geo%20Processing%20%282%29) |
| LAB-07 | [Geo Processing (3)](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-07%5D%20Geo%20Processing%20%283%29) |
| LAB-08 | [네트워크분석 (1)](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-08%5D%20%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%EB%B6%84%EC%84%9D%20%281%29) |
| LAB-09 | [네트워크분석 (2)](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-09%5D%20%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%EB%B6%84%EC%84%9D%20%282%29) |
| LAB-10 | [GeoCoding](05_QGIS%20%ED%99%9C%EC%9A%A9/%5BLAB-10%5D%20GeoCoding) |

</details>

## 📝 참고 사항

- 노트북에 실행 결과가 저장되어 있어 GitHub에서 바로 볼 수 있습니다.
- 일부 노트북은 저장소에 포함하지 않은 개인 모듈(`helpers`)을 사용하므로 그대로 실행되지 않을 수 있습니다.
- QGIS 프로젝트의 원본 공간 데이터(`.shp` 등)는 저장소에 포함하지 않았습니다.
