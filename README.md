# Hotel Booking Demand Analysis & Interactive Tableau Dashboard

An end-to-end Exploratory Data Analysis (EDA) and Business Intelligence project analyzing **85,365 hotel booking records (2015–2017)** across City Hotels and Resort Hotels to uncover booking patterns, cancellation drivers, market segment performance, and seasonal demand trends.

* **Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/nihal.tripathi2273/viz/HotelBookingAnalysisDashboard_17858446760200/MarketSegmentAnalysis?publish=yes)
* **Full Documentation:** [Hotel Booking Analysis Dashboard Documentation (PDF)](Hotel_Booking_Dashboard_Documentation.pdf)
* **EDA Notebook:** [Hotel_Booking_EDA.ipynb](Hotel_Booking_EDA.ipynb)
* **Tableau Workbook:** [Hotel Booking Analysis Dashboard.twbx](Hotel%20Booking%20Analysis%20Dashboard.twbx)

---

## Key Performance Indicators (2015–2017)

| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Bookings** | **85,365** | Combined cleaned reservations across City & Resort properties |
| **Cancelled Bookings** | **23,760** | ~27.8% overall cancellation volume requiring targeted retention |
| **Average Daily Rate (ADR)** | **$108.57** | Mean revenue per occupied room across all booking segments |
| **Average Lead Time** | **80.61 days** | Customers book ~2.7 months in advance on average |

---

## Dashboard Architecture & Visual Breakdown

The interactive Tableau dashboard includes dynamic filters for **Hotel Type**, **Market Segment**, and **Arrival Year (2015–2017)** across 7 core analytical views:

1. **Executive KPI Cards:** Top-level summary tracking Total Bookings (`85,365`), Cancelled Bookings (`23,760`), Average ADR (`$108.57`), and Average Lead Time (`80.61 days`).
2. **Booking by Hotel (Horizontal Bar Chart):** Compares property demand—**City Hotel (`52,105` bookings / ~61%)** significantly outperforms **Resort Hotel (`33,260` bookings / ~39%)**.
3. **Monthly Booking Trend (Line Chart):** Tracks seasonality across the calendar year—volume climbs steadily from January (`4,554`), peaks in **August (`11,257`)**, and tapers off through November (`4,836`) and December (`4,918`).
4. **Booking Distribution by Market Segment (Pie Chart):** Shows channel share—**Online Travel Agencies (Online TA)** dominate at **59.86%**, followed by **Offline TA/TO (15.97%)**, **Groups (5.53%)**, and **Corporate (4.84%)**.
5. **Cancellation by Hotel (Stacked Bar Chart):** Compares confirmed vs. cancelled stays—**City Hotel** records **`15,859` cancellations** (`36,246` non-cancelled) compared to **
