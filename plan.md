# Project Plan

- ~~Collect and store data in S3 as appropriate type (CSV, JSON, etc.)~~
- Fetch data directly in Databricks and store them in Catalog volume
    - ~~fetched 5 years of data, eg. `2022_qtrly` (total 1.21 GB and 61,430,227 rows) ~~
    - should I fetch more years to meet 2 GB?
- Data preparation and analysis using Spark on Databricks
    - ~~Use Databricks and Spark to read data from Catalog tables as data frame~~
    - ~~Preparation: EDA like, explore and clean the dataset, any transformations needed~~
    - Analysis: query and analyze the data to answer 5 real world questions, or find 5 useful insights
        - ~~Quarterly establishment (national, state, by industry)~~
        - ~~Employment level trends (national, state, by industry)~~
        - Average weekly wage (national, state, by industry)
    - Potential Analysis Questions
        - How have employment and wages changed across different industries over the past 5 years?
        - How have employment and wages compared between different states?
        - How have employment and wages changed overall across the country?
        - Any notable trends in specific industries or states?
    - Basic visualizations about the insights (Databricks visualizations, Excel, etc.)
- Submit source code (Databricks Spark code) and visualization screenshots
- Submit a paper: 2 to 4 pages, double-spaced, 12pt font, documenting:
    - Dataset description, what interested you
    - Options and approach to collect data, any challenges
    - Data preparation steps taken and challenges
    - Data analysis steps taken, describe 2 or more insights, and any challenges
    - Visualizations approach, describe 2 or more visualizations, and any challenges
    - Overall reflection (challenges overcome, learnings, how things went, what would do different next time)

# References
- [Downloadable Data Files](https://www.bls.gov/cew/downloadable-data-files.htm)
- [QuarterlyField layouts](https://www.bls.gov/cew/about-data/downloadable-file-layouts/quarterly/naics-based-quarterly-layout.htm)
- [Aggregation Level Codes](https://www.bls.gov/cew/classifications/aggregation/agg-level-titles.htm)
- [Industry Codes and Titles](https://www.bls.gov/cew/classifications/industry/industry-titles.htm)
- [Area Codes and Titles](https://www.bls.gov/cew/classifications/areas/qcew-area-titles.htm)
