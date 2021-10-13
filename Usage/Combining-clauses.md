The `Query` class is used to combine multiple clauses into a single query. To create a new query, you can either use `Query::new()` or construct a new `Query` class.

You can use any of the provided functions to construct and add clause to the query, or you can use `Query::addClause` to add a clause directly.

# Examples

The example below combines a `WHERE` clause with a `RETURN` clause.

```php
$nineties = Query::variable("nineties");
$released = $nineties->property("released");
$movie = Query::node("Movie")->named($nineties);
$expression = $released->gte(Query::literal(1990))->and($released->lt(Query::literal(2000)));

$statement = Query::new()
        ->match($movie)
	->where($expression)
	->returning($nineties->property("title"))
	->build();

$this->assertSame("MATCH (nineties:Movie) WHERE ((nineties.released >= 1990) AND (nineties.released < 2000)) RETURN nineties.title", $statement);
```