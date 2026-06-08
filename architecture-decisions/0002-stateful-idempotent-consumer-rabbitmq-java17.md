# 2. Stateful Idempotent Consumer RabbitMQ Java 17

## Status
Accepted

## Context
Implementation of idempotent with RabbitMQ in consumer RabbitMQ.

## Decision
Stateful Idempotency Key Pattern.

The implementation details include:
1. **One:** Dec...
2. **Two:** Dec...
3. **Three:** Dec...

## Consequences
* **Pros:** Consequences...
* **Pros:** Consequences...
* **Cons:** Consequences...
* **Cons:** Consequences...

## Code References
* **Stateful Idempotence Validator using RabbitMQ:** See `InputKafkaConsumer.java` inside [src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/infrastructure/security/IdempotencyValidator.java](https://github.com/stochastic-labs/idempotent-consumer-batch-api-java17/blob/main/src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/infrastructure/security/IdempotencyValidator.java#L25)
* **Stateful Idempotence in Kafka Consumer:** See `InputKafkaConsumer.java` inside [src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/interfaces/kafka/InputKafkaConsumer.java](https://github.com/stochastic-labs/idempotent-consumer-batch-api-java17/blob/main/src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/interfaces/kafka/InputKafkaConsumer.java#L45)
* **Stateful Idempotence in HTTP Interface:** See `InputController` inside [src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/interfaces/http/api/v1/InputController.java](https://github.com/stochastic-labs/idempotent-consumer-batch-api-java17/blob/main/src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/interfaces/http/api/v1/InputController.java#L40)