# Big Data Engineering Project Proposal

## Introduction
As part of this course, you are required to complete an individual or paired big data project using the concepts and tools learned in class.  The project will be completed using one or more datasets of your choosing.  You will architect, design, and implement a solution that performs data collection, preparation, analysis, and simple visualization of that dataset.  At the conclusion of the project, you will submit code artifacts and documentation for your solution.  It will be worth 20% of your course grade.

## Project Proposal
As a first step in your big data project, please submit a proposal with the following details:
1. Whether you are working individually or as a pair and the names of your team members (max 3 people with express consent from the professor).

I will be working individually.

2. Provide links to the public data source(s) you plan to use for this project.
- While we do not have the infrastructure or time to process truly high-velocity or high-volume datasets, the dataset you select should be suitable for a big data class.
- Generally, the dataset should be relatively high volume in the order of millions of rows and a minimum of 2 GB of data.
- While this is not BIG by the standards we use in class (generally in terms of terabytes or petabytes) it is sufficiently large to suffice for a big data class project.

Quarterly Census of Employment and Wages https://www.bls.gov/cew/downloadable-data-files.htm from the US Bureau of Labor Statistics

3. Make the case that the dataset satisfies one or more of the differentiating V’s of big data (volume, velocity, or variety).  Again, volume and velocity do not need to be in the order of terabytes to be suitable here.

This dataset satisfies the volume aspect of big data as it contains from around 500 MB (single file, annual average) up to 4.5 GB (by industry, quarterly) of data per year, depending on the data format and aggregation level chosen to download. Datasets are available from 1975 to 2026, guaranteeing a substantial volume of data for analysis.

4. Provide a general problem that you will work on with respect to this dataset and the big data concepts and tools that you might use to solve it.

Analyze employment and wage trends across different industries and geographic regions over time.

I plan to download the dataset .csv files in batches for the past 5 years and store them in S3. I will evaluate the desired structure and schema needed for analysis, then transform and aggregate the data accordingly using Spark. Finally, I will use Python for data analysis and visualization to answer the real-world questions below.

5. Provide three real-world questions that you would like to answer regarding the dataset that you chose.

- How have employment and wages changed across different industries over the past 5 years?
- How have employment and wages compared between different states?
- How have employment and wages changed overall across the country?

## Public Data Sources
You are free to use a public dataset of your choosing for this project so long as it satisfies project requirements.  Some good places to start:
•	Google Public Data: https://www.google.com/publicdata/directory
•	AWS Open Data: https://aws.amazon.com/opendata/
•	ArcGIS Open Data: https://www.esri.com/en-us/arcgis/products/arcgis-open-data
•	NASA Open Data: https://open.nasa.gov/open-data/
•	Data.gov: https://www.data.gov/
•	Twitter API: https://developer.twitter.com/en/docs/twitter-api/getting-started/about-twitter-api
