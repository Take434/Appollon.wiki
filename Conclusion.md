
## Future Work
The first features to be implemented, will be the ones described in the prototype. These include the __Listening Activity__, the __Personal Stats__ and an overhaul of the __Analyse your Playlist__ page to contain information about artists and possibly genres. Furthermore, the implementation of a blob storage is planned. The blob storage will contain the profile pictures of the users and the cover links from playlist, since their links might change. For this, the exact Spotify Developer Terms would need to be checked again, to ensure that the app is following the rules.  
After these are implemented, creating a recommendation page is planned. This would give the user an easy and user-friendly way to input different seed artists, tracks or genres to find songs, which they like. The Spotify app already has a very restricted recommendations feature, which shows tracks based on created playlists. Getting recommendations for other playlists is not possible.  

There are still bugs in the app. Some of the bigger issues include:  

Playlists, which are created by Spotify and are different for each user, have the same Spotify id but contain different songs for each user. An example of this would be the __Top Tracks of x__ playlist. At the moment it is not clear how these playlists can be identified, based on the Spotify API response. 

Performance. The process of gathering data from the API and storing it in the database can still be optimized. There is an extra API request being made, every time you query a paged result.  

The scales for the boxplots are still being worked on. They are not always correctly displayed and some, like the duration, still need updating.