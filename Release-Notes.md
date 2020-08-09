# 1.0.2

## Improvements

* Added `Take()` and `Skip()`
* Changed mechanism for naming an collection on an entity type, by adding `EntityNameAttribute`
* Removed creation constraints on `IPersistableEntity` 

## Fixes

* Changed types of `Limit` and `Offset` from `long` to `int`
* Changed `Guard` methods
* Fixed  errors in `DateTimeExtensions`

# 1.0.0

## New

QueryAny is now released in its first version. 

This version includes basic query support, including selects, joins and aggregations. See the [API](Language-Reference) for more details

The project includes a comprehensive sample Reference Implementation that includes multiple repository providers for various storage technologies. 

Included at the time of this release are: Azure CosmosDB (via Table API and via SQL API), and a non-distributed InMemory repository (useful for testing).

Other repository implementations will be forthcoming: SQL Server, Redis, Azure Table Storage.