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


_This page has been generated from code. To make any changes please update the example doc in the [doc](https://github.com/gchq/Gaffer/tree/master/doc/src/main/java/uk/gov/gchq/gaffer/doc) module, run it and replace the content of this page with the output._


1. [GetElementsBetweenSets](#getelementsbetweensets-example)
2. [GetElementsInRanges](#getelementsinranges-example)
3. [GetElementsWithinSet](#getelementswithinset-example)


GetElementsBetweenSets example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsBetweenSets](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetElementsBetweenSets.html).

### Required fields
No required fields


#### Get elements within set of vertices 1 and 2 and 4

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
final GetElementsBetweenSets operation = new GetElementsBetweenSets.Builder()
        .input(new EntitySeed(1))
        .inputB(new EntitySeed(2), new EntitySeed(4))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsBetweenSets",
  "input" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ],
  "inputB" : [ {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 4,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@509547fe[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@ce3aca0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@69eff89d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@620c693[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@42c82a05[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c620b6f[count=<java.lang.Integer>1]]
```
-----------------------------------------------

#### Get elements within set of vertices 1 and 2 and 4 with count greater than 2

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
final GetElementsBetweenSets operation = new GetElementsBetweenSets.Builder()
        .input(new EntitySeed(1))
        .inputB(new EntitySeed(2), new EntitySeed(4))
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(2))
                                .build())
                        .build())
                .edge("edge", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(2))
                                .build())
                        .build())
                .build())
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsBetweenSets",
  "view" : {
    "edges" : {
      "edge" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "input" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ],
  "inputB" : [ {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 4,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@7e9d7744[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4ddaacb1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4fbbc2ac[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3708e83e[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetElementsInRanges example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsInRanges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetElementsInRanges.html).

### Required fields
No required fields


#### Get all elements in the range from entity 1 to entity 4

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
final GetElementsInRanges operation = new GetElementsInRanges.Builder()
        .input(new Pair<>(new EntitySeed(1), new EntitySeed(4)))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsInRanges",
  "input" : [ {
    "class" : "uk.gov.gchq.gaffer.commonutil.pair.Pair",
    "first" : {
      "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
        "vertex" : 1,
        "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
      }
    },
    "second" : {
      "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
        "vertex" : 4,
        "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
      }
    }
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@51977ed4[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3ee4783b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@18a5afcd[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13afe6e4[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@79244b9b[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@641cc124[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@51f2d1ad[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d8685b1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@66a57909[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64329118[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@238a5b8a[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2aa8e947[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6708b02a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@17424782[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@66e518eb[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@b6a37a1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@29414f06[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2c3a63fb[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@62d604d7[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@38dbf013[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@1bc1b171[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@641b2c49[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@36b97ca1[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5105590d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@47592065[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7a1d35a3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@73c1235[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c8aeeee[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@725eb312[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@617d30d7[count=<java.lang.Integer>4]]
```
-----------------------------------------------

#### Get all elements in the range from entity 4 to edge 4_5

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
final GetElementsInRanges operation = new GetElementsInRanges.Builder()
        .input(new Pair<>(new EntitySeed(4), new EdgeSeed(4, 5, DirectedType.EITHER)))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsInRanges",
  "input" : [ {
    "class" : "uk.gov.gchq.gaffer.commonutil.pair.Pair",
    "first" : {
      "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
        "vertex" : 4,
        "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
      }
    },
    "second" : {
      "uk.gov.gchq.gaffer.operation.data.EdgeSeed" : {
        "source" : 4,
        "destination" : 5,
        "directedType" : "EITHER",
        "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
      }
    }
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@7f00912e[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79f3d49b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@36536973[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5a6b2ad1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@21195953[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46a906e7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6b1cf7b0[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68a265a0[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@39a6a26[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@d8aca8c[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetElementsWithinSet example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsWithinSet](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetElementsWithinSet.html).

### Required fields
No required fields


#### Get elements within set of vertices 1 and 2 and 3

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
final GetElementsWithinSet operation = new GetElementsWithinSet.Builder()
        .input(new EntitySeed(1), new EntitySeed(2), new EntitySeed(3))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsWithinSet",
  "input" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 3,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@41a3a7b1[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2bffbf34[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@26a30947[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4b269165[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1764399f[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@41342258[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7fe3f208[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b1e928[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@362f9060[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@56e9421f[count=<java.lang.Integer>2]]
```
-----------------------------------------------

#### Get elements within set of vertices 1 and 2 and 3 with count greater than 2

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
final GetElementsWithinSet operation = new GetElementsWithinSet.Builder()
        .input(new EntitySeed(1), new EntitySeed(2), new EntitySeed(3))
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(2))
                                .build())
                        .build())
                .edge("edge", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(2))
                                .build())
                        .build())
                .build())
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsWithinSet",
  "view" : {
    "edges" : {
      "edge" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "input" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 3,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@639b34f4[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@443e4970[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@447dfac0[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@37c71eb1[count=<java.lang.Integer>3]]
```
-----------------------------------------------




