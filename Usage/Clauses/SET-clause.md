The `SET` clause accepts a set of expressions to set.

# Examples

```php
$a = Query::variable("a");
$b = Query::variable("b");

$statement = Query::new()
	->set([$a, $b])
	->build();

$this->assertSame("SET a, b", $statement);
```