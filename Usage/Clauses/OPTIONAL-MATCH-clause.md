The `OPTIONAL MATCH` clause accepts a list of patterns to (optionally) match on.

# Examples

```php
$a = Query::node("a");
$b = Query::node("b");

$statement = Query::new()
	->optionalMatch([$a, $b])
	->build();

$this->assertSame("OPTIONAL MATCH (:a), (:b)", $statement);
```