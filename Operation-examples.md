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
4. [ExportToGafferResultCache](#exporttogafferresultcache-example)
5. [ExportToSet](#exporttoset-example)
6. [GenerateElements](#generateelements-example)
7. [GenerateObjects](#generateobjects-example)
8. [GetAdjacentEntitySeeds](#getadjacententityseeds-example)
9. [GetAllEdges](#getalledges-example)
10. [GetAllElements](#getallelements-example)
11. [GetAllEntities](#getallentities-example)
12. [GetAllJobDetails](#getalljobdetails-example)
13. [GetEdges](#getedges-example)
14. [GetElements](#getelements-example)
15. [GetEntities](#getentities-example)
16. [GetGafferResultCacheExport](#getgafferresultcacheexport-example)
17. [GetJobDetails](#getjobdetails-example)
18. [GetJobResults](#getjobresults-example)
19. [GetSetExport](#getsetexport-example)
20. [Limit](#limit-example)
21. [NamedOperation](#namedoperation-example)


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

Result:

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

Result:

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




ExportToGafferResultCache example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/resultcache/ExportToGafferResultCache.html).

#### Simple export and get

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToGafferResultCache())
        .then(new GetGafferResultCacheExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
    "key" : "ALL"
  } ]
}
```

Result:

```
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Export and get job details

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
final OperationChain<JobDetail> exportOpChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToGafferResultCache())
        .then(new GetJobDetails())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@601c6827[jobId=033273ce-093e-4f1a-873d-eab42d442036,userId=user01,status=RUNNING,startTime=1488981125253,endTime=<null>,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
```
-----------------------------------------------

#### Get export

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetGafferResultCacheExport.Builder()
                .jobId(jobDetail.getJobId())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
    "key" : "ALL",
    "jobId" : "033273ce-093e-4f1a-873d-eab42d442036"
  } ]
}
```

Result:

```
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Export multiple results to gaffer result cache and get all results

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
final OperationChain<Map<String, CloseableIterable<?>>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToGafferResultCache.Builder()
                .key("edges")
                .build())
        .then(new GetAllEntities())
        .then(new ExportToGafferResultCache.Builder()
                .key("entities")
                .build())
        .then(new GetExports.Builder()
                .exports(new GetGafferResultCacheExport.Builder()
                                .key("edges")
                                .build(),
                        new GetGafferResultCacheExport.Builder()
                                .key("entities")
                                .build())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "NONE",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.GetExports",
    "getExports" : [ {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
      "key" : "edges"
    }, {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
      "key" : "entities"
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: edges:
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




ExportToSet example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/set/ExportToSet.html).

#### Simple export and get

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToSet())
        .then(new GetSetExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "key" : "ALL",
    "start" : 0
  } ]
}
```

Result:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
```
-----------------------------------------------

#### Simple export and get with pagination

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToSet())
        .then(new GetSetExport.Builder()
                .start(2)
                .end(4)
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "key" : "ALL",
    "start" : 2,
    "end" : 4
  } ]
}
```

Result:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Export multiple results to set and get all results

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
final OperationChain<Map<String, CloseableIterable<?>>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToSet.Builder()
                .key("edges")
                .build())
        .then(new GetAllEntities())
        .then(new ExportToSet.Builder()
                .key("entities")
                .build())
        .then(new GetExports.Builder()
                .exports(new GetSetExport.Builder()
                                .key("edges")
                                .build(),
                        new GetSetExport.Builder()
                                .key("entities")
                                .build())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "NONE",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.GetExports",
    "getExports" : [ {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
      "key" : "edges",
      "start" : 0
    }, {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
      "key" : "entities",
      "start" : 0
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: edges:
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetAllJobDetails example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/job/GetAllJobDetails.html).

#### Get all job details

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
final GetAllJobDetails getAllJobDetails = new GetAllJobDetails();
```

As JSON:


```json
{ }
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails"
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@32f12b39[jobId=033273ce-093e-4f1a-873d-eab42d442036,userId=user01,status=FINISHED,startTime=1488981125253,endTime=1488981125261,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@432dfcfd[jobId=d6a721e3-d2ab-430c-86cf-1009db304530,userId=UNKNOWN,status=FINISHED,startTime=1488981117885,endTime=1488981117887,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b397852[jobId=4919ef6d-b33f-40fb-a144-ff487cc9daef,userId=user01,status=FINISHED,startTime=1488981125152,endTime=1488981125155,opChain=OperationChain[GetEdges->Deduplicate],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@424e7f50[jobId=3d011b01-77c3-4b9f-9f1f-55a0150e5ae8,userId=UNKNOWN,status=FINISHED,startTime=1488981117973,endTime=1488981117975,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3ff0f6a7[jobId=2b769873-ff09-42d7-84d1-c62c16472fd8,userId=UNKNOWN,status=FINISHED,startTime=1488981117955,endTime=1488981117956,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4677b75d[jobId=2e1f82b9-8ec6-4941-809f-15c2500e69ee,userId=UNKNOWN,status=FINISHED,startTime=1488981125348,endTime=1488981125348,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1579054[jobId=02a56198-ac2f-4959-a70c-0812f2ead8bd,userId=UNKNOWN,status=FINISHED,startTime=1488981117872,endTime=1488981117874,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7fc65023[jobId=6bf84878-757e-47d7-9e3d-ec361eeae12e,userId=user01,status=FINISHED,startTime=1488981125366,endTime=1488981125367,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25f6263e[jobId=7c3a71a8-4c04-40e0-bcdf-8081043c184d,userId=user01,status=RUNNING,startTime=1488981125513,endTime=<null>,opChain=OperationChain[GetAllJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@683fa52[jobId=e5355b46-5cb7-41e2-ba8a-5bc0121c09bb,userId=UNKNOWN,status=FINISHED,startTime=1488981118009,endTime=1488981118010,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7fa98b6f[jobId=672c632f-f52b-4a5a-9ca7-896c54ed1cbc,userId=UNKNOWN,status=FINISHED,startTime=1488981125362,endTime=1488981125363,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3b36efcd[jobId=83c0f165-49e4-4fa4-a751-09c43cab92cd,userId=user01,status=FINISHED,startTime=1488981125351,endTime=1488981125352,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@17356e1[jobId=f783a8b1-fcf2-418f-bdef-5ea73082d88a,userId=user01,status=FINISHED,startTime=1488981125399,endTime=1488981125400,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6631c8c3[jobId=a94f0689-6d78-4aa3-a648-0ff513ae9664,userId=UNKNOWN,status=FINISHED,startTime=1488981125378,endTime=1488981125379,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@10366777[jobId=f339f804-f614-43e3-b812-8ef471631ac1,userId=UNKNOWN,status=FINISHED,startTime=1488981117857,endTime=1488981117858,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@181d3fc2[jobId=781d6fea-3c59-4ea4-b49f-599ccf8b71ad,userId=UNKNOWN,status=FINISHED,startTime=1488981117985,endTime=1488981117986,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2cd0e225[jobId=77c84284-bb23-431f-8662-7771316a1633,userId=UNKNOWN,status=FINISHED,startTime=1488981125163,endTime=1488981125164,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@67d44eeb[jobId=f0978951-2e0c-478a-a046-3d1dc8b96505,userId=UNKNOWN,status=FINISHED,startTime=1488981125318,endTime=1488981125319,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@137a68ba[jobId=e8faec8d-a04d-4639-8ba9-d7cb60eb3aaf,userId=UNKNOWN,status=FINISHED,startTime=1488981118106,endTime=1488981118108,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@33b86047[jobId=14754b1e-8e66-450f-969b-837d6f5e5357,userId=UNKNOWN,status=FINISHED,startTime=1488981125063,endTime=1488981125064,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@20e0e52[jobId=b952eae0-b365-45e6-b5db-24f7bca4531f,userId=UNKNOWN,status=FINISHED,startTime=1488981117781,endTime=1488981117808,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@172049e3[jobId=512df9bc-5995-4afb-bee2-ab62250c85f1,userId=UNKNOWN,status=FINISHED,startTime=1488981117997,endTime=1488981117998,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@61312470[jobId=7e1dd2cd-f8d7-4b7e-bdc8-54cecedeacaf,userId=UNKNOWN,status=FINISHED,startTime=1488981118046,endTime=1488981118046,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2a4abf53[jobId=06d580a5-94b5-4ca2-8e3b-1dadf1c83df1,userId=UNKNOWN,status=FINISHED,startTime=1488981117900,endTime=1488981117902,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@62654419[jobId=a50f301d-a57a-48ef-b47a-7ba2cd4c8278,userId=user01,status=FINISHED,startTime=1488981125387,endTime=1488981125389,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f8f9ddc[jobId=c192c404-bd45-4c1d-8b92-e611827a40d8,userId=user01,status=FINISHED,startTime=1488981125354,endTime=1488981125354,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7878a21[jobId=96ab778a-aeb3-47de-a42b-47ea09ee1b38,userId=user01,status=FINISHED,startTime=1488981125481,endTime=1488981125482,opChain=OperationChain[GetAllEntities],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@58a7b62c[jobId=fa6413ff-3dce-4460-84d0-393233326456,userId=UNKNOWN,status=FINISHED,startTime=1488981125417,endTime=1488981125419,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6c046c74[jobId=573a8b33-67f4-441d-93fe-809ab87d0bb4,userId=user01,status=FINISHED,startTime=1488981125329,endTime=1488981125331,opChain=OperationChain[GetAllEdges->ExportToSet->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5b6e4246[jobId=5cfc9a0a-b175-4139-a1dc-5b9a028ec327,userId=user01,status=FINISHED,startTime=1488981125420,endTime=1488981125421,opChain=OperationChain[GetAllEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@53d5828c[jobId=7cc968ca-d1c3-42c0-9047-7cfef0e4bb43,userId=UNKNOWN,status=FINISHED,startTime=1488981118092,endTime=1488981118093,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c8241b1[jobId=9c45b49d-011e-488e-9aaa-aa1eb3a3fcab,userId=UNKNOWN,status=FINISHED,startTime=1488981117941,endTime=1488981117942,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@52e7d3bd[jobId=faef7f39-7075-4bce-8517-23390e12b981,userId=user01,status=FINISHED,startTime=1488981125334,endTime=1488981125340,opChain=OperationChain[GetAllEdges->ExportToSet->GetAllEntities->ExportToSet->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@51b394c8[jobId=cea9483b-4fae-44f4-9c8f-f6606f98c651,userId=user01,status=FINISHED,startTime=1488981125168,endTime=1488981125184,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1c65f0f7[jobId=e84013ba-7ad6-4684-81ec-e0419e234239,userId=user01,status=FINISHED,startTime=1488981125489,endTime=1488981125490,opChain=OperationChain[GetAllEntities],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5fd6c076[jobId=a22701fe-006e-4b58-bee3-174621a51f2b,userId=UNKNOWN,status=FINISHED,startTime=1488981118076,endTime=1488981118077,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25a7e80a[jobId=275d3d2c-cb3a-4d26-8e46-048cbca72c7c,userId=user01,status=FINISHED,startTime=1488981125144,endTime=1488981125150,opChain=OperationChain[GetEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@9481c1a[jobId=fee15981-61b7-4008-ad76-4b8645fde48e,userId=user01,status=FINISHED,startTime=1488981125076,endTime=1488981125114,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2a5bdbcd[jobId=440a34be-554c-4df9-8f1b-7c7b649796af,userId=user01,status=FINISHED,startTime=1488981125052,endTime=1488981125053,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1032f2fe[jobId=757d3b30-6e83-429d-b9df-1d8d5cf0eb45,userId=user01,status=FINISHED,startTime=1488981125428,endTime=1488981125429,opChain=OperationChain[GetAllEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@761c3205[jobId=8f498737-0cd8-44aa-b6a4-d0f2e9a10dfd,userId=user01,status=FINISHED,startTime=1488981125138,endTime=1488981125138,opChain=OperationChain[GetEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1d2493b2[jobId=544820aa-8b76-4156-8558-8338f5fe7fa5,userId=UNKNOWN,status=FINISHED,startTime=1488981125014,endTime=1488981125016,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a565721[jobId=f520706a-a912-4952-8235-b992b7e2899f,userId=user01,status=FINISHED,startTime=1488981125284,endTime=1488981125297,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetAllEntities->ExportToGafferResultCache->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@257cbfde[jobId=a8574258-59e2-4ce9-a3f4-67161a853f13,userId=UNKNOWN,status=FINISHED,startTime=1488981117824,endTime=1488981117826,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@70315fc6[jobId=8dd460aa-26ba-4110-9398-a1370798c9ee,userId=user01,status=FINISHED,startTime=1488981125271,endTime=1488981125274,opChain=OperationChain[GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@11a31e28[jobId=cb0618ac-296f-4558-8e5b-90e6487635d9,userId=UNKNOWN,status=FINISHED,startTime=1488981117919,endTime=1488981117920,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@18b548e9[jobId=6c1f0acb-605b-4a94-b83b-f16a75f07764,userId=UNKNOWN,status=FINISHED,startTime=1488981117840,endTime=1488981117842,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@39809183[jobId=d2723671-9c4d-41ab-aeee-91561a72000e,userId=user01,status=FINISHED,startTime=1488981125323,endTime=1488981125327,opChain=OperationChain[GetAllEdges->ExportToSet->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7faa7cd5[jobId=b82b3476-c8d5-4382-95fe-739f97f2317a,userId=user01,status=FINISHED,startTime=1488981125369,endTime=1488981125369,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@577dad70[jobId=c6ef0e53-abbb-4b63-bf50-62adaa6f1112,userId=UNKNOWN,status=FINISHED,startTime=1488981125509,endTime=1488981125511,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2113a303[jobId=48ce070a-5ab3-41a1-aa3c-0d9d0db7abd3,userId=user01,status=FINISHED,startTime=1488981125462,endTime=1488981125463,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6d0e651b[jobId=cde8ff55-832e-413d-8da9-6c0953c583d0,userId=UNKNOWN,status=FINISHED,startTime=1488981117930,endTime=1488981117931,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5007024e[jobId=d840493c-e32b-4489-a873-762b960d211c,userId=UNKNOWN,status=FINISHED,startTime=1488981125129,endTime=1488981125130,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6fb698dd[jobId=62476b3b-9387-4b31-820b-986b0e197385,userId=UNKNOWN,status=FINISHED,startTime=1488981125479,endTime=1488981125480,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b5b729[jobId=4a011082-1fdd-4411-b409-cf74a2af05e5,userId=user01,status=FINISHED,startTime=1488981125116,endTime=1488981125119,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@258d0cf0[jobId=a53b7669-7118-4603-9df1-7f3da789971f,userId=user01,status=FINISHED,startTime=1488981125456,endTime=1488981125457,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f9924a0[jobId=f0fa651c-588c-422e-94b6-b9faf29d4d25,userId=UNKNOWN,status=FINISHED,startTime=1488981118060,endTime=1488981118061,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34332670[jobId=ebc4174f-0b2f-4d78-ab3d-eb83d32ce9e0,userId=UNKNOWN,status=FINISHED,startTime=1488981118027,endTime=1488981118029,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4a94705a[jobId=9779ca4e-2467-49c7-8b84-501b5af723fb,userId=user01,status=FINISHED,startTime=1488981125382,endTime=1488981125383,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6a2c5bd3[jobId=ff6a4216-dc30-4afd-a331-ff6e95e94588,userId=UNKNOWN,status=FINISHED,startTime=1488981125451,endTime=1488981125453,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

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

Result:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetGafferResultCacheExport example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/resultcache/GetGafferResultCacheExport.html).

#### Simple export and get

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToGafferResultCache())
        .then(new GetGafferResultCacheExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
    "key" : "ALL"
  } ]
}
```

Result:

```
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Export and get job details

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
final OperationChain<JobDetail> exportOpChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToGafferResultCache())
        .then(new GetJobDetails())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@103f8056[jobId=444bb2bd-069f-43a9-889c-8079d837b266,userId=user01,status=RUNNING,startTime=1488981125628,endTime=<null>,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
```
-----------------------------------------------

#### Get export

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetGafferResultCacheExport.Builder()
                .jobId(jobDetail.getJobId())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
    "key" : "ALL",
    "jobId" : "444bb2bd-069f-43a9-889c-8079d837b266"
  } ]
}
```

Result:

```
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### Export multiple results to gaffer result cache and get all results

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
final OperationChain<Map<String, CloseableIterable<?>>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToGafferResultCache.Builder()
                .key("edges")
                .build())
        .then(new GetAllEntities())
        .then(new ExportToGafferResultCache.Builder()
                .key("entities")
                .build())
        .then(new GetExports.Builder()
                .exports(new GetGafferResultCacheExport.Builder()
                                .key("edges")
                                .build(),
                        new GetGafferResultCacheExport.Builder()
                                .key("entities")
                                .build())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "NONE",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.GetExports",
    "getExports" : [ {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
      "key" : "edges"
    }, {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
      "key" : "entities"
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: edges:
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetJobDetails example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/job/GetJobDetails.html).

#### Get job details in operation chain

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
final OperationChain<JobDetail> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new GetJobDetails())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@7a834aee[jobId=3fff2f40-8923-4339-b96c-484750b395ce,userId=user01,status=RUNNING,startTime=1488981125656,endTime=<null>,opChain=OperationChain[GetAllEdges->GetJobDetails],description=<null>]
```
-----------------------------------------------

#### Get job details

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
final GetJobDetails getJobDetails = new GetJobDetails.Builder()
        .jobId(jobId)
        .build();
```

As JSON:


```json
{
  "jobId" : "3fff2f40-8923-4339-b96c-484750b395ce"
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@48b9dea2[jobId=3fff2f40-8923-4339-b96c-484750b395ce,userId=user01,status=FINISHED,startTime=1488981125656,endTime=1488981125657,opChain=OperationChain[GetAllEdges->GetJobDetails],description=<null>]
```
-----------------------------------------------




GetJobResults example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.job.GetJobResults](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/job/GetJobResults.html).

#### Get job results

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
final GetJobResults getJobResults = new GetJobResults.Builder()
        .jobId(jobId)
        .build();
```

As JSON:


```json
{
  "jobId" : "8c3e712f-57c7-4bf9-a6e0-cecf5f28a83d"
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobResults"
```

Result:

```
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




GetSetExport example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/set/GetSetExport.html).

#### Simple export and get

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToSet())
        .then(new GetSetExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "key" : "ALL",
    "start" : 0
  } ]
}
```

Result:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
```
-----------------------------------------------

#### Simple export and get with pagination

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
final OperationChain<CloseableIterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToSet())
        .then(new GetSetExport.Builder()
                .start(2)
                .end(4)
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "ALL"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "key" : "ALL",
    "start" : 2,
    "end" : 4
  } ]
}
```

Result:

```
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
```
-----------------------------------------------

#### Export multiple results to set and get all results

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
final OperationChain<Map<String, CloseableIterable<?>>> opChain = new OperationChain.Builder()
        .first(new GetAllEdges())
        .then(new ExportToSet.Builder()
                .key("edges")
                .build())
        .then(new GetAllEntities())
        .then(new ExportToSet.Builder()
                .key("entities")
                .build())
        .then(new GetExports.Builder()
                .exports(new GetSetExport.Builder()
                                .key("edges")
                                .build(),
                        new GetSetExport.Builder()
                                .key("entities")
                                .build())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEdges",
    "deduplicate" : false,
    "includeEntities" : false,
    "includeEdges" : "ALL",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllEntities",
    "deduplicate" : false,
    "includeEntities" : true,
    "includeEdges" : "NONE",
    "includeIncomingOutGoing" : "OUTGOING",
    "seedMatching" : "EQUAL",
    "populateProperties" : true
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.GetExports",
    "getExports" : [ {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
      "key" : "edges",
      "start" : 0
    }, {
      "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
      "key" : "entities",
      "start" : 0
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: edges:
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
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

Result:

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

Result:

```
uk.gov.gchq.gaffer.named.operation.NamedOperation@3aba623c[operationName=2-hop,description=2 hop query]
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

Result:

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
