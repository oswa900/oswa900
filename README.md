<div align="center">
  <br />
  <h1>Jesús Oswaldo Muñiz Martínez</h1>
  <p>
    <strong>Junior Data Analyst</strong> &nbsp;·&nbsp; <strong>Project Manager</strong> &nbsp;·&nbsp; <strong>Manufacturing &amp; Quality Data</strong>
  </p>
  <p>Celaya, Guanajuato, México</p>
  <br />
  <a href="https://oswa900.github.io">
    <img src="https://img.shields.io/badge/Portfolio-oswa900.github.io-0071E3?style=for-the-badge" alt="Portfolio" />
  </a>
  &nbsp;
  <a href="mailto:joswaldomuniz@gmail.com">
    <img src="https://img.shields.io/badge/joswaldomuniz%40gmail.com-18181B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/English%20C1%20%7C%20Fran%C3%A7ais%20B1-18181B?style=for-the-badge" alt="Languages" />
  <br /><br />
</div>

---

### About

Computer Systems Engineering student (Management specialization) graduating in 2026 from TecNM Celaya.

- I use **SQL, Python, Excel and Power BI** to clean production data, calculate quality KPIs (**PPM, OEE, Cp/Cpk**) and present them in reports and dashboards.
- I check my numbers: in my projects, the same KPIs match in **pandas, SQL and Excel**, and every rejected row is explained.
- My **technical degree in machine tools** gives me shop-floor context for production and quality data.
- As **Product Owner**, I led a 4-person team through 3 Scrum sprints with Jira. I also coordinate the TecNM Celaya Programming Club.

---

### Featured project

#### [Automated Line Quality Report](https://github.com/oswa900/Reporte-automatico-de-calidad-de-linea) &nbsp;·&nbsp; [live results page](https://oswa900.github.io/Reporte-automatico-de-calidad-de-linea/)

Data pipeline on the **real, anonymized production data that Bosch published on Kaggle**: 1,183,747 parts, 4 lines and about 50 stations, in files that do not fit in a laptop's RAM.

- Turns more than 4,200 mostly empty columns into a **star schema** (raw → bronze → silver → gold) with Parquet and DuckDB.
- Runs end to end in **5.8 minutes on a laptop**, with **35 validation rules** and an automatic weekly report.
- Tested in CI on GitHub Actions. Power BI model, Power Query and DAX measures are ready; the dashboard is in progress.

<p><code>Python</code> <code>DuckDB</code> <code>Parquet</code> <code>PostgreSQL</code> <code>Power BI</code> <code>GitHub Actions</code></p>

---

### Quality &amp; manufacturing analytics

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/estudio-msa-gage-rr">MSA / Gage R&amp;R Study</a> &nbsp;·&nbsp; <a href="https://oswa900.github.io/estudio-msa-gage-rr/">live</a></h4>
      <p>Checks whether a gauge can be trusted before calculating Cpk: ANOVA and X̄-R methods, %GRR, ndc, bias and linearity per AIAG MSA 4th ed. Reproduces the AIAG manual examples and matches a formula-only Excel workbook in 91 of 91 values.</p>
      <p><code>Python</code> <code>SciPy</code> <code>Excel</code> <code>JavaScript</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/supplier-quality-scorecard">Supplier Quality Scorecard</a> &nbsp;·&nbsp; <a href="https://oswa900.github.io/supplier-quality-scorecard/">live</a></h4>
      <p>Incoming inspection KPIs by supplier: PPM, on-time delivery, lot acceptance, open SCARs and an A/B/C grade, with a defect Pareto. KPIs match in SQL and pandas.</p>
      <p><code>Python</code> <code>SQLite</code> <code>FastAPI</code> <code>Streamlit</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/quality-reporting-automation">Quality Reporting Automation</a></h4>
      <p>Consolidates and validates weekly Excel inspection files. Tested with 60 files and 4,335 records: all 123 planted errors detected, and reject rate and PPM match in pandas, SQL and Excel.</p>
      <p><code>Python</code> <code>pandas</code> <code>PostgreSQL</code> <code>Excel</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/quality-audit-tracker">Quality Audit Tracker</a></h4>
      <p>Tracks audit findings from registration to closure, with owners, due dates, evidence and verification by a different person. KPIs for backlog, overdue items, days to close and compliance, without hiding delays.</p>
      <p><code>Python</code> <code>pandas</code> <code>SQLite</code> <code>Excel</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/oee-plant-dashboard">OEE Plant Dashboard</a></h4>
      <p>Interactive dashboard for OEE, downtime and scrap, filtered by date, line and shift, with a downtime Pareto chart. OEE, MTBF and MTTR calculated in Python and SQL.</p>
      <p><code>Python</code> <code>SQL</code> <code>Streamlit</code> <code>Plotly</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/industrial-process-etl-spc">Industrial ETL &amp; SPC</a></h4>
      <p>Cleans noisy station logs and monitors the process: control limits, Cp and Cpk, and Welch's t-test to compare shifts.</p>
      <p><code>Python</code> <code>pandas</code> <code>SciPy</code> <code>Streamlit</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/smart-factory-digital-twin">Smart Factory Digital Twin</a></h4>
      <p>Simulator of a 4-stage assembly line to compare scenarios, find bottlenecks and estimate the annual benefit of a change.</p>
      <p><code>Python</code> <code>FastAPI</code> <code>React</code> <code>Docker</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/oswa900/predictive-maintenance-analysis">Predictive Maintenance</a></h4>
      <p>Predicts machine failures from sensor data (temperature, speed, torque, tool wear) with a Random Forest and engineered features.</p>
      <p><code>Python</code> <code>scikit-learn</code> <code>Streamlit</code></p>
    </td>
  </tr>
</table>

### Other data projects

- **[Device Malfunction Analytics](https://github.com/oswa900/device-malfunction-analytics)**: resumable pipeline for millions of openFDA device reports, analyzed with DuckDB and shown in a React dashboard (demo with 1,000,000 synthetic reports). `Python` `DuckDB` `React`
- **[Liga MX Predictor](https://github.com/oswa900/liga-mx-predictor)**: 5,480 matches cross-checked across sources, 8 models plus an ensemble, and a chronological test that reports honestly when the market beats the model. `Java` `Machine learning`
- **[Víspera](https://github.com/oswa900/premier-league-predictor)**: Premier League forecasts locked the day before each match, evaluated once on a pre-registered protocol. `Python`

### Public data &amp; tools

- **[Alerta de Agua MX](https://github.com/oswa900/alerta-agua-mx)** ([live](https://oswa900.github.io/alerta-agua-mx/)): drought monitor for Mexico's 2,478 municipalities since 2003, with 1- and 3-month forecasts, updated daily from SMN-CONAGUA and INEGI open data. `Python` `GitHub Actions`
- **[Gas price monitor](https://github.com/oswa900/monitor-precios-gasolina-mx)** ([live](https://oswa900.github.io/monitor-precios-gasolina-mx/)): daily prices at ~14,000 stations from CRE open data, flagging who sells above the agreed price. `Python` `GitHub Actions`
- **[QR permanente](https://github.com/oswa900/qr-permanente)** ([live](https://oswa900.github.io/qr-permanente/)): QR codes that never expire, with a dependency-free encoder that matches the reference implementation module by module. `JavaScript`

### Product &amp; team projects

- **[MoneyMind](https://github.com/oswa900/MoneyMind)** ([demo](https://money-mind-repo.vercel.app)): personal finance app that classifies expenses with AI. **Product Owner &amp; Developer** for a 4-person team over 3 Scrum sprints; tests documented for 8 user stories. `React` `Node.js` `MySQL` `Jira`
- **HackOnLinces**: backend for the club's hackathon registration, based on a challenge set with the Municipal Government of Celaya. `C#` `ASP.NET Core`
- **Semana Lince**: redesigned the remote database of the conference platform, migrated records and added attendance tracking. `PHP` `MySQL`
- **[OnLinces Connect](https://github.com/oswa900/onlincesconnect)**: tutoring platform to offer and find help by subject, with reviews and Google Meet sessions. `PHP` `MySQL`

---

### Tech stack

**Data &amp; BI**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)

**Web &amp; languages**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)

**Tools &amp; practices**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)

Scrum · user stories · KPIs · OEE · PPM · SPC · Cp/Cpk · Pareto · hypothesis testing · scenario analysis

---

### Leadership &amp; education

| Role / Degree | Organization | Period |
|---|---|---|
| **Coordinator &amp; Developer** | Programming Club — TecNM Celaya | 2023 – Present |
| **Coordinator** | ISC Student Association — TecNM Celaya | 2023 – 2024 |
| **B.Eng. Computer Systems Engineering** (Management specialization) | TecNM Celaya | 2022 – 2026 |
| **Technical Degree in Machine Tools** | CETIS No. 115 Mexicano-Japonés | 2018 – 2021 |
