# Manufacturing Energy Demand Forecasting

**Technical Specifications**

**Contracting Authority:** LMS - Laboratory for Manufacturing Systems and Automation
**Version:** 1.0
**Last updated:** February 2026

---

## 1. Business Context & Definitions

This tender concerns the development and operation of an AI-driven energy demand forecasting system for manufacturing facilities. The system shall predict electrical energy consumption at various time horizons (hourly, daily, weekly) based on production schedules, historical consumption patterns, weather conditions and operational variables. Manufacturing facility managers, energy managers and production planners will use the service outputs to optimise energy procurement, avoid peak demand charges, integrate renewable energy sources, participate in demand response programmes and improve production scheduling around favourable energy pricing.

### Key Terms

- **Energy Demand Forecasting:** Prediction of future electrical energy consumption at specified time intervals, enabling proactive energy management and cost optimisation.
- **Peak Demand:** Maximum instantaneous power consumption during a billing period, typically measured in kW. Peak demand charges often represent 30-50% of total electricity costs.
- **Demand Response:** Programmes that incentivise consumers to adjust electricity consumption during peak periods in response to price signals or grid reliability needs.
- **Load Profile:** Time-series pattern of energy consumption showing how power demand varies throughout the day, week or year.
- **Time-of-Use Pricing:** Electricity pricing structure where energy costs vary by time of day, day of week or season.

### 1.1 Contracting Authority Context

The contracting authority operates manufacturing facilities where industrial electricity costs comprise both energy charges (based on total consumption in kWh) and demand charges (based on peak power consumption in kW). For many manufacturers, demand charges represent 30-50% of total electricity costs, creating strong financial incentives to predict and manage peak loads. Traditional approaches to energy management rely on historical averages and manual judgment, providing limited capability to anticipate consumption patterns or respond proactively to changing conditions. The contracted service shall address these challenges by providing accurate predictions of facility energy consumption at multiple time horizons, enabling manufacturers to identify upcoming peak demand events, schedule energy-intensive operations during low-cost periods, coordinate production with on-site renewable generation and participate effectively in demand response programmes.

---

## 2. Objectives & Problem Statement

The contractor shall develop and deliver a production-ready energy demand forecasting service that predicts manufacturing facility electrical consumption at hourly, daily and weekly time horizons with sufficient accuracy to support operational and financial decision-making. The service shall expose a simple, authenticated API and remain available and responsive throughout operational hours. The service shall enable facility managers to receive forecasts of energy consumption profiles, obtain advance warning of potential peak demand events, evaluate what-if scenarios showing the impact of production schedule changes on energy costs and optimise energy procurement strategies based on predicted future needs.

---

## 3. Data Description

The contracting authority shall provide the following data to the contractor:

### Energy Consumption Data
*(Provided by Contracting Authority, Indicatively here)*

| Variable | Variable name | Type | Measurement unit | Description | Allowed values / Examples |
|---|---|---|---|---|---|
| Timestamp | `timestamp` | Timestamp | YYYY-MM-DD HH:MM | Measurement interval | 2026-02-11 14:00 |
| Facility ID | `facility_id` | String | - | Manufacturing facility identifier | FAC-01 |
| Energy Consumption | `energy_kwh` | Float | kWh | Interval energy consumption | 250.0, 500.0, 750.0 |
| Peak Demand | `peak_kw` | Float | kW | Maximum instantaneous power | 300.0, 500.0, 800.0 |
| Power Factor | `power_factor` | Float | - | Ratio of real to apparent power | 0.85, 0.90, 0.95 |
| Cost | `cost_eur` | Float | € | Energy cost for interval | 25.0, 50.0, 75.0 |

### Production Schedule Data
*(Provided by Contracting Authority, Indicatively here)*

| Variable | Variable name | Type | Measurement unit | Description | Allowed values / Examples |
|---|---|---|---|---|---|
| Date | `date` | Date | YYYY-MM-DD | Production date | 2026-02-15 |
| Shift | `shift` | String | - | Work shift identifier | Morning, Afternoon, Night |
| Production Volume | `volume` | Integer | units | Planned production quantity | 500, 1000, 1500 |
| Machine Utilisation | `utilization_pct` | Float | % | Planned equipment usage | 70.0, 85.0, 95.0 |
| Expected Energy | `expected_kwh` | Float | kWh | Forecasted energy consumption | 2000, 3000, 4000 |
| Weather Temperature | `temp_c` | Float | °C | Forecasted ambient temperature | 10.0, 15.0, 20.0 |

---

## 4. Analytics, Scope & Update Frequency

### Temporal Scope

The service shall generate energy consumption forecasts covering multiple time horizons to support different decision-making needs: short-term forecasts (1-24 hours ahead) for operational load management and peak demand avoidance; medium-term forecasts (1-7 days ahead) for daily production scheduling and demand response participation; and long-term forecasts (1-4 weeks ahead) for energy procurement planning and budget management. Forecasts shall be aligned to facility-specific time grids (typically hourly intervals) and shall account for shift schedules, production calendars and seasonal patterns.

### Update Frequency

Short-term forecasts shall be updated multiple times daily (minimum 4 times per day) to reflect latest production schedule changes and weather updates. Medium-term forecasts shall be generated daily, incorporating updated production plans and weather forecasts. Long-term forecasts shall be generated weekly or on-demand for planning purposes. The service shall support on-demand forecast generation via API requests to enable what-if scenario analysis for production planning decisions.

### Output Format

For each request, the service shall return a structured response including:

- **Issue time & forecast horizon:** Timestamp (UTC) when forecast is generated, plus start and end times of the forecasted period with temporal resolution specified.
- **Time-series energy forecasts:** Hourly (or interval-specific) predictions of energy consumption (kWh) and peak demand (kW) throughout the forecast horizon.
- **Peak demand warnings:** Identification of time periods where peak demand is predicted to exceed cost-optimisation thresholds or historical baselines, with magnitude estimates.
- **Cost impact estimates:** Predicted energy costs based on applicable tariff structures (time-of-use rates, demand charges), with cost savings opportunities identified.

### Technical Specifications (Suggested)

- **Backend APIs:** Python with FastAPI
- **Forecasting Models:** Python with Prophet, statsmodels, scikit-learn, LSTM networks, Transformer models
- **Data Storage:** TimescaleDB or InfluxDB for time-series data
- **Database:** PostgreSQL for metadata and configuration

---

## 5. Evaluation Protocols & Metrics

### 5.1 Data Usage & Operational Protocol

- The service shall generate forecasts using only information available at forecast generation time, including historical consumption data, confirmed production schedules and weather forecasts.
- Forecasts shall not use future actual consumption data in prediction models, respecting strict causality for operational validity.
- The service shall incorporate production schedule updates as they become available and shall clearly communicate forecast assumptions to users.
- Model outputs shall include prediction intervals (e.g. 80%, 95% confidence bands) to quantify forecast uncertainty and support risk-aware decision-making.
- All forecasts shall be reproducible from logged input data, model versions and configuration parameters for audit and continuous model improvement.

### 5.2 Data Gaps and Exceptions

- Periods with missing or incomplete historical consumption data shall be flagged and excluded from forecast accuracy assessment.
- If production schedule information is unavailable, the service shall generate forecasts using historical production patterns and shall clearly communicate increased uncertainty.
- Missing weather forecast data shall be handled through climatological averages with documented impact on forecast confidence, or the service shall alert users when critical data is unavailable.

### 5.3 Service Evaluation Metrics & KPIs

The delivered service shall be evaluated using the following quantitative metrics:

- **Forecast Accuracy (MAPE):** Short-term forecasts (1-24 hours) shall achieve Mean Absolute Percentage Error (MAPE) below 8%, medium-term forecasts (1-7 days) below 12%, measured against actual consumption data.
- **Peak Demand Prediction:** Peak demand forecasts shall achieve accuracy within ±8% of actual observed peaks for at least 70% of prediction instances.
- **Cost Savings Enablement:** Facilities using forecast-based scheduling shall demonstrate 10-20% reduction in energy costs compared to baseline scheduling practices, measured over quarterly periods.
- **Forecast Reliability:** The service shall maintain 95% uptime during operational hours and shall successfully return forecasts for at least 98% of valid requests.
- **Response Time:** Forecast generation shall complete within 30 seconds for short-term forecasts and within 2 minutes for medium-term forecasts, enabling timely operational decision-making.

---

## 6. Deliverables & Submissions

### 6.1 Required Reports

The contractor shall deliver three (3) reports during the service lifecycle:

- **Pre-Service Deliverable – Service Design & Setup Report:** Submitted prior to service start, describing the proposed approach, methodology, system architecture, security measures and integration plan.
- **Intermediate Deliverable – Interim Performance & Operations Report:** Submitted at an agreed midpoint, summarising service operation to date, data coverage, preliminary results and performance against defined metrics.
- **Final Deliverable – Final Evaluation & Recommendations Report:** Submitted at end of service period, presenting final performance results, insights, identified improvements and recommendations.

### 6.2 Technical Specifications & Documentation

The contractor shall provide:

- **Service Interface Documentation:** Full documentation of APIs, data formats, authentication and access controls.
- **Configuration & Versioning Documentation:** Documentation of configuration parameters, model versioning and operational procedures.
