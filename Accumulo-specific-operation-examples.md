Copyright 2016 Crown Copyright

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

_This page has been generated from code. To make any changes please update the Acccumulo operation examples in the [example](https://github.com/gchq/Gaffer/tree/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example) module, run it and replace the content of this page with the output._


1. [GetEdgesBetweenSets](#getedgesbetweensets-example)
2. [GetEdgesInRanges](#getedgesinranges-example)
3. [GetEdgesWithinSet](#getedgeswithinset-example)
4. [GetElementsBetweenSets](#getelementsbetweensets-example)
5. [GetElementsInRanges](#getelementsinranges-example)
6. [GetElementsWithinSet](#getelementswithinset-example)
7. [GetEntitiesInRanges](#getentitiesinranges-example)


GetEdgesBetweenSets example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesBetweenSets](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetEdgesBetweenSets.html).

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
        final GetEdgesBetweenSets operation = new GetEdgesBetweenSets.Builder()
                .addSeed(new EntitySeed(1))
                .addSeedB(new EntitySeed(2))
                .addSeedB(new EntitySeed(4))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ],
  "seedsB" : [ {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  }, {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 4,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesBetweenSets"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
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
        final GetEdgesBetweenSets operation = new GetEdgesBetweenSets.Builder()
                .addSeed(new EntitySeed(1))
                .addSeedB(new EntitySeed(2))
                .addSeedB(new EntitySeed(4))
                .view(new View.Builder()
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
  "view" : {
    "edges" : {
      "edge" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : { }
  },
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ],
  "seedsB" : [ {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  }, {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 4,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesBetweenSets"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetEdgesInRanges example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesInRanges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetEdgesInRanges.html).

#### Get all edges in the range from edge 1_2 to edge 1_4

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
        final GetEdgesInRanges<Pair<EdgeSeed>> operation = new GetEdgesInRanges.Builder<Pair<EdgeSeed>>()
                .addSeed(new Pair<>(new EdgeSeed(1, 2, true), new EdgeSeed(1, 4, true)))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.accumulostore.utils.Pair",
    "first" : {
      "uk.gov.gchq.gaffer.operation.data.EdgeSeed" : {
        "source" : 1,
        "destination" : 2,
        "directed" : true,
        "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
      }
    },
    "second" : {
      "uk.gov.gchq.gaffer.operation.data.EdgeSeed" : {
        "source" : 1,
        "destination" : 4,
        "directed" : true,
        "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
      }
    }
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesInRanges"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Get all edges in the range from edge 1_2 to edge 4_5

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
        final GetEdgesInRanges<Pair<ElementSeed>> operation = new GetEdgesInRanges.Builder<Pair<ElementSeed>>()
                .addSeed(new Pair<>((ElementSeed) new EdgeSeed(1, 2, true), new EdgeSeed(4, 5, true)))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.accumulostore.utils.Pair",
    "first" : {
      "uk.gov.gchq.gaffer.operation.data.EdgeSeed" : {
        "source" : 1,
        "destination" : 2,
        "directed" : true,
        "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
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

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesInRanges"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
```
-----------------------------------------------




GetEdgesWithinSet example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesWithinSet](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetEdgesWithinSet.html).

#### Get edges within set of vertices 1 and 2 and 3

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
        final GetEdgesWithinSet operation = new GetEdgesWithinSet.Builder()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .addSeed(new EntitySeed(3))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 3,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesWithinSet"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get edges within set of vertices 1 and 2 and 3 with count greater than 2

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
        final GetEdgesWithinSet operation = new GetEdgesWithinSet.Builder()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .addSeed(new EntitySeed(3))
                .view(new View.Builder()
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
  "view" : {
    "edges" : {
      "edge" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : { }
  },
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 3,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEdgesWithinSet"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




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
        final GetElementsBetweenSets<Element> operation = new GetElementsBetweenSets.Builder<>()
                .addSeed(new EntitySeed(1))
                .addSeedB(new EntitySeed(2))
                .addSeedB(new EntitySeed(4))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ],
  "seedsB" : [ {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  }, {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 4,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsBetweenSets"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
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
        final GetElementsBetweenSets<Element> operation = new GetElementsBetweenSets.Builder<>()
                .addSeed(new EntitySeed(1))
                .addSeedB(new EntitySeed(2))
                .addSeedB(new EntitySeed(4))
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
  "view" : {
    "edges" : {
      "edge" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ],
  "seedsB" : [ {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  }, {
    "uk.gov.gchq.gaffer.operation.data.EntitySeed" : {
      "vertex" : 4,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsBetweenSets"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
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
        final GetElementsInRanges<Pair<EntitySeed>, Element> operation = new GetElementsInRanges.Builder<Pair<EntitySeed>, Element>()
                .addSeed(new Pair<>(new EntitySeed(1), new EntitySeed(4)))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.accumulostore.utils.Pair",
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

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsInRanges"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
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
        final GetElementsInRanges<Pair<ElementSeed>, Element> operation = new GetElementsInRanges.Builder<Pair<ElementSeed>, Element>()
                .addSeed(new Pair<>(new EntitySeed(4), new EdgeSeed(4, 5, true)))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.accumulostore.utils.Pair",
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

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsInRanges"
```

Results:

```
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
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
        final GetElementsWithinSet<Element> operation = new GetElementsWithinSet.Builder<>()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .addSeed(new EntitySeed(3))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 3,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsWithinSet"
```

Results:

```
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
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
        final GetElementsWithinSet<Element> operation = new GetElementsWithinSet.Builder<>()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .addSeed(new EntitySeed(3))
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
  "view" : {
    "edges" : {
      "edge" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 2
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 3,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetElementsWithinSet"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetEntitiesInRanges example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEntitiesInRanges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/operation/impl/GetEntitiesInRanges.html).

#### Get all entities in the range from entity 1 to entity 4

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
        final GetEntitiesInRanges<Pair<EntitySeed>> operation = new GetEntitiesInRanges.Builder<Pair<EntitySeed>>()
                .addSeed(new Pair<>(new EntitySeed(1), new EntitySeed(4)))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "NONE",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.accumulostore.utils.Pair",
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

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEntitiesInRanges"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Get all entities in the range from entity 4 to edge 4_5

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
        final GetEntitiesInRanges<Pair<ElementSeed>> operation = new GetEntitiesInRanges.Builder<Pair<ElementSeed>>()
                .addSeed(new Pair<>(new EntitySeed(4), new EdgeSeed(4, 5, true)))
                .build();
```

As JSON:

```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "NONE",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.accumulostore.utils.Pair",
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

When used in a chain add the class as a property:

```json
"class" : "uk.gov.gchq.gaffer.accumulostore.operation.impl.GetEntitiesInRanges"
```

Results:

```
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




