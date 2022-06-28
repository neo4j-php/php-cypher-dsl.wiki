The [`CALL`](https://neo4j.com/docs/cypher-manual/current/clauses/call-subquery/) clause accepts a subquery or a decorator.

# Examples

```php
$statement = Query::new()
	->call(function (Query $query) {
                $name = Query::variable("name");
                $signature = Query::variable("signature");

                $query->callProcedure("dbms.procedures", [], [$name, $signature]);
        })
        ->build();

$this->assertSame("CALL { CALL dbms.procedures() YIELD name, signature }", $statement);
```

```php
$tom = Query::node("Person")->withProperties(["name" => Query::literal("Tom Hanks")]);
$coActors = Query::node();

$subQuery = Query::new()
    ->match($tom->relationshipTo(Query::node(), "ACTED_IN")->relationshipFrom($coActors, "ACTED_IN"))
    ->returning($coActors->property("name"));

$statement = Query::new()->call($subQuery)->build();

$this->assertStringMatchesFormat("CALL { MATCH (:Person {name: 'Tom Hanks'})-[:`ACTED_IN`]->()<-[:`ACTED_IN`]-(%s) RETURN %s.name }", $statement);
```