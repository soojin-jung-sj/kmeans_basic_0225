# 📊 Customer Segmentation Project
> **K-Means 클러스터링을 활용한 소득 및 소비 행태 기반 고객 세분화 분석**

이 프로젝트는 고객의 연간 소득과 소비 지수를 분석하여 데이터를 기반으로 한 **마케팅 페르소나를 정의**하고, 각 그룹에 최적화된 **타겟팅 전략(Targeting Strategy)**을 수립하는 것을 목표로 합니다.

---

## 🎯 Project Overview
비즈니스 환경에서 모든 고객에게 동일한 마케팅을 집행하는 것은 비효율적입니다. 본 분석을 통해 고객을 유사한 행동 패턴을 가진 그룹으로 분류하고, 마케팅 자원을 집중할 **핵심 타겟(High-Value Target)**을 식별합니다.

- **데이터셋**: 고객별 인구통계학적 정보, 연간 소득, 소비 점수
- **핵심 지표**: Annual Income(k$), Spending Score(1-100)
- **주요 기법**: K-Means Clustering, Silhouette Analysis

---

## 🛠 Tech Stack
- **Data Analysis**: `Pandas`, `NumPy`
- **Machine Learning**: `Scikit-learn` (K-Means)
- **Visualization**: `Matplotlib`, `Seaborn`

---

## 📈 Analysis Workflow

### 1. 최적의 군집 수(k) 결정
실루엣 분석(Silhouette Analysis)을 통해 데이터의 응집도와 분리도를 평가한 결과, **k=5**일 때 가장 높은 실루엣 계수(**0.5539**)를 기록하여 최적의 군집 수로 선정하였습니다.



### 2. K-Means 클러스터링 수행
5개의 그룹으로 분류된 고객 데이터는 소득과 소비 수준에 따라 뚜렷한 특징을 보입니다.

---

## 💡 Marketing Insights & Action Plan

분석 결과 도출된 5개의 고객 그룹별 맞춤형 마케팅 전략입니다.

| 그룹명 | 특성 (Income / Spend) | 마케팅 인사이트 및 전략 |
| :--- | :---: | :--- |
| **👑 VIP Star** | **High / High** | **핵심 타겟**: 가장 가치 있는 그룹. 전담 매니저 배치, 프라이빗 이벤트 초대, 로열티 프로그램 강화로 이탈 방지. |
| **🛍️ Potential Loyal** | **Low / High** | **트렌드 세터**: 소득 대비 소비가 적극적임. SNS 바이럴 마케팅, 한정판 굿즈, '가심비' 공략 상품 제안. |
| **💰 Careful Spender** | **High / Low** | **구매 전환 대상**: 구매력은 높으나 신중함. 타겟팅 할인 쿠폰, 제품의 품질 및 성능 강조 콘텐츠 전달. |
| **📉 Budget Conscious** | **Low / Low** | **가성비 타겟**: 가격 민감도가 매우 높음. 저가형 실속 세트 구성, '최저가 보장' 마케팅 수행. |
| **⚖️ Average Joe** | **Mid / Mid** | **안정적 고객군**: 대중적인 마케팅 전략 유지. 구독 서비스 제안 및 연관 상품 추천(Cross-selling). |

---

## 🚀 Conclusion
본 프로젝트를 통해 단순 감이 아닌 **데이터 기반의 의사결정(Data-Driven Decision Making)** 근거를 마련했습니다. 세분화된 고객 그룹별로 마케팅 예산을 차등 배정함으로써 **ROAS(광고비 대비 매출액)**를 극대화할 수 있을 것으로 기대합니다.

---

## 📂 Repository Structure
- `kmeans_income_spending.ipynb`: 전체 분석 및 시각화 코드
- `income_spending.csv`: 분석에 사용된 원본 데이터셋
- `README.md`: 프로젝트 요약 및 비즈니스 전략 보고서
