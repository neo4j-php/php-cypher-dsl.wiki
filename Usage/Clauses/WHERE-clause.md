The `WHERE` clause accepts an expression that must be satisfied.

# Examples

```php
$expression = Query::variable("n")->gte(Query::literal(10));

$statement = Query::new()
	->where($expression)
	->build();

$this->assertSame("WHERE (n >= 10)", $statement);
```