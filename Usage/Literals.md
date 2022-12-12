You can use literals in your Cypher query by using the `Query::literal` helper function. 

In most cases, PHP literals are automatically converted to Cypher literals. However, sometimes this is not possible, because the type is not supported in PHP (such as `Time` and `Point` types). In these cases, the literal needs to be constructed explicitly.

## Examples

To use the number `10` in your query:

```php
$ten = Query::literal(10);
```

To use the string `foobar` in your query:

```php
$foobar = Query::literal("foobar");
```

To use double quotes in your string:

```php
$foobar = Query::literal("foobar")->useDoubleQuotes();
```