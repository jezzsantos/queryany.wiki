In the design of QueryAny we aimed to achieve two things:
1. A fluent **language** that developers can use to construct queries across various repository technologies.
2. A programming **model** that repository developers can use to implement their `IStorage<TEntity>` repository implementations (using QueryAny).

# The Language

We wanted a familiar language to developers that looked and felt a little like LINQ, and a little bit like SQL, but not exactly like that, since this language cannot be either, and because we recognise that there are real constraints to what QueryAny must be generalised to, to be able to access both SQL and no-SQL type repositories.

For example: we can't realistically expect to support all the features of SQL (as a language) since No-SQL repositories would not be able to implement them (as SQL repositories would), so the language is necessarily restricted.

> It is worth noting that when we say No-SQL repositories, we are not including No-SQL Graph stores.

The language of QueryAny was necessarily designed to be a _fluent language_, to make it familiar to use, and to be highly discoverable for developers. (unlike LINQ-to-SQL that often requires the developer to observe examples in order to learn and access all its forms).

## Language Objectives

### Design Assumptions

#### Developer Motivations

To define a generalised repository layer for access by your domain logic has many unquestionable advantages when designing and implementing many software products and services sustainably over time. However, there are general trade-offs that have to be made between: performance and maintainability to achieve these benefits.

We assume that the developer using QueryAny understands these kinds of trade-offs, and is willing to compromise performance and data access efficiency over creating a highly maintainable and changeable code base. That they understand that when it comes to optimizing certain areas of their codebases, they must compromise maintainability and introduce complexity to achieve the maximum efficiencies that various technologies provide.

> If that is not a generally acceptable compromise, then developers won't find much value in repository patterns that are achievable with libraries like QueryAny.

#### Developer Acceptance

* We assume that a single repository (eg. database, or store) will contain one or more collections (eg. tables, buckets, containers, etc).
* We assume that a developer will wish to search for and retrieve a **whole entity** from a single collection in the repository
* We assume that a developer may want to search for and retrieve an **aggregated entity** from several collections the repository (explicitly or implicitly related in the repository).

### Capabilities & Features

* Be able to query for a whole single entity from a repository. Requires -> `Entity Naming` | `Field Conditions`
* Be able to query for a partial single entity from a repository. Requires -> `Entity Naming` | `Field Conditions` | `Field Selection`
* Be able to query for an whole aggregate entity from a repository. Requires -> `Entity Naming` | `Field Conditions` | `Entity Joining`
* Be able to query for an partial aggregate entity from a repository. Requires -> `Entity Naming` | `Field Conditions` | `Entity Joining` | `Field Selection`

There will be some capabilities that are supported by some types of repositories that are definitely not achievable across all types of repositories, and these are out of the scope of what QueryAny can do (or should) do.

* Navigating No-SQL graph repositories
* Certain features of SQL: ???

## Language Syntax

### From

A query must start by defining the primary entity being queried.

**Example:**

```
Query.From<CustomerEntity>()
```

The `From`<TEntity> method alone does not define any useful query, it must be combined with a `Join()` or '`Where()` method call.

`TEntity` must implement `INamedEntity` that defines the name of the entity in the repository.

> Naming Rule: If no name is defined (ie.`INamedEntity.EntityName` returns null) QueryAny will derive the name of the entity from the class name. The convention is to name these classes `XXXEntity`, and if that convention is used, then the entity name will be derived as `XXX`. Otherwise, the name of the entity will be assumed to be `Unknown`. 

### Join

The `From<TEntity>` method defines a primary entity in the repository, but you can also join on any field of that entity to another entity in the repository. This allows you to logically join data in the query results across several entities in the repository.

> Constraint: You can only join on another entity once.

> Note: Referential Integrity between entities in a repository is a concern of the repository implementation only - QueryAny does not understand, nor enforce referential integrity.

QueryAny does support the 4 logical joins (defined by SQL and set theory): `Inner (default)`, `Left`, `Right` and `Outer`.

> Note: Inner joins are the default unless otherwise stated.

**Example: single join to get another entity (in a one-to-one relationship)**

```
Query.From<CustomerEntity>()
	.Join<ProfileEntity, string>(customer => customer.Id, profile => profile.CustomerId)
```

**Example: multiple joins to get other entities (in a one-to-one relationships)** 

```
Query.From<CustomerEntity>()
	.Join<ProfileEntity, string>(customer => customer.Id, profile => profile.CustomerId)
	.AndJoin<PreferencesEntity, string>(customer => customer.Id, preferences => preferences.CustomerId, JoinType.Outer)
```

> Coming Soon: Joins to collections of other entities

### Where

The `Where` methods creates conditions for the query. 

QueryAny supports multiple where statements that can be logically `AND`ed and logically `OR`ed together, and even supports nested where statementsfor supporting complex conditions.

Any datatype of any field in the entity can be used in the evaluation of the condition.

Several evaluation operators are supported: `EqualTo`, `GreaterThan`, `GreaterThanEqualTo`, `LessThan`, `LessThanEqualTo`, `NotEqualTo`

> Constraint: there must be at least one `Where` or `WhereAll` statement in the query.

**Example: simple logical conditional**

```
Query.From<CustomerEntity>()
	.Where(customer => customer.Id, EqualTo, "25")
	.OrWhere(customer => customer.Id, EqualTo, "75")
```

**Example: complex nested logical conditionals**

```
Query.From<CustomerEntity>()
	.Where(customer => customer.Id, EqualTo, "25")
	.OrWhere(subQuery =>
		subQuery.Where(customer => customer.Id, NotEqualTo, "25")
		.AndWhere(customer => customer.CreatedDateUc, GreaterThan, now))
```

### Select

By default, all fields from all entities will be returned in query results. The use of the `Select` method is optional.

Use `Select` method to restrict the fields returned in the query results.

**Example: restricted fields of primary entity**

```
Query.From<CustomerEntity>()
	.Where(customer => customer.Id, EqualTo, "25")
	.Select(customer => customer.Id)
	.Select(customer => customer.Name)
```

> Coming Soon: Selecting multiple properties from joined entities

# The Model 

The model that is provided by the query language defines the structure of the query to implementers of the `IStorage<TEntity>` repository interface. 

For example: lets say that you wanted to write you implementation of `IStorage<TEntity>` for a JSON file system.

You may decide to store all entities in one JSON file, or you may decide to store each kind of entity in a different file (by the name of that entity). The choice is entirely yours.

But to do that you will need an object model in code to help you navigate your repository and find the query results.

This is what the model helps you do.

## QueryClause

The `QueryClause` defines the entire query, and is the root of the model.

Each query will include the information about the `Entities` (the primary entity and any joined entities), and will include data about each of the `Where` conditions.

You would navigate into a specific entity to discover information about its `Join`, and its `Selects`  

Example: a fully fledged QueryClause

```
            var query = Query.From<CustomerEntity>()
                .Join<ProfileEntity, string>(customer => customer.Id, profile => profile.CustomerId)
                .AndJoin<PreferencesEntity, string>(customer => customer.Id, preferences => preferences.CustomerId, JoinType.Outer)
                .Where(customer => customer.Id, ConditionOperator.EqualTo, "25")
                .OrWhere(subQuery =>
                    subQuery.Where(customer => customer.Id, ConditionOperator.NotEqualTo, "25")
                        .AndWhere(customer => customer.CreatedDateUc, ConditionOperator.GreaterThan, DateTime.UtcNow))
                .Select(customer => customer.Id)
                .Select(customer => customer.Name);
```

Would have a JSON model like this:

```
{
    "Entities":
    [{
            "Name": "customer",
            "Selects":
            [{
                    "Name": "Id"
                }, {
                    "Name": "Name"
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
            "Selects": [],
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



 