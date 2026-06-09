# Hi, I'm Jeenu Choi 👋
**Quantitative Researcher & Financial Engineer based in Seoul, Korea.**

저는 거시경제(Macro) 지표와 금융 시장 데이터의 구조적 붕괴(Structural Break)를 정량적으로 분석하고, 이를 바탕으로 한 시스템 트레이딩 및 자산배분 모델을 연구합니다. 수리적 엄밀성(No-Arbitrage)과 통계적 무결성을 중요하게 생각하며, 논문 수준의 연구를 파이썬 기반의 프러덕션 레벨 코드로 구현하는 것을 즐깁니다.

---

### 🔬 What I Do
- **Macro-Finance Integration:** VECM, ATSM(상태공간모형) 등을 활용한 거시경제 지표와 이자율 곡선의 상호작용 분석
- **Time-Series Forecasting:** SARIMA-VAR 하이브리드, 딥러닝 앙상블을 통한 자산 방향성 예측
- **Systematic Trading:** QuantLib 기반의 채권 가격 셋팅, 매크로 국면(Regime)에 따른 자동화된 자산배분 파이프라인 구축
- **Risk Management:** CVaR(조건부 가치위험), DCC-GARCH 기반의 시장 크래시 모니터링 및 마진콜 시뮬레이션

---

### 🎓 Education
| Period | Institution | Major |
| :--- | :--- | :--- |
| **Expected 2027.02** | **Kyunghee University** | Industrial Engineering (B.S.) |

---

### 🚀 Highlights & Projects

#### **[FICC-Quantitative-Trading-System]**
- **QuantLib & Python 기반의 프러덕션 레벨 채권/외환/상품 트레이딩 프레임워크**
- 3년/10년 국채선물 Z-Score 스프레드 트레이딩 및 **DV01 헷징 로직** 구현
- `MarginEngine`을 통한 실제 선물 계좌의 마진콜 및 강제청산(Forced Liquidation) 시뮬레이션 구현
- FRED API 자동 수집 및 NFCI/신용스프레드 기반의 **매크로 국면(Regime) 전환 자산배분기** 개발
- *Tech Stack: Python, QuantLib, Click, yfinance*

#### **[ATSM-Yield-Curve-Modeling]**
- **무차익 제약 하의 미국 국채 수익률 곡선 및 거시경제 변수 결합 연구 (Working Paper)**
- Gaussian 3-Factor 모델을 상태공간모형(Kalman Filter) 및 MLE로 추정
- Johansen 공적분 검정 및 **VECM(벡터오차수정모형)** 도입으로 가짜 회귀(Spurious Regression) 문제 해결
- 뉴욕 연은 ACM 모델과 **0.9757의 높은 상관관계** 달성 및 2020년 이후 기간 프리미엄의 구조적 전환 입증

#### **[Global-Sector-ETF-Allocation]**
- **11개 미국 섹터 ETF 수익률 예측 및 14개 ML/TS 모델 벤치마킹 프레임워크 (Submitted to Computational Economics)**
- 딥러닝(LSTM, Transformer)과 전통적 시계열 모형 간의 Error diversity 분석
- **SARIMA-VAR 하이브리드 조합 모형**을 직접 설계하여 Sharpe Ratio > 1.4 달성
- LPPL 모델 기반의 꼬리 위험(Tail Risk) 제어 로직 적용

---

### 📝 Research & Publications
* **"Assessing Prediction-Based Trading Strategies in Sector ETF Markets"** (2025)
  * *First Author (with Prof. Insu Choi)* — Submitted to Computational Economics (Under Review)
* **"Affine Term Structure Modeling of U.S. Treasury Yields with Macro-Finance Integration"** (2026)
  * *First Author (with Prof. Insu Choi)* — Working Paper (Target: IRFA)
* **"Structural Break Analysis of Bonds, Commodities, and Bitcoin"** (2026 - Present)
  * Vasicek 모델과 DCC-GARCH를 활용한 자산 간 동조화 붕괴 현상 연구

---

### 🏆 Awards & Experience
| Date | Organization / Competition | Description |
| :--- | :--- | :--- |
| **2024.08** | **HD Analysis (Corporate Analysis)** | **Alumni** - 기업 분석 및 섹터 분석 |
| **2026.02** | **FIND-A (Financial Data Analysis Club)** | **President** - 퀀트 리서치 및 시스템 트레이딩 세션 |
| **2025.02** | **DB Insurance & Finance Contest** | **Final Round** (Securities/Asset Management) - PSM 및 DID를 활용한 특례 상장 기업 성과 분석 |

---

### 🛠️ Tech Stack
* **Core:** Python, R, SQL
* **Quant & Finance:** QuantLib, statsmodels, PMdarima, PyPortfolioOpt
* **Data & ML:** Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, PyTorch
* **Modeling:** Time-Series (ARIMA, VAR, VECM), Bayesian Estimation, State-Space Models (Kalman Filter), Structural Break Tests
