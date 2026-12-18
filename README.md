# COV Stores | 3D retail analytics in Power BI

**The branch with the highest sales ranked last against its target.** I built a four-page Power BI report to understand why store rankings change and to explore inventory, waste and sales trends across a sample of 12 convenience stores in Yangon.

**60 days** · **15 product categories** · **26 DAX measures** · **20 October to 18 December 2026**

**[Get the full Power BI project](COV-PowerBI.zip)** · Four report pages, a 3D custom visual, a semantic model, five CSV files and a Python verification script.

## Which store performed best?

![Kyauktada ranks first in sales and twelfth in target achievement. Kamayut ranks fifth in sales and first in target achievement.](COV-Store-Rankings.png)

Kyauktada brought in **MMK 19.2 million more** than Kamayut, but its sales target was **MMK 22.2 million higher**. Kamayut led the network in target achievement despite ranking fifth by sales.

All 12 stores exceeded their targets. Before comparing store managers, I would check how the targets accounted for differences in floor area and visitor traffic.

<details>
<summary>See the full ranking for all 12 stores</summary>

| Store | Sales (MMK millions) | Target (MMK millions) | Target achieved | Sales rank | Achievement rank |
| --- | ---: | ---: | ---: | ---: | ---: |
| Kyauktada | 149.8 | 123.0 | 121.8% | 1 | 12 |
| Yankin | 145.9 | 117.0 | 124.7% | 2 | 10 |
| Sanchaung | 137.7 | 111.0 | 124.1% | 3 | 11 |
| Hlaing | 133.0 | 105.0 | 126.7% | 4 | 4 |
| Kamayut | 130.7 | 100.8 | 129.6% | 5 | 1 |
| Mingalardon | 122.7 | 94.8 | 129.4% | 6 | 2 |
| Bahan | 122.5 | 97.2 | 126.1% | 7 | 7 |
| Lanmadaw | 117.4 | 92.4 | 127.1% | 8 | 3 |
| Mayangone | 114.1 | 91.2 | 125.1% | 9 | 9 |
| Tamwe | 112.1 | 88.8 | 126.3% | 10 | 6 |
| Ahlone | 109.9 | 87.0 | 126.4% | 11 | 5 |
| Dagon North | 105.3 | 84.0 | 125.4% | 12 | 8 |

Ranks use unrounded values. Sales and targets are displayed in millions of Myanmar kyat.

</details>

## Open the report

1. Open [COV-PowerBI.zip](COV-PowerBI.zip) on GitHub and select the download icon. In Windows, right-click the downloaded file and select **Extract All**.
2. In the extracted folder, open `COVStoresLiquidGlass.pbip` in Power BI Desktop. Keep the report and semantic model folders alongside the project file. Select **Refresh** to load the embedded sample data.
3. On **12-Store Network**, sort the table by **Total Sales** and then by **Target Achievement %**, both descending. Keep all dates selected to reproduce the rankings above.

## How the report works

| Report page | What you can explore |
| --- | --- |
| 01 · 3D Liquid Glass Twin | Select a branch, move through the days and inspect a shelf for stock levels. |
| 02 · 12-Store Network | Compare sales against targets, conversion rates and average basket value. |
| 03 · 15-Category & Waste | Compare category margins, stockouts and waste costs. |
| 04 · 60-Day Trend & Traffic | Compare daily sales with targets and explore deliveries by weekday. |

The 3D visual uses Three.js to display the store layout. Selecting a shelf shows stock levels for that category. The shopper movements are simulated. The visual starts with a built-in sample. To make the visual follow report filters, select it and drag `COVStoreBI[COVStore3D]` into its **COVStore3D** field.

## How I prevented double-counting

Sales arrive at the category level. Each store has just one daily target. Joining that target directly to the category rows would multiply it by 15.

I used Power Query to load the sample data and connected two tables through shared store and date dimensions.

| Table | What one row represents | Rows |
| --- | --- | ---: |
| `FactCategoryDaily` | One product category at one branch on one date | 10,800 |
| `COVStoreBI` | One branch on one date, including target, visitors and transactions | 720 |

I compared stores across all categories because the targets apply to each store as a whole. Three DAX measures calculate target achievement.

```dax
Total Sales = SUM('FactCategoryDaily'[SalesMMK])

Sales Target = SUM('COVStoreBI'[DailyTargetMMK])

Target Achievement % = DIVIDE([Total Sales], [Sales Target])
```

## How I checked the results

I used Python to check for missing or duplicate keys and total each table separately. Across all branches, **MMK 1,501,253,100** in sales divided by **MMK 1,192,200,000** in targets gave **125.9%** target achievement.

To reproduce the rankings without Power BI, open a terminal in the extracted project folder and run the following command with Python 3.8 or later. The script uses only the Python standard library.

```bash
python verify_rankings.py
```
