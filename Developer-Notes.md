Page with notes and links used during developing.

API Gateway:
- https://medium.com/design-microservices-architecture-with-patterns/api-gateway-pattern-8ed0ddfce9df
- https://spring.io/guides/gs/gateway/
- https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/direct-client-to-microservice-communication-versus-the-api-gateway-pattern

Postgresql CDC for sending to achievement service:
- https://en.wikipedia.org/wiki/Change_data_capture
- https://www.codementor.io/@dmitrynarizhnykh/postgresql-change-data-capture-cdc-golang-sample-code-1v85n1hmpg
- https://gosunaina.medium.com/change-data-capture-cdc-with-embedded-debezium-and-spring-boot-b2db0362ae2e
- https://spring.io/blog/2020/12/14/case-study-change-data-capture-cdc-analysis-with-cdc-debezium-source-and-analytics-sink-in-real-time
- https://dzone.com/articles/implementing-the-outbox-pattern
- https://datacater.io/blog/2021-09-02/postgresql-cdc-complete-guide.html
- https://github.com/kchenery/sql-scripts/blob/master/Change%20Data%20Capture/CDC%20-%20Add%20new%20columns%20to%20CDC%20capture.sql
- https://medium.com/@ramesh.esl/change-data-capture-cdc-in-postgresql-7dee2d467d1b
- https://www.infoq.com/articles/wonders-of-postgres-logical-decoding-messages/

Achievements using PubSub pattern:
- https://stackoverflow.com/questions/3296147/how-to-build-a-db-based-ruleset-for-web-app-achievement-system
- https://medium.com/@gottfrois/temporary-queues-with-rabbitmq-using-web-stomp-e98e266d61e1
- https://stackoverflow.com/questions/31868300/pattern-or-library-to-queue-events-notifications-from-server-side-to-web-app
- https://learn.microsoft.com/pl-pl/azure/architecture/patterns/publisher-subscriber
- https://aws.amazon.com/blogs/compute/simplify-pubsub-messaging-with-amazon-sns-message-filtering/
- https://www.linkedin.com/pulse/extending-amazon-sns-subscription-browsers-websocket-api-polineni
- https://levelup.gitconnected.com/how-to-send-web-push-notifications-for-free-with-aws-and-without-firebase-19d02eadf1f7
- https://stackoverflow.com/questions/32642768/rabbitmq-is-it-possible-to-delete-queues-when-they-are-empty
- https://aws.amazon.com/blogs/mobile/appsync-simple-websocket-api/

Achievement unlocking (database based rule engine in java):
- https://www.baeldung.com/java-rule-engines
- https://www.javadevjournal.com/java/java-rule-engines/
- https://stackoverflow.com/questions/7294268/database-driven-rule-engines-in-java
- https://www.drools.org/


Achievement idea:
1. Create annotation that combines entity, and logic that runs a method on database create/update/modification
2. This logic updates dates + sends a message to achiev service (using sqs to not kill achiev service) with which user saves and what entity is saved (this info is just what table is in the entity annotation)
3. Achievement service checks rules for a given entity + user, and if yes sends achiev to queue
Note: Achiev should be only database based (so no code to show which achievs for given entity, so updating is easier)