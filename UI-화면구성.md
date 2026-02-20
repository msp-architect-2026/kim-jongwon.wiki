# UI - 화면구성

## 목적
사용자가 전략 파라미터를 입력하고, 백테스트 실행 결과를 시각적으로 분석할 수 있도록 설계되었습니다.

---

## 🖥️ Dashboard

![Dashboard Hero](images/01_dashboard_hero.png)

- 전략 선택
- 파라미터 입력
- 실행 요청 (POST /run_backtest)
- run_id 발급

---

## 📊 분석 결과 (5 Tabs)

### 1️⃣ KPI
![Stats KPI](images/02_ui_stats_kpi.png)

- Total Return
- Sharpe Ratio
- Max Drawdown

---

### 2️⃣ Equity Curve
![Equity Curve](images/03_ui_equity_curve.png)

시간에 따른 자산 가치 변화

---

### 3️⃣ Drawdown Curve
![Drawdown Curve](images/04_ui_drawdown_curve.png)

전고점 대비 하락률 시각화

---

### 4️⃣ Portfolio Analysis
![Portfolio Analysis](images/05_ui_portfolio_analysis.png)
![Cumulative Return](images/06_ui_cumulative_return.png)

---

### 5️⃣ Trades
![Trades Table](images/07_ui_trades_table.png)

---

## UX 설계 원칙

- 서버 렌더링 차트 (Matplotlib Agg → Base64)
- Disk write 없음 (완전 Stateless)
- 입력 검증 실패 → 400 user_error
- 시스템 오류 → 500 system_error