# The Evolution of Music Danceability Across Decades and Genres
## By Xiaotong Jiang ##
## Introduction
Music has evolved over the past century as musical styles, recording technologies, and listening perferences have changed. This project will investigate the following research Question: **How has the danceability of music changed over time, and do these trends differ across musical genres?** Understanding these trends may provide insight into the evolution of musical characteristics and how rhytmic patterns and musical preferences have changed over time.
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
