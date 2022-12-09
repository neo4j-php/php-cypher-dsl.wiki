The [`OPTIONAL MATCH`](https://neo4j.com/docs/cypher-manual/current/clauses/optional-match/) clause accepts a list of patterns to (optionally) match on. Refer to the `MATCH` clause documentation for more information about the syntax of patterns.

```php
Query::optionalMatch(CompletePattern|CompletePattern[] $patterns): Query
```

## Parameters

* **`$patterns`** : A single pattern to match, or a non-empty list of patterns to match.

## Relevant methods

* **`addPattern(CompletePattern ...$pattern): self`** : Add one or more patterns.

## Examples

```php
$movies = Query::node("Movie");
$query = Query::new()
    ->optionalMatch($movies)
    ->build();

$this->assertSame("OPTIONAL MATCH (:Movie)", $query);
```

## External links

* [Corresponding documentation on Neo4j.com](https://neo4j.com/docs/cypher-manual/current/clauses/optional-match/)