# The Evolution of Music Danceability Across Decades and Genres
## By Xiaotong Jiang ##
## Introduction
Music has evolved over the past century as musical styles, recording technologies, and listening perferences have changed. This project will investigate the following research question: **How has the danceability of music changed over time, and do these trends differ across musical genres?** 

Understanding these trends may provide insight into the evolution of musical characteristics and how rhytmic patterns and musical preferences have changed over time.
### Dataset Description
This project uses two Spotify datasets: tracks.csv and artists.csv.

The tracks dataset contains 586,672 rows and 22 columns, with each row representing an individual track. The artists dataset contians 1,162,095 rows and 5 columns, with each row representing an individual artist. The two datasets can be merged using artists ids associated with each track, allowing one to explore musical characteristics across both released years and genres.

### Relevent Variables
1. 'id': unique identifier of each track/artist within its respective dataset
2. 'id_artists': identifier of artists associated with a track
3. 'release_date': used to determine its release year and decade
4. 'danceability': score between 0 and 1 representing how suitable a track is for dancing based on its musical characteristics
5. 'genres': musical genres associated with each artist

Additional audio characteristics, such as energy, acousticness, loudness, instrumentalness, and track duration, will be used later to develop a classification model to help predict whether a track was released before 2000 or in or after 2000.

## Data Cleaning and Exporatory Data Analysis
### Data cleaning
Before conduction the analysis, I performed several data cleaning steps to prepare the datasets for examining dancebility across decades and musical genres.
#### Processing Release Dates
The original 'release_date' column contains inconsistent date format. Some observations contain a complete release data, while other contain only the release year, so I extracted the first four character of each release date and converted them into integers representing the release year and created a decade column to group tracks. I excluded tracks released before 1920 because the earlier period was underrepresented in the dataset.
#### Merging Tracks and Artists
Since a track may be associated with multiple artists, I extracted individual artist IDs from the 'id_artists' column and expanded the dataset so that each row represented a track-artist pair. Then, I performed a left merge with the artists dataset using artist IDs, preserving tracks even when their corresponding artist information was unavailable.
#### Handling Missing Genre Information
Empty genre lists were replaced with NaN to consistently represent missing genre information.
#### Processing and Selecting Genre
Since an artist may be associated with multiple genres, I extracted individual genre tags and expanded the dataset. Duplicated track-genre pairs were removed to ensure that each track was counted only once within each genre. I selected five musical genres for comparison: classical, latin, pop, rock, and soul. Due to the underrepresentation of several genres in earlier decades, I restricted the genre specific trend visualization to tracks released from 1970 onward. The overall danceability analysis includes tracks released form 1920 onward.
#### Preview of the Cleaned Dataset

The following table displays the first five rows of the cleaned dataset, including the columns most relevant to the research question.

| name | year | decade | danceability | genre_list |
|---|---:|---:|---:|---|
| Weather Bird | 1923 | 1920 | 0.831 | soul |
| Ain't Misbehavin' | 1923 | 1920 | 0.665 | soul |
| St. Louis Blues | 1923 | 1920 | 0.355 | soul |
| St. Louis Blues (with Louis Armstrong) | 1923 | 1920 | 0.408 | soul |
| Sobbin' Hearted Blues | 1923 | 1920 | 0.415 | soul |
### Univariate Analysis

I examined the distribution of danceability scores for tracks released from 1920 onward to better understand the primary variable in my research question.

<iframe
    src="assets/danceability_distribution.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

The distribution of danceability scores is unimodal, with the highest concentration of tracks having scores around 0.6. Moderate to high danceability scores are more common than very low danceability scores in the dataset.

To better understand the representation of different release periods in the dataset, I also examined the distribution of tracks across decades.

<iframe src="assets/tracks_by_decade.html" width="100%" height="500" frameborder="0"></iframe>

The number of tracks generally increases from the 1920s to the 1990s. Earlier decades contain considerably fewer observations than more recent decades. This uneven representation should be considered when interpreting average danceability across decades.

### Bivariate Analysis

#### Average Danceability Across Decades

To investigate how danceability has changed over time, I calculated the average danceability of tracks released in each decade from 1920 onward.

<iframe src="assets/danceability_by_decade.html" width="100%" height="500" frameborder="0"></iframe>

Average danceability declined from approximately 0.604 in the 1920s to 0.476 in the 1940s. Beginning in the 1950s, average danceability gradually increased through the 2000s. This suggests that the evolution of danceability has not followed a consistently increasing or decreasing trend over time.

#### Danceability Trends Across Musical Genres

To determine whether changes in danceability differ across musical genres, I compared the average danceability of classical, latin, pop, rock, and soul tracks across decades from 1970 onward.

<iframe src="assets/danceability_by_genre.html" width="100%" height="500" frameborder="0"></iframe>

The trends in danceability differ across musical genres. Classical music generally exhibits lower average danceability, while latin music shows an overall increasing trend. Rock remains relatively stable compared with some of the other genres. These differences suggest that the overall changes in danceability may not be uniform across musical genres.

### Interesting Aggregate Table

To examine the representation of different musical genres over time, I created a pivot table displaying the number of tracks associated with each selected genre within each decade.

| Decade | Classical | Latin | Pop | Rock | Soul |
|---:|---:|---:|---:|---:|---:|
| 1920 | 529 | 0 | 0 | 1 | 103 |
| 1930 | 996 | 0 | 0 | 0 | 540 |
| 1940 | 4218 | 1 | 0 | 3 | 208 |
| 1950 | 5960 | 51 | 0 | 48 | 1900 |
| 1960 | 2600 | 122 | 22 | 4228 | 3705 |
| 1970 | 1070 | 763 | 83 | 9728 | 3230 |
| 1980 | 1656 | 1679 | 267 | 8102 | 1467 |
| 1990 | 1050 | 3610 | 724 | 5407 | 1089 |
| 2000 | 427 | 3661 | 2465 | 2380 | 429 |
| 2010 | 428 | 3774 | 6668 | 1975 | 153 |
| 2020 | 61 | 1507 | 1679 | 154 | 41 |

The table reveals substantial differences in genre representation across decades. Classical and soul music are more strongly represented in earlier decades, while pop and latin music become more prominent in later decades. Rock has its highest track count in the 1970s.

Several genres have very few or no observations before 1970, making comparisons of average danceability across genres less reliable during these earlier periods. This finding supports my decision to restrict the genre-specific trend visualization to 1970 onward.

Since a track may be associated with multiple genres, the counts across genre columns are not necessarily mutually exclusive.
