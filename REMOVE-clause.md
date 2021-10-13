The `REMOVE` clause accepts a list of expressions to remove.

# Examples

```php
$n = Query::node("n");

$statement = Query::new()
	->remove($n)
	->build();

$this->assertSame("REMOVE (:n)", $statement);
```