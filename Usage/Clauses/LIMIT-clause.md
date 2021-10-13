The `LIMIT` clause accepts an expression that returns a scalar that is the limit.

# Examples

```php
$statement = Query::new()
        ->limit(Query::literal(10))
	->build();

$this->assertSame("LIMIT 10", $statement);
```