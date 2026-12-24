# Netflix Titles: Data Cleaning

Cleaning the Netflix Titles dataset in Google Sheets to make it ready for analysis.

## Dataset
- **Source:** [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Size:** 8,807 rows × 12 columns
- **Content:** 6,131 movies and 2,676 TV shows, with director, cast, country, date added, release year, rating, duration and genre
- **Cleaned data:** [Google Sheet](https://docs.google.com/spreadsheets/d/1KiCKRVmI8HTFJaToUJnOSFyihFKCYTZ1XHEr6QNEkMA/edit?usp=sharing)

## Cleaning Steps
| Change | Cells |
|---|---|
| Moved duration values out of the rating column | 3 |
| Filled blank director with "Unknown" | 2,634 |
| Filled blank cast with "Unknown" | 825 |
| Filled blank country with "Unknown" | 831 |
| Filled blank or misplaced rating with "Unknown" | 7 |
| Changed rating "UR" to "NR" | 3 |
| Kept only the first country | Multi-country rows |
| Converted date added to one format | 8,797 |
| Trimmed extra spaces in title, cast and description | 17 |
| Capitalised column names | 12 |
| Checked for duplicate rows | 0 found |

**Note:** 10 blank dates were left empty. Co-producing countries are not counted.

## Questions to Answer
1. Are there more movies or TV shows?
2. Which countries have the most titles?
3. In which year was the most content added?
4. Which ratings are most common?
5. Which genres appear most often?

## Before and After
### Before
<img src="Images/before.png">

### After
<img src="Images/after.png">

## Tools
[Google Sheets](https://docs.google.com/spreadsheets/d/1KiCKRVmI8HTFJaToUJnOSFyihFKCYTZ1XHEr6QNEkMA/edit?usp=sharing)

## Author
**Tirth Donga**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/tirth-donga-88ba383a4/) | [Portfolio](https://tirthdonga.github.io/Portfolio/)
