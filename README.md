# Analysis of Medicare Part D buprenorphine prescribers, 01/2013 to 12/2024

This repository contains the data, code and findings for a two-part class project on who prescribes buprenorphine, a medication that treats both opioid addiction and pain.

- **Assignment 1** looks at how the share of addiction prescriptions written by nurse practitioners (NPs) and physician assistants (PAs) changed nationally.
- **Assignment 2** looks at how that share differs by state, focusing on Tennessee and West Virginia because they have the widest differential for pain gaps.

## Data

This analysis uses 12 spreadsheets, one per year, downloaded from the Centers for Medicare & Medicaid Services' [Medicare Part D Prescribers by Provider and Drug](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider-and-drug) dataset through its API:

- `data/buprenorphine_2013.csv` to `data/buprenorphine_2024.csv`: every row where the generic drug name contains "Buprenorphine" (394,269 rows in total). Each row is one prescriber and one drug in one year.

Columns relevant to the analysis:

- `Prscrbr_NPI`: unique ID for each prescriber
- `Prscrbr_Type`: prescriber's specialty
- `Prscrbr_City`: prescriber's city or town
- `Prscrbr_State_Abrvtn`: prescriber's state
- `Brnd_Name`: brand name of the drug
- `Gnrc_Name`: generic name of the drug
- `Tot_Clms`: total Medicare Part D claims, including refills
- `GE65_Tot_Clms`: claims for people 65 and older
- `GE65_Sprsn_Flag`: symbol explaining why the 65 and older number is blank
- `year`: year of the data (added by me)

## Methodology

### Assignment 1: National trend

The notebook [`Assignment1.ipynb`](notebooks/Assignment1.ipynb) performs the following analyses:

##### Part 1: Scraping

- Used the CMS API to download the data and saved one CSV per year.

##### Part 2: Cleaning

- Combined the years, then removed products usually sold for pain (Butrans, Belbuca, Buprenex and generic buprenorphine patches) based on brand name, leaving 289,146 rows.
- Labeled prescribers as NP, PA or other.

##### Part 3: Analysis

- Calculated prescriptions and share by prescriber group and year, and each group's share of growth from 2016 to 2024.

### Assignment 2: State comparison

The notebook [`Assignment2.ipynb`](notebooks/Assignment2.ipynb) performs the following analyses:

##### Part 1: Separating addiction and pain products

- Sorted products by brand name:
  - **Addiction:** Buprenorphine-Naloxone, Suboxone, Buprenorphine Hcl, Zubsolv, Sublocade, Bunavail and Brixadi
  - **Pain:** Butrans, Belbuca, Buprenex and products listed only as "Buprenorphine," which are mostly generic pain patches
- Grouped prescribers into NP/PA and other, which is mostly doctors.

##### Part 2: Checking the method

- Reran the national trend with "Buprenorphine" counted as an addiction product. The 2024 NP/PA share barely changed (46.0% without it, 45.8% with it), so I left it out.
- Estimated how many 2024 addiction prescriptions went to people 65 and older: about 40%. It's an estimate because CMS hides small numbers.

##### Part 3: Comparing states

- Calculated the NP/PA share of addiction prescriptions in each state in 2019 and 2024.
- Calculated the "pain gap," a measure I made for this project: the NP/PA share of pain prescriptions minus the NP/PA share of addiction prescriptions, in percentage points. I only included places with at least 500 pain prescriptions and 1,000 addiction prescriptions that year.

##### Part 4: Comparing growth and towns

- Counted the listed addiction prescribers in each state from 2016 to 2024, for states that had at least 100 in 2016.
- Counted the towns with a listed addiction prescriber, and the towns where only NPs or PAs were listed.

## Findings

- NPs and PAs wrote 46% of Medicare's buprenorphine prescriptions for addiction in 2024, up from 1% in 2016.
- Tennessee had the widest pain gap in 2024. NPs and PAs wrote 79% of its pain prescriptions but 26% of its addiction prescriptions.
- West Virginia had the widest gap in the other direction: 32% of pain prescriptions and 69% of addiction prescriptions.
- From 2016 to 2024, the number of towns with a listed addiction prescriber grew 85% in West Virginia (40 to 74) and 27% in Tennessee (84 to 107).

## Outputs

Assignment 1:

- [`output/np_pa_prescriptions_by_year.csv`](output/np_pa_prescriptions_by_year.csv): prescriptions and shares by prescriber group and year

Assignment 2:

- [`output/state_addiction_share_2024.csv`](output/state_addiction_share_2024.csv): NP/PA share of addiction prescriptions by state
- [`output/pain_gap_2019.csv`](output/pain_gap_2019.csv) and [`output/pain_gap_2024.csv`](output/pain_gap_2024.csv): pain gap by state

## Running the analysis yourself

You can run the analysis yourself. To do so, you'll need the following installed on your computer:

- Python 3
- The Python libraries specified in [`requirements.txt`](requirements.txt)

## Licensing

All code in this repository is available under the [MIT License](https://opensource.org/licenses/MIT). The data files in the output/ directory are available under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) license.

## Feedback / Questions?

Contact Grace Thomas at grace.thomas02@journalism.cuny.edu.
