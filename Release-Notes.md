#LAN.Core.Eventing.SignalR

##3.3.2.0
BUGFIX: Errors will now get returned to the UI as intended.

##3.1.1.0
Adding a bunch XML of documentation, for better intellisense.

##3.1.0.0
Changed signature of all `IMessagingContext` members to have generic type, to allow for better targeting with Moq and other Mocking libraries.

Added `AssociatedEventName` property to the `SignalRExceptionEventArgs`, "OnConnected" and "OnDisconnected" are the value found when the exception occurred outside of the context of event processing.

##3.0.0.0
`ISignalRGroupRegistrar` renamed `IGroupRegistrar` and moved to the `LAN.Core.Eventing` for consistency.

Signature of `IGroupRegistrar` has changed to provide `principle` instead of the `userName`.  You can get some help with casting if you inherit from `GroupRegistrarBase<TPrinciple>`

`IMessagingContext` - All methods now return a running task that can be awaited, or left to run.

`HandlerBase<TReq, TPrinciple>` maintains current functionality, however there is now also an option for `AsyncHandlerBase<TReq, TPrinciple>`, that gives you an API that dovetails well with the async API changes that several .Net projects have adopted.

##2.2.0.0
Migrating over to the async signature for OnConnect/OnDisconnect - This gives us more consistent behavior when tasks are long running.
