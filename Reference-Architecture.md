Here we discuss what a codebase may look like that requires the use of **QueryAny**.

## Context

Imagine that you are building an API (in your favorite WebAPI framework), at some layer of that architecture you are going to implement some domain object.

Let's say for the sake of this reference, you are building a product to help people find and borrow a car, in a car sharing product. The main resource and domain you decide to define is around `Cars` themselves. So, you might have an API endpoint that returns a list of `Cars` that are currently available in your area to rent. Forgetting the specific web API framework that you are using, you might decide to delegate the API call to your domain object called `Cars`.

(Obviously, you would never cut and paste any of this code into your codebase (you wouldn't do that, right?). Much of the code we are going to show here is necessarily psuedo-code (because who wants to see all the gory bits right now?). But the patterns are real (taken from real products), and we will point out where you would think it through more in your code.)

## Implementation

So, now that you are not thining about your database anymore, and you can now focus on your problem domain, you define the `Cars` domain object something like this:
```
public class Cars : DomainObject
{
    public IStorage<TEntity> Storage { get; set; }
    
    public SearchResult<Car> SearchAvailableCars(SearchOptions searchOptions, GetOptions getOptions)
    {
        ...code to get the cars from persistence
    }
    
    ...
}
```
Where `DomainObject` (just go with the naming for now) is just a marker class for this example, but in reality might provide some base services to your domain objects.

And, where `SearchOptions` provides options for the caller to: limit, sort, order, etc, and `GetOptions` provides options for the caller to expand the hierarchy of the returned resultset, should the resultset return child resources. These are pretty standard things for an API to want to provide to callers. Don't worry about this stuff just yet.

Now, `IStorage<TEntity>` is your generic interface to access all the things you might want to do with your persistence layer. Obviously, the instance of this thing will be injected by your DI container (which you would always be using of course, to decouple our domain objects from their adapters to IO channels!)

We will just focus on what you need to do wth it for this example.

So, to keep it simple, we define this interface something like this, which gives you the basics for use by any API:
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

OK, but first what does `CarEntity` look like? A simple DTO like this:
```
public class CarEntity : IKeyedEntity
{
    public string Id { get; set; }

    public CarModel Model { get; set; } // Make, Model, Year, etc

    public DateTime CreatedOnUtc { get; set; }

    ...other attributes
}

public interface IKeyedEntity
{
    string Id { get; set; }
}
```

Just ignore the obsession with primitives here (we are trying to keep things simple for you).

OK, so now 