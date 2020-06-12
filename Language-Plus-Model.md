In the design of QueryAny we aimed to provide two things:
1. A fluent **language** that developers can use to construct queries across their data sources
2. A **model** that store technology developers can use to implement their `IStorage<TEntity>` repository implementations, using QueryAny

# The Language

We wanted a familiar language that looked and felt a little like Linq and a little like SQL, but not exactly, since we recognise that their are real constraints to what QueryAny must do to access non SQL repositories - like NV NoSql stores. For example: we can't realistically expect to support all the features of SQL (as a language) since No-Sql stores would not be able to implement them, so the language is necessarily restricted.

> It is worth noting that when we say No-Sql stores, we are not including Graph stores.

# The Model 