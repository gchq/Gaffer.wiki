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

_This page has been generated from code. To make any changes please updated the operation examples in the [example](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/tree/master/example/src/main/java/gaffer/example) module, run it and replace the content of this page with the output._


1. [AddElements](#addelements-example)
2. [GetRelatedEntities](#getrelatedentities-example)
3. [GenerateElements](#generateelements-example)
4. [GenerateObjects](#generateobjects-example)
5. [GetAdjacentEntitySeeds](#getadjacententityseeds-example)
6. [GetAllEdges](#getalledges-example)
7. [GetAllElements](#getallelements-example)
8. [GetAllEntities](#getallentities-example)
9. [GetEdgesBySeed](#getedgesbyseed-example)
10. [GetElementsBySeed](#getelementsbyseed-example)
11. [GetEntitiesBySeed](#getentitiesbyseed-example)
12. [GetRelatedEdges](#getrelatededges-example)
13. [GetRelatedElements](#getrelatedelements-example)
14. [GetRelatedEntities](#getrelatedentities-example)


AddElements example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/add/AddElements.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Add elements


```java
new AddElements.Builder()
                .elements(new Entity.Builder()
                                .group("entity")
                                .vertex(6)
                                .property("count", 1)
                                .build(),
                        new Edge.Builder()
                                .group("edge")
                                .source(5).dest(6).directed(true)
                                .property("count", 1)
                                .build())
                .build();
```


Updated graph:
```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5  -->  6
```

This operation can also be written in JSON:

```json
{
  "elements" : [ {
    "class" : "gaffer.data.element.Entity",
    "properties" : {
      "count" : 1
    },
    "group" : "entity",
    "vertex" : 6
  }, {
    "class" : "gaffer.data.element.Edge",
    "properties" : {
      "count" : 1
    },
    "group" : "edge",
    "source" : 5,
    "destination" : 6,
    "directed" : true
  } ]
}
```




GetRelatedEntities example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEntities.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Count all element groups


```java
new OperationChain.Builder()
                .first(new GetAllElements<>())
                .then(new CountGroups())
                .build()
```


Result:

```
GroupCounts{entityGroups={entity=5}, edgeGroups={edge=6}, limitHit=false}
```

This operation chain can also be written in JSON:

```json
{
  "operations" : [ {
    "class" : "gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "gaffer.operation.impl.CountGroups"
  } ]
}
```

-----------------------------------------------

#### Count all element groups with limit


```java
new OperationChain.Builder()
                .first(new GetAllElements<>())
                .then(new CountGroups(5))
                .build()
```


Result:

```
GroupCounts{entityGroups={entity=2}, edgeGroups={edge=3}, limitHit=true}
```

This operation chain can also be written in JSON:

```json
{
  "operations" : [ {
    "class" : "gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "gaffer.operation.impl.CountGroups",
    "limit" : 5
  } ]
}
```

-----------------------------------------------




GenerateElements example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/generate/GenerateElements.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Generate elements from strings


```java
new GenerateElements.Builder<String>()
                .objects(Arrays.asList("1,1", "1,2,1"))
                .generator(new DataGenerator())
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "elementGenerator" : {
    "class" : "gaffer.example.operation.generator.DataGenerator"
  },
  "objects" : [ "1,1", "1,2,1" ]
}
```

-----------------------------------------------

#### Generate elements from domain objects


```java
new GenerateElements.Builder<>()
                .objects(Arrays.asList(
                        new DomainObject1(1, 1),
                        new DomainObject2(1, 2, 1)))
                .generator(new DomainObjectGenerator())
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "elementGenerator" : {
    "class" : "gaffer.example.operation.GenerateElementsExample$DomainObjectGenerator"
  },
  "objects" : [ {
    "class" : "gaffer.example.operation.GenerateElementsExample$DomainObject1",
    "a" : 1,
    "c" : 1
  }, {
    "class" : "gaffer.example.operation.GenerateElementsExample$DomainObject2",
    "a" : 1,
    "b" : 2,
    "c" : 1
  } ]
}
```

-----------------------------------------------




GenerateObjects example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/generate/GenerateObjects.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Generate strings from elements


```java
new GenerateObjects.Builder<Element, String>()
                .elements(Arrays.asList(
                        new Entity.Builder()
                                .group("entity")
                                .vertex(6)
                                .property("count", 1)
                                .build(),
                        new Edge.Builder()
                                .group("edge")
                                .source(5).dest(6).directed(true)
                                .property("count", 1)
                                .build()))
                .generator(new DataGenerator())
                .build();
```


Results:

```
6,1
5,6,1
```

This operation can also be written in JSON:

```json
{
  "elementGenerator" : {
    "class" : "gaffer.example.operation.generator.DataGenerator"
  },
  "elements" : [ {
    "class" : "gaffer.data.element.Entity",
    "properties" : {
      "count" : 1
    },
    "group" : "entity",
    "vertex" : 6
  }, {
    "class" : "gaffer.data.element.Edge",
    "properties" : {
      "count" : 1
    },
    "group" : "edge",
    "source" : 5,
    "destination" : 6,
    "directed" : true
  } ]
}
```

-----------------------------------------------

#### Generate domain objects from elements


```java
new GenerateObjects.Builder<>()
                .elements(Arrays.asList(
                        new Entity.Builder()
                                .group("entity")
                                .vertex(6)
                                .property("count", 1)
                                .build(),
                        new Edge.Builder()
                                .group("edge")
                                .source(5).dest(6).directed(true)
                                .property("count", 1)
                                .build()))
                .generator(new DomainObjectGenerator())
                .build();
```


Results:

```
DomainObject1{a=6, c=1}
DomainObject2{a=5, b=6, c=1}
```

This operation can also be written in JSON:

```json
{
  "elementGenerator" : {
    "class" : "gaffer.example.operation.GenerateObjectsExample$DomainObjectGenerator"
  },
  "elements" : [ {
    "class" : "gaffer.data.element.Entity",
    "properties" : {
      "count" : 1
    },
    "group" : "entity",
    "vertex" : 6
  }, {
    "class" : "gaffer.data.element.Edge",
    "properties" : {
      "count" : 1
    },
    "group" : "edge",
    "source" : 5,
    "destination" : 6,
    "directed" : true
  } ]
}
```

-----------------------------------------------




GetAdjacentEntitySeeds example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetAdjacentEntitySeeds.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get adjacent entity seeds from vertex 2


```java
new GetAdjacentEntitySeeds.Builder()
                .addSeed(new EntitySeed(2))
                .build();
```


Results:

```
EntitySeed{vertex=3}
EntitySeed{vertex=4}
EntitySeed{vertex=5}
EntitySeed{vertex=1}
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------

#### Get adjacent entity seeds along outbound edges from vertex 2


```java
new GetAdjacentEntitySeeds.Builder()
                .addSeed(new EntitySeed(2))
                .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                .build();
```


Results:

```
EntitySeed{vertex=3}
EntitySeed{vertex=4}
EntitySeed{vertex=5}
```

This operation can also be written in JSON:

```json
{
  "includeIncomingOutGoing" : "OUTGOING",
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------

#### Get adjacent entity seeds along outbound edges from vertex 2 with count greater than 1


```java
new GetAdjacentEntitySeeds.Builder()
                .addSeed(new EntitySeed(2))
                .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
EntitySeed{vertex=3}
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "includeIncomingOutGoing" : "OUTGOING",
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------




GetAllEdges example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetAllEdges.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get all edges


```java
new GetAllEdges();
```


Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
```

This operation can also be written in JSON:

```json
{ }
```

-----------------------------------------------

#### Get all edges with count greater than 2


```java
new GetAllEdges.Builder()
                .view(new View.Builder()
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(2))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 2
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  }
}
```

-----------------------------------------------




GetAllElements example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetAllElements.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get all elements


```java
new GetAllElements<>();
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
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{ }
```

-----------------------------------------------

#### Get all elements with count greater than 2


```java
new GetAllElements.Builder<>()
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(2))
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(2))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 2
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 2
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  }
}
```

-----------------------------------------------




GetAllEntities example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetAllEntities.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get all entities


```java
new GetAllEntities();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{ }
```

-----------------------------------------------

#### Get all entities with count greater than 2


```java
new GetAllEntities.Builder()
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(2))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 2
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  }
}
```

-----------------------------------------------




GetEdgesBySeed example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetEdgesBySeed.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get edges by edge seeds 1 to 2 and 2 to 3


```java
new GetEdgesBySeed.Builder()
                .addSeed(new EdgeSeed(1, 2, true))
                .addSeed(new EdgeSeed(2, 3, true))
                .build();
```


Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 1,
      "destination" : 2,
      "directed" : true
    }
  }, {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 2,
      "destination" : 3,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------

#### Get edges by edge seeds 1 to 2 and 2 to 3 with count greater than 2


```java
new GetEdgesBySeed.Builder()
                .addSeed(new EdgeSeed(1, 2, true))
                .addSeed(new EdgeSeed(2, 3, true))
                .view(new View.Builder()
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(2))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 2
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "seeds" : [ {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 1,
      "destination" : 2,
      "directed" : true
    }
  }, {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 2,
      "destination" : 3,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------




GetElementsBySeed example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetElementsBySeed.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get entities and edges by entity seed 2 and edge seed 2 to 3


```java
new GetElementsBySeed.Builder<>()
                .addSeed(new EntitySeed(2))
                .addSeed(new EdgeSeed(2, 3, true))
                .build();
```


Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  }, {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 2,
      "destination" : 3,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------

#### Get entities and edges by entity seed 2 and edge seed 2 to 3 with count greater than 1


```java
new GetElementsBySeed.Builder<>()
                .addSeed(new EntitySeed(2))
                .addSeed(new EdgeSeed(2, 3, true))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  }, {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 2,
      "destination" : 3,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------




GetEntitiesBySeed example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetEntitiesBySeed.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get entities by entity seed 1 and 2


```java
new GetEntitiesBySeed.Builder()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 1
    }
  }, {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------

#### Get entities by entity seed 1 and 2 with count greater than 1


```java
new GetEntitiesBySeed.Builder()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 1
    }
  }, {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------




GetRelatedEdges example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEdges.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get all edges that are connected to vertex 2


```java
new GetRelatedEdges.Builder<EntitySeed>()
                .addSeed(new EntitySeed(2))
                .build()
```


Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------

#### Get all outbound edges that are connected to vertex 2


```java
new GetRelatedEdges.Builder<EntitySeed>()
                .addSeed(new EntitySeed(2))
                .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                .build();
```


Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "includeIncomingOutGoing" : "OUTGOING",
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------

#### Get all outbound edges that are connected to vertex 2 with count greater than 1


```java
new GetRelatedEdges.Builder<EntitySeed>()
                .addSeed(new EntitySeed(2))
                .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                .view(new View.Builder()
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "includeIncomingOutGoing" : "OUTGOING",
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------




GetRelatedElements example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedElements.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get entities and edges that are related to vertex 2


```java
new GetRelatedElements.Builder<EntitySeed, Element>()
                .addSeed(new EntitySeed(2))
                .build();
```


Results:

```
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EntitySeed" : {
      "vertex" : 2
    }
  } ]
}
```

-----------------------------------------------

#### Get all entities and edges that are related to edge 1 to 2


```java
new GetRelatedElements.Builder<EdgeSeed, Element>()
                .addSeed(new EdgeSeed(1, 2, true))
                .build();
```


Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 1,
      "destination" : 2,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------

#### Get all entities and edges that are related to edge 1 to 2 with count greater than 1


```java
new GetRelatedElements.Builder<EdgeSeed, Element>()
                .addSeed(new EdgeSeed(1, 2, true))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "edges" : {
      "edge" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    },
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "seeds" : [ {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 1,
      "destination" : 2,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------




GetRelatedEntities example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEntities.html).

Using this simple directed graph:

```
    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```
-----------------------------------------------

#### Get all entities that are connected to edge 1 to 2


```java
new GetRelatedEntities.Builder<EdgeSeed>()
                .addSeed(new EdgeSeed(1, 2, true))
                .build()
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
```

This operation can also be written in JSON:

```json
{
  "seeds" : [ {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 1,
      "destination" : 2,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------

#### Get all entities that are connected to edge 1 to 2 with count greater than 1


```java
new GetRelatedEntities.Builder<EdgeSeed>()
                .addSeed(new EdgeSeed(1, 2, true))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .filter(new ElementFilter.Builder()
                                        .select("count")
                                        .execute(new IsMoreThan(1))
                                        .build())
                                .build())
                        .build())
                .build();
```


Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```

This operation can also be written in JSON:

```json
{
  "view" : {
    "entities" : {
      "entity" : {
        "filterFunctions" : [ {
          "function" : {
            "class" : "gaffer.function.simple.filter.IsMoreThan",
            "value" : 1
          },
          "selection" : [ {
            "key" : "count"
          } ]
        } ]
      }
    }
  },
  "seeds" : [ {
    "gaffer.operation.data.EdgeSeed" : {
      "source" : 1,
      "destination" : 2,
      "directed" : true
    }
  } ]
}
```

-----------------------------------------------