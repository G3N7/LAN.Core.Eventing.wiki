Event handlers in C# should generally inherit [HandlerBase](https://github.com/G3N7/LAN.Core.Eventing/blob/master/LAN.Core.Eventing/HandlerBase.cs) or a subclass of it.  If you require custom behavior you can implement [IHandler](https://github.com/G3N7/LAN.Core.Eventing/blob/master/LAN.Core.Eventing/IHandler.cs) directly but generally you should not need to.

Although you could do authorization on a per handler bases, generally we recommend you create different subclasses of [HandlerBase](https://github.com/G3N7/LAN.Core.Eventing/blob/master/LAN.Core.Eventing/HandlerBase.cs) that create contexts of authorization within your app.  For example:
```c#
	public abstract class AdminHandlerBase<TReq> : HandlerBase<TReq, IMyAppPrinciple> where TReq : RequestBase
	{
		protected override bool IsAuthorized(TReq request, IMyAppPrinciple principal)
		{
			return principal.IsInRole(RoleEnum.SiteAdmin);
		}
	}
```
These reusable Base classes help ensure consistent authorization across your app.