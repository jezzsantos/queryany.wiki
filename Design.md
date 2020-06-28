In the design of QueryAny we aimed to achieve two things:
1. A fluent **language** that developers can use to construct queries across various repository technologies.
2. A programming **model** that repository developers can use to implement their `IStorage<TEntity>` repository implementations (using QueryAny).

# The Language

We wanted a familiar language to developers that looked and felt a little like LINQ, and a little bit like SQL, but not exactly like that, since this language cannot be either, and because we recognise that there are real constraints to what QueryAny must be generalised to, to be able to access: SQL, no-SQL and other types of repositories.

For example: we can't realistically expect to support all the optimization features of SQL (as a language) since No-SQL repositories would not be able to implement them (as SQL repositories would), so the language is necessarily restricted.

> It is worth noting that when we try to include No-SQL repositories, we are specifically excluding No-SQL Graph repositories.

The language of QueryAny was necessarily designed to be a _fluent language_, to make it familiar to use, and to be highly discoverable for developers. (Unlike more flexible and variable languages like LINQ-to-SQL that often requires the developer to observe its capabilities in multiple examples in order to learn and access all its features).

## Design Assumptions

It is always useful to state the assumptions that inform a design, so that consumers of the design can understand its applicability to their specific context, and expose its design, trade-offs, compromises and limitations.

### Developer Motivations

To define a generalised repository layer for access by your domain logic has many unquestionable advantages when designing and implementing many software products and services sustainably over time. These advantages are obtained by disciplines such as: separation of concerns, de-coupling, testability, inversion of control, layering, etc.

However, as with any design, there are general trade-offs that have to be made between: performance and maintainability to achieve these advantages. 

> As designs become more performance-optimized they also attract far more complexity and brittleness.

We assume that the developer using QueryAny understands these kinds of trade-offs over time in their software products and services, and is willing to compromise early performance-optimization over highly maintainable, flexible and ordered code base. That they also understand that when it comes to optimizing certain areas of their codebases, in those areas they also compromise maintainability and will introduce more complexity to attain the maximum performance-efficiencies that various technologies may provide.

> Highly maintainable/ordered systems, can be performance-optimized in any area. But highly performance-optimized systems generally become far to complex and brittle to make maintainable some time later.

If these design principles are not generally accepted, then developers won't find much value in repository patterns that are achievable with libraries like QueryAny.

### Developer Acceptance

These are the assumptions we have of the various repositories that are accessible by QueryAny:

* We assume that a single repository (eg. database, or store) will contain one or more collections (eg. tables, buckets, containers, etc).
* We assume that a developer will wish to search for and retrieve a **whole entity** from a single collection in the repository, OR
* We assume that a developer may want to search for and retrieve an **aggregated entity** from several collections the repository (explicitly or implicitly related in the repository). 
* We do not assume any repository implements referential integrity
* We do not assume any repository implements normalisation.

### Capabilities & Features

These are the capabilities that we assume developers are comfortable with accepting as necessary limitations of QueryAny:

* Be able to query for a whole single entity from a repository. Requires -> `Entity Naming` | `Field Conditions`
* Be able to query for a partial single entity from a repository. Requires -> `Entity Naming` | `Field Conditions` | `Field Selection`
* Be able to query for an whole aggregate entity from a repository. Requires -> `Entity Naming` | `Field Conditions` | `Entity Joining`
* Be able to query for an partial aggregate entity from a repository. Requires -> `Entity Naming` | `Field Conditions` | `Entity Joining` | `Field Selection`

There will be some capabilities that are supported by some types of repositories that are definitely not achievable across all types of repositories, and these are out of the scope of what QueryAny can do (or should) do.

* Not navigating No-SQL graph repositories
* Not optimizing for certain features of SQL: ??? (To Be listed here)

## Language Syntax

See the [Language Reference](Language-Reference)

# The Model 

The query language defines a structure of the query to implementers of the `IStorage<TEntity>` repository interface. This is the model used to drive the specific repository technology implementation.

For example: let's say that you wanted to write an implementation of `IStorage<TEntity>` for a JSON file system. You may decide to store all data in one JSON file, or you may decide to store a container of data in a different file (by the name of that container). You may decide to store the data as NV pairs or as a whole document. The design choice is entirely yours.

But to do any of this you will need an object model in code that describes the developers' query, to help you navigate your repository and extract the right query results.

## QueryClause

The `QueryClause` defines the entire query, and is the root of the model.

Each query will include the information about all the `Entities` involved (the **primary entity** and any joined entities), and will include all the data about each of the `Where` conditions, and any `Options`.

In essence, you would navigate into a specific entity to discover information about its specific `Join`, and its `Selects`.

Example: a fully fledged `QueryClause` like this:

```
            var query = Query.From<CustomerEntity>()
                .Join<ProfileEntity, string>(customer => customer.Id, profile => profile.CustomerId)
                .AndJoin<PreferencesEntity, string>(customer => customer.Id, preferences => preferences.CustomerId, JoinType.Outer)
                .Where(customer => customer.Id, ConditionOperator.EqualTo, "25")
                .OrWhere(subQuery =>
                    subQuery.Where(customer => customer.Id, ConditionOperator.NotEqualTo, "25")
                        .AndWhere(customer => customer.CreatedDateUc, ConditionOperator.GreaterThan, DateTime.UtcNow))
                .Select(customer => customer.Id)
                .Select(customer => customer.Name)
                .SelectFromJoin<PreferencesEntity>(customer => customer.AvatarPicture, preferences => preferences.Avatar)
```

Would have a JSON model like this:

```
{
    "Entities":
    [{
            "Name": "customer",
            "Selects":
            [{
                    "EntityName": "customer",
                    "FieldName": "Id",
                }, {
                    "EntityName": "customer",
                    "FieldName": "Name",
                }
            ]
        }, {
            "Name": "profile",
            "Selects": [],
            "Join": {
                "Left": {
                    "EntityName": "customer",
                    "JoinedFieldName": "Id"
                },
                "Right": {
                    "EntityName": "profile",
                    "JoinedFieldName": "CustomerId"
                },
                "Type": "Inner"
            }
        }, {
            "Name": "preferences",
            "Selects":
            [{
                    "EntityName": "preferences",
                    "FieldName": "Avatar",
                    "JoinedEntityName": "customer",
                    "JoinedFieldName": "AvatarPicture",
                }
            ]
            "Join": {
                "Left": {
                    "EntityName": "customer",
                    "JoinedFieldName": "Id"
                },
                "Right": {
                    "EntityName": "preferences",
                    "JoinedFieldName": "CustomerId"
                },
                "Type": "Outer"
            }
        }
    ],
    "Wheres":
    [{
            "Condition": {
                "FieldName": "Id",
                "Operator": "EqualTo",
                "Value": "25"
            },
            "Operator": "None"
        }, {
            "Operator": "Or",
            "NestedWheres":
            [{
                    "Condition": {
                        "FieldName": "Id",
                        "Operator": "NotEqualTo",
                        "Value": "25"
                    },
                    "Operator": "None"
                }, {
                    "Condition": {
                        "FieldName": "CreatedDateUc",
                        "Operator": "GreaterThan",
                        "Value": "2020-06-13T12:00:00.000Z"
                    },
                    "Operator": "And"
                }
            ]
        }
    ],
    "Options": {
        "IsEmpty": false
    }
}
```
## Notes to Implementers

When implementing a Query or Search method that uses `QueryAny.QueryClause` as an input to define the query, the following notes should help decide how to structure the implementation.

> The [AnyStorageBaseSpec](https://github.com/jezzsantos/queryany/blob/master/samples/ri/Storage.UnitTests/AnyStorageBaseSpec.cs) is a useful test specification to examine for testing any implementation of `IStorage<TEntity>`.

### Dates and Times

Not all storage technologies natively support storing and retrieving timezone information with dates and times. Most of these technologies assume that only UTC dates and times require storing.

Thus all repositories in this library will assume that dates and times are first converted to UTC before storing. These stores will only return UTC dates and times, and no local timezone information will be stored.

### Query Method

1. if a null query is passed to a search function, then it should return no query results.
1. `query.Options.IsEmpty` is a special case that indicates that there cannot be any `Where` conditions defined, and therefore the query should always return *no results*.
1. `query.Wheres.Count == 0` indicates that there are no `Where` conditions defined, and therefore the query should return 1. all results* from the entity containers. However, `Join` rules also apply. (ie. inner, outer, left, right join rules need to be honored).
1. Consider local efficiencies of fetching data from the repository, for that specific repository. For example, with a SQL database, the database itself may be best to operate Joins at the database.  Whereas, an in memory database, may just join in memory, since there is no latency in fetching the data.
1. If `query.Selects.Count == 0` then populate all properties of the entity with their respective values from the store.
1. If `query.Selects.Count > 0` then populate only those selected properties with their respective values from the store (also, do mapping of property values from any joined selects) but do NOT set any other properties to their respective values, leaving them with their default values.
