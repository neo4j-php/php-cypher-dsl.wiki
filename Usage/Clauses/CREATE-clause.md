The [`CREATE`](https://neo4j.com/docs/cypher-manual/current/clauses/create/) clause is used to create graph elements — nodes and relationships. It accepts a list of patterns to create.

```php
Query::create(CompletePattern|CompletePattern[] $patterns): Query
```

## Parameters

* **`$patterns`** : The pattern to create.

## Relevant methods

* **`addPattern(CompletePattern ...$pattern): self`** : Add one or more patterns to create.

## Examples

```php
$query = Query::new()
    ->create(Query::node("Person"))
    ->build();

$this->assertSame("CREATE (:Person)", $query);
```

```php
$query = Query::new()
    ->create(Query::node("Person")->withVariable('n')->withProperties([
        'name' => 'Marijn',
        'title' => 'Maintainer'
    ]))
    ->build();

$this->assertSame("CREATE (n:Person {name: 'Marijn', title: 'Maintainer'})", $query);
```

```php
$query = Query::new()
    ->create([Query::node("Person"), Query::node("Animal")])
    ->build();

$this->assertSame("CREATE (:Person), (:Animal)", $query);
```

## External links

* [Corresponding documentation on Neo4j.com](https://neo4j.com/docs/cypher-manual/current/clauses/create/)