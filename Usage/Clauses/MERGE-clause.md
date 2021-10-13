The `MERGE` accepts a pattern to merge, and optionally a clause to execute when the pattern is created and/or when it is matched.

# Examples

```php
$a = Query::node("a");

$statement = Query::new()
	->merge($a)
	->build();

$this->assertSame("MERGE (:a)", $statement);
```