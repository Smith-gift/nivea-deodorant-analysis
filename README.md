# NIVEA Deodorant Consumer Insights (Nigeria)

An interactive dashboard that explores which NIVEA deodorants people prefer, why they buy, and which ads influence them.

> **Simulated data.** This is an independent portfolio case study. The 13,574 survey responses are simulated, and the project was not commissioned by or affiliated with NIVEA. The findings demonstrate analysis, not real market facts.

![Dashboard overview](images/dashboard.png)

*Overview: all 13,574 simulated responses. Black & White is the overall favourite product (17%).*

## This dashboard is interactive

Click the fields at the top of the dashboard to change the data visuals:

- **Everyone, Women or Men:** see how each group answers
- **All of Nigeria:** open the list and pick one of the six geopolitical zones
- Combine both, for example women in the South West

The numbers, charts and chart headlines update straight away. The recommendations always use the full dataset. Hover over a bar on a computer to see its exact percentage.

The image above is only a screenshot. To use the dashboard, download `index.html` and open it in a browser.

## Screenshots

**1. Women:** Pearl & Beauty is the favourite product (24%), ahead of Black & White (20%).

![Dashboard filtered to women](images/women.png)

**2. Men:** Men Cool Kick leads (24%), with Men Deep close behind (22%).

![Dashboard filtered to men](images/men.png)

**3. Women in the South West:** two filters used together. Instagram moves just ahead of TikTok, and Pearl & Beauty (22%) only narrowly beats Black & White (21%).

![Dashboard filtered to women in the South West](images/women-south-west.png)

**4. Recommendations:** three actions drawn from the full dataset.

![Recommendations](images/recommendations.png)

**5. On a phone:** the same interactive dashboard on a small screen.

<img src="images/phone.png" alt="Dashboard on a phone" width="300">

## The question

Which deodorants do people like most, where do they notice them, and where should the brand focus its advertising?

## Key findings

| Finding | Result |
|---|---|
| Most-used brand | NIVEA, 30.1% (Rexona is second at 18.1%) |
| Favourite product overall | Black & White, 17.0% |
| Favourite among women | Pearl & Beauty, 24.3% |
| Favourite among men | Men Cool Kick, 24.2% |
| Strongest influence channels | TikTok 21.9%, Instagram 20.9% |
| Bought because of an online ad | 33.9% of people who saw a NIVEA ad, 21.7% of those who did not |
| Satisfied with NIVEA | 80.1% of current users, 53.9% of past users |

## Recommendations

1. **Promote Pearl & Beauty to women and Men Cool Kick to men.**
2. **Advertise on TikTok and Instagram first,** using customer reviews, the most persuasive ad style.
3. **Win back past users.** Find out why they left, because they were far less satisfied than current users.

The link between ads and purchases is not proof that ads cause sales, so test it before raising the budget.

## How AI was used to prepare the data

AI was used to clean the Excel spreadsheet, then validate and classify the data: 13,574 rows and 41 fields, covering all six geopolitical zones, 36 states and the FCT.

| Step | What was done |
|---|---|
| **Data cleaning** | Trimmed extra spaces, standardised text labels, and handled blank and "not applicable" values |
| **Data type conversion** | Converted product duration to whole numbers, in days |
| **De-duplication** | Removed repeated selections within an answer and checked that every respondent ID is unique |
| **Data validation** | Checked value ranges, state-to-zone matches and survey skip logic. The workbook's 11 QA checks all pass. |
| **Error correction** | Fixed answers that contradicted each other, such as a main brand missing from the list of brands used |
| **Data classification** | Labelled each field as categorical, ordinal, numeric or multi-select, and grouped ratings into satisfied and not satisfied |
| **Data transformation** | Split multi-select answers into one row per selection, so they can be counted correctly |
| **Anonymisation** | Removed the respondent name column |
| **Sorting and filtering** | Added filters to the data sheets and ranked answers from most to least common |
| **Aggregation and cross-tabulation** | Calculated counts and percentages, and compared them by gender, zone, ad exposure and NIVEA use |
| **Excel formulas** | Used `COUNTA`, `COUNTIF`, `COUNTIFS`, `IF` and `ABS` for totals and quality checks |
| **Documentation** | Wrote a data dictionary, change log and QA sheet |

### About the simulated data

- The first version was generated at random, so answers contradicted each other and no product stood out. Version 2 fixes this.
- **Built into version 2:** product preference by gender, and a higher chance of an online-ad purchase among people who saw NIVEA ads. The dashboard shows these patterns because they were put there.
- The workbook's **Change Log** lists every field changed and why.
- Known limits: product duration is not linked to purchase frequency, and likelihood to recommend is not linked to satisfaction.

## Files

- `index.html`: the interactive dashboard. Download it and open it in any browser.
- `data/nivea_survey_simulated.xlsx`: the dataset, data dictionary, change log and checks
- `images/`: screenshots of each view

## Tools

AI, Excel, Python, HTML, CSS and JavaScript. AI was also used to generate the simulated responses and build the dashboard.

## Author

Solomon Gift Amunde · [GitHub](https://github.com/Smith-gift)
