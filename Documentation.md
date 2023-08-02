## Architecture

### Overral

As this is a simple web app for learning most common technologies/ideas, a simple microservice architecture is used. For the sake of testing, an API gateway will be implemented that will posses such elements as request logging and a circuit breaker. All backend microservices (aside from the gateway) are not accessible from outside even with a token. Frontend is run from a nginx connecting to the gateway.

On entity update/creation, a queue message in SQS (with user info and what entity was updated) is send to achievement service which runs all the necessary rules for the entity (ex. on post update check nr. of posts for user), and if some achiev is earned, send a message to the user using RabbitMQ.

The services are connected as follows:
![Anime Web App](https://github.com/TheSausages/Anime_Web_Application/assets/50711105/b1a16301-e4a5-42ff-972d-3efd48979350)


### Databases

## API

API documentation can also be found in [stoplight](https://kziejloprivate.stoplight.io/docs/anime-web-application/branches/main).

<TODO: add after API created https://medium.com/@crshnburn/embed-swagger-ui-in-github-pages-9c77a86b2fd2>