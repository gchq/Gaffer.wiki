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

_This page has been generated from code. To make any changes please update the operation examples in the [example](https://github.com/gchq/Gaffer/tree/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example) module, run it and replace the content of this page with the output._


1. [AddElements](#addelements-example)
2. [CountGroups](#countgroups-example)
3. [Deduplicate](#deduplicate-example)
4. [GenerateElements](#generateelements-example)
5. [GenerateObjects](#generateobjects-example)
6. [GetAdjacentEntitySeeds](#getadjacententityseeds-example)
7. [GetAllEdges](#getalledges-example)
8. [GetAllElements](#getallelements-example)
9. [GetAllEntities](#getallentities-example)
10. [GetEdges](#getedges-example)
11. [GetElements](#getelements-example)
12. [GetEntities](#getentities-example)
13. [Limit](#limit-example)
14. [NamedOperation](#namedoperation-example)


In addition to these core operations, stores can implement their own specific operations. See [Accumulo specific operation examples](https://github.com/gchq/Gaffer/wiki/Accumulo-specific-operation-examples).

AddElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.add.AddElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/add/AddElements.html).

#### Add elements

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

As JSON:


```json
{
  "validate" : true,
  "skipInvalidElements" : false,
  "elements" : [ {
    "properties" : {
      "count" : 1
    },
    "group" : "entity",
    "vertex" : 6,
    "class" : "uk.gov.gchq.gaffer.data.element.Entity"
  }, {
    "properties" : {
      "count" : 1
    },
    "group" : "edge",
    "source" : 5,
    "destination" : 6,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.data.element.Edge"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.add.AddElements"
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



CountGroups example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.CountGroups](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/CountGroups.html).

#### Count all element groups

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
final OperationChain<GroupCounts> opChain = new OperationChain.Builder()
        .first(new GetAllElements<>())
        .then(new CountGroups())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.CountGroups"
  } ]
}
```

Result:

```
GroupCounts{entityGroups={entity=5}, edgeGroups={edge=6}, limitHit=false}
```
-----------------------------------------------

#### Count all element groups with limit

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
final OperationChain<GroupCounts> opChain = new OperationChain.Builder()
        .first(new GetAllElements<>())
        .then(new CountGroups(5))
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.CountGroups",
    "limit" : 5
  } ]
}
```

Result:

```
GroupCounts{entityGroups={entity=2}, edgeGroups={edge=3}, limitHit=true}
```
-----------------------------------------------




Deduplicate example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.Deduplicate](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/Deduplicate.html).

Note - deduplication is done using an in memory HashSet, so it is not advised for a large number of results.
#### Without deduplicating edges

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
final GetEdges<ElementSeed> operation = new GetEdges.Builder<>()
        .addSeed(new EntitySeed(1))
        .addSeed(new EntitySeed(2))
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
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### With deduplicate edges flag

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
final GetEdges<ElementSeed> build = new GetEdges.Builder<>()
        .addSeed(new EntitySeed(1))
        .addSeed(new EntitySeed(2))
        .deduplicate(true)
        .build();
```

As JSON:


```json
{
  "deduplicate" : true,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### With deduplicate edges chain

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
final OperationChain<CloseableIterable<Edge>> opChain = new OperationChain.Builder()
        .first(new GetEdges.Builder<>()
                .addSeed(new EntitySeed(1))
                .addSeed(new EntitySeed(2))
                .build())
        .then(new Deduplicate<Edge>())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "BOTH",
    "seedMatching" : "RELATED",
    "populateProperties" : true,
    "seeds" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.Deduplicate",
    "deduplicate" : false
  } ]
}
```

Result:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------




GenerateElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/generate/GenerateElements.html).

#### Generate elements from strings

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
final GenerateElements<String> operation = new GenerateElements.Builder<String>()
        .objects(Arrays.asList("1,1", "1,2,1"))
        .generator(new DataGenerator())
        .build();
```

As JSON:


```json
{
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.example.operation.generator.DataGenerator",
    "skipInvalid" : false
  },
  "objects" : [ "1,1", "1,2,1" ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Generate elements from domain objects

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
final GenerateElements<Object> operation = new GenerateElements.Builder<>()
        .objects(Arrays.asList(
                new DomainObject1(1, 1),
                new DomainObject2(1, 2, 1)))
        .generator(new DomainObjectGenerator())
        .build();
```

As JSON:


```json
{
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.example.operation.GenerateElementsExample$DomainObjectGenerator",
    "skipInvalid" : false
  },
  "objects" : [ {
    "class" : "uk.gov.gchq.gaffer.example.operation.GenerateElementsExample$DomainObject1",
    "a" : 1,
    "c" : 1
  }, {
    "class" : "uk.gov.gchq.gaffer.example.operation.GenerateElementsExample$DomainObject2",
    "a" : 1,
    "b" : 2,
    "c" : 1
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------




GenerateObjects example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/generate/GenerateObjects.html).

#### Generate strings from elements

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
final GenerateObjects<Element, String> operation = new GenerateObjects.Builder<Element, String>()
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

As JSON:


```json
{
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.example.operation.generator.DataGenerator",
    "skipInvalid" : false
  },
  "elements" : [ {
    "properties" : {
      "count" : 1
    },
    "group" : "entity",
    "vertex" : 6,
    "class" : "uk.gov.gchq.gaffer.data.element.Entity"
  }, {
    "properties" : {
      "count" : 1
    },
    "group" : "edge",
    "source" : 5,
    "destination" : 6,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.data.element.Edge"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects"
```

Results:

```
6,1
5,6,1
```
-----------------------------------------------

#### Generate domain objects from elements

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
final GenerateObjects<Element, Object> operation = new GenerateObjects.Builder<>()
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

As JSON:


```json
{
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.example.operation.GenerateObjectsExample$DomainObjectGenerator",
    "skipInvalid" : false
  },
  "elements" : [ {
    "properties" : {
      "count" : 1
    },
    "group" : "entity",
    "vertex" : 6,
    "class" : "uk.gov.gchq.gaffer.data.element.Entity"
  }, {
    "properties" : {
      "count" : 1
    },
    "group" : "edge",
    "source" : 5,
    "destination" : 6,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.data.element.Edge"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects"
```

Results:

```
DomainObject1{a=6, c=1}
DomainObject2{a=5, b=6, c=1}
```
-----------------------------------------------




GetAdjacentEntitySeeds example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentEntitySeeds](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAdjacentEntitySeeds.html).

#### Get adjacent entity seeds from vertex 2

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
final GetAdjacentEntitySeeds operation = new GetAdjacentEntitySeeds.Builder()
        .addSeed(new EntitySeed(2))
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentEntitySeeds"
```

Results:

```
EntitySeed{vertex=3}
EntitySeed{vertex=4}
EntitySeed{vertex=5}
EntitySeed{vertex=1}
```
-----------------------------------------------

#### Get adjacent entity seeds along outbound edges from vertex 2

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
final GetAdjacentEntitySeeds operation = new GetAdjacentEntitySeeds.Builder()
        .addSeed(new EntitySeed(2))
        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentEntitySeeds"
```

Results:

```
EntitySeed{vertex=3}
EntitySeed{vertex=4}
EntitySeed{vertex=5}
```
-----------------------------------------------

#### Get adjacent entity seeds along outbound edges from vertex 2 with count greater than 1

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
final GetAdjacentEntitySeeds operation = new GetAdjacentEntitySeeds.Builder()
        .addSeed(new EntitySeed(2))
        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
                                .build())
                        .build())
                .edge("edge", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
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
            "value" : 1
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
            "value" : 1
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentEntitySeeds"
```

Results:

```
EntitySeed{vertex=3}
```
-----------------------------------------------




GetAllEdges example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAllEdges.html).

#### Get all edges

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
final GetAllEdges operation = new GetAllEdges();
```

As JSON:


```json
{
  "deduplicate" : false,
  "includeEntities" : false,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges"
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
-----------------------------------------------

#### Get all edges with count greater than 2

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
final GetAllEdges operation = new GetAllEdges.Builder()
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
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
```
-----------------------------------------------




GetAllElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAllElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAllElements.html).

#### Get all elements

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
final GetAllElements<Element> operation = new GetAllElements<>();
```

As JSON:


```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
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
-----------------------------------------------

#### Get all elements with count greater than 2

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
final GetAllElements<Element> operation = new GetAllElements.Builder<>()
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
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetAllEntities example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAllEntities.html).

#### Get all entities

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
final GetAllEntities operation = new GetAllEntities();
```

As JSON:


```json
{
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "NONE",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all entities with count greater than 2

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
final GetAllEntities operation = new GetAllEntities.Builder()
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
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
    "edges" : { },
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
  "includeEdges" : "NONE",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetEdges example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html).

#### Get edges by edge seeds 1 to 2 and 2 to 3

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
final GetEdges<EdgeSeed> operation = new GetEdges.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed(1, 2, true))
        .addSeed(new EdgeSeed(2, 3, true))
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
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  }, {
    "source" : 2,
    "destination" : 3,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
```
-----------------------------------------------

#### Get edges by edge seeds 1 to 2 and 2 to 3 with count greater than 2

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
final GetEdges<EdgeSeed> operation = new GetEdges.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed(1, 2, true))
        .addSeed(new EdgeSeed(2, 3, true))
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
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  }, {
    "source" : 2,
    "destination" : 3,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all edges that are connected to vertex 2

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
final GetEdges<EntitySeed> operation = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed(2))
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all outbound edges that are connected to vertex 2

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
final GetEdges<EntitySeed> operation = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed(2))
        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Get all outbound edges that are connected to vertex 2 with count greater than 1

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
final GetEdges<EntitySeed> operation = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed(2))
        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
        .view(new View.Builder()
                .edge("edge", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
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
            "value" : 1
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEdges"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
```
-----------------------------------------------




GetElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetElements.html).

#### Get entities and edges by entity seed 2 and edge seed 2 to 3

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
final GetElements<ElementSeed, Element> operation = new GetElements.Builder<>()
        .addSeed(new EntitySeed(2))
        .addSeed(new EdgeSeed(2, 3, true))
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "source" : 2,
    "destination" : 3,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get entities and edges by entity seed 2 and edge seed 2 to 3 with count greater than 1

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
final GetElements<ElementSeed, Element> operation = new GetElements.Builder<>()
        .addSeed(new EntitySeed(2))
        .addSeed(new EdgeSeed(2, 3, true))
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
                                .build())
                        .build())
                .edge("edge", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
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
            "value" : 1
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
            "value" : 1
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "source" : 2,
    "destination" : 3,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements"
```

Results:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get entities and edges that are related to vertex 2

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
final GetElements<EntitySeed, Element> operation = new GetElements.Builder<EntitySeed, Element>()
        .addSeed(new EntitySeed(2))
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
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements"
```

Results:

```
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all entities and edges that are related to edge 1 to 2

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
final GetElements<EdgeSeed, Element> operation = new GetElements.Builder<EdgeSeed, Element>()
        .addSeed(new EdgeSeed(1, 2, true))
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
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all entities and edges that are related to edge 1 to 2 with count greater than 1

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
final GetElements<EdgeSeed, Element> operation = new GetElements.Builder<EdgeSeed, Element>()
        .addSeed(new EdgeSeed(1, 2, true))
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
                                .build())
                        .build())
                .edge("edge", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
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
            "value" : 1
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
            "value" : 1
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
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements"
```

Results:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetEntities example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetEntities](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEntities.html).

#### Get entities by entity seed 1 and 2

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
final GetEntities<EntitySeed> operation = new GetEntities.Builder<EntitySeed>()
        .addSeed(new EntitySeed(1))
        .addSeed(new EntitySeed(2))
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
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEntities"
```

Results:

```
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get entities by entity seed 1 and 2 with count greater than 1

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
final GetEntities<EntitySeed> operation = new GetEntities.Builder<EntitySeed>()
        .addSeed(new EntitySeed(1))
        .addSeed(new EntitySeed(2))
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
                                .build())
                        .build())
                .build())
        .build();
```

As JSON:


```json
{
  "view" : {
    "edges" : { },
    "entities" : {
      "entity" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 1
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "NONE",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEntities"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all entities that are connected to edge 1 to 2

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
final GetEntities<EdgeSeed> operation = new GetEntities.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed(1, 2, true))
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
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEntities"
```

Results:

```
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Get all entities that are connected to edge 1 to 2 with count greater than 1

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
final GetEntities<EdgeSeed> operation = new GetEntities.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed(1, 2, true))
        .view(new View.Builder()
                .entity("entity", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                .select("count")
                                .execute(new IsMoreThan(1))
                                .build())
                        .build())
                .build())
        .build();
```

As JSON:


```json
{
  "view" : {
    "edges" : { },
    "entities" : {
      "entity" : {
        "transientProperties" : { },
        "preAggregationFilterFunctions" : [ {
          "function" : {
            "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo" : false,
            "value" : 1
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "deduplicate" : false,
  "includeEntities" : true,
  "includeEdges" : "NONE",
  "includeIncomingOutGoing" : "BOTH",
  "seedMatching" : "RELATED",
  "populateProperties" : true,
  "seeds" : [ {
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetEntities"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




Limit example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.Limit](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/Limit.html).

#### Limit elements to 3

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
final GetAllElements<Element> operation = new GetAllElements.Builder<>()
        .limitResults(3)
        .build();
```

As JSON:


```json
{
  "deduplicate" : false,
  "resultLimit" : 3,
  "includeEntities" : true,
  "includeEdges" : "ALL",
  "includeIncomingOutGoing" : "OUTGOING",
  "seedMatching" : "EQUAL",
  "populateProperties" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
```

Results:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Limit elements to 3 in chain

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
final OperationChain<CloseableIterable<Element>> opChain = new OperationChain.Builder()
        .first(new GetAllElements<>())
        .then(new Limit.Builder<Element>()
                .limitResults(3)
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.Limit",
    "deduplicate" : false,
    "resultLimit" : 3
  } ]
}
```

Result:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------




NamedOperation example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.named.operation.NamedOperation](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/named/operation/NamedOperation.html).

#### Add named operation

As Java:


```java
final AddNamedOperation operation = new AddNamedOperation.Builder()
        .operationChain(new OperationChain.Builder()
                .first(new GetAdjacentEntitySeeds.Builder()
                        .inOutType(GetOperation.IncludeIncomingOutgoingType.OUTGOING)
                        .build())
                .then(new GetAdjacentEntitySeeds.Builder()
                        .inOutType(GetOperation.IncludeIncomingOutgoingType.OUTGOING)
                        .deduplicate(true)
                        .build())
                .build())
        .description("2 hop query")
        .name("2-hop")
        .readAccessRoles("read-user")
        .writeAccessRoles("write-user")
        .overwrite()
        .build();
```

As JSON:


```json
{
  "operationChain" : {
    "operations" : [ {
      "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentEntitySeeds",
      "deduplicate" : false,
      "includeEntities" : true,
      "includeEdges" : "ALL",
      "includeIncomingOutGoing" : "OUTGOING",
      "seedMatching" : "RELATED",
      "populateProperties" : true
    }, {
      "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentEntitySeeds",
      "deduplicate" : true,
      "includeEntities" : true,
      "includeEdges" : "ALL",
      "includeIncomingOutGoing" : "OUTGOING",
      "seedMatching" : "RELATED",
      "populateProperties" : true
    } ]
  },
  "operationName" : "2-hop",
  "description" : "2 hop query",
  "readAccessRoles" : [ "read-user" ],
  "writeAccessRoles" : [ "write-user" ],
  "overwriteFlag" : true
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.named.operation.AddNamedOperation"
```

-----------------------------------------------

#### Get all named operations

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
final GetAllNamedOperations operation = new GetAllNamedOperations();
```

As JSON:


```json
{ }
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.named.operation.GetAllNamedOperations"
```

Results:

```
uk.gov.gchq.gaffer.named.operation.NamedOperation@296746c9[operationName=2-hop,description=2 hop query]
```
-----------------------------------------------

#### Run named operation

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
final NamedOperation operation = new NamedOperation.Builder()
        .name("2-hop")
        .seeds(Collections.singletonList(new EntitySeed(2)))
        .build();
```

As JSON:


```json
{
  "operationName" : "2-hop",
  "seeds" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.named.operation.NamedOperation"
```

Results:

```
EntitySeed{vertex=4}
```
-----------------------------------------------

#### Delete named operation

As Java:


```java
final DeleteNamedOperation operation = new DeleteNamedOperation.Builder()
        .name("2-hop")
        .build();
```

As JSON:


```json
{
  "operationName" : "2-hop"
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.named.operation.DeleteNamedOperation"
```

-----------------------------------------------

