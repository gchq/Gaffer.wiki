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
uk.gov.gchq.gaffer.jobtracker.JobDetail@676ee0b4[jobId=a47b64e4-96b2-4d7a-818e-b61601154719,userId=user01,status=RUNNING,startTime=1491201747490,endTime=<null>,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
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
    "jobId" : "a47b64e4-96b2-4d7a-818e-b61601154719"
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@1ed0f7c0[jobId=3c3f48b1-999e-4215-9d7f-c22b6c7a4cfe,userId=UNKNOWN,status=FINISHED,startTime=1491201742421,endTime=1491201742422,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3db0441e[jobId=89994a41-0914-4966-9d51-9167339b02c3,userId=user01,status=FINISHED,startTime=1491201748160,endTime=1491201748161,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@273a76fa[jobId=d6b09f4d-d68a-4a3d-b253-409d3aaf8725,userId=user01,status=FINISHED,startTime=1491201748255,endTime=1491201748256,opChain=OperationChain[GetAllEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@28967fde[jobId=f1180e5f-5580-4c78-ac1e-114d0ce4a19f,userId=user01,status=FINISHED,startTime=1491201748063,endTime=1491201748063,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7491c423[jobId=a7acc413-d5c5-4b6d-a898-70bb0a09d73c,userId=user01,status=FINISHED,startTime=1491201748344,endTime=1491201748345,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@204b6c8f[jobId=ee6b5ad0-1d9d-4a19-a24d-a9e0624397a7,userId=UNKNOWN,status=FINISHED,startTime=1491201748435,endTime=1491201748436,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@38431e31[jobId=13281cf8-3f3c-4ca8-aaf8-53640009b761,userId=UNKNOWN,status=FINISHED,startTime=1491201741680,endTime=1491201741681,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7186edd0[jobId=2afc1b68-0cc0-4a12-8b6c-2c20c57b40b0,userId=user01,status=RUNNING,startTime=1491201748564,endTime=<null>,opChain=OperationChain[GetAllJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5331398e[jobId=50b08358-de2b-4c16-8ffd-6c9e5f0a6e24,userId=UNKNOWN,status=FINISHED,startTime=1491201740777,endTime=1491201740778,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5e955b9f[jobId=406270ba-7804-458f-babf-bba1e3cc8ca3,userId=UNKNOWN,status=FINISHED,startTime=1491201742775,endTime=1491201742776,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@24833a14[jobId=75ddf1d0-3b84-4189-b965-0c5c50b92f4c,userId=UNKNOWN,status=FINISHED,startTime=1491201741172,endTime=1491201741173,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@740cdd6[jobId=e72dc0f2-e21b-4e52-b69f-0f1e6d825b00,userId=user01,status=FINISHED,startTime=1491201747235,endTime=1491201747241,opChain=OperationChain[GetEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f90f417[jobId=cef67c73-3cb8-44d9-ba08-2143cb4fb074,userId=user01,status=FINISHED,startTime=1491201748440,endTime=1491201748440,opChain=OperationChain[GetAllEntities],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@326f758[jobId=01468c37-48ef-4160-8315-40f55608d4c6,userId=UNKNOWN,status=FINISHED,startTime=1491201747089,endTime=1491201747090,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6667b7fe[jobId=e1ff7be9-d93c-4317-be8a-dfa53eb4be22,userId=UNKNOWN,status=FINISHED,startTime=1491201742194,endTime=1491201742195,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@d1a7696[jobId=77db76eb-4f3b-4f9d-865f-52825839410e,userId=UNKNOWN,status=FINISHED,startTime=1491201742600,endTime=1491201742601,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5ca8e81f[jobId=1195fe77-dbb6-4e7a-8533-62f1168053b3,userId=UNKNOWN,status=FINISHED,startTime=1491201740909,endTime=1491201740914,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7374913f[jobId=1bc4ada2-d69c-4922-9235-7c51c9803aea,userId=user01,status=FINISHED,startTime=1491201747863,endTime=1491201747865,opChain=OperationChain[GetAllEdges->ExportToSet->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@31aa04d2[jobId=4679ed58-ae46-4d56-be41-28190dae6183,userId=user01,status=FINISHED,startTime=1491201748437,endTime=1491201748437,opChain=OperationChain[GetAllEntities],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@26ba9860[jobId=25be5f2a-c902-46fa-963e-26622196c952,userId=user01,status=FINISHED,startTime=1491201747867,endTime=1491201747871,opChain=OperationChain[GetAllEdges->ExportToSet->GetAllEntities->ExportToSet->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57154c63[jobId=fe807081-62b4-4ab6-830e-98c0f5d794b8,userId=user01,status=FINISHED,startTime=1491201747244,endTime=1491201747248,opChain=OperationChain[GetEdges->Deduplicate],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5d61cbbe[jobId=65745231-c685-4bdd-8bc0-bbeac87df370,userId=UNKNOWN,status=FINISHED,startTime=1491201742685,endTime=1491201742686,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@35334eb[jobId=515dfcef-06a6-467f-860c-8f7c1cab210e,userId=user01,status=FINISHED,startTime=1491201748347,endTime=1491201748348,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3eb3ea67[jobId=f1387298-bf08-412e-b3f0-507985c6b860,userId=UNKNOWN,status=FINISHED,startTime=1491201747856,endTime=1491201747857,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4caf82b3[jobId=14727ca1-abb3-48ed-bda2-0150de019ad6,userId=UNKNOWN,status=FINISHED,startTime=1491201741884,endTime=1491201741885,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@af7de88[jobId=64cc597d-feeb-4fe3-a0ff-71f7f5ce96e2,userId=UNKNOWN,status=FINISHED,startTime=1491201742514,endTime=1491201742515,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@bdc32f7[jobId=fbef08e1-cc32-4cfd-a551-3d5265013add,userId=UNKNOWN,status=FINISHED,startTime=1491201746980,endTime=1491201746981,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@178bfc91[jobId=7dc2f16f-4460-46bd-9f9c-d354bd53af80,userId=UNKNOWN,status=FINISHED,startTime=1491201742323,endTime=1491201742324,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@edb5862[jobId=a47b64e4-96b2-4d7a-818e-b61601154719,userId=user01,status=FINISHED,startTime=1491201747490,endTime=1491201747577,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@15e60076[jobId=bd37a955-e1f6-4a1f-8d43-bd3c2871d7af,userId=user01,status=FINISHED,startTime=1491201747963,endTime=1491201747963,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5265f041[jobId=0c937f0d-882b-4d8a-9fff-c4e317ef812f,userId=user01,status=FINISHED,startTime=1491201748252,endTime=1491201748252,opChain=OperationChain[GetAllEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7cdcbeb8[jobId=1ee8ed67-d6bc-4161-8577-6ab3672e4459,userId=UNKNOWN,status=FINISHED,startTime=1491201747959,endTime=1491201747960,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6c1f74b2[jobId=b1aab382-99b8-4a56-ad4e-6bad3fbd8ad4,userId=user01,status=FINISHED,startTime=1491201747132,endTime=1491201747134,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@20f7b29a[jobId=58b385aa-203d-4ea5-b3fc-92bee7256557,userId=UNKNOWN,status=FINISHED,startTime=1491201742100,endTime=1491201742101,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@172749fc[jobId=6e8bc9ee-0262-4ebf-92eb-bbc7425a1c18,userId=UNKNOWN,status=FINISHED,startTime=1491201741783,endTime=1491201741785,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4ecda3b8[jobId=2e31367f-33de-4c90-92f2-0ec681d5ae3d,userId=user01,status=FINISHED,startTime=1491201747859,endTime=1491201747862,opChain=OperationChain[GetAllEdges->ExportToSet->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34f4203a[jobId=706c79f8-8ca0-4a36-9256-52a7966d014e,userId=UNKNOWN,status=FINISHED,startTime=1491201747224,endTime=1491201747225,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@181fc184[jobId=32591e3d-902f-4220-9340-6699c3c85096,userId=user01,status=FINISHED,startTime=1491201747230,endTime=1491201747230,opChain=OperationChain[GetEdges],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2a021c53[jobId=610355f5-36cf-43fe-863e-d83bd511c620,userId=user01,status=FINISHED,startTime=1491201747100,endTime=1491201747131,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2cf62fc5[jobId=26fc6d9f-1e40-44c6-b27d-c397a19c56fa,userId=user01,status=FINISHED,startTime=1491201747672,endTime=1491201747762,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetAllEntities->ExportToGafferResultCache->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6b7492c6[jobId=fcc88503-922c-417f-a076-02a0070e5373,userId=user01,status=FINISHED,startTime=1491201748151,endTime=1491201748152,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6c0e9340[jobId=b2dfb572-bfae-40ed-a9ad-3123d1522ee3,userId=user01,status=FINISHED,startTime=1491201747339,endTime=1491201747434,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1736e78d[jobId=e385f452-04b3-49ae-89ab-29b564c1ea31,userId=UNKNOWN,status=FINISHED,startTime=1491201741505,endTime=1491201741508,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2c958ca[jobId=50ea1f3a-24f7-42e6-98eb-cd34f1eb779f,userId=user01,status=FINISHED,startTime=1491201748154,endTime=1491201748155,opChain=OperationChain[GetAdjacentEntitySeeds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@59002191[jobId=6c735f83-7c23-4cd4-8cf7-c2a4342ee892,userId=UNKNOWN,status=FINISHED,startTime=1491201740518,endTime=1491201740536,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2173fa4[jobId=d2e46b14-6d05-4763-b2ae-4b6740e2ec74,userId=UNKNOWN,status=FINISHED,startTime=1491201748562,endTime=1491201748563,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7cc2705d[jobId=74d6da6e-38ac-4b57-b2a7-06c859d368ad,userId=user01,status=FINISHED,startTime=1491201748061,endTime=1491201748061,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@91ef13c[jobId=9b0b2661-f1e7-4263-8198-01e5db342e9b,userId=user01,status=FINISHED,startTime=1491201747004,endTime=1491201747004,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2b86de31[jobId=b1c15418-ac61-40e1-83b6-68ce65776ac8,userId=UNKNOWN,status=FINISHED,startTime=1491201741991,endTime=1491201741992,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@56120199[jobId=42c50bb2-6a79-48de-b343-80edb4663d2a,userId=UNKNOWN,status=FINISHED,startTime=1491201747335,endTime=1491201747335,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3d4cff6d[jobId=2887efa8-ed0a-469a-abdc-bb19ac07a215,userId=UNKNOWN,status=FINISHED,startTime=1491201741334,endTime=1491201741338,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1748ae9a[jobId=9ef46898-9acf-41af-a977-bf3897a1b032,userId=UNKNOWN,status=FINISHED,startTime=1491201748251,endTime=1491201748251,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6ca33905[jobId=715ddc1b-aee1-4a9c-8793-d8b882dfff98,userId=UNKNOWN,status=FINISHED,startTime=1491201748057,endTime=1491201748058,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4dfa1d30[jobId=10b17ff8-8e47-4f81-851e-212a77b5f0bf,userId=user01,status=FINISHED,startTime=1491201747966,endTime=1491201747966,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5ae97bd1[jobId=c4547811-0bdf-4095-b85f-0aa510a5262d,userId=UNKNOWN,status=FINISHED,startTime=1491201741054,endTime=1491201741055,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@532f375[jobId=646d1930-1892-480a-a29a-7cdf7a64b793,userId=user01,status=FINISHED,startTime=1491201747582,endTime=1491201747664,opChain=OperationChain[GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@123a162b[jobId=3ba73558-8122-43af-92f8-adea314fecba,userId=UNKNOWN,status=FINISHED,startTime=1491201742887,endTime=1491201742888,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@18927d6c[jobId=cf7b82f0-353e-4f5c-bc8d-1e9b08962786,userId=UNKNOWN,status=FINISHED,startTime=1491201748343,endTime=1491201748343,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@42c0d5e4[jobId=81e50dd4-6d9c-4d68-872e-f5d5971222d1,userId=UNKNOWN,status=FINISHED,startTime=1491201740678,endTime=1491201740679,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6d88cad0[jobId=b36585f3-81cb-4926-9fa9-35e9d8b058f8,userId=UNKNOWN,status=FINISHED,startTime=1491201748148,endTime=1491201748149,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@446f93bb[jobId=b2135588-dc24-4cab-9790-730c1e24eef4,userId=user01,status=RUNNING,startTime=1491201749090,endTime=<null>,opChain=OperationChain[GetAllEdges->ExportToGafferResultCache->GetJobDetails],description=<null>]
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
    "jobId" : "b2135588-dc24-4cab-9790-730c1e24eef4"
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@4ffa25d1[jobId=aac7e0ef-b624-46b7-a014-e2f8ff77ea46,userId=user01,status=RUNNING,startTime=1491201749533,endTime=<null>,opChain=OperationChain[GetAllEdges->GetJobDetails],description=<null>]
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
  "jobId" : "aac7e0ef-b624-46b7-a014-e2f8ff77ea46"
}
```

When used in a chain add the class as a property:


```json
"class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@b83fd3f[jobId=aac7e0ef-b624-46b7-a014-e2f8ff77ea46,userId=user01,status=FINISHED,startTime=1491201749533,endTime=1491201749534,opChain=OperationChain[GetAllEdges->GetJobDetails],description=<null>]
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
  "jobId" : "7c6c7d9b-76d5-415d-b285-16a711368287"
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




