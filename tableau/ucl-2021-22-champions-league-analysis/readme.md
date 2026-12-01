# Deep Dive into the Champions League UCL 2021–22 Analysis

An exploratory analysis of team and player performance in the 2021–22 UEFA Champions League, combining statistical tables, a Python/Jupyter data-preparation workflow, and an interactive Tableau Public dashboard.

## Interactive dashboard

[Open the UCL 2021–22 dashboard on Tableau Public](https://public.tableau.com/app/profile/wessam3726/viz/DSProjekt27-04-2025new/Dashboard)

The dashboard overview reports **750 players**, **125 matches**, **32 teams**, **15 European countries**, and **370 goals**. It presents team comparisons, player rankings, position-based statistics, and interactive details through filters and tooltips.

## Questions explored

- Which team had the strongest attacking output?
- Who were the leading goal scorers?
- How do player positions relate to goals, assists, attempts, and ball recoveries?
- Which players had the highest attacking impact?
- Which teams received the most yellow and red cards?
- Which teams showed the strongest goalkeeping performance?
- How did teams compare in passing, dribbling, tackles, clearances, and other match actions?

## Main observations shown in the dashboard

- **Real Madrid** is identified as the winner of the competition.
- **Karim Benzema** is shown as the top scorer with **15 goals**; **Robert Lewandowski** follows with **13 goals**.
- The dashboard reports **370 goals** across **125 matches**, or approximately **2.96 goals per match**.
- The attacking-impact ranking places **Robert Lewandowski** first, followed by **Karim Benzema** and **Sébastien Haller**.
- Team comparisons show different leaders across attacking, passing, defensive, discipline, and goalkeeping measures rather than one team leading every metric.

These are dashboard observations; the exact ranking can depend on the selected metric, filters, and calculation used in the published workbook.


## Data files

Put the eight source tables in `data/raw/`:

| File | Subject |
|---|---|
| `attempts.csv` | Shot attempts and related attacking events |
| `attacking.csv` | Attacking contributions |
| `defending.csv` | Defensive actions |
| `disciplinary.csv` | Yellow and red cards |
| `distributon.csv` | Distribution and passing statistics (source filename retained) |
| `goalkeeping.csv` | Goalkeeper statistics |
| `goals.csv` | Goals and scoring details |
| `key_stats.csv` | General player statistics |

The prepared table is `data/processed/cleaned_data.csv`. The notebook describes the preparation and analysis workflow. The PDF is an exported report of the analysis.

## Workflow

1. Load and inspect the source CSV tables in the notebook.
2. Clean and align the tables, then combine the required player statistics.
3. Save the consolidated result as `data/processed/cleaned_data.csv`.
4. Use the prepared data to build and explore the Tableau dashboard.
5. Keep screenshots in `images/dashboard/` as a static preview of the interactive workbook.


## Tools

- Python and Jupyter Notebook for data preparation and analysis
- pandas and other Python data-analysis libraries used in the notebook
- Tableau Public for interactive visualization

See the notebook for the exact libraries and processing steps used in this project.

## Data attribution and use

The project analyzes UEFA Champions League 2021–22 statistics. Keep the source attribution with the data and review the data provider’s terms before redistributing source CSV files. The Tableau workbook is published on Tableau Public at the link above.


---
## Autor

<div align="center">

### **Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**
</div>

## Kontakt

| Kontakt      | Link                                                                            |
| ------------ | ------------------------------------------------------------------------------- |
| **E-Mail**   | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com)                   |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub**   | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed)                   |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
