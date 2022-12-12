The `Query` class is used to combine multiple clauses into a single query. To create a new query, you can either use `Query::new()` or the `query()` function.

You can use any of the provided functions to construct and add clause to the query, or you can use `Query::addClause` to add a `Clause` class directly.

## Examples

The example below combines a `WHERE` clause with a `RETURN` clause.

```php
$nineties = Query::node("Movie");
$expression = $nineties->property('released')->gte(1990)->and($nineties->property('released')->lt(2000));

$statement = Query::new()
    ->match($nineties)
    ->where($expression)
    ->returning($nineties->property("title"))
    ->build();

$this->assertStringMatchesFormat("MATCH (%s:Movie) WHERE ((%s.released >= 1990) AND (%s.released < 2000)) RETURN %s.title", $statement);
```