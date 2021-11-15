The `SET` clause accepts a set of expressions to set.

# Examples

```php
$a = Query::variable("a")->assign(Query::literal(10));
$b = Query::variable("b")->assign(Query::literal(15));

$statement = Query::new()
	->set([$a, $b])
	->build();

$this->assertSame("SET (a = 10), (b = 15)", $statement);
```