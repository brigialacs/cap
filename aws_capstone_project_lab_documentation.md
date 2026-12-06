# AWS Academy Data Engineering Capstone Project

## 1. Goal of the project

The goal of this project was to use AWS services to store and analyse
fisheries data. I uploaded the datasets to Amazon S3, used AWS Glue to
create a table, and then used Amazon Athena to run queries about Fiji's
fishing catches and mackerel catches.

## 2. Steps I took

1.  I opened the lab environment and checked the CSV files.
2.  I prepared the files in the required Parquet format. For the Fiji
    EEZ dataset, I also changed two column names so they matched the
    other dataset columns:
    -   `fish_name` to `common_name`
    -   `country` to `fishing_entity`
3.  I tried uploading the Parquet files with the AWS CLI, but I received
    an `AccessDenied` error because my lab role did not have permission
    to upload to the bucket. I uploaded the files directly through the
    S3 console in the lab instead.
4.  I checked that the three Parquet files were in the
    `data-source-58241` bucket.
5.  In AWS Glue, I used the `fishdb` database and the `fishcrawler`
    crawler. I ran the crawler again after uploading the Fiji EEZ file
    so that the table would be updated.
6.  In Athena, I set the query results location to
    `s3://query-results-58241/`.
7.  I checked the data and ran the queries from the assignment. I also
    created the required views and checked the results.

## 3. Code I had to figure out

I am including only the code I had to work out myself. The other SQL
queries were provided in the assignment, so I explain what they did in
the next section instead of copying all their code here.

### Renaming the Fiji EEZ columns and saving the file as Parquet

``` python
import pandas as pd

data_location = 'SAU-EEZ-242-v48-0-old.csv'
df = pd.read_csv(data_location)

df.rename(columns={
    "fish_name": "common_name",
    "country": "fishing_entity"
}, inplace=True)

print(df.head(1))
df.to_csv('SAU-EEZ-242-v48-0.csv', header=True, index=False)
df.to_parquet('SAU-EEZ-242-v48-0.parquet')
```

I had to rename these columns because their names were different from
the other datasets. This made the column names consistent before I
uploaded the Parquet file.

### Task 2 challenge query

For the challenge, I had to work out how to select Fiji's catch across
the high-seas areas. I used `area_name IS NULL` to select the Global
high-seas records, together with the Pacific high-seas records.

``` sql
CREATE OR REPLACE VIEW "challenge" AS
SELECT
    year,
    fishing_entity AS Country,
    CAST(CAST(SUM(landed_value) AS DOUBLE) AS DECIMAL(38,2)) AS ValueAllHighSeasCatch
FROM fishdb.data_source_58241
WHERE area_name IS NULL
    AND fishing_entity = 'Fiji'
    AND year > 2000
GROUP BY year, fishing_entity
ORDER BY year;
```

The view stores the yearly landed value for Fiji from 2001 onwards. I
initially typed the view name as `challange`, so I had to pay attention
to the correct spelling, `challenge`.

## 4. Queries and explanations of the results

The following queries were part of the assignment. I have explained what
each one does and what I saw in the results. I will add my screenshots
below the relevant explanations.

### 4.1 Checking the area names

The first query was:

``` sql
SELECT DISTINCT area_name
FROM fishdb.data_source_58241;
```

It returned `Fiji`, `Pacific, Western Central`, and `NULL`. This showed
that the table contained the Fiji EEZ data, the Pacific high-seas data,
and the Global high-seas data.

**Screenshot:** Add the screenshot of the distinct `area_name` results
here.

### 4.2 Fiji's catch in the Pacific, Western Central high seas

This query calculated Fiji's yearly landed value in the Pacific, Western
Central high-seas area, from 2001 onwards. It filtered for Fiji and
grouped the results by year.

**Screenshot:** Add the screenshot of the Pacific, Western Central query
results here.

### 4.3 Fiji's catch across all high-seas areas

The `challenge` view calculated Fiji's yearly catch value across the
high seas. The query used the records where `area_name` was `NULL` and
filtered for Fiji from 2001 onwards.

For example, the 2001 result shown for Fiji was about **\$65.49
million**.

**Screenshot:** Add the screenshot of the `challenge` query or view
results here.

### 4.4 Fiji's open-seas catch value

This query calculated Fiji's yearly open-seas catch value from 2001
onwards. It used `area_name IS NULL` to select the open-seas records.

For 2001, the result was **\$65,491,257.47**.

**Screenshot:** Add the screenshot of the open-seas query results here.

### 4.5 Fiji's EEZ catch value

This query calculated the yearly value of Fiji's catch in its EEZ by
selecting records where `area_name` contained `Fiji`.

For 2001, the result was **\$62,488,719.36**.

**Screenshot:** Add the screenshot of the EEZ query results here.

### 4.6 Combined Fiji EEZ and open-seas catch value

This query included both the Fiji EEZ records and the open-seas records,
then added their landed values for each year.

For 2001, the combined result was **\$127,979,976.82**. The two
separately displayed values add up to \$127,979,976.83. The one-cent
difference is because the combined query sums the original values before
rounding, while the separate results are rounded individually.

**Screenshot:** Add the screenshot of the combined query results here.

### 4.7 Mackerel catch view

I created the `MackerelsCatch` view to keep the mackerel records from
2015 onwards. It included the year, fishing area, country, and total
catch weight.

The view was created successfully and appeared in Athena with the
columns `year`, `wherecaught`, `country`, and `totalweight`.

**Screenshot:** Add the screenshot showing the successful view creation
or the view columns here.

### 4.8 Mackerel catch by country and year

This query used the `MackerelsCatch` view to show the maximum catch
weight for each country and year, sorted by year and weight.

In the 2015 results, some of the highest values shown were: - USA:
859.53 tonnes - Fiji: 601.87 tonnes - Indonesia: 128.20 tonnes - Viet
Nam: 88.42 tonnes - Japan: 86.41 tonnes

**Screenshot:** Add the screenshot of the yearly country results here.

### 4.9 China's mackerel catch

The final query filtered the `MackerelsCatch` view to show only China's
records. It ran successfully and showed China's catches in different
years and areas, including `Pacific, Western Central` and `Fiji`.

**Screenshot:** Add the screenshot of China's query results here.

## 5. Conclusion

I uploaded the datasets to S3, used Glue to update the table, and used
Athena to analyse Fiji's fishing catch values and mackerel catches. The
queries helped me compare Fiji's open-seas and EEZ catches and look at
mackerel catches by country and year.
