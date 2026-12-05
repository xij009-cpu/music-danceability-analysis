---
layout: default
title: "The Evolution of Music Danceability Across Decades and Genres"
description: "By Xiaotong Jiang"
permalink: /
---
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

## Assessment of Missingness

### NMAR Analysis

One column in the merged dataset that may be Not Missing at Random (NMAR) is `genres`. The probability of an artist's genre information being missing may depend on the actual genre of the artist. For example, artists associated with less widely recognized, niche, or difficult-to-classify musical genres may be less likely to have their genres documented.

If the probability of missingness depends on the unobserved genre itself, the missingness mechanism would be NMAR.

Additional information about Spotify's genre classification process, the availability of artist metadata, and whether artists have been reviewed for genre classification could help explain why genre information is missing. If these additional observed variables fully explain the missingness without requiring knowledge of the missing genre itself, the missingness could instead be considered Missing at Random (MAR).

### Missingness Dependency
Approximately 3.46% of the observations in the merged track-artist dataset contain missing follower information. Since an artist may be associated with multiple tracks, I aggregated the data by artist ID before conducting the permutation tests to avoid counting the same artist multiple times.

I investigated whether the missingness of `followers` depends on an artist's average track release year or average track energy. For each test, I randomly shuffled the missingness labels 10,000 times to generate an empirical null distribution while keeping the observed characteristics fixed.

#### Permutation Test 1: Release Year

**Null Hypothesis:** The distribution of artists' average track release years is the same regardless of whether follower information is missing.

**Alternative Hypothesis:** The distribution of artists' average track release years differs depending on whether follower information is missing.

**Test Statistic:** Absolute difference in mean release year between artists with and without missing follower information.

**Significance Level:** 0.05

**Observed Test Statistic:** 5.3359 years

**Empirical P-value:** 0.0

<iframe src="assets/followers_missingness_year.html" width="100%" height="500" frameborder="0"></iframe>

Artists with missing follower information had an average track release year of approximately 2001.31, compared with 1995.97 for artists with available follower information.

None of the 10,000 simulated test statistics were at least as extreme as the observed difference. Since the empirical p-value is below the significance level of 0.05, I reject the null hypothesis. There is statistically significant evidence that the missingness of follower information is associated with artists' average track release years.

#### Permutation Test 2: Energy

**Null Hypothesis:** The distribution of artists' average track energy is the same regardless of whether follower information is missing.

**Alternative Hypothesis:** The distribution of artists' average track energy differs depending on whether follower information is missing.

**Test Statistic:** Absolute difference in mean energy between artists with and without missing follower information.

**Significance Level:** 0.05

**Observed Test Statistic:** 0.003486

**Empirical P-value:** 0.0821

<iframe src="assets/followers_missingness_energy.html" width="100%" height="500" frameborder="0"></iframe>

Approximately 8.21% of the 10,000 simulated test statistics were at least as extreme as the observed difference. Since the p-value of 0.0821 is greater than the significance level of 0.05, I fail to reject the null hypothesis.

There is insufficient statistical evidence that the missingness of follower information depends on artists' average track energy. However, this does not establish that the two variables are independent.

#### Conclusion

Overall, the permutation tests provide statistically significant evidence that the missingness of follower information is associated with artists' average track release years, while there is insufficient evidence of an association with average track energy.

These findings suggest that follower information is unlikely to be Missing Completely at Random (MCAR), since its missingness is associated with an observed variable. However, these results alone cannot establish whether the underlying missingness mechanism is MAR or NMAR.


## Hypothesis Testing

To further investigate the relationship between release year and danceability, I conducted a hypothesis test comparing tracks released before 2000 with tracks released in or after 2000 among the five selected musical genres.

Since a track may belong to multiple genres, I removed duplicated track IDs to ensure that each track contributed only once to the hypothesis test. The resulting dataset contains 89,131 unique tracks.

### Hypotheses

**Null Hypothesis:** The distribution of danceability scores is the same for tracks released before 2000 and tracks released in or after 2000.

**Alternative Hypothesis:** Tracks released in or after 2000 have higher average danceability scores than tracks released before 2000.

**Test Statistic:** Difference in mean danceability between tracks released in or after 2000 and tracks released before 2000.

**Significance Level:** 0.05

I selected the difference in means as the test statistic because danceability is a quantitative variable, and my research question specifically compares the average danceability of two groups.

### Observed Results

| Release Period | Number of Tracks | Mean Danceability |
|---|---:|---:|
| Before 2000 | 64,218 | 0.469657 |
| 2000 or later | 24,913 | 0.614281 |

The observed difference in mean danceability is approximately 0.1446, indicating that more recently released tracks have higher average danceability scores in the selected dataset.

### Permutation Test

Under the null hypothesis, danceability scores are distributed in the same way regardless of release period. I randomly shuffled the release period labels while keeping the danceability scores unchanged.

I repeated this process 10,000 times and calculated the difference in mean danceability for each permutation to generate an empirical null distribution.

<iframe src="assets/hypothesis_test.html" width="100%" height="500" frameborder="0"></iframe>

**Observed Test Statistic:** 0.144624

**Empirical P-value:** 0.0

### Conclusion

None of the 10,000 simulated test statistics were greater than or equal to the observed test statistic. Since the empirical p-value is smaller than the significance level of 0.05, I reject the null hypothesis.

There is statistically significant evidence that tracks released in or after 2000 have higher average danceability scores than tracks released before 2000 among the five selected musical genres.

This result supports the overall trend observed in the exploratory data analysis. However, it does not establish that release year directly causes changes in danceability, since other factors, such as genre representation, may also contribute to the observed difference.


## Framing a Prediction Problem

### Prediction Problem

Based on the findings from the exploratory data analysis and hypothesis testing, I want to investigate whether musical characteristics can be used to predict a track's release period.

My prediction problem is a binary classification problem: predicting whether a track was released before 2000 or in or after 2000 using its audio characteristics.

### Response Variable

The response variable is `after_2000`, a boolean variable created from the release year.

- False: The track was released before 2000.
- True: The track was released in or after 2000.

I selected this response variable because the previous hypothesis test showed a statistically significant difference in average danceability between these two release periods. I want to further investigate whether audio characteristics can distinguish tracks from these periods.

### Evaluation Metric

I selected the F1 score as the primary evaluation metric because the dataset contains an unequal number of tracks from the two release periods.

| Release Period | Number of Tracks | Percentage |
|---|---:|---:|
| Before 2000 | 64,218 | 72.05% |
| 2000 or later | 24,913 | 27.95% |

Accuracy alone may be misleading because a model that always predicts the majority class could achieve approximately 72.05% accuracy without correctly identifying any tracks released in or after 2000.

The F1 score balances precision and recall for the positive class, which represents tracks released in or after 2000. I will also report accuracy as a secondary evaluation metric.

### Information Available at the Time of Prediction

At the time of prediction, I assume that the audio characteristics of a track are available, but its actual release date is unknown.

Therefore, I will use audio characteristics such as danceability, energy, acousticness, loudness, instrumentalness, and track duration as predictive features.

I will exclude release year, release date, and decade because these variables directly reveal the response variable and would result in data leakage.

## Baseline Model

### Model Description

For my baseline model, I used a Decision Tree Classifier to predict whether a track was released before 2000 or in or after 2000.

The baseline model uses two features:

| Feature | Variable Type | Description |
|---|---|---|
| `danceability` | Quantitative | How suitable a track is for dancing, measured on a scale from 0 to 1. |
| `energy` | Quantitative | The perceived intensity and activity of a track, measured on a scale from 0 to 1. |

The baseline model contains two quantitative features, zero ordinal features, and zero nominal features. Therefore, no categorical encoding is required. Feature scaling is also unnecessary because decision trees make predictions based on feature thresholds rather than distances between observations.

### Model Training

I split the dataset into a training set containing 80% of the observations and a testing set containing the remaining 20%.

| Dataset | Number of Tracks |
|---|---:|
| Training Set | 71,304 |
| Testing Set | 17,827 |
| Total | 89,131 |

I used a sklearn Pipeline containing a Decision Tree Classifier with a maximum depth of 3 and a random state of 42.

The maximum depth was restricted to keep the baseline model relatively simple and provide a starting point for evaluating the improvements made in the final model.

The model was fitted using only the training data and evaluated on the testing data.

### Model Performance

| Evaluation Metric | Score |
|---|---:|
| F1 Score | 0.4664 |
| Accuracy | 0.7627 |

The baseline model achieved an accuracy of approximately 76.27% and an F1 score of approximately 0.4664 on the testing set.

Although the accuracy is higher than the majority-class benchmark, the relatively low F1 score suggests that the model has difficulty identifying tracks released in or after 2000.

Since F1 score is my primary evaluation metric, I do not consider the baseline model's performance satisfactory. However, the results suggest that danceability and energy contain some useful information for predicting a track's release period.

In the final model, I will introduce additional audio characteristics, perform feature engineering, and tune the decision tree's hyperparameters to improve prediction performance.


## Final Model

### Additional Features

To improve the performance of my baseline model, I retained danceability and energy and introduced four additional quantitative audio features.

| Feature | Reason for Including |
|---|---|
| `acousticness` | Recording technologies and the use of acoustic versus electronic instruments may differ across release periods. |
| `loudness` | Changes in recording, mixing, and production techniques over time may influence the overall loudness of tracks. |
| `instrumentalness` | The prominence of instrumental music and vocals may vary across musical styles and release periods. |
| `duration_ms` | Track duration may reflect changes in recording formats, music distribution, and listening preferences over time. |

### Feature Engineering

In addition to the original audio characteristics, I engineered two new quantitative features.

#### Rhythmic Energy

Rhythmic Energy = Danceability × Energy

Danceability measures how suitable a track is for dancing, while energy measures its perceived intensity and activity.

Combining these two variables allows the model to capture tracks that are both highly danceable and energetic. This interaction may help distinguish release periods because rhythmic patterns, production styles, and the popularity of dance-oriented music have changed over time.

#### Acoustic-Instrumental Interaction

Acoustic-Instrumental Interaction = Acousticness × Instrumentalness

This feature captures tracks that have both high acousticness and high instrumentalness.

Older and newer tracks may differ in their use of acoustic instruments, electronic production, and vocals. Combining acousticness and instrumentalness allows the model to capture these characteristics together rather than considering them only individually.

These two engineered features were implemented using a FunctionTransformer within a sklearn Pipeline containing the Decision Tree Classifier.

The final model uses six original quantitative features and two engineered quantitative features, resulting in eight features in total.

### Hyperparameter Tuning

I retained the Decision Tree Classifier because it can capture nonlinear relationships between audio characteristics and release periods.

To improve the model while controlling its complexity, I tuned two hyperparameters:

| Hyperparameter | Values Tested | Best Value |
|---|---|---|
| `max_depth` | 3, 5, 10, 15, 20 | 10 |
| `min_samples_leaf` | 1, 10, 50, 100 | 1 |

The maximum depth controls how complex the decision tree can become. A shallow tree may underfit the data, while an excessively deep tree may overfit the training data.

The minimum number of samples per leaf controls the minimum number of observations required in a terminal node. Increasing this value may reduce overfitting by preventing the model from creating overly specific decision rules.

I used GridSearchCV with five-fold cross-validation and F1 score as the scoring metric to identify the best combination of hyperparameters using only the training data.

The best combination was a maximum depth of 10 and a minimum of 1 sample per leaf, achieving a mean cross-validation F1 score of approximately 0.7044.

### Final Model Performance

I trained and evaluated the final model using the same training and testing datasets as the baseline model to ensure a consistent comparison.

| Evaluation Metric | Baseline Model | Final Model | Improvement |
|---|---:|---:|---:|
| F1 Score | 0.4664 | 0.7112 | +0.2448 |
| Accuracy | 0.7627 | 0.8470 | +0.0843 |

The final model achieved an F1 score of approximately 0.7112 and an accuracy of approximately 84.70% on the testing set.

Compared with the baseline model, the final model improved the F1 score by approximately 52.5% relative to the baseline and increased accuracy by approximately 8.43 percentage points.

These results suggest that incorporating additional audio characteristics, engineering interaction features, and tuning the decision tree's hyperparameters collectively improved the model's ability to distinguish between the two release periods.

Although the final model performs substantially better than the baseline model, it still makes incorrect predictions. Musical characteristics may overlap across release periods, and audio features alone cannot perfectly determine when a track was released.


### Confusion Matrix

To further evaluate the performance of the final model, I created a confusion matrix comparing the actual and predicted release periods of tracks in the testing dataset.

<iframe src="assets/final_model_confusion_matrix.html" width="100%" height="500" frameborder="0"></iframe>

The final model correctly classified 11,740 tracks released before 2000 and 3,359 tracks released in or after 2000.

However, 1,093 tracks released before 2000 were incorrectly classified as tracks released in or after 2000, while 1,635 tracks released in or after 2000 were incorrectly classified as older tracks.

The model is better at correctly identifying tracks released before 2000 than tracks released in or after 2000. This difference suggests that there is still room for improvement, particularly in identifying more recently released tracks.


## Fairness Analysis

### Group Selection

To investigate the fairness of my final model, I examined whether the model performs differently for tracks with lower and higher danceability scores.

I selected danceability as the grouping variable because it is the primary musical characteristic investigated throughout this project and is also one of the features used in the prediction model.

I used the median danceability score of the training dataset, which is approximately 0.515, as the threshold for separating tracks into two groups.

- Group X: Tracks with low danceability.
- Group Y: Tracks with high danceability.

Using the median allows me to compare two groups with approximately equal numbers of observations.

### Evaluation Metric

I selected the F1 score as the evaluation metric for the fairness analysis, consistent with the primary evaluation metric used to evaluate the baseline and final models.

| Group | Number of Tracks | F1 Score |
|---|---:|---:|
| Low Danceability | 8,877 | 0.491228 |
| High Danceability | 8,950 | 0.774431 |

The observed results indicate that the final model performs better on tracks with higher danceability scores.

### Hypotheses

**Null Hypothesis:** The final model performs equally well for tracks with low and high danceability, and the observed difference in F1 scores is due to random chance.

**Alternative Hypothesis:** The final model performs worse for tracks with low danceability than for tracks with high danceability.

**Test Statistic:** Difference in F1 score between the high-danceability group and the low-danceability group.

**Significance Level:** 0.05

### Permutation Test

Under the null hypothesis, group membership is assumed to be exchangeable. I randomly shuffled the danceability group labels while keeping the actual and predicted release periods unchanged.

For each permutation, I calculated the F1 score for both groups and recorded the difference between their F1 scores.

I repeated this process 10,000 times to generate an empirical null distribution.

<iframe src="assets/fairness_analysis.html" width="100%" height="500" frameborder="0"></iframe>

**Observed Test Statistic:** 0.283203

**Empirical P-value:** 0.0

### Conclusion

None of the 10,000 simulated differences in F1 scores were greater than or equal to the observed difference.

Since the empirical p-value is smaller than the significance level of 0.05, I reject the null hypothesis.

There is statistically significant evidence that the final model performs worse on tracks with low danceability than on tracks with high danceability under the permutation test assumptions.

Although the final model improved substantially compared with the baseline model, its performance is not consistent across the two danceability groups.

One possible explanation is that higher danceability scores may provide more useful information for distinguishing tracks released in or after 2000. Differences in the proportion of tracks from each release period within the two groups may also influence their F1 scores.

Further investigation would be necessary to determine the reasons for this performance difference.
