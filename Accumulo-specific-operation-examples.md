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
uk.gov.gchq.gaffer.data.element.Entity@2a9a78b9[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@53f425d1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@41a9490d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@154a14cb[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@fd2bc3e[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@247ac379[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@3940859e[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2e8a50c5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3b43b07a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3905c0fa[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetElementsInRanges example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsInRanges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetElementsInRanges.html).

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
uk.gov.gchq.gaffer.data.element.Entity@26a38029[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@241c1e40[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6c775823[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2ef40be8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@146c64d7[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@50c69604[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@6a66a7f[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@8839a08[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7fbe0d13[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1bacc256[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2eeca6ce[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3aab3ac1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@35f26e12[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4831a488[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@320a196[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@60befe01[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@469a8efa[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@34a6745[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5e05aab[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1239f2e0[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Edge@c64303[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@50e67c11[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@575441a4[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@a27075c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@38cb8340[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5bae76bc[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2e82450c[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1cadba67[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7818eb31[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@502b6918[count=<java.lang.Integer>4]]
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
        .input(new Pair<>(new EntitySeed(4), new EdgeSeed(4, 5, true)))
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
        "directed" : true,
        "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
      }
    }
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@65f2a894[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@119fda97[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@561403fa[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a5a4894[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5a1cf343[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3538c1f5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@43c50f7b[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3b23f17f[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@6988bb3[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@75dcc5fc[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetElementsWithinSet example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsWithinSet](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetElementsWithinSet.html).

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
uk.gov.gchq.gaffer.data.element.Entity@263cf50[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f2eab4[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1a431a57[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5dd1697b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@415434de[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5567c10a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@57f4f853[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1b8d967[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@612aff4a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a2e1df4[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@625743cf[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@43056c3a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@436aa8cc[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18d12fce[count=<java.lang.Integer>3]]
```
-----------------------------------------------




