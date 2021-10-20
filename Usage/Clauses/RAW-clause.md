The `RAW` clause is a pseudo-clause that accepts a clause name and a clause subject.

# Examples

```php
$nested = Query::variable("nested");

$statement = Query::new()
	->raw("UNWIND", sprintf("%s AS x", $nested->toQuery()))
	->build();

$this->assertSame("UNWIND nested AS x", $statement);
```