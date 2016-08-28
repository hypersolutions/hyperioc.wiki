## The Factory class

The hub of the framework is the _Factory_ class. This contains the registration and resolution API. You need to keep an instance of the _Factory_ alive for the lifetime of your application or application domain. 

Very simply, to register an a type:

```
var factory = new Factory();
factory.Add<IAccountService, AccountService>();
```

By default, all registration is transient meaning that each and every instance returned from the _Factory_ is a new instance.

To control this, the API provides two ways of configuring the _lifetime_ of a registered type. For _singletons_ there is a built-in extension:

```
var factory = new Factory();
factory.Add<IAccountService, AccountService>().AsSingleton();
```
Or alternatively you can implement the _ILifetimeManager_ interface or (preferably) inherit from the _LifetimeManager_ class, and attach your own _lifetime_ management:
```
var factory = new Factory();
factory.Add<IAccountService, AccountService>().SetLifetimeTo(new HttpLifetimeManager());
```
## The FactoryBuilder class
A cleaner and more configurable way to construct your containers is to use the _FactoryBuilder_ class.
```
var factory = FactoryBuilder
    .Build()
    .WithProfile<MainProfile>()
    .Create();
```
Where the _MainProfile_ class is defined:
```
public class MainProfile : FactoryProfile
{
    public override void Construct(IFactoryBuilder builder)
    {
        builder.Add<IAccountService, AccountService>();
    }
}
```
Using the _FactoryBuilder_ class allows you to separate your deployment configuration by environment. The **.WithProfile()** accepts a predicate so you can, for example read a value from your config file and load only specific profiles:
```
var config = ConfigurationManager.AppSettings["Config"];

var factory = FactoryBuilder
    .Build()
    .WithProfile<DebugProfile>(() => config == "DEBUG")
    .WithProfile<LiveProfile>(() => config == "LIVE")
    .Create();

public class DebugProfile : FactoryProfile
{
    public override void Construct(IFactoryBuilder builder)
    {
        builder.Add<IAccountService, DebugAccountService>();
    }
}

public class LiveProfile : FactoryProfile
{
    public override void Construct(IFactoryBuilder builder)
    {
        builder.Add<IAccountService, AccountService>();
    }
}

```
The **Build** method on the _FactoryBuilder_ accepts a _Factory_ instance. This allows you to chain _factories_ together is you so wish.

## Multiple interface instances
For scenarios where you have multiple instances of the same interface, the **Add** method on the _Factory_ class allows for a key to be provided. In fact all types are registered with an implicit key created but you can specify your own:
```
var factory = new Factory();
factory.Add<IAccountService, FirstAccountService>("First");
factory.Add<IAccountService, SecondAccountService>("Second");
```
