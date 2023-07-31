### Targeted Audience

The project generally revolves around Spotify users. Depending on the interest of the person, they can use different features within the application. Like comparing their statistics with friends and family or getting an in-depth insight into their listening behavior, like genres and artists or more specific: a breakdown of their playlists audio features. The age of most Spotify users ranges from 18 to 34 with 55% back in March 2018 in USA [[5]](#5).  

Depending on the interest of the person, they can use different features within the application. Like comparing their statistics with friends and family or are interested

### What's the demand for it?

Spotify is the largest music streaming service in the world with a total of 515 million monthly active users at the start of 2023. This number consists of 210 million premium subscriptions and 305 million free accounts [[1]](#1). Adding onto this, is Spotify's steady increase in monthly active users across the past 8 years [[2]](#2).

Furthermore Spotify has a system called "Spotify Wrapped", which is a highlight of the users activity on Spotify at the end of the year. This feature contains statistics about a users most streamed tracks, favorite artists and popular playlists, supported by listening time. It also gives insights into unique tracks or genres, that they listened to [[6]](#6). Spotify Wrapped is a highly supported system by its users with more than 400 million social media posts featuring it in the first 3 days of its release last year, as described in a Sprout Blog [[3]](#3).

### Competition

There are already a handful of Apps, which contribute data about users listening behavior, e.g [Stats for Spotify](https://www.statsforspotify.com/) and [Spotify Track](https://spotifytrack.net/). These share many similarities like displaying top artists, top genres and top tracks. In this next section I want to further elaborate the features of **Stats for Spotify**.

Stats for Spotify has 4 main features:

1. Displaying your top tracks ![](images/StatsForSpotify_TopTracks.png)
	_source: [[4]](#4)_
2. Displaying your top artists ![](images/StatsForSpotify_TopArtists.png)
	_source: [[4]](#4)_
3. Displaying your top Genres ![](images/StatsForSpotify_TopGenres.png)
	_source: [[4]](#4)_
4. Displaying your recently played tracks ![](images/StatsForSpotify_RecentlyPlayed.png)
	_source: [[4]](#4)_

Furthermore it allows you to change the time period of your rankings between the last 4 weeks, the last 6 months and of all time.
This website enables simple usage of these 4 features and has a really basic design with the focus on the actual data. All of this data can be collected straight from the API without any processing, the only thing required for that, is the permission from the User.
If interested in the raw data, this is a great website for that.
What we didn't like about this website however is, that design was not in the developers' focus and it only supplies very generic data. The Spotify API offers much more data than this website displays, like:

1. information about genres for tracks and artists
2. audio features for tracks
3. recommendations based on artists/tracks/genres and said audio features

Due to this, the applications focus was heavily on the design part and on contributing more detailed data. At the time of writing this, the recommendations are not yet implemented, though it is something for the future.

### Why a website?
The application uses Nextjs newest experimental feature called server-actions. Since they were just recently released, they do not support a PWA (progressive web app). The application is built as a web app instead of a PWA mainly because of the experimental features from Nextjs. The server-actions lack in-depth documentations for building a PWA and there are other frameworks and libraries that offer better support. While most features of a PWA would be handy for our application, including an offline-modus and an app-like design


## References
<a id="1">[1]<a/> Spotify [Finances PDF](https://s29.q4cdn.com/175625835/files/doc_financials/2023/Shareholder-Deck-Q1-2023-FINAL.pdf) accessed on 20.07.2023  
<a id="2">[2]<a/> Statista [Spotify Monthly Active Users](https://www.statista.com/statistics/367739/spotify-global-mau/) accessed on 20.07.2023  
<a id="3">[3]<a/>
Sprout Blog by Katie Woods [Link](https://sproutsocial.com/insights/spotify-wrapped/) accessed on 25.07.2023  
<a id="4">[4]<a/>
Stats for Spotify [Images](https://www.statsforspotify.com/) accessed on 24.07.2023  
<a id="5">[5]<a/>
Statista [Spotify users by age in the U.S. 2018](https://www.statista.com/statistics/475821/spotify-users-age-usa/) accessed on 25.07.2023  
<a id="6">[6]<a/>
Spotify [Spotify Wrapped](https://newsroom.spotify.com/2022-wrapped/) accessed on 25.07.2023
