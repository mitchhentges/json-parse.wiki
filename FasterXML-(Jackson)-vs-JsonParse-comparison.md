Comparison (lower is better):
![](https://github.com/mitchhentges/json-parse/blob/master/resources/comparison-nocache.png)
![](https://github.com/mitchhentges/json-parse/blob/master/resources/comparison-cache.png)

So, if just a little bit of parsing is needed, `JsonParse` has less overhead. If a lot of parsing is occurring, then `Jackson` is faster.

For these tests, the converted JSON was always `{"a":true, "foo": "confirmed", "bar": -3.642}`. Additionally, for each "case" (where _i_ is the number of sequential conversions on the same JSON string), the JVM was started fresh. So, the results of each case should be fully independent.