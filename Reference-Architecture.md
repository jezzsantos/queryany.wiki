Here we demonstrate what a codebase may look like that makes use of **QueryAny**.

## Context

Imagine that you are building an API (in your favorite Web API framework - ours is [ServiceStack](www.servicestack.net)), at some layer of that architecture you are going to implement some domain objects. 

Let's say for the sake of this reference, that you are building a product to help people find and borrow cars, in a car sharing product. The main API resource and the main domain object you decide to define is around `Cars` themselves. 

So, you might have an API endpoint that returns a list of *available* `Cars` that are currently available in your area to rent. 

Now, forgetting the specific Web API framework that you are using, after the incoming call is authorized, caller identified, and rate limited etc, you might decide to forward the API call directly to your domain object called `Cars` to deal with the request. (We are obviously going to hide other details in this call chain too, just for simplicity)

OK, so we will demonstrate how that domain code looks, and hint at how would approach the delicate matter of isolating our domain objects from any persistence technology, or knowledge about how the state of these objects is persisted. Now, you can just focus on applying your domain rules and workflows.

> Note: **Obviously, you would never cut and paste any of this code into your codebase (you wouldn't do that, right?). Much of the code we are going to show here is necessarily pseudo-code (because who wants all the gory bits to get in the way?). But the patterns are real (taken from real products), and we will point out where you would think it through more in your code.)**

## Implementation

So, now that you are not thinking about your database anymore, and you can now focus on your problem domain, you might define the `Cars` domain object something like this:
```
public class Cars : DomainObject
{
    public IStorage<CarEntity> Storage { get; set; }
    
    public List<Car> SearchAvailable(SearchOptions searchOptions, GetOptions getOptions)
    {
        ...code to get the cars from persistence storage
    }
    
    ...
}
```
> Where `DomainObject` is just a simple marker class used only in this example, but in reality would be called something else and might provide some base services to your domain objects in a real implementation.

>  And, where `SearchOptions` provides options for the caller to: limit, sort, order, etc, and `GetOptions` provides options for the caller to expand the hierarchy of the returned entities in the result set, should the result set return child resources. These are pretty standard things for an API to want to provide control of to its callers. Don't worry about this stuff just yet. It is optional.

Now, `IStorage<TEntity>` is your generic interface to access all the things you might want to do with your persistence layer. 

>  Obviously, the real instance of this thing will be injected by your DI container into your production code at runtime.

> (which you would always be using of course, to decouple your domain objects from their adapters to any IO repositories that they need to use - right!).

So, to keep it simple, we define the `IStorage<TEntity>` interface something like this, which gives you the basics for use by any domain object:
```
    public interface IStorage<TEntity> where TEntity : IKeyedEntity, new()
    {
        void Add(TEntity entity);

        TEntity Update(TEntity entity, bool ignoreConcurrency);

        void Delete(string id, bool ignoreConcurrency);

        TEntity Get(string id);

        QueryResults<TEntity> Query(QueryClause query, SearchOptions options);

        long Count();
    }
```
Now, focus on this method specifically: `QueryResults<TEntity> Query<TEntity>(Query query, SearchOptions options);`

This method is the one that you are going to use to retrieve the collection of `CarEntity` that you want. 

And you will need to give this method a configured query to find the correct collection of cars. You may also want to: limit, sort, order and control the attributes coming back in the list of cars (for efficiency).

OK, but first what does `CarEntity` look like? A simple DTO/POCO like this:
```
public class CarEntity : IKeyedEntity
{
    public string Id { get; set; }

    public CarModel Model { get; set; } // eg. Make, Model, Year, etc

    public DateTime CreatedOnUtc { get; set; }

    public DateTime OccupiedUntilUtc { get; set; }

    ...other attributes
}

public interface IKeyedEntity
{
    string Id { get; set; }
}
```

> Just ignore the obsession with primitives here (we are trying to keep things simple for you for this example).

OK, so now let's implement the `SearchAvailable()` method.

It might be a simple as this:

```
    public List<Car> SearchAvailable(SearchOptions searchOptions, GetOptions getOptions)
    {
        var query = Query
            .From<CarEntity>()
            .Where<CarEntity>(car => car.OccupiedUntilUtc, ConditionOperator.LessThan, DateTime.UtcNow) // Obviously just an example way of determining this for this sample!
            .Select<CarEntity>(car => car.Id);

        var cars = Storage.Query(query, searchOptions);

        // Do what you have to do any expansions defined in GetOptions

        return cars.Results.ConvertAll(c => c.ConvertTo<Car>());
    }
```

As you can see, the only knowledge this layer of code has of your persistence layer is:
1. Your domain has things called `xxxEntity` and that is where the state of your domain is persisted.
1. `IStorage<TEntity>` is your single gateway to that state.
1. Your domain must know that the `CarEntity` it wants are defined in a simple one-level data structure. Your domain could access other resources to in the same way (note: query Joins are coming soon)

What you don't have to know anymore:
1. How to use any ORM.
1. You no longer assume a relational database design, or any relationships for that matter.
1. Where the data is actually persisted. eg. which database, or what format.
1. Constructing queries is done based on reflection of the actual Entities that you have defined, and is fully typed. No guessing, no ugly strings!
1. Your domain logic has no reference to any persistence technology at all. That be plugged in at runtime.



What this now means is that your domain logic will never care about where the data comes from anymore. It is totally portable when you decide to change persistence stores, or more likely when your product grows to the point that you want to split the 1cars1 service out into its own service, and may decide then to change how its persisted for performance.

## See full example

If you want to see the full example implemented in real working code, head over our reference Implementation: https://github.com/jezzsantos/queryany/tree/master/samples/ri