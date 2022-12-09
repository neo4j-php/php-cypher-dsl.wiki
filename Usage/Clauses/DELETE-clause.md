The [`DELETE`](https://neo4j.com/docs/cypher-manual/current/clauses/delete/) clause is used to delete nodes, relationships or paths. It accepts a list of structural values to be deleted.

```php
Query::delete(Pattern|StructuralType|(Pattern|StructuralType)[] $structures, bool $detach = false): Query
Query::detachDelete(Pattern|StructuralType|(Pattern|StructuralType)[] $structures): Query
```

## Parameters

* **`$structures`** : The structures to delete. If a `Pattern` is given, it is automatically converted to a variable.
* **`$detach`** : Whether to `DETACH DELETE`.

## Relevant methods

* **`setDetach(bool $detach = true): self`** : Sets the clause to `DETACH DELETE`.
* **`addStructure(Pattern|StructuralType ...$structures): self`** : Add one or more structures to delete.

## Examples

### Delete a single node

```php
$unknown = Query::node('Person')->withProperties([
    'name' => 'UNKNOWN'
]);

$query = Query::new()
    ->match($unknown)
    ->delete($unknown)
    ->build();

$this->assertStringMatchesFormat("MATCH (%s:Person {name: 'UNKNOWN'}) DELETE %s", $query);
```

### Delete all nodes

```php
$everything = Query::node();

$query = Query::new()
    ->match($everything)
    ->delete($everything)
    ->build();

$this->assertStringMatchesFormat("MATCH (%s) DELETE %s", $query);
```

### Delete all nodes and relationships

```php
$everything = Query::node();

$query = Query::new()
    ->match($everything)
    ->delete($everything, true)
    ->build();

$this->assertStringMatchesFormat("MATCH (%s) DETACH DELETE %s", $query);
```

```php
$everything = Query::node();

$query = Query::new()
    ->match($everything)
    ->detachDelete($everything)
    ->build();

$this->assertStringMatchesFormat("MATCH (%s) DETACH DELETE %s", $query);
```

### Delete multiple (independent) nodes

```php
$persons = Query::node('Person');
$animals = Query::node('Animal');

$query = Query::new()
    ->match([$persons, $animals])
    ->delete([$persons, $animals])
    ->build();

$this->assertStringMatchesFormat("MATCH (%s:Person), (%s:Animal) DELETE %s, %s", $query);
```

## External links

* [Corresponding documentation on Neo4j.com](https://neo4j.com/docs/cypher-manual/current/clauses/delete/)