In this package you will find a event aggregator solution which can be used to communicate between different classes like viewmodels or services.

## `EventAggregator`
The `EventAggregator` class is the core class in the `CodeMonkeys.Messaging` package and is responsible for managing the subscribers and the message publication.

### How to configure the event aggregator
The event aggregator can't be configured directly. Internally we are using a class called `SubscriptionManager` which checks in intervals which subscribers are still alive. Subscribers which are not alive are removed automatically.

### How to register a subscriber

### How to deregister a subscriber