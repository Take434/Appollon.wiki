The project involves the following frameworks:
1. Tailwind
	Tailwind is our main styling framework. It provides classes similar to bootstrap with the difference that each class usually only applies 1 css property. This enables really specific styling options without having to write any custom css ourselves. Ever since we found this framework, we loved it and despised Bootstrap. 
2. Zod
	Zod is used to provide typesafety. It essentially checks if a certain object, for example one that comes from the Spotify API, is of another type and prints detailed erros if thats not the case. It offers many options for nullable properties or special enums and simply helps that there is no wrong types within your application.
3. Prisma
	Prisma is the main database framework. The decision to employ Prisma came from its ease of use and developer-friendly features. It comes with auto-generated typescript types and uses smart queries to increase performance. There is 1 problem with it though, which is that you can't create many entities at once that have nested objects. More on that later.
4. Nextjs
	Nextjs is the biggest framework. Its necessary for the communication between back- and frontend. It also delivers 