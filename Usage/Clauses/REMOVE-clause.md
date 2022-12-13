The [`REMOVE`](https://neo4j.com/docs/cypher-manual/current/clauses/remove/) clause is used to remove properties from nodes and relationships, and to remove labels from nodes.

```php
Query::remove(Label|Property|(Label|Property)[] $expressions): Query
```

## Parameters

* **`$expressions`** : A single property or label to remove, or a non-empty list of properties and labels to remove.

## Relevant methods

* **`addExpression(Label|Property ...$expressions): self`** : Add one or more labels and properties to remove.

## Examples

### Remove a property

```php
$a = node()->withProperties(['name' => 'Andy']);
$query = query()
    ->match($a)
    ->remove($a->property('age'))
    ->returning([$a->property('name'), $a->property('age')])
    ->build();

$this->assertStringMatchesFormat("MATCH (%s {name: 'Andy'}) REMOVE %s.age RETURN %s.name, %s.age", $query);
```

### Remove a label from a node

```php
$n = node()->withProperties(['name' => 'Peter']);
$query = query()
    ->match($n)
    ->remove($n->labeled('German'))
    ->returning($n->property('name'))
    ->build();

$this->assertStringMatchesFormat("MATCH (%s {name: 'Peter'}) REMOVE %s:German RETURN %s.name", $query);
```

### Remove multiple labels from a node

```php
$n = node()->withProperties(['name' => 'Peter']);
$query = query()
    ->match($n)
    ->remove($n->labeled('German', 'Swedish'))
    ->returning($n->property('name'))
    ->build();

$this->assertStringMatchesFormat("MATCH (%s {name: 'Peter'}) REMOVE %s:German:Swedish RETURN %s.name", $query);
```

## External links

* [Corresponding documentation on Neo4j.com](https://neo4j.com/docs/cypher-manual/current/clauses/remove/)