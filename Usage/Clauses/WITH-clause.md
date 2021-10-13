The `WITH` clause accepts a list of expression, with optionally an alias for each expression.

# Examples

```php
$statement = Query::new()
	->with(["n" => Query::variable("a")])
	->build();

$this->assertSame("WITH a AS n", $statement);
```