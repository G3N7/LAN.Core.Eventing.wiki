In your handlers you respond to a client via the IMessageContext, which exposes:
```c#
void PublishToClient(EventName name, ResponseBase response);
```
Will send a response to the connection that initiated the request.

***

```c#
void PublishToAll(EventName name, ResponseBase response);
```
Will send the response to all connected clients of all users.

***

```c#
void PublishToGroup(string groupName, EventName name, ResponseBase response);
void PublishToGroups(string[] groupNames, EventName name, ResponseBase response);
```
Will send a response to a group or groups excluding the client that sent the request.  This makes the intent to send to the group and the client an explicit behavior, preventing duplicates being sent to the caller.

***

```c#
void PushToGroup(string groupName, EventName name, PushBase pushMessage);
void PushToGroups(string[] groupNames, EventName name, PushBase pushMessage);
```
Will push a message to a group or groups.  These messages could be initiated by background processes, or other server side concerns.