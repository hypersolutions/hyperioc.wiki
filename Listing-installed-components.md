## The config logger

One the _Factory_ class there is a method define called **Log**. Calling this will write out all the _IoC_ configuration to either a supplied _IConfigLogger_ implementation, or, by default, to the debug window:
```
var factory = new Factory();
factory.Add<IAccountService, AccountService>();
factory.Log();
```
The output will look something like:

```
Logging the registration...

Registered type: 'HyperIoC.IFactoryResolver' contains...
Type: 'HyperIoC.Factory' with key 'HyperIoC.Factory' as 'HyperIoC.Lifetime.SingletonLifetimeManager' lifetime
Registered type: 'HyperIoC.IFactoryResolver' complete.

Registered type: 'HyperIoCDemo.IAccountService' contains...
Type: 'HyperIoCDemo.AccountService' with key 'HyperIoCDemo.AccountService' as 'HyperIoC.Lifetime.TransientLifetimeManager' lifetime
Registered type: 'HyperIoCDemo.IAccountService' complete.

Registration log complete.
```

As you can see from the above window, the _IFactoryResolver_ is registered first and then each configured component. It will details the key (or default key), the full type name and the lifetime strategy being used.

You can provide your own logger by implementing the _IConfigLogger_ to write out the messages:
```
public class TestConfigLogger : IConfigLogger
{
    public void Log(string message)
    {
        // Log the message...
    }
}

var factory = new Factory();
factory.Add<IAccountService, AccountService>();
factory.Log(new TestConfigLogger());

```
