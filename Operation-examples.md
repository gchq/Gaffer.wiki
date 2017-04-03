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
uk.gov.gchq.gaffer.jobtracker.JobDetail@7a3b68ee[jobId=54ab0293-7f33-4184-b575-6d4204527803,userId=user01,status=RUNNING,startTime=1491230058832,endTime=<null>,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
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
    "jobId" : "54ab0293-7f33-4184-b575-6d4204527803"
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@149e5727[jobId=8f03c440-ebe8-4c2b-917f-6efe7532d21d,userId=UNKNOWN,status=FINISHED,startTime=1491230053335,endTime=1491230053336,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@415e5bb0[jobId=5ff1cbde-00ed-4765-b431-461b89a1ae2b,userId=user01,status=FINISHED,startTime=1491230059535,endTime=1491230059536,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2bc18259[jobId=24d97b80-3e50-4293-b05e-f0542e10d536,userId=user01,status=FINISHED,startTime=1491230058565,endTime=1491230058571,opChain=OperationChain[GetEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@62e69759[jobId=f95e9b34-6e60-4f1c-9426-24180e1e2fe9,userId=user01,status=FINISHED,startTime=1491230059247,endTime=1491230059250,opChain=OperationChain[GetAllEdges->ExportToSet->GetAllEntities->ExportToSet->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@756ae659[jobId=7cc9c569-a2df-4dd3-9911-76dd85f9de84,userId=user01,status=FINISHED,startTime=1491230058939,endTime=1491230059028,opChain=OperationChain[GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@48e9fdf5[jobId=293a1201-3cb9-4d2f-a251-1091260d2475,userId=UNKNOWN,status=FINISHED,startTime=1491230059828,endTime=1491230059828,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@10dfc135[jobId=7f2f5f49-637f-439b-8fd0-bbce3c21aa28,userId=UNKNOWN,status=FINISHED,startTime=1491230052639,endTime=1491230052641,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7974fd92[jobId=58e10f1a-2cda-4817-8f6d-2b29e21dc3b4,userId=UNKNOWN,status=FINISHED,startTime=1491230053423,endTime=1491230053424,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5d605d77[jobId=9d2630d3-fab1-44ec-b43a-855483ee0cb0,userId=UNKNOWN,status=FINISHED,startTime=1491230052956,endTime=1491230052957,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6a5e8278[jobId=548e4e90-427b-46e1-a658-30cb3f032266,userId=UNKNOWN,status=FINISHED,startTime=1491230059728,endTime=1491230059728,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@45bb7a39[jobId=2c5d66cb-9d55-441e-b7da-8996452aeb83,userId=user01,status=FINISHED,startTime=1491230059239,endTime=1491230059242,opChain=OperationChain[GetAllEdges->ExportToSet->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6b3556ba[jobId=9110a65f-8262-4bc4-9ec6-29b55e671638,userId=user01,status=FINISHED,startTime=1491230059638,endTime=1491230059638,opChain=OperationChain[GetAllEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@69f62a91[jobId=62d3c0f9-9057-4bea-b2ec-40ea2cc69d2c,userId=UNKNOWN,status=FINISHED,startTime=1491230053148,endTime=1491230053149,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@727661df[jobId=ca96b5c2-6366-49ff-bccc-43d0185925f9,userId=user01,status=FINISHED,startTime=1491230058465,endTime=1491230058467,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@65d8b35c[jobId=673cef47-92b8-4465-a621-38572b13e0e7,userId=user01,status=FINISHED,startTime=1491230059037,endTime=1491230059140,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetAllEntities->ExportToGafferResultCache->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@62b698cf[jobId=2709bb15-cdae-4c68-ae39-5d37252c39e1,userId=user01,status=FINISHED,startTime=1491230059350,endTime=1491230059350,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b6ca6c5[jobId=02ec7d8c-1494-4150-921a-37d4c20a9400,userId=user01,status=FINISHED,startTime=1491230059732,endTime=1491230059733,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7cc06f62[jobId=b0262665-8f44-44a6-a3b7-f18754f6d124,userId=UNKNOWN,status=FINISHED,startTime=1491230058422,endTime=1491230058423,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1dab17e1[jobId=65f0d7af-74b2-4320-93c1-07e0231df750,userId=UNKNOWN,status=FINISHED,startTime=1491230054387,endTime=1491230054388,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@566e6b6e[jobId=8c8b4af2-9adc-4750-a03d-32cf48a5db02,userId=user01,status=FINISHED,startTime=1491230059450,endTime=1491230059450,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2073fc05[jobId=264690d5-f982-491a-8cfc-0f48d9187552,userId=user01,status=FINISHED,startTime=1491230059641,endTime=1491230059642,opChain=OperationChain[GetAllEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1fa8c170[jobId=f1f8d650-bf71-4d6e-81aa-f6bf42ba4d9c,userId=UNKNOWN,status=FINISHED,startTime=1491230059532,endTime=1491230059532,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1d030a52[jobId=54ab0293-7f33-4184-b575-6d4204527803,userId=user01,status=FINISHED,startTime=1491230058832,endTime=1491230058933,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7e0d437f[jobId=6cf48855-0253-490f-9f98-5dd9e8b53585,userId=UNKNOWN,status=FINISHED,startTime=1491230053989,endTime=1491230053990,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4d00d3fe[jobId=9ea02430-f683-4362-8c41-1baffa2e9df2,userId=UNKNOWN,status=FINISHED,startTime=1491230059636,endTime=1491230059637,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@473cf198[jobId=27881d30-b5c5-4fdb-a299-c5370192ffff,userId=UNKNOWN,status=FINISHED,startTime=1491230052858,endTime=1491230052859,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@227538f6[jobId=b1b1b769-acfd-43ae-abe0-9a7cc4f11370,userId=UNKNOWN,status=FINISHED,startTime=1491230058665,endTime=1491230058666,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2fb5a16d[jobId=da262980-7a9e-4367-9567-5c2724794232,userId=UNKNOWN,status=FINISHED,startTime=1491230052748,endTime=1491230052749,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@625a6ce5[jobId=99922180-f207-492e-8a82-3f74f6439366,userId=UNKNOWN,status=FINISHED,startTime=1491230053708,endTime=1491230053709,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c9e4f61[jobId=fcce0dcf-0276-4f1a-889f-f328cf763bef,userId=UNKNOWN,status=FINISHED,startTime=1491230059444,endTime=1491230059445,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@37d0b766[jobId=faf55c7a-c5b5-4b67-8cb4-2b47fcc53118,userId=UNKNOWN,status=FINISHED,startTime=1491230053897,endTime=1491230053897,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4c511567[jobId=38bd51ee-fb25-49e1-9892-d80a8debad36,userId=user01,status=FINISHED,startTime=1491230059538,endTime=1491230059538,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@37aacac7[jobId=76536989-94f2-45dc-aaa4-57b3b48dd1e8,userId=UNKNOWN,status=FINISHED,startTime=1491230059918,endTime=1491230059919,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6416702b[jobId=64ce626f-40d7-4a13-9505-0d3152038782,userId=user01,status=FINISHED,startTime=1491230059832,endTime=1491230059833,opChain=OperationChain[GetAllEntities],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7c8e9103[jobId=79972b63-57a8-4d2d-99ce-2a423dded500,userId=user01,status=FINISHED,startTime=1491230059729,endTime=1491230059729,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@42a3df8a[jobId=574a8da6-e5f1-402c-af82-731bb3f1ac44,userId=UNKNOWN,status=FINISHED,startTime=1491230058309,endTime=1491230058310,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@62aa5113[jobId=eef81d12-3517-4a41-a3a2-903eb324c904,userId=UNKNOWN,status=FINISHED,startTime=1491230052364,endTime=1491230052385,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@535c112f[jobId=31de2233-8791-4da7-ae41-f52602ff7d3a,userId=UNKNOWN,status=FINISHED,startTime=1491230053049,endTime=1491230053051,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1568f5ef[jobId=a7d491e7-b507-441b-ab70-e2a3102f6b52,userId=user01,status=FINISHED,startTime=1491230058670,endTime=1491230058774,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@341a3b72[jobId=7c65f72e-fd61-4876-acc4-dfdfa6859110,userId=UNKNOWN,status=FINISHED,startTime=1491230054170,endTime=1491230054171,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a34055[jobId=21d76a68-b17f-4ebb-b664-67ec118891ae,userId=UNKNOWN,status=FINISHED,startTime=1491230053514,endTime=1491230053515,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@770a7e4e[jobId=e44a7d5a-ef0b-4de8-952f-5f64e2e13c40,userId=user01,status=FINISHED,startTime=1491230058332,endTime=1491230058333,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@420acab2[jobId=db6fd9f7-c65d-463e-9ed3-4340a41982a6,userId=UNKNOWN,status=FINISHED,startTime=1491230053809,endTime=1491230053810,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6fa0248b[jobId=7fdf7ff5-3d75-4140-92c2-e402a1aea856,userId=user01,status=FINISHED,startTime=1491230059544,endTime=1491230059545,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6560c343[jobId=8321be19-6494-4f5b-b813-c2a44d3e0468,userId=user01,status=RUNNING,startTime=1491230059920,endTime=<null>,opChain=OperationChain[GetAllJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@40c8b50a[jobId=597c190b-97bb-4f35-8366-074f3f8971f3,userId=UNKNOWN,status=FINISHED,startTime=1491230059344,endTime=1491230059344,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@9973a42[jobId=47bf4115-93a7-492a-856e-cf5123e40e67,userId=user01,status=FINISHED,startTime=1491230058559,endTime=1491230058560,opChain=OperationChain[GetEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@46099599[jobId=1cb51242-22f4-458e-bf7b-6a3fa1775679,userId=user01,status=FINISHED,startTime=1491230059243,endTime=1491230059245,opChain=OperationChain[GetAllEdges->ExportToSet->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5a9b5205[jobId=9f33d76e-a9b8-4932-a2ad-c27d5a2bd303,userId=user01,status=FINISHED,startTime=1491230058573,endTime=1491230058577,opChain=OperationChain[GetEdges->Deduplicate],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@46b2fc8c[jobId=4d7651cd-bd6e-446a-921a-677ce784a596,userId=user01,status=FINISHED,startTime=1491230059829,endTime=1491230059830,opChain=OperationChain[GetAllEntities],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79a2e81[jobId=dcbe7913-6635-4f36-a863-9f6549bb09de,userId=UNKNOWN,status=FINISHED,startTime=1491230052515,endTime=1491230052517,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@31fa515e[jobId=c1d259bb-24be-4e43-ae6b-2e0e7b1ee3e5,userId=UNKNOWN,status=FINISHED,startTime=1491230054081,endTime=1491230054082,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5847c522[jobId=ead3560f-523d-4b66-a0a4-12b82b0be72b,userId=UNKNOWN,status=FINISHED,startTime=1491230053608,endTime=1491230053610,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@607a7928[jobId=9e1c5c8c-7a93-4e1c-8c40-3f0b377474e3,userId=UNKNOWN,status=FINISHED,startTime=1491230054259,endTime=1491230054260,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@68f3246e[jobId=0aeb82e2-bbc3-4590-b16a-e6c3c24b2bf1,userId=UNKNOWN,status=FINISHED,startTime=1491230053243,endTime=1491230053244,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2588f83e[jobId=8d838f4b-290c-4aee-ba62-62f5b47fdaa5,userId=user01,status=FINISHED,startTime=1491230059347,endTime=1491230059347,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@434e7023[jobId=d4d21b7d-a955-4021-ba82-4985da4c58dd,userId=UNKNOWN,status=FINISHED,startTime=1491230058554,endTime=1491230058554,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@55f41215[jobId=a0085f20-5abd-4d60-9ff8-b02cc91c62a4,userId=user01,status=FINISHED,startTime=1491230059447,endTime=1491230059448,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1d49833b[jobId=4123acb1-e984-4fa3-a96d-6a653aca95b7,userId=UNKNOWN,status=FINISHED,startTime=1491230059236,endTime=1491230059237,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2de88ae8[jobId=68339be3-61cc-432a-819c-02684622e3d5,userId=user01,status=FINISHED,startTime=1491230058433,endTime=1491230058464,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@2d67dcea[jobId=7ece4a38-4090-4364-b9e1-1c1b62932069,userId=user01,status=RUNNING,startTime=1491230060435,endTime=<null>,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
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
    "jobId" : "7ece4a38-4090-4364-b9e1-1c1b62932069"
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@6e2485b4[jobId=7b7b09b5-f591-4ca4-aabe-846231c8b244,userId=user01,status=RUNNING,startTime=1491230060812,endTime=<null>,opChain=OperationChain[GetAllEdges->GetJobDetails],description=<null>]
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
  "jobId" : "7b7b09b5-f591-4ca4-aabe-846231c8b244"
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@37695f43[jobId=7b7b09b5-f591-4ca4-aabe-846231c8b244,userId=user01,status=FINISHED,startTime=1491230060812,endTime=1491230060812,opChain=OperationChain[GetAllEdges->GetJobDetails],description=<null>]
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
  "jobId" : "f0e6cef9-fa2a-4aac-8e38-b4e725610deb"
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
uk.gov.gchq.gaffer.named.operation.NamedOperation@7265375c[operationName=2-hop,description=2 hop query]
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




