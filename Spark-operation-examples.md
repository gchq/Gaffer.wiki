Copyright 2016-2017 Crown Copyright

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.


_This page has been generated from code. To make any changes please update the examples in the [spark-examples](https://github.com/gchq/Gaffer/tree/master/library/spark/spark-examples/src/main/java/uk/gov/gchq/gaffer/spark/examples) module, run it and replace the content of this page with the output._


1. [GetDataFrameOfElements](#getdataframeofelements-example)
2. [GetJavaRDDOfAllElements](#getjavarddofallelements-example)
3. [GetJavaRDDOfElements](#getjavarddofelements-example)
4. [GetRDDOfAllElements](#getrddofallelements-example)
5. [GetRDDOfElements](#getrddofelements-example)


GetDataFrameOfElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.spark.operation.dataframe.GetDataFrameOfElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/spark/operation/dataframe/GetDataFrameOfElements.html).

#### Get data frame of elements with entity group

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
GetDataFrameOfElements operation = new GetDataFrameOfElements.Builder()
                .view(new View.Builder()
                        .entity("entity")
                        .build()).
                .sqlContext(sqlc)
                .build();
Dataset<Row> df = getGraph().execute(operation, new User("user01"));
df.show();
```

The results are:

```
+------+------+-----+
| group|vertex|count|
+------+------+-----+
|entity|     1|    3|
|entity|     2|    1|
|entity|     3|    2|
|entity|     4|    1|
|entity|     5|    3|
+------+------+-----
```
As Java:


```java
df.filter("vertex = 1 OR vertex = 2").show();
```

The results are:

```
+------+------+-----+
| group|vertex|count|
+------+------+-----+
|entity|     1|    3|
|entity|     2|    1|
+------+------+-----
```
As Java:


```java
df.filter("count > 1").show();
```

The results are:

```
+------+------+-----+
| group|vertex|count|
+------+------+-----+
|entity|     1|    3|
|entity|     3|    2|
|entity|     5|    3|
+------+------+-----
```
#### Get data frame of elements with edge group

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
GetDataFrameOfElements operation = new GetDataFrameOfElements.Builder()
                .view(new View.Builder()
                        .entity("edge")
                        .build()).
                .sqlContext(sqlc)
                .build();
Dataset<Row> df = getGraph().execute(operation, new User("user01"));
df.show();
```

The results are:

```
+-----+---+---+-----+
|group|src|dst|count|
+-----+---+---+-----+
| edge|  1|  2|    3|
| edge|  1|  4|    1|
| edge|  2|  3|    2|
| edge|  2|  4|    1|
| edge|  2|  5|    1|
| edge|  1|  2|    3|
| edge|  3|  4|    4|
| edge|  2|  3|    2|
| edge|  1|  4|    1|
| edge|  2|  4|    1|
| edge|  3|  4|    4|
| edge|  2|  5|    1|
+-----+---+---+-----
```
As Java:


```java
df.filter("src = 1 OR src = 3").show();
```

The results are:

```
+-----+---+---+-----+
|group|src|dst|count|
+-----+---+---+-----+
| edge|  1|  2|    3|
| edge|  1|  4|    1|
| edge|  1|  2|    3|
| edge|  3|  4|    4|
| edge|  1|  4|    1|
| edge|  3|  4|    4|
+-----+---+---+-----
```
As Java:


```java
df.filter("count > 1").show();
```

The results are:

```
+-----+---+---+-----+
|group|src|dst|count|
+-----+---+---+-----+
| edge|  1|  2|    3|
| edge|  2|  3|    2|
| edge|  1|  2|    3|
| edge|  3|  4|    4|
| edge|  2|  3|    2|
| edge|  3|  4|    4|
+-----+---+---+-----
```



GetJavaRDDOfAllElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.spark.operation.javardd.GetJavaRDDOfAllElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/spark/operation/javardd/GetJavaRDDOfAllElements.html).

#### get Java RDD of elements

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
GetJavaRDDOfAllElements<ElementId> operation = new GetJavaRDDOfAllElements.Builder<>()
                .javaSparkContext(sc)
                .build();
JavaRDD<Element> rdd = graph.execute(operation, new User("user01"));
List<Element> elements = rdd.collect();
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Entity@7a69f009[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3e4ec710[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5895053f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@47f3d27c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5981c513[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@10509800[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@601ccbc8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@39259585[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6edb66ef[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7a5f63ac[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7c9ba5a4[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@69078e0f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5c5e61de[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5d9d2bfa[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7c0a0368[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29a89d10[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@657596a[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@32a170a1[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1e1c34de[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@73316a10[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@4f91f115[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@760ca43e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@949c4e5[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@71d04e36[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@31091040[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@22b76f0b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@659ef954[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@164cba2f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6fbe33b6[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7668d67d[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@642ec5bd[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@174086d5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@97d2408[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3916c064[count=<java.lang.Integer>1]]
```
#### get Java RDD of elements returning edges only

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
GetJavaRDDOfAllElements<ElementId> operation = new GetJavaRDDOfAllElements.Builder<>()
                .view(new View.Builder()
                        .edge("edge")
                        .build())
                .javaSparkContext(sc)
                .build();
JavaRDD<Element> rdd = graph.execute(operation, new User("user01"));
List<Element> elements = rdd.collect();
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Edge@57df8c89[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ca1a458[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@515fec68[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@11df2bdf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3acf46a9[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6b9da6cc[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@458f2b7b[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2d6661c6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6ddc80cd[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6b71f07c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5719ca9a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@49eff9ee[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@403cd2f6[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@24aa289d[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@3d7e6b88[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@be8c540[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2d651da9[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@587e2658[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@169224f4[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5b9d31a3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5e90e72c[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@77755640[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@70c769de[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@42655e4c[count=<java.lang.Integer>1]]
```



GetJavaRDDOfElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.spark.operation.javardd.GetJavaRDDOfElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/spark/operation/javardd/GetJavaRDDOfElements.html).

#### get Java RDD of elements

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
GetJavaRDDOfElements operation = new GetJavaRDDOfElements.Builder()
                .input(new EdgeSeed(1, 2, true), new EdgeSeed(2, 3, true))
                .javaSparkContext(sc)
                .build();
JavaRDD<Element> rdd = graph.execute(operation, new User("user01"));
List<Element> elements = rdd.collect();
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Entity@55500099[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6eee98a9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@45bc393b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c6acc72[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@29eb4fae[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@33dab1ea[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@178b234b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3d287494[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@4ecdcaa0[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@287e6772[count=<java.lang.Integer>2]]
```
#### get Java RDD of elements returning edges only

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
GetJavaRDDOfElements operation = new GetJavaRDDOfElements.Builder()
                .input(new EdgeSeed(1, 2, true), new EdgeSeed(2, 3, true))
                .view(new View.Builder()
                        .edge("edge")
                        .build())
                .javaSparkContext(sc)
                .build();
JavaRDD<Element> rdd = graph.execute(operation, new User("user01"));
List<Element> elements = rdd.collect();
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Edge@6d73be54[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3d86dcb5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6f6768a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5f4b0f37[count=<java.lang.Integer>2]]
```



GetRDDOfAllElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.spark.operation.scalardd.GetRDDOfAllElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/spark/operation/scalardd/GetRDDOfAllElements.html).

#### get RDD of all elements

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Scala:


```scala
val operation = new GetRDDOfAllElements.Builder()
    .sparkContext(sc)
    .build()
val rdd = graph.execute(operation, new User(\"user01\"))
val elements = rdd.collect())
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Entity@45c7239e[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@8a17eb[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@150ed956[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5142f8ed[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2d65ea88[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d809580[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@1ea7270f[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@58e431a6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5ad7b198[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@230213d7[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@4bad7e7[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d2abfd7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1a168a9b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29b9aea5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7b6e519a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53128d27[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@7d7e878c[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@19d6d200[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@103da221[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@57017eb4[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@5e4ac13f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@71234e24[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@c72d68b[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@505aed6f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@58919d62[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3328ba3a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@29f4f45a[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2e42559e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7a6cb7b9[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ce33ba4[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@23b5846[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3e69133a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2127aa31[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@348c8baa[count=<java.lang.Integer>1]]
```



GetRDDOfElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.spark.operation.scalardd.GetRDDOfElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/spark/operation/scalardd/GetRDDOfElements.html).

#### get RDD of elements

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Scala:


```scala
val operation = new GetRDDOfElements.Builder()
    .input(new EdgeSeed(1, 2, true), new EdgeSeed(2, 3, true))
    .sparkContext(sc)
    .build()
val rdd = graph.execute(operation, new User(\"user01\"))
val elements = rdd.collect())
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Entity@60958595[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3e6105f3[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4928f8d9[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53d957f5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1facc936[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@29d409ad[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@27b4c27e[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3e4b5f82[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@4757d404[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4ec72422[count=<java.lang.Integer>2]]
```
The normal Spark methods are now available on the RDD, e.g.:
As Scala:


```scala
rdd.count()
```

The result is:
```
5
```
#### get RDD of elements returning edges only

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Scala:


```scala
val operation = new GetRDDOfElements.Builder()
    .input(new EdgeSeed(1, 2, true), new EdgeSeed(2, 3, true))
    .view(new View.Builder()
                .edge("edge")
                .build())
    .sparkContext(sc)
    .build()
val rdd = graph.execute(operation, new User(\"user01\"))
val elements = rdd.collect())
      
```

The results are:

```
uk.gov.gchq.gaffer.data.element.Edge@2402414[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@14e27432[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5c63155a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3270abb7[count=<java.lang.Integer>2]]
```

