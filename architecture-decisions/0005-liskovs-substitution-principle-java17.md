# 2. Liskov’s Substitution Principle Java 17

## Status
Accepted

## Context
Implementation of SOLID Liskov’s Substitution Principle.

## Decision
SOLID Pattern.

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
* **Parent Class Interface Declaration:** See `InputRepository.java` inside [src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/domain/repository/InputRepository.java](https://github.com/stochastic-labs/idempotent-consumer-batch-api-java17/blob/main/src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/domain/repository/InputRepository.java#L5)
* **Children Class Implementation:** See `InputDBRepository.java` inside [src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/infrastructure/db/postgres/repository/InputDBRepository.java](https://github.com/stochastic-labs/idempotent-consumer-batch-api-java17/blob/main/src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/infrastructure/db/postgres/repository/InputDBRepository.java#L12)
* **Parent Classes Should Easily Substituted:** See `UseCaseConfig.java` inside [src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/infrastructure/config/UseCaseConfig.java](https://github.com/stochastic-labs/idempotent-consumer-batch-api-java17/blob/main/src/main/java/com/stochasticlabs/idempotentconsumerbatchapijava17/infrastructure/config/UseCaseConfig.java#L12)

