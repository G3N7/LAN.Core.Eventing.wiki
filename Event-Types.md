When we think about events between client and server, there is some implicit directionality built into our wording.  For example, we may be think about a user add in terms of `AddUser` and `UserAdded`.

In order to provide routing with convention instead of static wire-up we have decided to standardize on using the suffix of `Request` and `Response` to describe our most common use-case, a single client to the server and back.  For our previous example this would mean `UserAddRequest` and `UserAddResponse`.  You will want to inherit `RequestBase` or `ResponseBase` when developing this use-case.  When creating a `Response`, you must past the `Request` to ensure the message is set to the correct connection.

`PushBase` gives us a way to push out messages to a group that are not necessarily initiated by a request.

By using this convention for routing and not broadcasting every `Response` we get some built in efficiency, by ensuring the minimum amount of data goes over the wire to fulfill our intent.