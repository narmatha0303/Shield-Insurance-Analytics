# Shield Insurance | Leadership Analytics

![Shield Insurance portfolio project](Shield-Insurance-Banner.png)

A Power BI leadership dashboard developed during the Codebasics Virtual Internship at AtliQ Technologies. It analyzes premium revenue, customer acquisition, sales-channel performance and insurance policy preferences from November 2022 to April 2023.

## Project resources

- [Interactive Power BI dashboard (public)](https://app.powerbi.com/view?r=eyJrIjoiN2Y4YWZhNmEtNTgxMy00MjkwLThlNzktNzhiYjU2YTcyM2Y2IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)
- [Stakeholder presentation](Stakeholder-Presentation.pptx)
- [DAX metrics workbook](DAX-Metrics.xlsx)
- [Dashboard user guide](Dashboard-User-Guide.pptx)
- [Codebasics portfolio](https://codebasics.io/portfolio/Narmatha-Annadurai)
- [Stakeholder presentation recording (Google Drive)](https://drive.google.com/file/d/1LvlPx_UEAGg-axOmn2HDJAMdAUh5b_VU/view?usp=sharing)

## Business objectives

- Monitor premium revenue, customers, daily performance and previous-month variance.
- Identify seasonal changes, city-level revenue concentration and policy purchase patterns.
- Compare digital and offline sales channels by revenue and customer contribution.
- Understand customer trends and settlement estimates across age bands.

## Approach and methodology

Prepared the course data in Power Query, established relationships between sales and the date, customer, policy and sales-mode dimensions, and developed DAX measures for filter-aware KPIs, monthly comparisons, channel shares and expected settlement. Revenue is premium revenue in INR. Customer counts use distinct buyers. Daily averages use days with sales. Expected settlements are estimates based on policy coverage and age-specific settlement rates, annualized over the selected period.

## Key findings

| Metric | Result |
|---|---:|
| Total premium revenue | ₹989.25M |
| Total customers | 26,841 |
| Average daily revenue | ₹5.47M |
| Average daily customers | 148.29 |
| Highest month | March 2023 — ₹263.84M and 7,081 customers |
| Offline revenue share | 71.13% |
| Digital revenue share | 28.87% |
| Largest age group | 31–40 — 9,872 customers |

Delhi NCR and Mumbai contributed around 64.80% of total revenue. Offline agents alone generated ₹550.76M and served 14,873 customers. April revenue declined approximately 41.73% from March.

## Dashboard walkthrough

### Overview
![Overview page](Report-2.png)
Headline KPIs, selectable trends, city performance and customer distribution.

### Sales mode
![Sales mode analysis](Report-3.png)
Channel revenue and customer shares, monthly trends and city performance.

### Age group
![Age group analysis](Report-4.png)
Customer trends, sales-mode distribution, expected settlement and policy preferences.

### Home
![Home page](Report-1.png)
Navigation, data period and support.

## Business recommendations

Maintain the offline-agent channel while improving digital acquisition. Investigate March's performance drivers and April's decline. Prioritize high-contribution cities and tailor policy messaging to age-group preferences. Use expected settlement estimates to inform planning alongside actual claims data.

## Data confidentiality

The original internship dataset and Power BI model are private. This repository contains project documentation, aggregate dashboard screenshots and the stakeholder presentation.

## Author

Narmatha Annadurai · [LinkedIn](https://www.linkedin.com/in/narmatha-annadurai/)

