The `CREATE` clause accepts a list of patterns to create.

# Example

```php
$tom = Query::node("Person")->named("tom");

$statement = Query::new()
	->create($tom)
	->build();

$this->assertSame("CREATE (tom:Person)", $statement);
```