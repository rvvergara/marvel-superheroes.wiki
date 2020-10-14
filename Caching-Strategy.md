## Marvel Superheroes API Caching Strategy

![Redis Caching Strategy](https://i.imgur.com/5kdZWOP.png)

I am utilizing pagination for making requests. The reason is that (at the time of writing) Marvel has around 1493 characters in its database and that it only allows a maximum of 100 characters to be returned per request.

So in order for my API to be useful and for my users to be able to get the whole collection, I structured the request path for characters to include a query string for page (i.e, `/characters?page=10`).

The response will not only include an array of all ID's of Marvel Characters but also the ff additional information:

- Total number of characters (at this point is 1493)
- Limit of characters fetched per page (this limit can be set at the `/src/utils/constants.js` file.
- Total number of pages (which is total number of characters divided by limit of characters per page)
- Page number

Ok so having that out of the way, here's how the caching magic of Redis is used:

1. Whenever a user makes a request for, let's say, `/characters?page=13`, the application will first check if the redis database contains results for page 13. If so then it immediately sends the response to the user

2. If the redis server doesn't have it (or if it has already expired) then the application runs the `characters.js` controller `index` function/action that fetches from the Marvel database using the page and the limit as parameters. 

3. Upon receiving the response from the Marvel database, we structure the response object accordingly and then set this data into the Redis database.Then it sends out the appropriate response to the user.

### Doing the same for `/characters/:id`

I tried to do the same thing for this route but didn't observe any major improvement in speed of response.. Nonetheless for multiple concurrent requests this may show some performance improvements.