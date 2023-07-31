All in all this project was very interesting to work on. Something that stood out was the fact, that it was always necessary to think about the Spotify API. Even in the early planning stages it was obvious, that only functionalities enabled by the API could be implemented. Especially the "Listening History" Tab of the application is not easy to implement, because Spotify does not provide any data for it. For that reason, this feature was not implemented in the scope of this university project, but it would be interesting to do so in the future.  
Another big part of our site, the statistics focusing on genres, is also not well supported by the Spotify API. According to the reference each song can return a string containing genres, but most songs are actually not categorized, meaning this string is usually empty. An Idea to still get genres for each song, would be to classify them with a neural network, after they are requested from the API, but this was out of scope for the project.  
Something else that became obvious, was the fact, that the prototyping phase of this project was very extensive. Looking back, it might have been possible to reduce the time spent on prototyping and focus more on the actual implementation.  
Also, this wiki only discusses the most interesting or important features, there are many things, that have been left out, for example the logo design.  
Furthermore, there are many features that still need implementation before Appollon can be called a finished product, these can be found in the Future Work section below. After these are implemented, Spotify can be requested to move the app into production mode, allowing all users to register without having to explicitly add them.

Future work
- data cleanup
	- delete playlists, if no user follows them anymore?
	- delete songs if they are in no playlists?
- storing images in blob storage (azure / aws bucket)


Playlists created by Spotify, that are different for each user, share the same id
for example top tracks for a user

