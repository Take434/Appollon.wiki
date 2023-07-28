

TODO: Rate limit 429

## Endpoints

The Spotify API has many different endpoints providing you with unique data. These range from general data about available genres to querying public playlists or getting recommendations or even user-specific data about their profile and playlists. Besides get methods, Spotify allows certain post-/put- and delete methods. These perform actions such as removing/adding tracks to playlists or following/unfollowing artists. An important notice is, that some of these endpoints require different scopes. These scopes are essentially permissions that the user has to give the app to perform certain actions in behalf of them. For example, to get the liked songs of a user, the app needs the "user-library-read" scope to query the endpoint successfully. 

Now for the actual Endpoints. In our application we have 6 main endpoints, which we query, to gain the data.  
First one being the "/me" endpoint. This one provides us the general information about the user, like their name and their profile picture. This one is queried right at the start, after the login process finished.  
An important concept to understand for the next endpoints is, that most endpoints require a body with a limit and an offset. These values are used to only return a specific amount of data, since playlists can contain only a couple or even multiple thousands of songs. The default limit is either 50 or 100 per request. More of this will be discussed once we start to talk about an endpoint in-depth.  
Secondly, the "/me/playlists" endpoint retrieves us data about a users playlists, including ones he created himself or those he is following. This endpoint only provides general information, like the title, the name of the creator, a cover link and more. This does not include any tracks yet, because these are obtained from the following endpoint "/playlists/*playlistId*/tracks".  
Another endpoint is "/artists". This gets information about many artists, based on their ids, which are required in the body. Especially important for genres.  
The fifth is the "/me/tracks" endpoint. This one returns the liked songs of a user. While these seem like a normal playlist, they actually are handled a bit differently in the API. They are a collection of tracks and therefore don't have an overlying playlist or similar.  
Last but not least, the "/audio-features" endpoint. This one expects an array of trackIds and returns their corresponding audio features. These include information such as beats per minute, tempo or danceability.  
All of these endpoints can be seen and tested with your own data on the official [Spotify Web API](https://developer.spotify.com/documentation/web-api) page. Only restriction being, that you need a Spotify account. 

Now about the coding part. The process of querying data from the API will be explained through the function, responsible for retrieving the liked songs by a user.
Within the function *getSavedTracks* the first thing to be checked is, if there is a valid token. This token is required to authorize in each API request. This is done in the following way:
```typescript
const token = cookies().get("token")?.value;

  if (!token) {
    return "No token found";
  }
```
## Terminology
<a id="api">API</a> Application Interface  
Reference https://www.ibm.com/topics/api

(Playlists/audio features/artists/tracks/playlistItems/me)