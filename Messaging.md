# CodeMonkeys.Messaging

[![Nuget](https://img.shields.io/nuget/v/CodeMonkeys.Messaging.svg?style=flat-square)](https://www.nuget.org/packages/CodeMonkeys.Messaging/)

The `CodeMonkeys.Messaging` package provides ...

# Overview
In this package you will find a event aggregator solution which can be used to communicate between different classes like viewmodels or services.

- [`EventAggregator`](#-eventaggregator-)
  * [How to configure the event aggregator](#how-to-configure-the-event-aggregator)
  * [How to register a subscriber](#how-to-register-a-subscriber)
  * [How to deregister a subscriber](#how-to-deregister-a-subscriber)
- [Abstractions](#abstractions)
  * [IEvent](#ievent)
  * [ISubscriber](#isubscriber)
  * [ISubscriberOf](#isubscriberof)

## `EventAggregator`
The `EventAggregator` class is the located in the `CodeMonkeys.Messaging` package and is responsible for managing event subscriptions and message publication.

### How to configure the event aggregator
The event aggregator can't be configured directly. But the `SubscriptionManager` can be configured through the `EventAggregator` constructor which takes a `SubscriptionManagerOptions` parameter.

The `SubscriptionManager` is responsible for auto-removing dead subscriptions. For that a action is triggered in intervals which removes them. 

```csharp
var options = new SubscriptionManagerOptions
{
    FlushSubscriptionsPeriod = TimeSpan.FromSeconds(20)
};

var aggregator = new EventAggregator(options);
```

### How to register a subscriber

### How to deregister a subscriber

## Abstractions

### IEvent
The `IEvent` interface must be implemented by types which should be send over the `EventAggregator.Publish` or `EventAggregator.PublishAsync` methods.

### ISubscriber

### ISubscriberOf