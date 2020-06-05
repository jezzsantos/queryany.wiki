Here we demonstrate what a codebase may look like that makes use of **QueryAny**.

## Context

Imagine that you are building an API (in your favorite WebAPI framework), at some layer of that architecture you are going to implement some domain object. 

Let's say for the sake of this reference, that you are building a product to help people find and borrow cars, in a car sharing product. The main API resource and the main domain object you decide to define is around `Cars` themselves. 

So, you might have an API endpoint that returns a list of *available* `Cars` that are currently available in your area to rent. 

Now, forgetting the specific Web API framework that you are using, after the incoming call is authorized, caller identified, and rate limited etc, you might decide to forward the API call directly to your domain object called `Cars` to deal with the request. (We are obviously going to hide other details in this call chain too just for simplicity)

OK, so we will demonstrate how that domain code looks, and hint at how would approach the delicate matter of isolating our domain objects from any persistence technology, or knowledge about how the state of these objects is persisted. Now, you can just focus on applying your domain rules and workflows.

> Note: **Obviously, you would never cut and paste any of this code into your codebase (you wouldn't do that, right?). Much of the code we are going to show here is necessarily psuedo-code (because who wants all the gory bits to get in the way?). But the patterns are real (taken from real products), and we will point out where you would think it through more in your code.)**

## Implementation

So, now that you are not thinking about your database anymore, and you can now focus on your problem domain, you might define the `Cars` domain object something like this:
```
public class Cars : DomainObject
{
    public IStorage<CarEntity> Storage { get; set; }
    
    public SearchResult<Car> SearchAvailable(SearchOptions searchOptions, GetOptions getOptions)
    {
        ...code to get the cars from persistence
    }
    
    ...
}
```
Where `DomainObject` (just go with the naming for now) is just a marker class used only in this example, but in reality might provide some base services to your domain objects in a real implementation.

And, where `SearchOptions` provides options for the caller to: limit, sort, order, etc, and `GetOptions` provides options for the caller to expand the hierarchy of the returned entities in the result set, should the result set return child resources. These are pretty standard things for an API to want to provide control of to its callers. Don't worry about this stuff just yet. It is optional.

Now, `IStorage<TEntity>` is your generic interface to access all the things you might want to do with your persistence layer. Obviously, the real instance of this thing will be injected by your DI container 

> (which you would always be using of course, to decouple your domain objects from their adapters to any IO repositories that they need to use!).

So, to keep it simple, we define the `IStorage<TEntity>` interface something like this, which gives you the basics for use by any domain object:
```
public interface IStorage<TEntity>
    {
        void Add(IKeyedEntity entity);

        TEntity Update<TEntity>(TEntity entity, bool ignoreConcurrency)
            where TEntity : IKeyedEntity, new();

        void Delete(IKeyedEntity entity, bool ignoreConcurrency);

        TEntity Get<TEntity>(string id)
            where TEntity : IKeyedEntity, new();

        SearchResults<TEntity> Query<TEntity>(Query query, SearchOptions options)
            where TEntity : IKeyedEntity, new();

        ...other useful methods
    }
``` 
Now, focus on this method specifically: `SearchResults<TEntity> Query<TEntity>(Query query, SearchOptions options) where TEntity : IKeyedEntity, new();`

This method is the one that you are going to use to retrieve the collection of `CarEntity` that you want. And you will need to give this method a query to find the correct collection of cars, and also you will want to: limit, sort, order and control the attributes coming back in the list of cars (for efficiency).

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
    public SearchResult<Car> SearchAvailable(SearchOptions searchOptions, GetOptions getOptions)
    {
        var query = Query
            .From<CarEntity>()
            .Where<CarEntity>(e => e.OccupiedUntilUtc, Condition.LT, DateTime.UtcNow) // Obviously just an example way of determining this!
            .Select<CarEntity>(e => e.Id);

        var cars = Storage.Query(query, searchOptions);

        // Do what you have to do any expansions defined in GetOptions

        return cars;
    }
```

As you can see the only knowledge this layer of code has of your persistence layer is:
1. Your domain has things called `xxxEntity` and that is where the state of your domain is persisted.
1. `IStorage<TEntity>` is your single gateway to that state.
1. Your domain must know that the `CarEntity` it wants are defined in a simple one-level data structure. Your domain could access other resources to in the same way (note: query Joins are coming soon)

What you don't have to know anymore:
1. How to use any ORM
1. Assume relational database design, or any relationships.
1. Where the data is actually persisted. eg. which IO device.
1. Constructing queries is done based on reflection of the actual Entities that you have defined, and is fully typed. No guessing, no ugly strings!

## See it in code

Reference Implementation: https://github.com/jezzsantos/queryany/tree/master/samples/ri