# Netflix Movies and TV Shows Data Analysis using SQL

![](https://github.com/najirh/netflix_sql_project/blob/main/logo.png)

## Overview

This project involves a comprehensive analysis of Netflix's movies and TV shows data using SQL. The goal is to extract valuable insights and answer various business questions based on the dataset. The following README provides a detailed account of the project's objectives, business problems, solutions, findings, and conclusions.

## Objectives

The primary objectives of this project are:

- Analyze the Netflix dataset using PostgreSQL to extract meaningful business insights.
- Practice and strengthen SQL skills by solving real-world business problems.
- Perform data exploration to understand the distribution of Movies and TV Shows.
- Analyze content ratings, genres, countries, directors, actors, and release trends.
- Identify the longest movies, long-running TV shows, and average movie durations.
- Examine yearly content releases and recently added content on the platform.
- Discover the most popular genres, top content-producing countries, and most featured directors and actors.
- Apply SQL techniques such as filtering, aggregation, sorting, grouping, ranking, and data transformation.
- Utilize advanced SQL features including Window Functions, Common Table Expressions (CTEs), String Functions, Date Functions, and Array Functions.
- Demonstrate the ability to solve business-oriented analytical problems using SQL, making the project suitable for data analyst, business analyst, and software engineering portfolios.

## Dataset

The data for this project is sourced from the Kaggle dataset:

- **Dataset Link:** [Movies Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows?resource=download)

## Schema

```sql
DROP TABLE IF EXISTS netflix;
CREATE TABLE netflix
(
    show_id      VARCHAR(5),
    type         VARCHAR(10),
    title        VARCHAR(250),
    director     VARCHAR(550),
    casts        VARCHAR(1050),
    country      VARCHAR(550),
    date_added   VARCHAR(55),
    release_year INT,
    rating       VARCHAR(15),
    duration     VARCHAR(15),
    listed_in    VARCHAR(250),
    description  VARCHAR(550)
);
```

## Business Problems and SQL Solutions

### 1. Count the Number of Movies vs TV Shows

**Objective:** Determine the distribution of content types available on Netflix.

```sql
SELECT
    type,
    COUNT(*) AS total_count
FROM netflix
GROUP BY type;
```

---

### 2. Find the Most Common Rating for Movies and TV Shows

**Objective:** Identify the most frequently assigned content rating for Movies and TV Shows separately.

```sql
SELECT
    type,
    rating
FROM
(
    SELECT
        type,
        rating,
        COUNT(*) AS total,
        RANK() OVER(PARTITION BY type ORDER BY COUNT(*) DESC) AS ranking
    FROM netflix
    GROUP BY type, rating
) AS t
WHERE ranking = 1;
```

---

### 3. List All Movies Released in 2020

**Objective:** Retrieve all movies that were released in the year 2020.

```sql
SELECT *
FROM netflix
WHERE type = 'Movie'
AND release_year = 2020;
```

---

### 4. Find the Top 5 Countries with the Most Content

**Objective:** Identify the countries that have contributed the highest number of titles to Netflix.

```sql
SELECT
    UNNEST(STRING_TO_ARRAY(country, ',')) AS country,
    COUNT(show_id) AS total_content
FROM netflix
GROUP BY country
ORDER BY total_content DESC
LIMIT 5;
```

---

### 5. Identify the Longest Movie

**Objective:** Find the movie with the maximum runtime available on Netflix.

```sql
SELECT
    title,
    CAST(REPLACE(duration, ' min', '') AS INTEGER) AS duration_minutes
FROM netflix
WHERE type = 'Movie'
AND duration IS NOT NULL
ORDER BY duration_minutes DESC
LIMIT 1;
```

---

### 6. Find Content Added in the Last 5 Years

**Objective:** Retrieve all titles that were added to Netflix within the last five years.

```sql
SELECT *
FROM netflix
WHERE TO_DATE(date_added, 'Month DD, YYYY')
>= CURRENT_DATE - INTERVAL '5 years';
```

---

### 7. Find the Number of Movies and TV Shows Released Each Year

**Objective:** Analyze yearly content production trends by content type.

```sql
SELECT
    release_year,
    type,
    COUNT(*) AS total
FROM netflix
GROUP BY release_year, type
ORDER BY release_year;
```

---

### 8. Find Directors Who Have Directed the Most Content

**Objective:** Identify the directors with the highest number of titles on Netflix.

```sql
SELECT
    director,
    COUNT(*) AS total_titles
FROM netflix
WHERE director IS NOT NULL
GROUP BY director
ORDER BY total_titles DESC
LIMIT 10;
```

---

### 9. Find Actors Who Appeared in the Most Netflix Titles

**Objective:** Identify the actors with the highest number of appearances across Netflix titles.

```sql
SELECT
    TRIM(actor) AS actor,
    COUNT(*) AS appearances
FROM netflix,
LATERAL UNNEST(STRING_TO_ARRAY(casts, ',')) AS actor
GROUP BY actor
ORDER BY appearances DESC
LIMIT 10;
```

---

### 10. Find the Average Movie Duration

**Objective:** Calculate the average runtime of movies available on Netflix.

```sql
SELECT
    ROUND(
        AVG(
            CAST(REPLACE(duration, ' min', '') AS INTEGER)
        ),
        2
    ) AS average_duration
FROM netflix
WHERE type = 'Movie';
```

---

### 11. Find the Year with the Highest Number of Releases

**Objective:** Determine which release year has the highest number of Netflix titles.

```sql
SELECT
    release_year,
    COUNT(*) AS total_titles
FROM netflix
GROUP BY release_year
ORDER BY total_titles DESC
LIMIT 1;
```

---

### 12. Find All TV Shows with More Than 5 Seasons

**Objective:** Identify long-running TV Shows that have more than five seasons.

```sql
SELECT
    title,
    CAST(
        REPLACE(
            REPLACE(duration, ' Seasons', ''),
            ' Season',
            ''
        ) AS INTEGER
    ) AS seasons
FROM netflix
WHERE type = 'TV Show'
AND CAST(
        REPLACE(
            REPLACE(duration, ' Seasons', ''),
            ' Season',
            ''
        ) AS INTEGER
    ) > 5
ORDER BY seasons DESC;
```

---

### 13. Find the Top 10 Genres on Netflix

**Objective:** Identify the most common genres available on Netflix.

```sql
SELECT
    TRIM(genre) AS genre,
    COUNT(*) AS total_titles
FROM netflix,
LATERAL UNNEST(STRING_TO_ARRAY(listed_in, ',')) AS genre
GROUP BY genre
ORDER BY total_titles DESC
LIMIT 10;
```

---

### 14. Find Directors Who Have Directed Both Movies and TV Shows

**Objective:** Identify directors who have worked on both Movies and TV Shows.

```sql
SELECT
    director,
    COUNT(DISTINCT type) AS content_types
FROM netflix
WHERE director IS NOT NULL
GROUP BY director
HAVING COUNT(DISTINCT type) = 2;
```

---

### 15. Find the Most Popular Genre on Netflix

**Objective:** Determine the genre with the highest number of titles on Netflix.

```sql
SELECT
    TRIM(genre) AS genre,
    COUNT(*) AS total_titles
FROM netflix,
LATERAL UNNEST(STRING_TO_ARRAY(listed_in, ',')) AS genre
GROUP BY genre
ORDER BY total_titles DESC
LIMIT 1;
```

## Findings and Conclusion

- **Content Distribution:** Netflix's catalog consists of a diverse mix of Movies and TV Shows, with Movies making up a significant portion of the platform's content.
- **Audience Ratings:** The analysis identified the most common content ratings for both Movies and TV Shows, providing insights into the platform's target audience.
- **Regional Presence:** Countries such as the United States and India contribute a substantial share of Netflix's content library, highlighting key production markets.
- **Content Trends:** Yearly release patterns and recently added titles reveal Netflix's content growth and acquisition trends over time.
- **Popular Genres:** Genre analysis identified the most common categories available on the platform, helping understand audience preferences.
- **Directors and Actors:** The project highlights the directors and actors with the highest number of Netflix titles, along with directors who have worked across both Movies and TV Shows.
- **Content Characteristics:** The analysis identified the longest movie, average movie duration, and long-running TV Shows with more than five seasons.
- **Business Insights:** The SQL queries demonstrate how business questions can be answered using data analysis techniques, enabling informed decisions related to content strategy, audience targeting, and catalog management.

### Conclusion

This project demonstrates the practical application of SQL for solving real-world business problems using the Netflix dataset. By leveraging SQL concepts such as filtering, aggregation, window functions, string manipulation, date functions, and data transformation, meaningful insights were extracted from the data. The project showcases strong SQL querying and analytical skills, making it a valuable addition to a data analyst, business analyst, or software engineering portfolio.
