This page will give only a very short overview of the deployment process of Appollon.  
There might be an update in the future to describe the deployment in further detail, but due to length limitations in the context of the university project this page will be limited to notes for now.

## First Deployment Idea
The Idea was to have the deployment of Appollon done in Microsoft Azure.

## Problems with Azure
- the Static Web App did not fit the project / did not work
- Deployment using Docker
	- Problems getting the docker image because of pnpm [[2]](#2)
	- deploying to GHCR [[1]](#1) worked well enough
	- connecting to Azure required additional steps [[3]](#3)
		- had to create an application in the application registry
		- connect this application to the azure subscription
		- give the application Collaborator access
		- Use the Application Credentials in the GitHub action
	- deploying to Azure does not work
		- For some reason the image seems to be corrupted or not functional
			- the container remains stuck in a waiting state
			- this means that the image is broken
		- There might be problems when pulling from GHCR
			- after further testing GHCR does not seem to be the problem
		- Error while container starts (ENOTFOUND)
			- this seems to be caused by experimental fetch? [relevant github discussion](https://github.com/ajnart/homarr/pull/976)
			- further research shows that the problem seems to be connected to DNS Settings
			- probably occurs because container cant access internet
		- Due to the error above Azure could not be used, no solution has been found as of yet
		- Asked on the official Azure discord, but no answers yet

## Vercel deployment
- because azure did not work Vercel was chosen
- the process is very simple [[4]](#4)
- Vercel has developed Next.js so there is great integration
- configuration to use a custom domain is simple

### Restrictions of Vercel
- limited reply time for server actions
	- depending on the plan chosen server actions only run for a limited amount of time
	- the free tier only allows for 10 seconds
	- this means that the server has to respond in 10 seconds or times out
	- this is not possible if the user queries more than a few hundred songs from Spotify
	- After some testing the limit seems to be about 400 Songs in a playlist
	- possible solutions
		- there is little to be done about the speed of the Spotify API
		- implement multithreading
		- optimize server actions
		- neither was implemented because of time constraints
		- most likely the app will be deployed on azure if the issue described above is fixed

## Resources
<a id="1">[1]</a> GitHub Docs [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) accessed 29.07.2023  
<a id="2">[2]</a> pnpm Docs [pnpm CLI](https://pnpm.io/) accessed 29.07.2023  
<a id="3">[3]</a> Microsoft Docs 2023 [Configure a GitHub Action to create a container instance](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-github-action?tabs=openid) accessed 29.07.2023  
<a id="4">[4]</a> Next.js Docs [Deploying Your Next.js App](https://nextjs.org/learn/basics/deploying-nextjs-app/deploy) accessed 29.07.2023  
<a id="5">[5]</a> Vercel Docs 2023 [Limits](https://vercel.com/docs/concepts/limits/overview) accessed 29.07.2023