## Architecture

### Overral

As this is a simple web app for learning most common technologies/ideas, a simple microservice architecture is used. For the sake of testing, an API gateway will be implemented that will posses such elements as request logging and a circuit breaker. All backend microservices (aside from the gateway) are not be accessible from outside even with a token. Frontend is run from a nginx connecting to the gateway.

The services are connected as follows:

### Databases

## API

API documentation can also be found in [stoplight](https://kziejloprivate.stoplight.io/docs/anime-web-application/branches/main).

<TODO: add after API created https://medium.com/@crshnburn/embed-swagger-ui-in-github-pages-9c77a86b2fd2>