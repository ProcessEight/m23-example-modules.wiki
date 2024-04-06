## Active Record

Collections use an implementation of the Active Record pattern, where each row of an SQL result set is created as a new object.

## ORM

Collections expose functions to select and filter the objects returned; These functions are translated into an SQL query which returns the rows which match the criteria.

## Singleton

The Object Manager always returns the same instance of an object, unless the `singleton="false"` instruction is included in the `di.xml` definition of a dependency.

## Event-Observer

Magento allows events to be dispatched and client code can subscribe to (observe) events.

## Aspect-oriented programming

Magento implements AOP in the form of 'plugins'. These allow public methods (only) to be intercepted before, around (during) and after execution.