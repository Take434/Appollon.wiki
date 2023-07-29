The main functionality of Appollon is the visualization of the users Spotify Data. This page aims to explain the why and how Box-Whisker-Plots were chosen to represent the audio features of songs.

## What is a boxplot?
Boxplots are graphs used to represent a data set's  

- minimum  
	the lowest data point in the set excluding outliers
- maximum  
	the highest data point in the set excluding outliers
- median  
	the middle value in the data set
- first quartile  
	the median of the lower half of the data set
- third quartile  
	the median of the upper half of the data set
- interquartile range  
	the distance between the upper and lower quartiles  

Further information on boxplots can be found [here](https://en.wikipedia.org/wiki/Box_plot) and [here](https://builtin.com/data-science/boxplot).
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\boxplot_parts.jpg)  
_Different parts of a boxplot | image Michael Galarnyk taken from [[1]](#1)_  

## Advantages of boxplots
Boxplots can easily handle large amounts of data, because it is represented by the key metrics mentioned above [[2]](#2). This is particularly important, because it is unclear how many songs are in the playlists of users.  Furthermore, just like histograms, boxplots provide a clear summary of a data set in a visual way, making it easy to compare data [[2]](#2). This is important, because a major use-case of Appollon is the comparison of playlists and personal statistics, as discussed on [market analysis](Market%20Analysis.md). Another advantage boxplots provide is the representation of outliers, which are often omitted in other graphs [[2]](#2).

## Disadvantages of boxplots
While there was no official beta-testing, multiple possible users who viewed the site or prototype during different stages of development gave the feedback that the boxplots were not intuitive. Empirical evidence also suggests that boxplots are often misinterpreted [[3]](#3).  

To avoid users not knowing how to read the boxplots representing their data, a section on the about page was added, explaining how the boxplots should be interpreted.  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\about_read_plots.png)  
_Screenshot of the about page detailing how to read the boxplots_

## Implementing the boxplots
While there are some react libraries providing boxplot components (e. g. [this](https://www.react-graph-gallery.com/boxplot), [this](https://apexcharts.com/react-chart-demos/box-whisker-charts/basic/)) none of these fit the use case of Appollon. Therefore it was decided to write a boxplot component from scratch.  
The approach chose was to first normalize the data, then calculate all the statistics and use those to render an SVG. There were several challenges to overcome with this, a very detailed summary of the implementation can be found [in this comment](https://github.com/Take434/Appollon/issues/8#issuecomment-1613746360).  

There are a few different types of this boxplot component to help in different use-cases:  

### Base function  
The basic boxplot function takes in props containing styling data and statistical data and then displays those using SVG.
```tsx
const BoxPlot = (props: StylingProps & StatisticalBoxPlotProps) => {
return (
    <div className="w-full">
      <svg width={props.svgWidth} height={props.svgHeight}>
        <line
          x1={`${props.lowerWhisker}%`}
          y1="0%"
          x2={`${props.lowerWhisker}%`}
          y2="60%"
          stroke={props.textColor}
          strokeWidth="2"
        />
        [...]
      </svg>
    </div>
  );
};
```

### Data calculation function
This calculates the values needed to display a boxplot from a provided array of data.
```ts
const calculateData = (
  data: number[],
  scale: number[],
  svgWidth: number,
  svgHeight: number
) => {

	...
	
	return {
    median: data[Math.floor(data.length / 2)],
    q1: q1,
    q3: q3,
    lowerWhisker: lowerWhisker,
    upperWhisker: upperWhisker,
    outliers: data.filter((x) => x < lowerWhisker || x > upperWhisker),
    svgWidth: svgWidth,
    svgHeight: svgHeight,
    scaleStep: 92 / (scale.length - 1),
    offset: offset,
    scale: scale,
  };
};
```

### Boxplot without popover  
This component takes in raw data, calls the calculation function and displays it using the Boxplot component from above.
```tsx
export const BoxPlotWithoutPopover = (props: StylingProps & DataProps) => {
  const stats = calculateData(
    props.data,
    props.scale,
    props.svgWidth,
    props.svgHeight
  );
  return <BoxPlot {...{ ...stats, ...props }} />;
};
```
Calling this component like this:
```tsx
<BoxPlotWithoutPopover
  data={[
	2.323, 2, 4, 2, 1.43, 2.12, 5.323, 1.123, 2.234, 3.092, 2.32, 3.23,
	2.32,
  ]}
  scale={[1, 2, 3, 4, 5, 6, 7]}
  textColor={theme.extend.colors.textDark}
  boxColor={theme.extend.colors.primary}
  medianColor={theme.extend.colors.textLight}
  svgHeight={100}
  svgWidth={384}
/>
```
Produces the following  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\boxplot_without_popover.png)  
_Screenshot of a basic boxplot_

### Boxplot with popover  
This component adds a Popover panel triggered by clicking the boxplot which displays the median, lower- and upper whisker, the amount of outliers and two quartiles.
```tsx
export const BoxPlotWithPopover = (props: StylingProps & DataProps) => {
  ...
  return (
	<Popover className="relative">
      <Popover.Button className="focus:outline-none">
        <BoxPlot {...{ ...stats, ...props }} />
      </Popover.Button>

      <Popover.Panel>
        <Popover.Button className="absolute z-10 w-full top-0 ...">
          <div className="grid grid-cols-2 justify-items-start">
            <p className="col-span-2 justify-self-center">Stats:</p>
            <p>left whisker: {stats.lowerWhisker}</p>
            <p>right whisker: {stats.upperWhisker}</p>
            <p>q1: {stats.q1}</p>
            <p>q3: {stats.q3}</p>
            <p>median: {stats.median}</p>
            <p>amount of outliers: {stats.outliers.length}</p>
          </div>
        </Popover.Button>
      </Popover.Panel>
    </Popover>
  );
};
```
This component is called in the same way as the one without popover, the popover has not yet been styled properly, currently it looks as follows:  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\boxplot_with_popover.png)  
_Screenshot of a boxplot with active popover_

### Boxplot for pre-calculated data  
In comparison to the other boxplot components this one directly takes in the values needed for the creation of the SVG, eliminating the need to pass in the whole dataset. This is necessary because otherwise the backend would have to send all audio-features for all songs in a playlist, which would increase loading time dramatically. With this it is possible to calculate the needed values on the server. Currently it only returns the basic boxplot component, but there will probably be some more operations, that will take place in this wrapper, which is why it seemed appropriate to already create it.
```tsx
export const PreCalculatedBoxPlot = (
  props: StylingProps & StatisticalBoxPlotProps
) => {
  return <BoxPlot {...props} />;
};
```
This component is called like this:  
```tsx
<PreCalculatedBoxPlot
  {...{
	...data,
	textColor: theme.extend.colors.textDark,
	boxColor: theme.extend.colors.primary,
	medianColor: theme.extend.colors.textLight,
	svgHeight: 100,
	svgWidth: 384,
  }}
/>
```
The output visualization does not differ from the boxplot without popover.

## Resources
<a id="1">[1]</a> Brennan Whitfield, 2023 [Understanding Boxplots](https://builtin.com/data-science/boxplot) accessed 28.07.2023  
<a id="2">[2]</a> Alice Ladkin, 2018 [Advantages & Disadvantages of a Box Plot](https://sciencing.com/create-boxplot-chart-5858878.html) accessed 28.07.2023  
<a id="3">[3]</a> Stephanie Lem et. al, 2012 [The heuristic interpretation of box plots](https://www.sciencedirect.com/science/article/abs/pii/S0959475213000029) accessed 28.07.2023  

## Improvement Ideas 
- continually load the data into a histogram
- this can then be displayed as a boxplot
- when more data is loaded, the histogram and boxplot update
## First Deployment Idea
The Idea was to have the deployment of our app done in Microsoft Azure.

## Testing cool sources
this is actually something to consider when testing citation [[1]](#1)

## Problems with azure
- the Static Web App didnt suit our needs/didnt work
- Deployment using Docker
	- Problems getting the docker image because of pnpm
	- deploying to ghcr worked well enough
	- connecting to azure required additional steps
		- had to create an application in the application registry
		- connect this application to my subscription
		- give the application Collaborator access
		- Use the Application Credentials in the Github action
	- deploying to azure does not work
		- For some reason it the image seems to be corrupted or not functional
			- the container remains stuck in a waiting state
			- this means that the image is broken
		- There might be problems when pulling from GHCR
	- interesting problem ENOTFOUND
		- this seems to be caused by experimental fetch? https://github.com/ajnart/homarr/pull/976
- Deployment on vercel




## References
<a id="1">[1]</a>
This is a very cool source
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\AppollonLogo.svg)  
_Appollon Logo, created by Tim_

---
This wiki aims to explain Appollon, a project which was developed in the context of a course at the university.
It will give an overview over the project, explain for whom the website was developed, discuss the prototyping / design choices and explain some of the more interesting technical details.

## What is Appollon
This project aims to visualize a users Musical Preferences.  
In order to achieve this, it utilizes the Spotify API, meaning that a Spotify account is required for the app to function.  
Currently the following features are implemented: 
- login with your Spotify account
- view the playlists on your account
	- analyze these playlists, showing the average features of the songs in it

The following will be implemented in the near future:
- View your personal stats from a specified time span

There are more things that need implementation before the app can move on from pre-release stage, these will be discussed in the [Conclusion](Conclusion.md).

## Scope of the University Project
The Project took place over the span of approximately 4 months, therefore the focus was not on creating a finished product. Instead the task was pretty open and let the students choose in which aspects of the project they wanted to invest more time.  
In the case of Appollon the focus is prototyping as well as actual implementation and deployment. Because of this, the market analysis is less detailed and no beta testing or studies were conducted.

### Workload distribution
Appollon is implemented by two students, Jonas (HappyChickenESL on Github) and Tim (Take434). Very detailed information about the  division of work concerning implementation can be viewed in this repo, but that does not include graphics, prototyping and research. The following is an estimate.
- idea generation / brainstorming (both)
- market analysis (Jonas)
- Prototyping (Tim)
- Implementation
	- Backend (Jonas)
		- Database
		- Spotify API Communication
	- Frontend (Tim)
		- Data Visualization
		- implementing the prototype with Next.js
- Deployment (Tim)

Appollon is dependent on a users Spotify account, all data used by the app is supplied by Spotify. This necessitates a login into the users Spotify account through the app. In order to achieve this, Spotify implements the OAuth 2.0 authorization framework [[2]](#2)[[#1]](#1), which specifies how third party applications should obtain limited access to an HTTP service on the behalf of the resource owner [[1]](#1).  

## OAuth 2.0
The detailed specifications of the OAuth 2.0 authorization framework can be found in the request for comment [[1]](#1), the following aims to give a general overview of the login process.  

As discussed in [1.2 Protocol Flow of the RFC](https://datatracker.ietf.org/doc/html/rfc6749#section-1.2), the following steps are necessary to access a resource (Spotify data) on a users behalf:   

- The client (Appollon in this case) has to acquire permission to access the resource (Spotify Data) from the user through an authorization grant
- The client then requests an access token from the authorization server (Spotify) using the grant
- It can then access the protected resource (Spotify Data) on the resource server (Spotify) while supplying the access token  

![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\OAuth_abstract_flow.png)  
_Abstract Protocol Flow from [here](https://datatracker.ietf.org/doc/html/rfc6749#section-1.2)_

## Spotify's Implementation
Spotify allows for four different OAuth flows, depending on the use case [[2]](#2). Since Appollon is a long-running application and the user should grant permission only once, the authorization code flow [[3]](#3) is recommended by Spotify [[2]](#2). The other OAuth flows are not important for the scenario of Appollon [[2]](#2) and will not be discussed further.  

The important benefit of the authorization code flow is that users only have to give permission once, after that the application can keep accessing the necessary data without the user having to interfere [[3]](#3). The following graphic from the Spotify Docs illustrates how this works.  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\spotify-auth-code-flow.png)  
_authorization code flow from [[3]](#3)_  

- Appollon request authorization data from Spotify, providing the scopes that should be accessed
- Spotify prompts the user to login and grant permission
- Appollon gets a code back from the user, which is used to request an access and refresh token from Spotify
- The access token is used by Appollon to make requests
- If the access token has expired the refresh token can be used to request a new one from Spotify  

The detailed implementation in Appollon is discussed in the [Spotify Authentication Issue](https://github.com/Take434/Appollon/issues/5). It includes more technical detail and discusses which parameters have to be included in the requests to Spotify.

## Users in Appollon
After a user has logged in through the OAuth authorization flow described above, Appollon requests information about the user, such as their Spotify user id, email and profile picture. This information is then used to either create a new user in the database or find the user in Appollon's database in order to update their tokens.  

The access token is set as a cookie for the user, providing an easy way to identify which user is making requests to the server. If Spotify responds with the HTTP Status Code 401 this indicates, that the access token has expired [[4]](#4). In that case the refresh token is retrieved from the database and used to request a new access token which is then updated in the cookies and database.

## References
<a id="1">[1]</a> D. Hardt, Ed. 2012 [The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749) accessed 28.07.2023  
<a id="2">[2]</a> Spotify Docs [Authorization](https://developer.spotify.com/documentation/web-api/concepts/authorization) accessed 28.07.2023  
<a id="3">[3]</a> Spotify Docs [Authorization Code Flow](https://developer.spotify.com/documentation/web-api/tutorials/code-flow) accessed 28.07.2023  
<a id="4">[4]</a> Spotify Web API Reference [Get Current User's Profile](https://developer.spotify.com/documentation/web-api/reference/get-current-users-profile) accessed 28.07.2023  
### Targeted Audience

The project generally revolves around Spotify users. The type of person can depend on whether they simply want to share their statistics with friends and family or are actually interested in getting an in-depth insight into their listening behavior, like genres/artists or more specific: a breakdown of their playlists audio features. The age of most Spotify users ranges from 18 to 34 with 55% back in March 2018 in USA [[5]](#5)

### What's the demand for it?

Spotify is the largest music streaming service in the world with a total of 515 million monthly active users at the start of 2023. This number consists of 210 million premium subscriptions and 305 million free accounts [[1]](#1). Adding onto this, is Spotifys steady increase in monthly active users across the past 8 years [[2]](#2).

Furthermore Spotify has a system called "Spotify Wrapped", which is a highlight of the users activity on Spotify at the end of the year. This feature contains statistics about your most streamed tracks, favorite artists and popular playlists, supported by listening time. It also gives insights about unique tracks or genres, that you listened to [[6]](#6).  Spotify Wrapped is a highly supported system by its users with more than 400 million social media posts featuring it in the first 3 days of its release last year, as described in a Sprout Blog [[3]](#3).

### Competition

There are already a handful of Apps, which contribute data about users listening behavior, e.g [Stats for Spotify](https://www.statsforspotify.com/) and [Spotify Track](https://spotifytrack.net/). These share many similarities like displaying top artists, top genres and top tracks. In this next section I want to further elaborate the features of **Stats for Spotify**.

Stats for Spotify has 4 main features:

1. Displaying your top tracks ![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\StatsForSpotify_TopTracks.png)
2. Displaying your top artists ![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\StatsForSpotify_TopArtists.png)
3. Displaying your top Genres ![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\StatsForSpotify_TopGenres.png)
4. Displaying your recently played tracks ![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\StatsForSpotify_RecentlyPlayed.png)
source: [[4]](#4)

Furthermore it allows you to change the time period of your rankings between the last 4 weeks, the last 6 months and of all time.
This website enables simple usage of these 4 features and has a really basic design with the focus on the actual data. All of this data can be collected straight from the API without any processing, the only thing required for that, is the permission from the User.
If interested in the raw data, this is a great website for that.
What we didn't like about this website however is, that design was not in the developers' focus and it only supplies very generic data. The Spotify API offers much more data than this website displays, like:

1. information about genres for tracks and artists
2. audio features for tracks
3. recommendations based on artists/tracks/genres and said audio features

Due to this, our applications focus was heavily on the design and on contributing more detailed data. At the time of writing this, the recommendations are not yet implemented, though it is something for the future.

### Why a website?


## References
<a id="1">[1]<a/>
Spotify Finances pdf
[Link](https://s29.q4cdn.com/175625835/files/doc_financials/2023/Shareholder-Deck-Q1-2023-FINAL.pdf)  
<a id="2">[2]<a/>
Spotify monthly active users by statista
[Link](https://www.statista.com/statistics/367739/spotify-global-mau/)  
<a id="3">[3]<a/>
Sprout Blog by Katie Woods
[Link](https://sproutsocial.com/insights/spotify-wrapped/)  
<a id="4">[4]<a/>
Stats for Spotify Images
[Link](https://www.statsforspotify.com/)
<a id="5">[5]<a/>
User Statistics Age Spotify
[Spotify users by age in the U.S. 2018 | Statista](https://www.statista.com/statistics/475821/spotify-users-age-usa/)
<a id="6">[6]<a/>
Spotify about
[Spotify Wrapped](https://newsroom.spotify.com/2022-wrapped/)

The next stage in the development progress is the creation of high fidelity prototypes with respect to colors and definitive layout decisions _CITATION NEEDED_. This is also achieved in Figma by using the wireframes as a basis and adding color, icons and actual images. For Appollon, two high fidelity prototypes were created with different colors and wireframes for some of the pages to make a direct comparison possible.

### First Design
The goal of this design is a light, modern look. This is already present in the wireframe with the rounded corners and layout decisions but it is necessary to chose the colors to fit this aesthetic _CITATION NEEDED_.

#### Colors
The first design focuses on a light color scheme with pastel accents. Violet serves as a primary color with a greyish blue being the secondary color. the background is white. This is the color palette created for the design, with many pastel colors fitting the scheme, the actual design only utilizes a few of these, but it is good to have several colors that can be used for messages an such _CITATION NEEDED_. 
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\first_design_colors.png)  
_screenshot of color palette for first design_  

#### Prototype
The prototype using these colors looks like this, an interactive version can be found [here](https://www.figma.com/proto/4vLbYgGMmYkaR9V2ubhHF7/Untitled?page-id=32%3A2&type=design&node-id=49-575&viewport=1015%2C217%2C0.33&t=RGAPErDWaHv070zd-1&scaling=min-zoom&starting-point-node-id=49%3A575&mode=design).
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\first_design_prototype.png)  
_screenshot of first design_  
The colors violet, white and blueish gray were chosen because of the contrast between white and violet. Blueish gray can serve as a great secondary color here, because there is enough contrast between violet and also white and it fits the color scheme nicely.  
The two images on the first and second page are free images from [pexels](https://pexels.com), their [licensing](https://www.pexels.com/license/) states, that these images can be used without any restrictions.

### Second Design
In contrast to the first design this prototype aims to follow the current notion of dark color themes _CITATION NEEDED_. It also utilizes a different login page and there were some changes made to the homepage.

#### Colors
As mentioned above this design uses a darker color as the background, which means, that the primary and secondary colors have to be light enough to create a high contrast.
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\second_design_colors.png)  
_screenshot of color palette for second design_  
The background is a linear gradient starting at a dark blue and getting lighter. The primary color is a pink with the secondary color being a dark red. The shades between these two colors are used in the graphs.

#### Prototype
There is no interactive version of this prototype.
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\second_design_prototype.png)  
_screenshot of second design_  
Because it was decided, that this design would be implemented it also includes a loading page.  
Another important difference to the first design is the homepage, which now includes the users Spotify profile picture instead of a stock image. Because of this the layout had to be changed, as the profile picture is perfectly square and would not have fit with the layouts from the wireframing stage.

## Resources
All images on this page are screenshot of our own work.
J. Detand, R. Bastiaens, B. Grimonprez and O. Rysman describe prototyping as any technique that can translate an idea into something concrete [[1]](#1). This also means, according to them, that "[any] prototype (...) has a specific objective/goal" ([[1](#1)] page 1). They go on to explain, that a prototype is meant to "better understand the complexity of a design" ([[1](#1)] page 2). While this study is not specifically focused on software development, the definition describes the goal of prototyping in UI design very well. It is important to better understand the complex design of a website and refine it to really fit a clients needs ([[2]](#2) section 2.1.3).

## Functionalities
To start developing an app it is necessary to have a clear idea of the wanted functionalities _CITATION NEEDED_ Therefore the first step is to brainstorm different features that should be implemented in Appollon. This was done together and simply written down as a short list. The asterisks indicate which features should have priority. 
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\AppollonFeatureList.png)
(planned features, screenshot)  
During this step it is import to keep the [Spotify API](spotifyApi) in mind, because it provides the data. It is not possible to implement any features, if the API does not offer the needed data. 

## Information architecture
When developing any application, the information architecture is essential to the user experience _CITATION NEEDED_. In the case of Appollon it was decided that the following features would be implemented
- personal statistics
	- overview over the top tracks
	- users top genres
- playlist statistics
	- different genres in playlist
	- artists in playlist
	- audio features of songs in playlist
- listening history  
Furthermore a login page, a home page and a loading screen would be needed.

There is already a hierarchy apparent here. "Personal Statistics", "Playlist Statistics" and "Listening History" are the most general categories the features can be grouped in. 

## Navigation
Due to the nature of the information architecture the navigation is pretty simple to conceptualize each of the categories will be its own page.  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_navbar.png)  
(wireframe for the nav-bar, screenshot)  
The pages are, in order: home, personal statistics, playlist overview and history.  
from the playlist overview page it will be possible to select the different playlists to analyze.  
As shown above the currently selected page will be highlighted by being moved up and having a circle around it.

## Wireframing
The wireframing part of the prototyping process has its own wiki page, read more about it [here](wireframing).

## Prototypes
The actual prototypes for Appollon can be found [on this wiki page](prototypes).

## Conclusion
The prototyping process is a very important part of the overall development of any application or website and it definitely made the actual implementation of Appollon much easier.  
It helped to decide on layouts, colors and even before that, was very important to decide on the features of the site as a whole.


## More material

Prototyping
- https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=cf6cf251be13f7fbdd45c6deb4d94c565c25db32
- https://www.researchgate.net/publication/283327322_Prototype_development_in_mobile-learning_design_research
- https://www.mockplus.com/blog/post/prototyping-method
- https://www.andromo.com/blog/how-to-prototype-mobile-apps/

Information Architecture
- https://www.uxmatters.com/mt/archives/2020/05/the-importance-of-information-architecture-to-ux-design.php
- https://link.springer.com/article/10.1007/s12008-020-00697-2
- https://www.browserstack.com/guide/importance-of-information-architecture

## References
All images on this page are screenshots of our own work.
<a id="1">[1]</a> Jan Detand et. al 2010 [The role of prototyping in product development](https://www.researchgate.net/publication/240045178_The_role_of_prototyping_in_product_development)  accessed on 24.07.2023  
<a id="2">[2]</a> Carfagni, M., Fiorineschi, L., Furferi, R. _et al._ [Usefulness of prototypes in conceptual design: students’ view. _Int J Interact Des Manuf_ **14**, 1305–1319 (2020)](https://link.springer.com/article/10.1007/s12008-020-00697-2) accessed on 24.07.2023  


### General
The Spotify API has many different endpoints providing you with unique data. These range from general data about available genres to querying public playlists, getting recommendations or even user-specific data about their profile and playlists. Besides get methods, Spotify allows certain post-/put- and delete methods. These perform actions such as removing/adding tracks to playlists or following/unfollowing artists [[2]](#2), [[3]](#3).  

It is important to know, that some of these endpoints require different scopes. These scopes are essentially permissions that the user has to give the app to perform certain actions in behalf of them. For example, to get the liked songs of a user, the app needs the "user-library-read" scope to query the endpoint successfully [[4]](#4).  

Requesting a Spotify endpoint returns 1 of 4 specific status codes [[2]](#2):
- 200: OK - a successful request, the results will be returned
- 401: Unauthorized - the request either did not include user authorization or it included invalid ones
- 403: Forbidden - a successful request was sent, but the server refused to fulfill it 
- 429: Too Many Requests - the app sent too many requests to the API

Spotifys API implements a rate limit, limiting the amount of requests you can make in a 30 seconds time window. The exact number of allowed requests are not officially shared, but the API will start returning the 429 status code after too many requests. This has the consequence of not being able to retrieve any more data from the API for a maximum of 30 seconds. These rate limits also differ for Applications in development mode and those who applied for extended quota mode [[1]](#1), with ones in development mode having lower rate limits [[5]](#5).

The Spotify API implements paged requests. What this means, is, that most requests, that returns any number of items, require two parameters.  
The first one is the *offset*, which tells the API how many items should be skipped.
The second one is the *limit*, which tells the API how many items to return. The limit has a maximum value, that depends on the endpoint queried, but usually it is 50.  
Since it is important to understand this concept for the further read of this page, I
Since a more detailed explanation of the concept of pagination is out of scope for this project, a more in-depth document can be found [here](https://dev.to/pragativerma18/unlocking-the-power-of-api-pagination-best-practices-and-strategies-4b49)

### Endpoints
The application uses 6 main endpoints, which are query, to gain the data.  
First one being the "/me" endpoint. This one provides general information about the user, like their name and their profile picture. This one is queried right at the start, after the login process finished.  

An important concept to understand for the next endpoints is, that most endpoints require a body with a limit and an offset. These values are used to only return a specific amount of data, since playlists can contain only a couple or even multiple thousands of songs. The default limit is either 50 or 100 per request.  

Secondly, the "/me/playlists" endpoint retrieves data about a users playlists, including ones he created himself or those he is following. This endpoint only provides general information, like the title, the name of the creator, a cover link and more. This does not include any tracks yet, because these are obtained from the "/playlists/*playlistId*/tracks" endpoint.  

Another endpoint is "/artists". This gets information about many artists, based on their ids, which are required in the body. Especially important for genres.  

The fifth is the "/me/tracks" endpoint. This one returns the liked songs of a user. While these seem like a normal playlist, they are handled a bit differently in the API. They are a collection of tracks and therefore don't have an overlying playlist or similar.  
The last one is the "/audio-features" endpoint. This one expects an array of trackIds and returns their corresponding audio features. These include information such as beats per minute, tempo or danceability.  

All of these endpoints can be seen and tested with your own data on the official [Spotify Web API](https://developer.spotify.com/documentation/web-api) page. Only restriction being, that you need a Spotify account [[6]](#6). 


### API Requests in the Application
The process of querying data from the API will be explained by the *getSavedTracks* function. It is responsible for retrieving the liked songs for a user.
Within the function the first thing to be checked, is, if there is a valid token. This token is required to authorize in each API request. This is achieved in the following way:
```typescript
const token = cookies().get("token")?.value;

  if (!token) {
    return "No token found";
  }
```

Next up is the first actual API call. This one is just to obtain the total amount of items that need to queried from the API, since paging is used here.  
This code snippet uses many different libraries and patterns. Axios is used to make easy API calls for node.js. In typescript, Axios takes a generic, which predefines its expected type. This type comes from Zod, which is important for the typesafety and makes Zod objects, that have inferable types. Here we use the get method, which requires an url. In this case, the url is  
"https://api.spotify.com/v1/me/tracks".  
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
<a id="api">API</a> Application Interface  
Reference https://www.ibm.com/topics/api

## References
<a id="1">[1]<a/> Spotify Docs [Quota Modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)  
<a id="2">[2]<a/> Spotify Docs [API Calls](https://developer.spotify.com/documentation/web-api/concepts/api-calls)  
<a id="3">[3]<a/> Spotify Docs [Overview](https://developer.spotify.com/documentation/web-api)  
<a id="4">[4]<a/> Spotify Docs [Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes)  
<a id="5">[5]<a/> Spotify Docs [Rate Limits](https://developer.spotify.com/documentation/web-api/concepts/rate-limits)  
<a id="6">[6]<a/> Spotify Web API Reference [Get Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/get-users-saved-tracks)


## important to remember
- short paragraph detailing workload distribution
- sources, citing

## structure of wiki
- [introduction](home) (Tim)
	- What is the project about
		general overview
	- what is discussed in the wiki
- [market analysis](marketAnalysis) (Jonas)
	- who is this project for
	- why is there any demand for it
	- what is the competition
	- why website (no pwa)
- [Prototyping](prototyping) (Tim)
	- How was the prototyping done
	-  Design
		- How was the design created
		- What / why is the Logo
- [Which Frameworks/Tools](techStack) (Jonas)
	- Licensing?
- [Workflow](workflow) (Tim)
	- Issues 
	- Pull requests usw.
	- linter / automated jobs
- [Spotify API Structure](spotifyApi)
	- Login (Tim)
	- Endpoints (Jonas)
		- how to query those
- [Database](dbSetup)
	- Setup (Tim)
	- Model (Jonas)
- [Nextjs Server Actions](next/serverActions) (Tim)
- [Boxplot visualization](boxplot.md) (Tim)
- [Other Graphs](visualization/graphs) (Tim)
- [Deployment](deployment) (Tim)
	- Azure static Web App (didnt work)
	- Docker via ghrc and Azure
- [Conclusion](conclusion) (Jonas / Tim)
	- future work?
	- assessment of project

- TODO
	- Ask Michalski for spotify email
	- polish playlist analysis page
	- add personal stats page/endpoints
	- enable example account
		- special cookie?
		- fake user with some Data from DB
Many frameworks are used in Appollon to increase developer productivity and user experience.
The Project involves the following frameworks:
1. Tailwind
	Tailwind is the main styling framework. It provides classes similar to bootstrap with the difference that each class usually only applies one CSS property. This enables really specific styling options without having to write any custom CSS ourselves. Out of the box, features like pseudo-classes supporting events or typing arbitrary values, are included within tailwind. Furthermore it supplies a simple way to implement responsive design [[1]](#1).
2. Zod
	Zod is used to provide type safety. It essentially checks if a certain object, for example one that comes from the Spotify API, is of another type and prints detailed errors if that's not the case. It offers many options for nullable properties or special enums and simply helps that there is no wrong types within your application.
3. Prisma
	Prisma is the main database framework. The decision to employ Prisma came from its ease of  use and developer-friendly features. It comes with auto-generated typescript types and uses  smart queries to increase performance. There is one problem with it though, which is that you  can't create many entities at once that have nested objects. More on that later.
4. Nextjs
	Nextjs is the biggest framework. Its necessary for the communication between back- and frontend. Its main focus lies in the performance optimization and the directory-based routing. It provides server-actions, which gives an easy option for requests to the server, which will be talked about more later on. It's based on the React library and makes use of its behavior.

## References
<a id="1">[1]</a> Tailwind Documentation [Link](https://tailwindcss.com/docs/) accessed on 23.07.2023
<a id="2">[2]</a> yousufhasan [Problem with creating many nested objects](https://github.com/prisma/prisma/issues/5455) accessed on 23.07.2023
<a id="3">[3]</a>
<a id="4">[4]</a>
Wireframing is another very important step in UX Design [[1]](#1). This process describes the creation of wireframes, which are simple concepts of the different pages of an app, that focus on structure and functionality opposed to the final design and details like colors [[1]](#1).  
According to the definition, wireframes are not bound to any single medium, but can be created using special programs, plain html or with pen and paper ([[2]](#2), [[3]](#3)). In the case of Appollon, a dedicated Program, [Figma](https://www.figma.com/), was used to create the wireframes and prototypes.  

To start developing the wireframes it is important to know which pages are needed in the application, this has become obvious while developing the information architecture. In the following the wireframing process will be discussed for each page in the order they were developed in.

### Login Page
The login page is the first thing a new user sees when accessing the application, therefore it should provide a good first impression. To achieve this, some best practices are to keep the page as simple as possible and use clear branding [[4]](#4). The actual login dialogue will be handled by Spotify, additionally it was decided that there should also be options to view the code, access an about page and preview the app with an example account.  
Here are the two wireframes created for the page:  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_login.png)   
The name of the app is placed in a box at the top of the page and bold, to create a sense of visual hierarchy and provide clear branding. Beneath that is a short description of the app with the four options the user has on this page presented below. Both wireframes also incorporate space for an image. It is also important to note, that the option to connect the users account to Spotify, which is the most important action on this page, is very prominent on top of the other options in both designs.

### Home Page
This is the page users will land on either after logging in or after opening the site, if they have already locked in previously. Therefore this page should aim to provide the user with an overview over the most important data and quick access to important features _CITATION NEEDED_.
These are the three different wireframes for the homepage:  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_homepage.png)  
All pages employ the navbar, discussed above, there is also a header with the apps logo, which has not yet been developed in stage of the prototyping process and an icon to open a dropdown with less important interactions, namely logout and the about page. This follows the concept discovered in this article [[5]](#5) (subsection 5) which describes, that the important actions, in this case the navigation, should be easily accessible while using the app one handed. In contrast the less important / destructive actions, for example logout, should be placed in the zone that is hard to reach with a thumb, so they are not accidently pressed [[5]](#5).  
The major difference between the three pages is the proportion between images and actual data. The first page is completely focused on data and quick-links, providing an overview over the users top genres and quick access to top songs as well as playlists.  
However this might feel too cluttered, therefore the other two approaches try to add whitespace and images. This makes it possible to easily decide on a layout by comparing the existing wireframes. 

### Personal history
This page represents a feature, that will not be implemented in the scope of the university project. There is a wireframe for it, but it is not very detailed and will not be discussed further.  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_history.png)
### Analyze Playlist - Overview
On this page the user will get an overview of his playlists. They can then click a playlist to get to a detailed analysis. 
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_playlist_overview.png)  
Because of the fact, that users have an unknown number of playlists a simple list is the best choice to present them _CITATION NEEDED_. It can be extended any number of times to fit the users amount of playlists. The two designs above also include a few details about the playlists, such as the title, the amount of songs in it and the creator. The only difference in design is the placement of the playlist cover. In the first design the cover is inside of the box symbolizing a playlist, this looks very static, especially compared to the second design in which the covers are offset and the boxes smaller, making for a more open and dynamic feel _CITATION NEEDED_.

### Personal statistics
The personal statistics page is meant to display statistics describing the users recent listening activities on Spotify. The design of this page should be data focused and easy to understand.  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_stats_page.png)  
This wireframe shows the users favorite genres and artists as easy to comprehend pie charts and uses a bar chart to give an overview of the listening activity form the last week.  
Furthermore the average audio features of the top songs are displayed as boxplot diagrams. This was decided to be the the way audio features should be visualized on the site. A more detailed explanation of these plots, why they were chosen and how they are implemented can be found [here](Boxplot%20Visualization.md).

### Analyze Playlist - Details
This is the page detailing statistics of a specific playlist, it is reached by clicking on a playlist on the overview page. The wireframe looks as follows:  
![](C:\Users\timhe\Desktop\programmierZeugs\wiki-to-pdf-pipline\Appollon.wiki\images\wireframe_analyse_playlist.png)  
At the top of the page there is a section describing which playlist is being viewed. Below that is are two pie charts showing the artists and associated with the playlist. The last component of this page is detailing the audio features of the songs in the playlist. This is done using the same boxplots that are present on the personal statistics page which has the effect that the user can better compare the average audio features of his top songs and playlists. The fact that they are in the same format enables this _CITATION NEEDED_.

The next step is the actual [high fidelity prototyping](Prototypes.md)

## References
<a id="1">[1]</a> Jaye Hannah 2023 [What exactly is wireframing? A comprehensive guide](https://careerfoundry.com/en/blog/ux-design/what-is-a-wireframe-guide/) accessed on 24.07.2023  
<a id="#2">[2]</a> experienceux [what is wireframing](https://www.experienceux.co.uk/faqs/what-is-wireframing/) accessed on 25.07.2023  
<a id="3">[3]</a> interaction design foundation [what is wireframing](https://www.interaction-design.org/literature/topics/wireframing#:~:text=Wireframing%20is%20a%20process%20where,user%2Dfocused%20prototypes%20and%20products) accessed on 25.07.2023  
<a id="4">[4]</a> Jamie Juviler 2022 [8 Login Screen Best Practices for your website or app](https://blog.hubspot.com/website/login-screen) accessed on 25.07.2023  
<a id="5">[5]</a> Palak Sanghani 2023 [15 mobile app design best practices](https://www.thoughtspot.com/data-trends/best-practices/mobile-app-design-best-practices) accessed on 25.07.2023  
While developing any software, a good workflow is very important to keep track of the bigger picture and get the work done effectively [[1]](#1)[[2]](#2). It helps to stay organized and keeps developers motivated because their work is quickly being used [[1]](#1) this cuts development time and improves performance [[2]](#2).  
While the actual steps in a software development workflow vary from article to article [[1]](#1), [[2]](#2), [[3]](#3), these general stages are similar and can be summarized as follows:  

- Planning / Requirement Analysis [[2]](#2)[[3]](#3)
- Product Design [[2]](#2)[[3]](#3)
- Development [[1]](#1)[[2]](#2)[[3]](#3)
- Testing [[2]](#2)[[3]](#3)
- Deployment [[1]](#1)[[2]](#2)[[3]](#3)
- Maintenance  [[1]](#1)[[2]](#2)[[3]](#3)  

In the case of Appollon the first two stages, Planning and Product Design, are already covered in the [Prototyping](Prototyping.md) part of this wiki and will thus not be explained here.

## Different Approaches
There are multiple different models as described by Kendra Risener in his study [[4]](#4).  
It is outside of the scope of this wiki to explain the these because, in the case of Appollon, since there are only two developers involved it seemed unnecessary to follow any principles to strictly.

## Workflow in Appollon
Instead it was decided to follow an approach loosely inspired by SCRUM:  

As the first step it was necessary to define features wanted in the application to read more about this, refer to [this](Prototyping.md) wiki page.  

After that a prototype of the site had to be developed, this process is described in the Prototyping-Section of the wiki.  

The Development step was achieved by defining features that should be implemented in this GitHub using Issues. This is comparable to stories in SCRUM [[5]](#5). These features were then realized in a branch from the default, which was main. In the case of Appollon both developers, Tim and Jonas, had one branch, in which they implemented the feature they were working on. This is not the way things are done in SCRUM, here each feature would be in its own separate branch [[6]](#6). It was chosen not to follow this pattern, because each developer would always focus on one feature, complete it, merge into main and then use their personal branch for the next feature, thus achieving the same result.

Testing did not take place as a separate stage, features were tested by both developers after implementation. 

The Deployment stage has its own [wiki page](Deployment.md) discussing the strategies and problems involved.

Since the site is not yet finished the maintenance step has not been reached.

## Quality Control in Appollon
To avoid bugs and improve code quality in Appollon there are a few quality control measures in place. Quality Control is, in comparison to Quality Assurance, describes more basic testing to keep code quality higher [[7]](#7). This can be done automatically by using a code linter together with a GitHub action.

### Code Linters
A code linter is a dedicated program that detects errors in code [[7]](#7) and point these out. Linters are language specific, as they define very specific rules, that are only applicable to the programming language that the linter was written for [[7]](#7).  

### GitHub Actions
GitHub describes GitHub Actions as a "continuous integration and continuous delivery platform"[[8]](#8). It allows for the creation of pipelines, that are run by GitHub Runners, dedicated virtual machines, and can be triggered on a number of events that might occur in the repository [[8]](#8).  

### Automated Linting 
In the case of Appollon a GitHub Action was configured to run every time something is pushed on any branch. This action then runs a code linter to check for any formal / syntactical errors in the code that was just pushed.

### Branch protection rules
Furthermore there are branch protection rules in place to make sure nothing can be pushed on the main branch directly.  This means, that any changes have to be approved through a pull request before being merged into the main branch.  
A pull request is a way to "tell others about changes you've pushed to a branch" [[9]](#9). These changes are requested to be merged into another branch after review from another collaborator.
It is also possible to add more requirements that have to be met before a pull request can be accepted [[10]](#10).  

In Appollon the code linter is run when a pull request is created and it has to succeed without any errors before the request can be approved and merged. This ensures, that the code on the main branch is always up to the standards set in the linter, thus creating a higher code quality.

## Resources
<a id="1">[1]</a> Vishal Pallerla 2022 [Why You Should Invest In Developer Workflow Optimization](https://www.devzero.io/blog/why-you-should-invest-in-developer-workflow-optimization) accessed 26.07.2023  
<a id="2">[2]</a> Victoria Puzhevichm 2022 [How to Create an Optimized Software Development Workflow](https://scand.com/company/blog/optimize-development-workflow/) accessed 26.07.2023  
<a id="3">[3]</a> Andreja Velimirovic 2022 [What is SDLC? Understand the Software Development Life Cycle](https://phoenixnap.com/blog/software-development-life-cycle) accessed 26.07.2023  
<a id="4">[4]</a> Kendra Risener 2022 [A Study of Software Development Methodologies](https://scholarworks.uark.edu/cgi/viewcontent.cgi?article=1105&context=csceuht) accessed 26.07.2023  
<a id="5">[5]</a> Claire Drumond [What is scrum and how to get started](https://www.atlassian.com/agile/scrum) accessed 26.07.2023  
<a id="6">[6]</a> Dan Radigan [Branching strategy: a path to greatness](https://www.atlassian.com/agile/software-development/branching) accessed 26.07.2023  
<a id="7">[7]</a> Mahipal Nehra 2020 [Software quality control with code linters](https://www.decipherzone.com/blog-detail/software-quality-control-code-linters) accessed 26.07.2023  
<a id="8">[8]</a> GitHub Docs [Understanding GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions) accessed 26.07.2023  
<a id="9">[9]</a> GitHub Docs [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) accessed 28.07.2023
<a id="10">[10]</a> GitHub Docs [About status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks) accessed 28.07.2023
# Appollon Wiki
### [Introduction](Introduction.md)
### [Market Analysis](Market%20Analysis.md)
## Prototyping
### [Overview](Prototyping.md)
### [Wireframing](Wireframing.md)
### [Prototypes](Prototypes.md)
## Workflow
### [Overview](Workflow.md)
## Development
### [Frameworks and tools](Frameworks.md)
### [Database](database)
## Spotify
### [Login Process](Authentication.md)
### [API Endpoints](Spotify%20Endpoints.md)
## Data Visualization
### [Boxplots](Boxplot%20Visualization.md)
## Deployment
### [Overview](Deployment.md)
## Conclusion
### [Summary](Conclusion.md)
