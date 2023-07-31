Many frameworks and Libraries are used in Appollon to increase developer productivity and user experience.
The Project involves the following frameworks:

## Tailwind
Tailwind is the main styling framework. It provides classes similar to bootstrap with the difference that each class usually only applies one CSS property. This enables really specific styling options without having to write any custom CSS ourselves. Out of the box, features like pseudo-classes supporting events or typing arbitrary values, are included within tailwind. Furthermore it supplies a simple way to implement responsive design [[1]](#1).

## Prisma

2. Prisma
	Prisma is the main database framework. The decision to employ Prisma came from its ease of  use and developer-friendly features. It comes with auto-generated typescript types and uses  smart queries to increase performance. Smart Queries mean that Prisma checks if similar requests to the database are sent at similar times and batches them together, resulting in less calls to the database and therefore increase performance [[2]](#2). Prisma studio, a web interface to create, read, edit or delete data, is an out-of-box feature, that comes alongside Prisma [[3]](#3). There is one problem with it though, which is that Prisma does not support creating many entities at once that have nested objects. More on this topic can be found [here](https://github.com/prisma/prisma/issues/5455)
3. NextJs
	Nextjs is a fullstack framework. Meaning, that it assists in both back- and frontend developing. Its main focus lies in the performance optimization and the directory-based routing, which is provided by the App-Router. It's based on the React library and makes use of its behavior. Furthermore, Nextjs has an experimental feature called server-actions. These give an easy option for requests to the server and are used in this application [[4]](#4).

3. Zod
	Zod is used to provide type safety. It essentially checks if a certain object, for example one that comes from the Spotify API, is of another type and prints detailed errors if that's not the case. It offers many options for nullable properties or special enums and simply helps that there is no wrong types within your application.

## References
<a id="1">[1]</a> Tailwind Documentation [Link](https://tailwindcss.com/docs/) accessed on 23.07.2023  
<a id="2">[2]</a> Prisma Docs [Smart Queries](https://www.prisma.io/docs/guides/performance-and-optimization/query-optimization-performance) accessed on 23.07.2023  
<a id="3">[3]</a> Prisma Docs [Overview](https://www.prisma.io/docs) accessed on 23.07.2023  
<a id="4">[4]</a> NextJs Docs [Overview](https://nextjs.org/learn/foundations/about-nextjs/what-is-nextjs) accessed on 23.07.2023  