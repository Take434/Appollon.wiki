J. Detand, R. Bastiaens, B. Grimonprez and O. Rysman describe prototyping as any technique that can translate an idea into something concrete [[1]](#1). This also means, according to them, that "[any] prototype (...) has a specific objective/goal" ([[1](#1)] page 1). They go on to explain, that a prototype is meant to "better understand the complexity of a design" ([[1](#1)] page 2). While this study is not specifically focused on software development, the definition describes the goal of prototyping in UI design very well. It is important to better understand the complex design of a website and refine it to really fit a clients needs ([[2]](#2) section 2.1.3).

## Functionalities
To start developing an app it is necessary to have a clear idea of the wanted functionalities _CITATION NEEDED_ Therefore the first step is to brainstorm different features that should be implemented in Appollon. This was done together and simply written down as a short list. The asterisks indicate which features should have priority. 
![](images/AppollonFeatureList.png)  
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
![](images/wireframe_navbar.png)  
The pages are, in order: home, personal statistics, playlist overview and history.  
from the playlist overview page it will be possible to select the different playlists to analyze.  
As shown above the currently selected page will be highlighted by being moved up and having a circle around it.

## Wireframing
Wireframing is another very important step in UX Design [[3]](#3). This process describes the creation of wireframes, which are simple concepts of the different pages of an app, that focus on structure and functionality opposed to the final design and details like colors [[3]](#3).  
According to the definition, wireframes are not bound to any single medium, but can be created using special programs, plain html or with pen and paper ([[4]](#4), [[5]](#5)). In the case of Appollon, a dedicated Program, [Figma](https://www.figma.com/), was used to create the wireframes and prototypes.  

To start developing the wireframes it is important to know which pages are needed in the application, this has become obvious while developing the information architecture. In the following the wireframing process will be discussed for each page in the order they were developed in.

### Login Page
The login page is the first thing a new user sees when accessing the application, therefore it should provide a good first impression. To achieve this, some best practices are to keep the page as simple as possible and use clear branding [[6]](#6). The actual login dialogue will be handled by Spotify, additionally it was decided that there should also be options to view the code, access an about page and preview the app with an example account.  
Here are the two wireframes created for the page:  
![](images/wireframe_login.png)   
The name of the app is placed in a box at the top of the page and bold, to create a sense of visual hierarchy and provide clear branding. Beneath that is a short description of the app with the four options the user has on this page presented below. Both wireframes also incorporate space for an image. It is also important to note, that the option to connect the users account to Spotify, which is the most important action on this page, is very prominent on top of the other options in both designs.

### Home Page
This is the page users will land on either after logging in or after opening the site, if they have already locked in previously. Therefore this page should aim to provide the user with an overview over the most important data and quick access to important features _CITATION NEEDED_.
These are the three different wireframes for the homepage:  
![](images/wireframe_homepage.png)  
All pages employ the navbar, discussed above, there is also a header with the apps logo, which has not yet been developed in stage of the prototyping process and an icon to open a dropdown with less important interactions, namely logout and the about page. This follows the concept discovered in this article [[7]](#7) (subsection 5) which describes, that the important actions, in this case the navigation, should be easily accessible while using the app one handed. In contrast the less important / destructive actions, for example logout, should be placed in the zone that is hard to reach with a thumb, so they are not accidently pressed [[7]](#7).  
The major difference between the three pages is the proportion between images and actual data. The first page is completely focused on data and quick-links, providing an overview over the users top genres and quick access to top songs as well as playlists.  
However this might feel too cluttered, therefore the other two approaches try to add whitespace and images. This makes it possible to easily decide on a layout by comparing the existing wireframes. 

### Personal history
This page represents a feature, that will not be implemented in the scope of the university project. There is a wireframe for it, but it is not very detailed and will not be discussed further.  
![](images/wireframe_history.png)
### Analyze Playlist - Overview
On this page the user will get an overview of his playlists. They can then click a playlist to get to a detailed analysis. 
![](images/wireframe_playlist_overview.png)  
Because of the fact, that users have an unknown number of playlists a simple list is the best choice to present them _CITATION NEEDED_. It can be extended any number of times to fit the users amount of playlists. The two designs above also include a few details about the playlists, such as the title, the amount of songs in it and the creator. The only difference in design is the placement of the playlist cover. In the first design the cover is inside of the box symbolizing a playlist, this looks very static, especially compared to the second design in which the covers are offset and the boxes smaller, making for a more open and dynamic feel _CITATION NEEDED_.

### Personal statistics
The personal statistics page is meant to display statistics describing the users recent listening activities on Spotify. The design of this page should be data focused and easy to understand.  
![](images/wireframe_stats_page.png)  
This wireframe shows the users favorite genres and artists as easy to comprehend pie charts and uses a bar chart to give an overview of the listening activity form the last week.  
Furthermore the average audio features of the top songs are displayed as boxplot diagrams. This was decided to be the the way audio features should be visualized on the site. A more detailed explanation of these plots, why they were chosen and how they are implemented can be found [here](visualisation/boxplot).

### Analyze Playlist - Details
This is the page detailing statistics of a specific playlist, it is reached by clicking on a playlist on the overview page. The wireframe looks as follows:  
![](images/wireframe_analyse_playlist.png)  
At the top of the page there is a section describing which playlist is being viewed. Below that is are two pie charts showing the artists and associated with the playlist. The last component of this page is detailing the audio features of the songs in the playlist. This is done using the same boxplots that are present on the personal statistics page which has the effect that the user can better compare the average audio features of his top songs and playlists. The fact that they are in the same format enables this _CITATION NEEDED_.

## Prototypes
The next stage in the development progress is the creation of high fidelity prototypes with respect to colors and definitive layout decisions _CITATION NEEDED_. This is also achieved in Figma by using the wireframes as a basis and adding color, icons and actual images. For Appollon, two high fidelity prototypes were created with different colors and wireframes for some of the pages to make a direct comparison possible.

### First Design
The goal of this design is a light, modern look. This is already present in the wireframe with the rounded corners and layout decisions but it is necessary to chose the colors to fit this aesthetic _CITATION NEEDED_.

#### Colors
The first design focuses on a light color scheme with pastel accents. Violet serves as a primary color with a greyish blue being the secondary color. the background is white. This is the color palette created for the design, with many pastel colors fitting the scheme, the actual design only utilizes a few of these, but it is good to have several colors that can be used for messages an such _CITATION NEEDED_. 
![](images/first_design_colors.png)

#### Prototype
The prototype using these colors looks like this, an interactive version can be found [here](https://www.figma.com/proto/4vLbYgGMmYkaR9V2ubhHF7/Untitled?page-id=32%3A2&type=design&node-id=49-575&viewport=1015%2C217%2C0.33&t=RGAPErDWaHv070zd-1&scaling=min-zoom&starting-point-node-id=49%3A575&mode=design).
![](images/first_design_prototype.png)  
The colors violet, white and blueish gray were chosen because of the contrast between white and violet. Blueish gray can serve as a great secondary color here, because there is enough contrast between violet and also white and it fits the color scheme nicely.  
The two images on the first and second page are free images from [pexels](pexels.com), their licensing states, that these images can be used without any restrictions.

### Second Design
In contrast to the first design this prototype aims to follow the current notion of dark color themes _CITATION NEEDED_. It also utilizes a different login page and there were some changes made to the homepage.

#### Colors
As mentioned above this design uses a darker color as the background, which means, that the primary and secondary colors have to be light enough to create a high contrast.
![](images/second_design_colors.png)  
The background is a linear gradient starting at a dark blue and getting lighter. The primary color is a pink with the secondary color being a dark red. The shades between these two colors are used in the graphs.

#### Prototype
There is no interactive version of this prototype.
![](images/second_design_prototype.png)  
Because it was decided, that this design would be implemented it also includes a loading page.  
Another important difference to the first design is the homepage, which now includes the users Spotify profile picture instead of a stock image. Because of this the layout had to be changed, as the profile picture is perfectly square and would not have fit with the layouts from the wireframing stage.

## Conclusion
The prototyping process is a very important part of the overall development of any application or website and it definitely made the actual implementation of Appollon much easier.  
It helped to decide on layouts, colors and even before that, was very important to decide on the features of the site as a whole.


## possible references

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
<a id="1">[1]</a> Jan Detand et. al 2010 [The role of prototyping in product development](https://www.researchgate.net/publication/240045178_The_role_of_prototyping_in_product_development)  accessed on 24.07.2023  
<a id="2">[2]</a> Carfagni, M., Fiorineschi, L., Furferi, R. _et al._ [Usefulness of prototypes in conceptual design: students’ view. _Int J Interact Des Manuf_ **14**, 1305–1319 (2020)](https://link.springer.com/article/10.1007/s12008-020-00697-2) accessed on 24.07.2023  
<a id="3">[3]</a> Jaye Hannah 2023 [What exactly is wireframing? A comprehensive guide](https://careerfoundry.com/en/blog/ux-design/what-is-a-wireframe-guide/) accessed on 24.07.2023  
<a id="#4">[4]</a> experienceux [what is wireframing](https://www.experienceux.co.uk/faqs/what-is-wireframing/) accessed on 25.07.2023  
<a id="5">[5]</a> interaction design foundation [what is wireframing](https://www.interaction-design.org/literature/topics/wireframing#:~:text=Wireframing%20is%20a%20process%20where,user%2Dfocused%20prototypes%20and%20products) accessed on 25.07.2023  
<a id="6">[6]</a> Jamie Juviler 2022 [8 Login Screen Best Practices for your website or app](https://blog.hubspot.com/website/login-screen) accessed on 25.07.2023  
<a id="7">[7]</a> Palak Sanghani 2023 [15 mobile app design best practices](https://www.thoughtspot.com/data-trends/best-practices/mobile-app-design-best-practices) accessed on 25.07.2023  