The Spotify API (Application Programming Interface, a deeper explanation can be found [here](#7)) has many different endpoints providing you with unique data. These range from general data about available genres to querying public playlists, getting recommendations or even user-specific data about their profile and playlists. Besides get methods, Spotify allows certain post-/ put- and delete methods. These perform actions such as removing/adding tracks to playlists or following/ un-following artists [[2]](#2)[[3]](#3).  

It is important to know, that some of these endpoints require different scopes. These scopes are essentially permissions that the user has to give the app to perform certain actions in behalf of them. For example, to get the liked songs of a user, the app needs the "user-library-read" scope to query the endpoint successfully [[4]](#4).  

Requesting a Spotify endpoint returns 1 of 4 specific status codes [[2]](#2):
- 200: OK - a successful request, the results will be returned
- 401: Unauthorized - the request either did not include user authorization or it included invalid ones
- 403: Forbidden - a successful request was sent, but the server refused to fulfill it 
- 429: Too Many Requests - the app sent too many requests to the API

Spotify's API implements a rate limit, limiting the amount of requests you can make in a 30 seconds time window. The exact number of allowed requests are not officially shared, but the API will start returning the 429 status code after too many requests. This has the consequence of not being able to retrieve any more data from the API for a maximum of 30 seconds. These rate limits also differ for Applications in development mode and those who applied for extended quota mode [[1]](#1), with ones in development mode having lower rate limits [[5]](#5).

The Spotify API implements paged requests. What this means, is, that most requests, that returns any number of items, require two parameters.  
The first one is the *offset*, which tells the API how many items should be skipped.
The second one is the *limit*, which tells the API how many items to return. The limit has a maximum value, that depends on the endpoint queried, but usually it is 50.  
Since it is important to understand this concept for the further read of this page, I
Since a more detailed explanation of the concept of pagination is out of scope for this project, a more in-depth document can be found [here](https://dev.to/pragativerma18/unlocking-the-power-of-api-pagination-best-practices-and-strategies-4b49)

### Endpoints
The application uses 6 main endpoints, which are query, to gain the data.  
First one being the `/me` endpoint. This one provides general information about the user, like their name and their profile picture. This one is queried right at the start, after the login process finished.  

An important concept to understand for the next endpoints is, that most endpoints require a body with a limit and an offset. These values are used to only return a specific amount of data, since playlists can contain only a couple or even multiple thousands of songs. The default limit is either 50 or 100 per request.  

Secondly, the `/me/playlists` endpoint retrieves data about a users playlists, including ones he created himself or those he is following. This endpoint only provides general information, like the title, the name of the creator, a cover link and more. This does not include any tracks yet, because these are obtained from the `/playlists/playlistId/tracks` endpoint.  

Another endpoint is `/artists`. This gets information about many artists, based on their ids, which are required in the body. Especially important for genres.  

The fifth is the `/me/tracks` endpoint. This one returns the liked songs of a user. While these seem like a normal playlist, they are handled a bit differently in the API. They are a collection of tracks and therefore don't have an overlying playlist or similar.  
The last one is the `/audio-features` endpoint. This one expects an array of `trackIds` and returns their corresponding audio features. These include information such as beats per minute, tempo or danceability.  

All of these endpoints can be seen and tested with your own data on the official [Spotify Web API](https://developer.spotify.com/documentation/web-api) page. Only restriction being, that you need a Spotify account [[6]](#6). 


### API Requests in the Application
The process of querying data from the API will be explained by the `getSavedTracks` function. It is responsible for retrieving the liked songs for a user.
Within the function the first thing to be checked, is, if there is a valid token. This token is required to authorize in each API request. This is achieved in the following way:
```typescript
const token = cookies().get("token")?.value;

  if (!token) {
    return "No token found";
  }
```

Next up is the first actual API call. This one is just to obtain the total amount of items that need to queried from the API, since paging is used here.  
This code snippet uses many different libraries and patterns. Axios is used to make easy API calls for node.js. In typescript, Axios takes a generic, which predefines its expected type. This type comes from Zod, which is important for the typesafety and makes Zod objects, that have inferable types. Here we use the get method, which requires an url. In this case, the url is  
`https://api.spotify.com/v1/me/tracks`.  
Furthermore, you have the option to pass a request body. Since the Spotify API is being requested, the headers with Authorization is required. Otherwise we would get the 401 response from the API, because our token is not valid. Params are also a know property in the request body object. the market is also required, which determines the targeted market for the request. This is important, because certain tracks are only available in certain countries.  
Now we have the limit and offset property. The limit determines how many tracks should be returned and the offset marks how many tracks should be skipped. Here we only want to have 1 track returned, so we use these values. 

```typescript
const apiCall = await axios.get<z.infer<typeof apiSavedTracksResponse>>(
    "https://api.spotify.com/v1/me/tracks",
    {
      headers: {
        Authorization: "Bearer " + token,
      },
      params: {
        market: "GE",
        limit: 1,
        offset: 0,
      },
    }
  );
```

For reference, the Zod object looks like this: 
```typescript
const apiSavedTracksResponse = z.object({
  limit: z.number(),
  offset: z.number(),
  total: z.number(),
  items: z.array(
    z.object({
      track: apiTrack,
    })
  ),
});
```
This pattern is often repeated among all Spotify API endpoints. They return an object with items, which is an array of your desired items and information about the request itself, like limit, offset and total items returned. 

In the following code snippet lies the main syntax of the function. It consists of a while-loop, that loops as long as there are still tracks to be queried. Next up, the calculations of how many tracks still need to be queried. If there are more than 50, the limit will be set to 50.  
Now the API request is send to Spotify again with the difference, that there are dynamic values transmitted every time. At the end, the data from the API is being pushed into an array using the spread operator and the current track count is increased.

```typescript
while (totalTrackCount > currentTrackCount) {
    const currentTrackLimit =
      totalTrackCount - currentTrackCount > 50
        ? 50
        : totalTrackCount - currentTrackCount;

    const res = await axios.get<z.infer<typeof apiSavedTracksResponse>>(
      "https://api.spotify.com/v1/me/tracks",
      {
        headers: {
          Authorization: "Bearer " + token,
        },
        params: {
          market: "GE",
          limit: currentTrackLimit,
          offset: currentTrackCount,
        },
      }
    );
    
    savedTracksArray.push(...res.data.items.map((items) => items.track));
    currentTrackCount += currentTrackLimit;
  }
```

Lastly, the newly retrieved data is checked, if it is of the correct type and that there are no required objects or properties missing. This is again done by using the Zod framework. If there are no errors with the data, the data is afterwards returned.

```typescript
const parsedData = savedTracks.safeParse(savedTracksArray);

  if (!parsedData.success) {
    console.log(parsedData.error);
    console.error(parsedData.error.flatten());
    return;
  }

  return parsedData.data;
```

## Terminology
<a id="api">[API]</a> An API is a set of rules that allow different applications to communicate with each other. It acts as a facilitator to enable developers to use functionalities and data of another application or service. The way an API functions, is as followed: 
Sending a request to an API (including headers and potentially a request body with parameters)    $\rightarrow$ API calls the underlying application for the data (if the request is valid)  
$\rightarrow$ data is sent to the API  
$\rightarrow$ response with the data is sent back to the requester  
A common example for an API would be various logins. For example Paypal when purchasing items [[8]](#8).

## References
<a id="1">[1]<a/> Spotify Docs [Quota Modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes) last accessed 21.07.2023  
<a id="2">[2]<a/> Spotify Docs [API Calls](https://developer.spotify.com/documentation/web-api/concepts/api-calls) last accessed 20.07.2023  
<a id="3">[3]<a/> Spotify Docs [Overview](https://developer.spotify.com/documentation/web-api) last accessed 21.07.2023  
<a id="4">[4]<a/> Spotify Docs [Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes) last accessed 21.07.2023  
<a id="5">[5]<a/> Spotify Docs [Rate Limits](https://developer.spotify.com/documentation/web-api/concepts/rate-limits) last accessed 21.07.2023  
<a id="6">[6]<a/> Spotify Web API Reference [Get Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/get-users-saved-tracks) last accessed 21.07.2023  
<a id="7">[7]<a/> Spotify Web API Reference [Get Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/get-users-saved-tracks)  
<a id="8">[8]<a/> IBM [What is an API?](https://www.ibm.com/topics/api) last accessed 24.07.2023