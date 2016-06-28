Documentation for the API is availble via [hapi-swagger](https://github.com/glennjones/hapi-swagger). Adding routes to the docs is as easy and adding the `api` tag to the route.

_Example_

```javascript
{
  method: 'POST',
  path: '/api/healthcheck',
  config: {
    tags: ['api'],
    auth: false,
    ...
  },
}
```

> [Swagger.io](http://swagger.io)
