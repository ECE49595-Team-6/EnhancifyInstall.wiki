# Now Playing

<p align="center">
<img src="https://github.com/user-attachments/assets/d8c915df-07a6-4765-971f-461af872d37f" width="800">
</p>
This guide helps you in using Enhancify's Now Playing page. The Now Playing page allows users to view metrics of the currently playing song, get song recommendations, and discover their listening history.

***

# Page features

* [Song metrics](#song-metrics)
* [Song recommendations](#song-recommendations)
* [Metrics based recommendations](#metrics-based-recommendations)
* [Listening history](#listening-history)
* [Page settings](#page-settings)

# Song metrics

<p align="center">
     <img width="700" alt="Screenshot 2024-11-13 at 8 50 07 PM" src="https://github.com/user-attachments/assets/8684d249-c597-416d-84ed-0162d5937057">
</p>

The bottom section of the Now Playing page displays metrics of the currently playing song. Metrics are re-evaluated each time the user plays a new song. Users can remove metrics from the user interface in the settings menu.
<br>

Meaning of song metrics:
* **`Acousticness`**: A confidence measure from 0 to 100 of whether the track is acoustic. 100 represents high confidence the track is acoustic.
* **`Danceability`**: Danceability describes how suitable a track is for dancing based on a combination of musical elements including tempo, rhythm stability, beat strength, and overall regularity. A value of 0 is least danceable and 100 is most danceable.
* **`Energy`**: Energy is a measure from 0 to 100 and represents a perceptual measure of intensity and activity. Typically, energetic tracks feel fast, loud, and noisy.
* **`Instrumentalness`**: Predicts whether a track contains no vocals. The closer the instrumentalness value is to 100, the greater likelihood the track contains no vocal content.
* **`Key`**: The key the track is in. Integers map to pitches using standard [Pitch Class notation](https://en.wikipedia.org/wiki/Pitch_class). E.g. 0 = C, 1 = C♯/D♭, 2 = D, and so on. If no key was detected, the value is -1.
* **`Liveness`**: Detects the presence of an audience in the recording. Higher liveness values represent an increased probability that the track was performed live.
* **`Loudness`**: The overall loudness of a track in decibels (dB). Loudness values are averaged across the entire track and are useful for comparing relative loudness of tracks. Values typically range between -60 and 0 db.
* **`Mode`**: Mode indicates the modality (major or minor) of a track, the type of scale from which its melodic content is derived. Major is represented by 1 and minor is 0.
* **`Speechiness`**: Speechiness detects the presence of spoken words in a track. The more exclusively speech-like the recording (e.g. talk show, audio book, poetry), the closer to 1.0 the attribute value.
* **`Tempo`**: The overall estimated tempo of a track in beats per minute (BPM). In musical terminology, tempo is the speed or pace of a given piece and derives directly from the average beat duration.
* **`Valence`**: A measure from 0.0 to 1.0 describing the musical positiveness conveyed by a track. Tracks with high valence sound more positive (e.g. happy, cheerful, euphoric), while tracks with low valence sound more negative (e.g. sad, depressed, angry).

Descriptions of song metrics above were obtained from [Spotify](https://developer.spotify.com/documentation/web-api/reference/get-audio-features). For more in-depth descriptions, please visit [Spotify](https://developer.spotify.com/documentation/web-api/reference/get-audio-features).

# Song recommendations

<p align="center">
     <img width="720" alt="Screenshot 2024-11-14 at 3 44 55 PM" src="https://github.com/user-attachments/assets/8fda7d92-6df4-46c2-abf0-251c516b3757">
</p>
With Enhancify, users can obtain personalized song recommendations. Enhancify uses the listening history of users to generate song recommendations. Users can choose whether they want song recommendations to be based on previously listened to songs or artists. As the user plays more songs, the recommendations change.
<br> <br>
In the top right hand corner of the recommendations section, the label in green background displays the recommendation target. If the recommendation target says "songs", then recommendations are based on the previous 5 songs the user listened to. If the recommendation target says "artists", then recommendations are based on the previous 5 artists the user listened to. Users can change the recommendation target in the settings pop-up.

# Metrics based recommendations

<p align="center">
     <img width="700" alt="Screenshot 2024-11-14 at 3 57 21 PM" src="https://github.com/user-attachments/assets/9d60bf95-69e0-48f6-ac1e-6ec6dc1f14c3">
</p>

In addition to getting recommendations based on listening history, users can get recommendations based on song metrics. This feature allows users to select song metrics of the currently playing song. Then, the recommendation engine will provide song recommendations that have similar metric values to the song metrics selected by the user.
<br> <br>
Below are the steps for getting metrics based recommendations:

## 1. Select metrics

<p align="center">
     <img width="600" alt="Screenshot 2024-11-14 at 4 01 03 PM" src="https://github.com/user-attachments/assets/21b41972-5a3e-4636-a52c-78ec21cffe27">
</p>

Users can choose which metrics are used to generate song recommendations by clicking on metrics. The selected metrics will be highlighted.


## 2. Click recommendations by metrics button

<p align="center">
<img width="600" alt="Screenshot 2024-11-14 at 4 03 46 PM" src="https://github.com/user-attachments/assets/7b6b819d-b9e0-4ab0-8d50-397df8d95631">
</p>

The recommendations by metrics button contains is located above song metrics. It is a square button with a disk icon in the center.

## 3. Metrics based recommendations pop-up

<p align="center">
<img width="600" alt="Screenshot 2024-11-14 at 4 09 17 PM" src="https://github.com/user-attachments/assets/1b809888-0109-438f-9d42-fc348f675d2a">
</p>

After clicking on the disk icon, a pop-up should appear that will contain labels representing metrics the user selected and a list of tracks that have similar metrics to the metric values selected by the user.

# Listening history 🚧

This feature is under development

# Page settings

<p align="center">
     <img width="700" alt="Screenshot 2024-11-14 at 4 40 46 PM" src="https://github.com/user-attachments/assets/2efd28ca-cb82-4031-9261-fd2be507c26a">
</p>

The settings menu allows users to change the recommendation target and what metrics are displayed to the screen.
<br>

Users can change the recommendation target by clicking on the green button that says songs. After clicking the button, the recommendations will be re-evaluated so that they are based on the previous 5 artists listened to by the user.
<br>

Users can remove song metrics from the user interface by clicking on metrics labels. Invisible metrics have a grey background.

