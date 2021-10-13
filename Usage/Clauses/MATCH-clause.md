The `MATCH` clause accepts a list of patterns to match on.

# Examples

```php
$a = Query::node("a");
$b = Query::node("b");
$c = Query::node("c");

$statement = Query::new()
	->match([$a, $b, $c])
	->build();

$this->assertSame("MATCH (:a), (:b), (:c)", $statement);
```