The `WHERE` clause accepts an expression that must be satisfied.

# Examples

```php
$expression = Query::variable("n")->gte(Query::literal(10));

$statement = Query::new()
	->where($expression)
	->build();

$this->assertSame("WHERE (n >= 10)", $statement);
```

```php
$variable = Query::variable("n");

$exists = new Exists((new MatchClause())->addPattern(Query::node()->named($variable)));
$expression = $exists->and($variable->gte(Query::literal(10)));

$statement = Query::new()
	->where($expression)
	->build();

$this->assertSame("WHERE ((EXISTS { MATCH (n) }) AND (n >= 10))", $statement);
```