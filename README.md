# migration-data-quality

## What this project does

## Data source
United Nations DESA, Population Division (2024), International Migrant Stock 2024, CC BY 3.0 IGO.
CSV version by DataHub: https://datahub.io/core/international-migrant-stock

## Planned checks
1. Missing values: every row must have a total, a figure for men and a figure for women.
2. Duplicates: each country or area appears only once per year.
3. Impossible values: no negative numbers, men plus women must equal the total, and migrants cannot be more than 100% of the population.
4. Wrong codes: the year and the estimate basis must be on a list of allowed values.
5. Coverage: every country or area must have all eight years, and imputed estimates are listed.
