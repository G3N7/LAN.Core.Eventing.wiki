#LAN.Core.Eventing.SignalR#
##3.0.0.0##
`ISignalRGroupRegistrar` renamed `IGroupRegistrar` and moved to the `LAN.Core.Eventing` for consistency.

Signature of `IGroupRegistrar` has changed to provide `principle` instead of the `userName`.  You can get some help with casting if you inherit from `GroupRegistrarBase<TPrinciple>`

`IMessagingContext` - All methods now return a running task that can be awaited, or left to run.

`HandlerBase<TReq, TPrinciple>` maintains current functionality, however there is now also an option for `AsyncHandlerBase<TReq, TPrinciple>`, that gives you an API that dovetails well with the async API changes that several .Net projects have adopted.

##2.2.0.0##
Migrating over to the async signature for OnConnect/OnDisconnect - This gives us more consistent behavior when tasks are long running.
