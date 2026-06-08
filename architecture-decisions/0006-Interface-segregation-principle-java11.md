# 2. Interface Segregation Principle Java 11

## Status
Accepted

## Context
Implementation of SOLID Interface Segregation Principle.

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
* **Interface Parent Class:** See `RoutingStrategy.java` inside [src/main/java/com/stochasticlabs/conditionalroutingoutboxapijava11/strategy/RoutingStrategy.java](https://github.com/stochastic-labs/conditional-routing-outbox-api-java11/blob/main/src/main/java/com/stochasticlabs/conditionalroutingoutboxapijava11/strategy/RoutingStrategy.java#L6)
* **Children Implementation Interface:** See `KafkaRoutingStrategy.java` inside [src/main/java/com/stochasticlabs/conditionalroutingoutboxapijava11/strategy/KafkaRoutingStrategy.java](https://github.com/stochastic-labs/conditional-routing-outbox-api-java11/blob/main/src/main/java/com/stochasticlabs/conditionalroutingoutboxapijava11/strategy/KafkaRoutingStrategy.java#L15)
* **Large Interface Usage Loop:** See `RoutingService.java` inside [src/main/java/com/stochasticlabs/conditionalroutingoutboxapijava11/service/RoutingService.java](https://github.com/stochastic-labs/conditional-routing-outbox-api-java11/blob/main/src/main/java/com/stochasticlabs/conditionalroutingoutboxapijava11/service/RoutingService.java#L41)