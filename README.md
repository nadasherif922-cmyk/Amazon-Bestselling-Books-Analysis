# Amazon Bestsellers 2009-2019: What Do They Have in Common?

A data analysis case study for an independent publisher, done in Excel.
Author: Nada Sherif. Date: November 2026

##Description

Analys Amazon's Top 50 bestsellers (2009-2019) for a fictional independent publisher. Cleaned the data in Excel (duplicates, zero prices, inconsistent spellings), built pivot tables and charts on price, ratings, reviews, authors and title longevity, and presented five recommendations. Documented every step in a cleaning log.



## Business question
Which factors (genre, price, rating, reviews, author) go with success on
Amazon's Top 50 bestseller list, and how should a publisher price and
choose new titles?

## Data
- Source: "Amazon Top 50 Bestselling Books 2009-2019" (Kaggle, Souter Saalu)
- License: CC0 (public domain)
- Size: 550 rows originally, 547 after cleaning; 350 titles, 246 authors
- Columns: Name, Author, User Rating, Reviews, Price, Year, Genre

## Process
Tool: Microsoft Excel (tables, filters, Find & Replace, pivot tables, charts).
Cleaning, all documented in the cleaning_log sheet:
1. Removed 3 duplicate rows (same title and year, different edition price)
2. Replaced 12 zero prices with blanks
3. Standardized 1 title spelling (5 rows) and 2 author spellings (4 rows)
4. Restored 3 cut-off texts, checked against book listings
5. Documented that review counts are one snapshot per title
6. Final check: row count, blanks, genre counts and averages verified

## Key findings
- Non Fiction costs more than Fiction ($14.89 vs $11.38 on average)
- Average bestseller price fell from $15.40 (2009) to $10.08 (2019)
- The 2014 price peak is inflated by one $105 textbook; the 2015 drop is
  partly caused by 9 cheap adult coloring books
- Ratings are almost identical across genres (about 4.6); Fiction has more reviews
- No author dominates: the top 10 authors make up about 18% of entries
- 73% of titles appear in only one year; long-running titles are mostly
  evergreen self-help, reference and children's books

## Recommendations
1. Use recent prices as a benchmark ($9-10 Fiction, $10-14 Non Fiction)
2. Plan for review volume, not just a good rating
3. Build a backlist of evergreen titles
4. Treat trend categories as short bursts
5. Sign new authors, not only big names

## Limitations and next steps
The data contains bestsellers only, so it describes patterns but cannot show
cause and effect. Averages are based on small groups. Next steps: sales rank
data, non-bestsellers for comparison, data after 2019, and a repeat of the
analysis in SQL and Python.

## Files
- bestsellers_clean.xlsx: cleaned data, pivot tables, notes, cleaning log
- bestsellers_case_study.pptx / .pdf: presentation- charts/: exported charts

## Visualizations
![Price by Genre and Year](price_by_genre_year.png)
