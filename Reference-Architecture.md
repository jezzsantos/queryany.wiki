Here we discuss what a codebase may look like that requires the use of **QueryAny**.

Imagine that you are building an API (in your favorite WebAPI framework), at some layer of that architecture you are going to implement some domain object.

Let's say for the sake of this reference, you are building a product to help people find and borrow a car, in a car sharing product. The main resource and domain you decide to define is around `Cars` themselves. So, you might have an API endpoint that returns a list of `Cars` that are currently available in your area to rent. Forgetting the specific web API framework that you are using, you might decide to delegate the API call to your domain object called `Cars`.

So you define the `Cars` domain object something like this:

```
public class Cars : DomainObject<CarsEntity>
{
    ...
}
```

Where `DomainObject<CarsEntity>` (just go with the naming for now) is a base class that (amoung some other things) provides access to your persistence layer defined like this:

```
public class DomainObject<TEntity>
{
    public IStorage<TEntity> Storage { get; set; }

    ...
}
```

Now, `IStorage<TEntity>` is your generic interface to access all the things you might want to do with your persistance layer. We will just focus on what you need to do wth it for this example.

So, to keep it simple, we define the interface like this:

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

This method is the one that you are going to use to retrieve the collection of `CarEntity` that you want. And you will need to give this method a query to find the correct collection of cars, and limit, sort, order the list of them.

