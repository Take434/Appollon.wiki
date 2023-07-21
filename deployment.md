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
	- interesting problem ![[images/Pasted image 20230721101648.png]]
		- this seems to be caused by experimental fetch? https://github.com/ajnart/homarr/pull/976
- Deployment on vercel




## References
<a id="1">[1]</a>
This is a very cool source