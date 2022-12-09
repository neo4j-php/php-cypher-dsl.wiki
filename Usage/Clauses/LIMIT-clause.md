The [`LIMIT`](https://neo4j.com/docs/cypher-manual/current/clauses/limit/) clause constrains the number of returned rows. It accepts an integer representing the maximum number of records in the output.

```php
Query::limit(int|IntegerType $limit): Query
```

## Parameters

* **`$limit`** : The amount to use as the limit.

## Relevant methods

* **`setLimit(int|IntegerType $limit): self`** : Sets the limit.

## Examples

### Return a limited subset of the rows

```php
$persons = Query::node('Person');
$query = Query::new()
    ->match($persons)
    ->returning($persons->property('name'))
    ->limit(3)
    ->build();

$this->assertStringMatchesFormat("MATCH (%s:Person) RETURN %s.name LIMIT 3", $query);
```

## External links

* [Corresponding documentation on Neo4j.com](https://neo4j.com/docs/cypher-manual/current/clauses/limit/)