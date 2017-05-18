### Description

To build the `SELECT` clause, you have to use the `.select()` method in QueryBuilder.

The `.select()` method can receive: 
- `String`(column using the markdown for it); 
- [`Column`](https://github.com/augustoccesar/QueryBuilder/wiki/Column) instance; 
- [`SelectBuilder`](https://github.com/augustoccesar/QueryBuilder/wiki/SelectBuilder)(nested subquery); 
- [`Aggregation`](https://github.com/augustoccesar/QueryBuilder/wiki/Aggregation) instance; 
- `MutableList`(built using `Column.multiColumns()`).

### Examples

#### Markdown
Both of the following generates the same result for building with [column markdown](https://github.com/augustoccesar/QueryBuilder/wiki/Column#markdown).
```java
.select("{u}id", "{u}name{custom_alias}", "{u}age", "{u}gender")
.select(Column.multiColumns("u", "id", "name{custom_alias}", "age", "gender"))
```

#### Column instance
This is used more inside the library, is not recommended to use to build the queries
because is very verbose and tedious, but can be useful for some automated query builders.

For `Column` constructors, please check its [own page](https://github.com/augustoccesar/QueryBuilder/wiki/Column).
```java
.select(new Column("u", "name", false))
```