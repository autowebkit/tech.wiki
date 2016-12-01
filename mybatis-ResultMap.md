When mybatis use the select clause, you can set the result type as `resultType` or `resultMap`. you can only use one of them in a select. 

`resultType`	The fully qualified class name or alias for the expected type that will be returned from this statement. Note that in the case of collections, this should be the type that the collection contains, not the type of the collection itself. 

`resultMap`	A named reference to an external resultMap. Result maps are the most powerful feature of MyBatis, and with a good understanding of them, many difficult mapping cases can be solved. 

For a select clause return one row data, the result data was composed as a map, key is the table's column name, and value is the column value, if no row selected, it will return `null`; while if the `select` return more than one rows, it will return **a list of `returnType` data**, if no row selected, it will return an empty list(It depends on mybatis implementation). 