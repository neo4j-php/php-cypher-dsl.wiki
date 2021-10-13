The `DELETE` clause accepts a list of nodes to be deleted

# Examples

```php
$tom = Query::node("Person")->named("tom");

$statement = Query::new()
	->delete($tom)
	->build();

$this->assertSame("DELETE (tom:Person)", $statement);
```

```php
$tom = Query::node("Person")->named("tom");

$statement = Query::new()
	->detachDelete($tom)
	->build();

$this->assertSame("DETACH DELETE (tom:Person)", $statement);
```