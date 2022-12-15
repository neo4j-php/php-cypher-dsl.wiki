The [`SET`](https://neo4j.com/docs/cypher-manual/current/clauses/set/) clause  is used to update labels on nodes and properties on nodes and relationships. It accepts a number of expressions to set.

```php
Query::set(Label|PropertyReplacement|(Label|PropertyReplacement)[] $expressions): Query
```

## Parameters

* **`$expressions`** : A single expression to set, or a non-empty list of expressions to set.

## Relevant methods

* **`add(Label|PropertyReplacement ...$expressions): self`** : Add one or more expressions to this SET clause.

## Examples

```php
$n = node()->withProperties(['name' => 'Andy']);
$query = query()
    ->match($n)
    ->set($n->property('surname')->replaceWith('Taylor'))
    ->returning([$n->property('name'), $n->property('surname')])
    ->build();

$this->assertStringMatchesFormat("MATCH (%s {name: 'Andy'}) SET %s.surname = 'Taylor' RETURN %s.name, %s.surname", $query);
```

## External links

* [Corresponding documentation on Neo4j.com](https://neo4j.com/docs/cypher-manual/current/clauses/set/)