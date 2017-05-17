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
uk.gov.gchq.gaffer.data.element.Entity@93e7924[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@57e9c736[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@73a08c13[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@33334038[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7301bda[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@244a8cfd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@53fd4c73[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7a66e4b4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7d8fcee9[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@d5288c1[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@34f5d3cc[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79fbc2a2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7a00a3f2[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@630d28f3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@797ceced[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5eb5cfb2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2155f8a5[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2b9506cc[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@35908cd7[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@45280d88[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@4b365558[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@48969994[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@79515265[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7c90548a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5f542d5[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@795321c6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@a6286f3[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7428b731[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5b64b08b[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3b59e730[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@2512bbb6[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@14b2011a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6aac1bef[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1eb811ed[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@b36f11a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4e73173a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6cd035e0[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6663d198[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5ae1426f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@cfd44ce[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@616f1f84[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@19f8ed20[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@495a264a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2fe7c09b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@366d69dc[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@682213dc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@70d210e4[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6120e57d[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@3c5e430c[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@441a0ba8[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@24af76ff[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@42c2741a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@c4a196d[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18190407[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@475e8175[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@166d5f20[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@4a30bdf1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a59b18c[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@3d60e94a[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7ab14fe3[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@67f64fc[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34c28576[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@ed2001d[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7eec8873[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3495bd6[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@230097fc[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@3dcca969[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@277911b3[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Edge@13f124d8[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1abdd5fd[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@71a58e5c[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6699e109[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@5fc3278f[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1dee1663[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2e0c0162[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@25b3fdc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@44e28f47[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29d2c4b6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@671bc7ff[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3ce5b11f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6cad9973[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53650724[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6af80688[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7b842f81[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7b624783[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@c523ec[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2aa3a93a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@700163c8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@19b67c14[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3045e68d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@71873c6[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7cfc5fce[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@5600da99[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@496e3f5a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@dace3f2[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1330dfa6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@43341b4b[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7b187898[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1141b77a[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@419871b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@67942a90[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ff04242[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@4396c4a1[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b7fb297[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4d79c9c2[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@10c6707d[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@7663c759[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@170e3f92[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@349ee750[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6c2deec0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@49cb513[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6208f8bd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@216f27cb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@223796c8[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@43628bb0[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@660a5e71[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Edge@20f0a0a9[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ee6ed4d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4ab99824[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d04e4d[count=<java.lang.Integer>2]]
```



