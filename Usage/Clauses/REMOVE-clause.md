The `REMOVE` clause accepts a list of expressions to remove.

# Examples

```php
$n = Query::variable("n")->withLabels(["foo"]);

$statement = Query::new()
	->remove($n)
	->build();

$this->assertSame("REMOVE n:foo", $statement);
```