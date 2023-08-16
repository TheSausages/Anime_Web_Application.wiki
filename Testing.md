There are 3 types of test present in the project:
1. [Unit tests for both Front- and Backend](#Unit_tests)
2. [Integration tests between backend and the Database layers](#Integration_tests)
3. [Automated tests](#Automated_tests)

First two will be run upon changing a given microservice, the automated ones will be run on each change. In the future more tests are planned, including stress tests.

## Unit tests

Unit tests will be created for both Front- and Backend. For the site Jenkins will be used, and they will tests given components and their logic.
Backend will test both services and classes when neccessery.

## Integration tests

These tests will be run in the backend using the `@SpringBootTest` annotation with TestContainers. This will enablke testing the services fully including security and queries. In order to test Anilist Graphql queries (implemented using the dedicated Spring dependency) it's test module will be used.

## Automated tests

These tests will be created using the Appium framework (see [link](https://github.com/appium/appium)). This will enable testing both the web and mobile app using the same tool. They will be integrated into github actions and run on each change. 