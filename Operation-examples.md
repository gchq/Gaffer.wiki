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


_This page has been generated from code. To make any changes please update the example doc in the [doc](https://github.com/gchq/Gaffer/tree/master/doc/dev-doc/src/main/java/uk/gov/gchq/gaffer/doc) module, run it and replace the content of this page with the output._


1. [AddElements](#addelements-example)
2. [CountGroups](#countgroups-example)
3. [ExportToGafferResultCache](#exporttogafferresultcache-example)
4. [ExportToSet](#exporttoset-example)
5. [GenerateElements](#generateelements-example)
6. [GenerateObjects](#generateobjects-example)
7. [GetAdjacentIds](#getadjacentids-example)
8. [GetAllElements](#getallelements-example)
9. [GetAllJobDetails](#getalljobdetails-example)
10. [GetElements](#getelements-example)
11. [GetGafferResultCacheExport](#getgafferresultcacheexport-example)
12. [GetJobDetails](#getjobdetails-example)
13. [GetJobResults](#getjobresults-example)
14. [GetSetExport](#getsetexport-example)
15. [Limit](#limit-example)
16. [NamedOperation](#namedoperation-example)
17. [ToArray](#toarray-example)
18. [ToMap](#tomap-example)
19. [ToEntitySeeds](#toentityseeds-example)
20. [ToList](#tolist-example)
21. [ToMap](#tomap-example)
22. [ToSet](#toset-example)
23. [ToStream](#tostream-example)
24. [ToVertices](#tovertices-example)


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
                .input(new Entity.Builder()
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.add.AddElements",
  "validate" : true,
  "skipInvalidElements" : false,
  "input" : [ {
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
        .first(new GetAllElements())
        .then(new CountGroups())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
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
        .first(new GetAllElements())
        .then(new CountGroups(5))
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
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
        .first(new GetAllElements())
        .then(new ExportToGafferResultCache<>())
        .then(new DiscardOutput())
        .then(new GetGafferResultCacheExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
    "key" : "ALL"
  } ]
}
```

Result:

```
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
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
        .first(new GetAllElements())
        .then(new ExportToGafferResultCache<>())
        .then(new DiscardOutput())
        .then(new GetJobDetails())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f9403ae[jobId=5dfc144d-5efc-4044-ac65-b5e276c97fbe,userId=user01,status=RUNNING,startTime=1493990854904,endTime=<null>,opChain=OperationChain[GetAllElements->ExportToGafferResultCache->DiscardOutput->GetJobDetails],description=<null>]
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
    "jobId" : "5dfc144d-5efc-4044-ac65-b5e276c97fbe",
    "key" : "ALL"
  } ]
}
```

Result:

```
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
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
        .first(new GetAllElements())
        .then(new ExportToGafferResultCache.Builder<>()
                .key("edges")
                .build())
        .then(new DiscardOutput())
        .then(new GetAllElements())
        .then(new ExportToGafferResultCache.Builder<>()
                .key("entities")
                .build())
        .then(new DiscardOutput())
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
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
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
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
final OperationChain<Iterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllElements())
        .then(new ExportToSet<>())
        .then(new DiscardOutput())
        .then(new GetSetExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "start" : 0
  } ]
}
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
final OperationChain<Iterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllElements())
        .then(new ExportToSet<>())
        .then(new DiscardOutput())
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "start" : 2,
    "end" : 4
  } ]
}
```

Result:

```
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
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
        .first(new GetAllElements())
        .then(new ExportToSet.Builder<>()
                .key("edges")
                .build())
        .then(new DiscardOutput())
        .then(new GetAllElements())
        .then(new ExportToSet.Builder<>()
                .key("entities")
                .build())
        .then(new DiscardOutput())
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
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
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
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
        .input("1,1", "1,2,1")
        .generator(new ElementGenerator())
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements",
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.doc.operation.generator.ElementGenerator"
  },
  "input" : [ "1,1", "1,2,1" ]
}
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
        .input(new DomainObject1(1, 1),
                new DomainObject2(1, 2, 1))
        .generator(new DomainObjectGenerator())
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements",
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.doc.operation.GenerateElementsExample$DomainObjectGenerator"
  },
  "input" : [ {
    "class" : "uk.gov.gchq.gaffer.doc.operation.GenerateElementsExample$DomainObject1",
    "a" : 1,
    "c" : 1
  }, {
    "class" : "uk.gov.gchq.gaffer.doc.operation.GenerateElementsExample$DomainObject2",
    "a" : 1,
    "b" : 2,
    "c" : 1
  } ]
}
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
final GenerateObjects<String> operation = new GenerateObjects.Builder<String>()
        .input(new Entity.Builder()
                        .group("entity")
                        .vertex(6)
                        .property("count", 1)
                        .build(),
                new Edge.Builder()
                        .group("edge")
                        .source(5).dest(6).directed(true)
                        .property("count", 1)
                        .build())
        .generator(new ObjectGenerator())
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects",
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.doc.operation.generator.ObjectGenerator"
  },
  "input" : [ {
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
final GenerateObjects<Object> operation = new GenerateObjects.Builder<>()
        .input(new Entity.Builder()
                        .group("entity")
                        .vertex(6)
                        .property("count", 1)
                        .build(),
                new Edge.Builder()
                        .group("edge")
                        .source(5).dest(6).directed(true)
                        .property("count", 1)
                        .build())
        .generator(new DomainObjectGenerator())
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects",
  "elementGenerator" : {
    "class" : "uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObjectGenerator"
  },
  "input" : [ {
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

Result:

```
DomainObject1{a=6, c=1}
DomainObject2{a=5, b=6, c=1}
```
-----------------------------------------------




GetAdjacentIds example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAdjacentIds.html).

#### Get adjacent ids from vertex 2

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
final GetAdjacentIds operation = new GetAdjacentIds.Builder()
        .input(new EntitySeed(2))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",
  "input" : [ {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
EntityId{vertex=3}
EntityId{vertex=4}
EntityId{vertex=5}
EntityId{vertex=1}
```
-----------------------------------------------

#### Get adjacent ids along outbound edges from vertex 2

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
final GetAdjacentIds operation = new GetAdjacentIds.Builder()
        .input(new EntitySeed(2))
        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",
  "includeIncomingOutGoing" : "OUTGOING",
  "input" : [ {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
EntityId{vertex=3}
EntityId{vertex=4}
EntityId{vertex=5}
```
-----------------------------------------------

#### Get adjacent ids along outbound edges from vertex 2 with count greater than 1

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
final GetAdjacentIds operation = new GetAdjacentIds.Builder()
        .input(new EntitySeed(2))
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",
  "view" : {
    "edges" : {
      "edge" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 1
          },
          "selection" : [ "count" ]
        } ]
      }
    },
    "entities" : { }
  },
  "includeIncomingOutGoing" : "OUTGOING",
  "input" : [ {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
EntityId{vertex=3}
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
final GetAllElements operation = new GetAllElements();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
}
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
final GetAllElements operation = new GetAllElements.Builder()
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements",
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
  }
}
```

Result:

```
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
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
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@75def162[jobId=a4d9e863-61a2-4b2d-8c8e-92fc9e66fbad,userId=user01,status=FINISHED,startTime=1493990855350,endTime=1493990855352,opChain=OperationChain[GetAllElements->ExportToSet->DiscardOutput->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@39a5f69c[jobId=f2b24da3-6f11-4bea-b2fb-a98775211683,userId=user01,status=RUNNING,startTime=1493990855897,endTime=<null>,opChain=OperationChain[GetAllJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4b2e8870[jobId=82482931-5454-4823-b63a-710bd23d3420,userId=user01,status=FINISHED,startTime=1493990840846,endTime=1493990840958,opChain=OperationChain[GetElements->ExportToGafferResultCache],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@49d72445[jobId=b6f67ec0-33ef-41ee-9e81-fd32f1070699,userId=user01,status=FINISHED,startTime=1493990832810,endTime=1493990832811,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@695a1550[jobId=8c8e63f6-1f04-4024-b423-29fe017d64ad,userId=UNKNOWN,status=FINISHED,startTime=1493990855542,endTime=1493990855543,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6e4453a[jobId=84b0deb4-ddef-48d3-a591-17d7a534eeba,userId=user01,status=FINISHED,startTime=1493990833424,endTime=1493990833424,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@134f1a2c[jobId=03a6202d-32e9-4ef6-816f-f10103a01632,userId=UNKNOWN,status=FINISHED,startTime=1493990850054,endTime=1493990850055,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4b4d9083[jobId=6180ed45-ef6c-48ea-b8b9-8dc795f43609,userId=UNKNOWN,status=FINISHED,startTime=1493990854457,endTime=1493990854458,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@464c219e[jobId=e47d5d5a-df2e-475f-8aaf-fbd238de83c7,userId=user01,status=FINISHED,startTime=1493990855798,endTime=1493990855798,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7233fb84[jobId=8ed317c2-efdd-4913-a489-8381bd8e9f54,userId=UNKNOWN,status=FINISHED,startTime=1493990854727,endTime=1493990854728,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f02f202[jobId=70e04fcd-b6d5-4aba-81c5-2f444b661366,userId=user01,status=FINISHED,startTime=1493990832481,endTime=1493990832490,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4050889a[jobId=9c2e0e9f-57a8-4baf-b785-f556634b90c1,userId=user01,status=FINISHED,startTime=1493990832465,endTime=1493990832479,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@65a08bba[jobId=9bd5e8b3-c4bb-41ea-9d9a-fec06514e05f,userId=UNKNOWN,status=FINISHED,startTime=1493990849261,endTime=1493990849261,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7c8d75cf[jobId=f32840ee-c58b-44ae-baaa-2fabea90d747,userId=UNKNOWN,status=FINISHED,startTime=1493990848589,endTime=1493990848590,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@761baf95[jobId=17e4e770-7465-436d-9f9c-86afb8d0b11f,userId=user01,status=FINISHED,startTime=1493990855546,endTime=1493990855546,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30d569d9[jobId=d279438a-32fb-4e65-bbda-21b8dea2b4b1,userId=user01,status=FINISHED,startTime=1493990833045,endTime=1493990833046,opChain=OperationChain[GetAdjacentIds->GetElements->GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@14bc276c[jobId=132a17f0-4024-4498-be04-058b1e8638b9,userId=user01,status=FINISHED,startTime=1493990840831,endTime=1493990840846,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@59db8afd[jobId=ca7240b1-08ea-41d8-a292-d8f34d243ca8,userId=user01,status=FINISHED,startTime=1493990855548,endTime=1493990855548,opChain=OperationChain[GenerateObjects],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3a329e03[jobId=cbd700f9-d2fc-4e83-a662-e5c36becca96,userId=UNKNOWN,status=FINISHED,startTime=1493990854579,endTime=1493990854580,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34967334[jobId=21c31324-2229-4d9b-a275-62a44c1a85cb,userId=UNKNOWN,status=FINISHED,startTime=1493990855638,endTime=1493990855639,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3bb87f6c[jobId=cc2db871-ead3-43f1-b278-bb754f13cdbb,userId=user01,status=FINISHED,startTime=1493990855802,endTime=1493990855802,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@372f0992[jobId=0ecd68ef-1ff3-440b-8a67-99400f6f02c1,userId=UNKNOWN,status=FINISHED,startTime=1493990849153,endTime=1493990849154,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7cc6551b[jobId=8a57721d-be3b-4eb1-adde-c148e8e36170,userId=user01,status=FINISHED,startTime=1493990842674,endTime=1493990842675,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@768e4931[jobId=d509fc66-f7d5-40f3-98b8-1a5104537705,userId=user01,status=FINISHED,startTime=1493990854622,endTime=1493990854624,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@38960641[jobId=71b3d83e-53e9-4805-befa-6528500a23bf,userId=user01,status=FINISHED,startTime=1493990832815,endTime=1493990832817,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@d0f2baa[jobId=3d8a8026-6f95-4710-9b37-b95f41fe099d,userId=UNKNOWN,status=FINISHED,startTime=1493990848390,endTime=1493990848392,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@23162b2b[jobId=e1fca721-ac20-4ea9-9e15-4262de1aa05a,userId=user01,status=FINISHED,startTime=1493990843096,endTime=1493990843099,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5664ff62[jobId=b27ed62a-3ab8-4961-b5a9-d174cbdeaa03,userId=user01,status=FINISHED,startTime=1493990843077,endTime=1493990843077,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@682788f1[jobId=8574d8d3-f150-45f4-b33d-b792878577eb,userId=user01,status=FINISHED,startTime=1493990855448,endTime=1493990855448,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@131d5a56[jobId=afc4afb2-4373-42ae-841a-d1e60b654fff,userId=user01,status=FINISHED,startTime=1493990854588,endTime=1493990854620,opChain=OperationChain[GetAllElements->CountGroups],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@18c41638[jobId=539b99b1-28a2-40e3-91b3-c836c67261d1,userId=user01,status=FINISHED,startTime=1493990832663,endTime=1493990832664,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1068af6f[jobId=bb04d383-f674-4360-b72c-a5e2aef6f243,userId=user01,status=FINISHED,startTime=1493990832936,endTime=1493990832939,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7979e4b0[jobId=289141b3-bc15-49ee-b4b3-7b94ea9dca16,userId=UNKNOWN,status=FINISHED,startTime=1493990849360,endTime=1493990849361,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@235813a[jobId=16e78b71-9491-48e5-9e2d-bef8d457b520,userId=user01,status=FINISHED,startTime=1493990833563,endTime=1493990833569,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4e494a37[jobId=5e624872-d756-48be-b991-42ba45444687,userId=UNKNOWN,status=FINISHED,startTime=1493990848680,endTime=1493990848681,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@67482c83[jobId=d991e1be-3869-4f98-9c1f-18732763fe58,userId=UNKNOWN,status=FINISHED,startTime=1493990848293,endTime=1493990848295,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@73dbe1f1[jobId=c23c7ba1-e369-49e3-832a-81065ff05de9,userId=user01,status=FINISHED,startTime=1493990832929,endTime=1493990832931,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4b165c64[jobId=0b0d60df-1e49-49fd-9738-a2a8f79f7134,userId=user01,status=FINISHED,startTime=1493990832931,endTime=1493990832932,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1ed091be[jobId=3dc98069-a406-43fd-8af6-a489ea670263,userId=user01,status=FINISHED,startTime=1493990842664,endTime=1493990842665,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30c2ef0f[jobId=bfd832c6-a475-47e6-9b74-14e7edc11946,userId=user01,status=FINISHED,startTime=1493990833431,endTime=1493990833432,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1c3a448f[jobId=966d5de9-bc68-4c90-9c80-0c141732d612,userId=user01,status=FINISHED,startTime=1493990841185,endTime=1493990841282,opChain=OperationChain[GetJobResults],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@9ed62e[jobId=eab93345-c098-4b97-a4c7-4b51dc3b0405,userId=UNKNOWN,status=FINISHED,startTime=1493990847657,endTime=1493990847674,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6536de10[jobId=b3753836-0b8b-4603-847b-b5f441ac9c1f,userId=user01,status=FINISHED,startTime=1493990840483,endTime=1493990840501,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f71ee69[jobId=5d4f9018-bf6b-472e-84ba-48ae057ff673,userId=user01,status=FINISHED,startTime=1493990843278,endTime=1493990843279,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@53e228df[jobId=32161e5d-4f95-4495-9197-b24959417243,userId=UNKNOWN,status=FINISHED,startTime=1493990848866,endTime=1493990848867,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@586ccc1f[jobId=4b4de4c7-21e0-4457-b302-d2b6f10c105b,userId=user01,status=FINISHED,startTime=1493990833040,endTime=1493990833043,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@50cd01a8[jobId=6b548659-b386-4db7-b8e8-fadbcd3965cd,userId=UNKNOWN,status=FINISHED,startTime=1493990848960,endTime=1493990848961,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@47bcbb7a[jobId=ab3f4906-909e-4c04-9026-649ce9e37f21,userId=user01,status=FINISHED,startTime=1493990855645,endTime=1493990855646,opChain=OperationChain[GetAdjacentIds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@163cf5a1[jobId=2b96ec9f-dbc1-4777-9c56-8e3e34cafa75,userId=publicUser,status=FINISHED,startTime=1493990840549,endTime=1493990840550,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7623224e[jobId=e5b31cd4-b953-4f85-b6cc-4daba0d5fe4d,userId=user01,status=FINISHED,startTime=1493990855642,endTime=1493990855643,opChain=OperationChain[GetAdjacentIds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@45297f28[jobId=4ececccb-6850-49d0-bbb9-9c5fc100d1c8,userId=user01,status=FINISHED,startTime=1493990843056,endTime=1493990843057,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5068c3c5[jobId=4b42285e-e0ff-4966-a935-103214e96e7f,userId=UNKNOWN,status=FINISHED,startTime=1493990847902,endTime=1493990847903,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@35dbd342[jobId=e0f20869-72d5-467d-a188-f50fe869981d,userId=user01,status=FINISHED,startTime=1493990833417,endTime=1493990833418,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6b10ddbf[jobId=ebac7c1b-4653-47a4-956e-b6bd84167b44,userId=user01,status=FINISHED,startTime=1493990854480,endTime=1493990854480,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@54788c79[jobId=993a76d3-980d-4ce2-b6c5-40fb2a29185d,userId=user01,status=FINISHED,startTime=1493990854731,endTime=1493990854844,opChain=OperationChain[GetAllElements->ExportToGafferResultCache->DiscardOutput->GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@b69fdd2[jobId=400f59c0-bc22-422c-a6f0-1b19520248cf,userId=user01,status=FINISHED,startTime=1493990843313,endTime=1493990843313,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7a8990e3[jobId=b7fa7932-60d6-45c5-82c6-723641f36171,userId=user01,status=FINISHED,startTime=1493990842588,endTime=1493990842597,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@745770a5[jobId=2cfe29ca-4c89-4c08-9c45-ac934362f712,userId=user01,status=FINISHED,startTime=1493990842985,endTime=1493990843055,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1f7dfcae[jobId=ec31810e-72fa-4a5d-8828-f1e40122d6d9,userId=user01,status=FINISHED,startTime=1493990842820,endTime=1493990842836,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5bbe15fe[jobId=e7deb819-db42-46b6-8cf4-292763cddb66,userId=user01,status=FINISHED,startTime=1493990833750,endTime=1493990836309,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6d8698e2[jobId=163fe8dd-b911-4591-ad5e-155179d39b22,userId=user01,status=FINISHED,startTime=1493990842836,endTime=1493990842839,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7ae47c6b[jobId=09a1b580-c99f-497e-96d4-0e7edeb0c56d,userId=user01,status=FINISHED,startTime=1493990855652,endTime=1493990855653,opChain=OperationChain[GetAdjacentIds],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@229b1faf[jobId=82245f6c-1eb8-4eef-9774-ff9bc5b28781,userId=user01,status=FINISHED,startTime=1493990840954,endTime=1493990840954,opChain=OperationChain[GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6349f3e7[jobId=5dfc144d-5efc-4044-ac65-b5e276c97fbe,userId=user01,status=FINISHED,startTime=1493990854904,endTime=1493990855017,opChain=OperationChain[GetAllElements->ExportToGafferResultCache->DiscardOutput->GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@52f31fde[jobId=ff238f99-05e5-4b7e-9d58-b7fa8a7ad354,userId=user01,status=FINISHED,startTime=1493990843218,endTime=1493990843278,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7949e19b[jobId=b39a21af-6f45-4e72-8ebc-1af925376934,userId=privateUser,status=FINISHED,startTime=1493990840560,endTime=1493990840561,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@600727b5[jobId=aa2c3e2f-9718-4caa-a527-eb9598b775a6,userId=UNKNOWN,status=FINISHED,startTime=1493990855342,endTime=1493990855343,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@205137d8[jobId=38ccbce8-9124-496a-89d7-c47863de8c00,userId=user01,status=FINISHED,startTime=1493990842499,endTime=1493990842588,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1b22bcbb[jobId=61317cc0-cec6-44e3-b6b9-c5e216c942aa,userId=UNKNOWN,status=FINISHED,startTime=1493990849565,endTime=1493990849565,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@66ec79a9[jobId=f81bf315-46cc-4c80-b027-9c29db67af7d,userId=UNKNOWN,status=FINISHED,startTime=1493990849462,endTime=1493990849463,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@12fc79b6[jobId=1edbc734-b437-4fbd-b0c9-263703a40b36,userId=UNKNOWN,status=FINISHED,startTime=1493990855896,endTime=1493990855896,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@14055762[jobId=f548448f-18cb-4166-bdab-7a6c8e55b196,userId=user01,status=FINISHED,startTime=1493990855132,endTime=1493990855246,opChain=OperationChain[GetAllElements->ExportToGafferResultCache->DiscardOutput->GetAllElements->ExportToGafferResultCache->DiscardOutput->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@77f58164[jobId=0724237f-5639-40a6-8e91-dc57c514e20c,userId=UNKNOWN,status=FINISHED,startTime=1493990848198,endTime=1493990848199,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2cc92d0[jobId=7a46b4b7-e5cc-4cf4-920d-83c541e258bb,userId=UNKNOWN,status=FINISHED,startTime=1493990855797,endTime=1493990855797,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5a4d221a[jobId=307dee49-cb27-44a7-a511-5f02026328b4,userId=user01,status=FINISHED,startTime=1493990836332,endTime=1493990836376,opChain=OperationChain[GetAdjacentIds->GetAdjacentIds->ToSet->GetAdjacentIds->GetElements->ToCsv],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@17e4efcc[jobId=b5bd7ca2-5b38-47f5-91a6-bf614b8c738c,userId=user01,status=FINISHED,startTime=1493990855451,endTime=1493990855451,opChain=OperationChain[GenerateElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3844a33c[jobId=b8243992-f025-40fc-91eb-bab79f46bd01,userId=UNKNOWN,status=FINISHED,startTime=1493990847799,endTime=1493990847802,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@108adb62[jobId=1a0fb37e-05ea-49e7-ae28-45af6e7d2545,userId=user01,status=FINISHED,startTime=1493990833191,endTime=1493990833196,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2679a5d1[jobId=9edeb59b-8256-4aa1-8796-0bbd4da744a1,userId=user01,status=FINISHED,startTime=1493990833205,endTime=1493990833206,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@73c4d558[jobId=3667bd02-e944-4963-8a87-2c73befcdd45,userId=UNKNOWN,status=FINISHED,startTime=1493990849055,endTime=1493990849056,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@fbfa931[jobId=6638146e-0605-4901-861a-554ca875177f,userId=user01,status=FINISHED,startTime=1493990841161,endTime=1493990841179,opChain=OperationChain[GetAllJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3c51172e[jobId=f1a83a4a-1cd5-47b1-822f-15345ba46e9f,userId=user01,status=FINISHED,startTime=1493990833570,endTime=1493990833633,opChain=OperationChain[GetElements->ExportToSet->ToVertices->ToEntitySeeds->GetElements->ExportToSet->DiscardOutput->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7a468a0d[jobId=116d382a-b9eb-4687-8e84-52d150b499d3,userId=user01,status=FINISHED,startTime=1493990832655,endTime=1493990832658,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2ace5f3b[jobId=a781f573-ec7e-44a1-b80e-1316491ebad1,userId=UNKNOWN,status=FINISHED,startTime=1493990849909,endTime=1493990849910,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@117affb9[jobId=6ed3ad35-fc65-477f-95dc-0b9ae69309c1,userId=user01,status=FINISHED,startTime=1493990833197,endTime=1493990833198,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@63fe2a86[jobId=5a995029-3c23-4ac7-b0ce-015611f2de42,userId=user01,status=FINISHED,startTime=1493990833437,endTime=1493990833439,opChain=OperationChain[GetElements->GetElements->GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57a2a9b0[jobId=5d901c01-cf78-47f1-96b7-b91beca8ad34,userId=user01,status=FINISHED,startTime=1493990833214,endTime=1493990833221,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@17505c21[jobId=02232405-d264-475b-b10a-4fa37aec653d,userId=UNKNOWN,status=FINISHED,startTime=1493990848771,endTime=1493990848772,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2df722b6[jobId=d359223b-ff78-4c4d-ac5b-8e73d48eed19,userId=user01,status=FINISHED,startTime=1493990855354,endTime=1493990855357,opChain=OperationChain[GetAllElements->ExportToSet->DiscardOutput->GetAllElements->ExportToSet->DiscardOutput->GetExports],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1694f65[jobId=52b6681b-64b2-4ed1-9271-b462a46b26d4,userId=UNKNOWN,status=FINISHED,startTime=1493990848100,endTime=1493990848101,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@19fa47ab[jobId=cc5f87c0-ff2a-4478-b305-ed69c8662c57,userId=user01,status=FINISHED,startTime=1493990842851,endTime=1493990842852,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5fbbe41a[jobId=d0f754fa-1fcc-47e8-b394-52cdb9938910,userId=user01,status=FINISHED,startTime=1493990832808,endTime=1493990832810,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4d835f71[jobId=b5a51ae8-c406-4360-a790-489c8cb0dd90,userId=user01,status=FINISHED,startTime=1493990840852,endTime=1493990840852,opChain=OperationChain[GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@12b9bddb[jobId=9bc3314f-4f10-4818-835a-0b3be6b87703,userId=user01,status=FINISHED,startTime=1493990855023,endTime=1493990855122,opChain=OperationChain[GetGafferResultCacheExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@fae8058[jobId=dffd064c-ba87-475b-8f6b-3bc6e1f21f85,userId=user01,status=FINISHED,startTime=1493990843305,endTime=1493990843306,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@44225919[jobId=beb3828d-3754-4b95-893c-a9bab7f5dc03,userId=UNKNOWN,status=FINISHED,startTime=1493990848487,endTime=1493990848488,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@682dcaba[jobId=19906683-b5f0-4977-a6ea-4c08b4f3d0e9,userId=UNKNOWN,status=FINISHED,startTime=1493990855445,endTime=1493990855446,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4439feb3[jobId=8f6549d6-0bba-4596-8a62-1029de9fe467,userId=user01,status=FINISHED,startTime=1493990840504,endTime=1493990840513,opChain=OperationChain[GetElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@13964992[jobId=2df91233-2744-4700-9d02-fccf4749f2ae,userId=user01,status=FINISHED,startTime=1493990833360,endTime=1493990833361,opChain=OperationChain[GetAllElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6841a7f8[jobId=07ee5836-2fbf-4efb-aa2b-34936826f7c8,userId=user01,status=FINISHED,startTime=1493990855345,endTime=1493990855349,opChain=OperationChain[GetAllElements->ExportToSet->DiscardOutput->GetSetExport],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3efdd178[jobId=988e7c33-79e1-4d5e-85ed-7d09096a869c,userId=UNKNOWN,status=FINISHED,startTime=1493990848004,endTime=1493990848005,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@353a7c72[jobId=58a9782c-34fd-4a7f-97a0-f375e7aef2e9,userId=user01,status=FINISHED,startTime=1493990832652,endTime=1493990832655,opChain=OperationChain[AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1441799e[jobId=23eec88f-603d-4b37-ae82-b607dd94e7db,userId=UNKNOWN,status=FINISHED,startTime=1493990849671,endTime=1493990849672,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@715a7289[jobId=ee9fd508-59d0-4c5e-8b60-6d6dafcf78d5,userId=user01,status=FINISHED,startTime=1493990841057,endTime=1493990841057,opChain=OperationChain[GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@21fc0bcb[jobId=ab2b974e-c1ef-4352-9064-f3cf61a1868b,userId=UNKNOWN,status=FINISHED,startTime=1493990849788,endTime=1493990849789,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@47c33a6a[jobId=4c006c18-4fbd-43fb-bd8e-f4fa0f205109,userId=user01,status=FINISHED,startTime=1493990841160,endTime=1493990841160,opChain=OperationChain[GetJobDetails],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@58d12685[jobId=87fe9e15-e25c-4022-b9d4-7eebff98e74b,userId=user01,status=FINISHED,startTime=1493990833351,endTime=1493990833360,opChain=OperationChain[GenerateElements->AddElements],description=<null>]
```
-----------------------------------------------




GetElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetElements.html).

#### Get entities and edges by entity id 2 and edge id 2 to 3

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
final GetElements operation = new GetElements.Builder()
        .input(new EntitySeed(2), new EdgeSeed(2, 3, true))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "input" : [ {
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

#### Get entities and edges by entity id 2 and edge id 2 to 3 with count greater than 1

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
final GetElements operation = new GetElements.Builder()
        .input(new EntitySeed(2), new EdgeSeed(2, 3, true))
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "view" : {
    "edges" : {
      "edge" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 1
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
            "value" : 1
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "input" : [ {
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
final GetElements operation = new GetElements.Builder()
        .input(new EntitySeed(2))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "input" : [ {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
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
final GetElements operation = new GetElements.Builder()
        .input(new EdgeSeed(1, 2, true))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "input" : [ {
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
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
final GetElements operation = new GetElements.Builder()
        .input(new EdgeSeed(1, 2, true))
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "view" : {
    "edges" : {
      "edge" : {
        "preAggregationFilterFunctions" : [ {
          "predicate" : {
            "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
            "orEqualTo" : false,
            "value" : 1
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
            "value" : 1
          },
          "selection" : [ "count" ]
        } ]
      }
    }
  },
  "input" : [ {
    "source" : 1,
    "destination" : 2,
    "directed" : true,
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

Result:

```
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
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
        .first(new GetAllElements())
        .then(new ExportToGafferResultCache<>())
        .then(new DiscardOutput())
        .then(new GetGafferResultCacheExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
    "key" : "ALL"
  } ]
}
```

Result:

```
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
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
        .first(new GetAllElements())
        .then(new ExportToGafferResultCache<>())
        .then(new DiscardOutput())
        .then(new GetJobDetails())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@743e997a[jobId=2ea847e9-aa53-4d09-b9ec-c7ae7103fcbf,userId=user01,status=RUNNING,startTime=1493990856242,endTime=<null>,opChain=OperationChain[GetAllElements->ExportToGafferResultCache->DiscardOutput->GetJobDetails],description=<null>]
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
    "jobId" : "2ea847e9-aa53-4d09-b9ec-c7ae7103fcbf",
    "key" : "ALL"
  } ]
}
```

Result:

```
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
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
        .first(new GetAllElements())
        .then(new ExportToGafferResultCache.Builder<>()
                .key("edges")
                .build())
        .then(new DiscardOutput())
        .then(new GetAllElements())
        .then(new ExportToGafferResultCache.Builder<>()
                .key("entities")
                .build())
        .then(new DiscardOutput())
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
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
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
    Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
    Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
    Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
    Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
    Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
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
        .first(new GetAllElements())
        .then(new DiscardOutput())
        .then(new GetJobDetails())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@2819f6b9[jobId=c838d344-6889-4b0a-afab-c96516c53f30,userId=user01,status=RUNNING,startTime=1493990856625,endTime=<null>,opChain=OperationChain[GetAllElements->DiscardOutput->GetJobDetails],description=<null>]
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails",
  "jobId" : "c838d344-6889-4b0a-afab-c96516c53f30"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@31c5e561[jobId=c838d344-6889-4b0a-afab-c96516c53f30,userId=user01,status=FINISHED,startTime=1493990856625,endTime=1493990856625,opChain=OperationChain[GetAllElements->DiscardOutput->GetJobDetails],description=<null>]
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
  "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobResults",
  "jobId" : "8a593ec8-f079-42e8-8354-a640dc15ac54"
}
```

Result:

```
Entity{vertex=5, group='entity', properties={count=<java.lang.Integer>3}} 
Entity{vertex=4, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=3, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>4}} 
Entity{vertex=3, group='entity', properties={count=<java.lang.Integer>2}} 
Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} 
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
final OperationChain<Iterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllElements())
        .then(new ExportToSet<>())
        .then(new DiscardOutput())
        .then(new GetSetExport())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "start" : 0
  } ]
}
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
final OperationChain<Iterable<?>> opChain = new OperationChain.Builder()
        .first(new GetAllElements())
        .then(new ExportToSet<>())
        .then(new DiscardOutput())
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport",
    "start" : 2,
    "end" : 4
  } ]
}
```

Result:

```
Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} 
Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} 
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
        .first(new GetAllElements())
        .then(new ExportToSet.Builder<>()
                .key("edges")
                .build())
        .then(new DiscardOutput())
        .then(new GetAllElements())
        .then(new ExportToSet.Builder<>()
                .key("entities")
                .build())
        .then(new DiscardOutput())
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "edges"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet",
    "key" : "entities"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.DiscardOutput"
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
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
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
final OperationChain<Iterable<? extends Element>> opChain = new OperationChain.Builder()
        .first(new GetAllElements())
        .then(new Limit<>(3))
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAllElements"
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.Limit",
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
                .first(new GetAdjacentIds.Builder()
                        .inOutType(SeededGraphFilters.IncludeIncomingOutgoingType.OUTGOING)
                        .build())
                .then(new GetAdjacentIds.Builder()
                        .inOutType(SeededGraphFilters.IncludeIncomingOutgoingType.OUTGOING)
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
  "class" : "uk.gov.gchq.gaffer.named.operation.AddNamedOperation",
  "operationChain" : {
    "operations" : [ {
      "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",
      "includeIncomingOutGoing" : "OUTGOING"
    }, {
      "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",
      "includeIncomingOutGoing" : "OUTGOING"
    } ]
  },
  "operationName" : "2-hop",
  "description" : "2 hop query",
  "readAccessRoles" : [ "read-user" ],
  "writeAccessRoles" : [ "write-user" ],
  "overwriteFlag" : true
}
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
{
  "class" : "uk.gov.gchq.gaffer.named.operation.GetAllNamedOperations"
}
```

Result:

```
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@5d42fd02[creatorId=user01,creatorId={"operations":[{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"},{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"}]},readAccessRoles=[read-user],writeAccessRoles=[write-user]]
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
final NamedOperation<EntityId, CloseableIterable<EntityId>> operation =
        new NamedOperation.Builder<EntityId, CloseableIterable<EntityId>>()
                .name("2-hop")
                .input(new EntitySeed(2))
                .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.named.operation.NamedOperation",
  "operationName" : "2-hop",
  "input" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
EntityId{vertex=4}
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
  "class" : "uk.gov.gchq.gaffer.named.operation.DeleteNamedOperation",
  "operationName" : "2-hop"
}
```

-----------------------------------------------




ToArray example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToArray](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToArray.html).

Note - conversion into an array is done in memory, so it is not advised for a large number of results.
#### To array example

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
final OperationChain<? extends Element[]> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToArray<>())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToArray"
  } ]
}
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
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




ToMap example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToMap](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToMap.html).

#### To csv example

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
final OperationChain<Iterable<? extends String>> opChain = new Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToCsv.Builder()
                .includeHeader(true)
                .generator(new CsvGenerator.Builder()
                        .group("Edge group")
                        .vertex("vertex")
                        .source("source")
                        .property("count", "total count")
                        .build())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToCsv",
    "elementGenerator" : {
      "class" : "uk.gov.gchq.gaffer.data.generator.CsvGenerator",
      "fields" : {
        "GROUP" : "Edge group",
        "VERTEX" : "vertex",
        "SOURCE" : "source",
        "count" : "total count"
      },
      "constants" : { },
      "quoted" : false
    },
    "includeHeader" : true
  } ]
}
```

Result:

```
Edge group,vertex,source,total count
entity,1,3
edge,1,3
edge,1,1
entity,2,1
edge,2,2
edge,2,1
edge,2,1
edge,1,3
```
-----------------------------------------------




ToEntitySeeds example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToEntitySeeds](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToEntitySeeds.html).

#### To stream example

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
final OperationChain<Iterable<? extends EntitySeed>> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToEntitySeeds())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToEntitySeeds"
  } ]
}
```

Result:

```
EntityId{vertex=Entity{vertex=1, group='entity', properties={count=<java.lang.Integer>3}} }
EntityId{vertex=Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} }
EntityId{vertex=Edge{source=1, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} }
EntityId{vertex=Entity{vertex=2, group='entity', properties={count=<java.lang.Integer>1}} }
EntityId{vertex=Edge{source=2, destination=3, directed=true, group='edge', properties={count=<java.lang.Integer>2}} }
EntityId{vertex=Edge{source=2, destination=4, directed=true, group='edge', properties={count=<java.lang.Integer>1}} }
EntityId{vertex=Edge{source=2, destination=5, directed=true, group='edge', properties={count=<java.lang.Integer>1}} }
EntityId{vertex=Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} }
```
-----------------------------------------------




ToList example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToList](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToList.html).

Note - conversion into a List is done using an in memory ArrayList, so it is not advised for a large number of results.
#### To list example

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
final OperationChain<List<? extends Element>> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToList<>())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToList"
  } ]
}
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
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




ToMap example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToMap](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToMap.html).

#### To map example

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
final OperationChain<Iterable<? extends Map<String, Object>>> opChain = new Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToMap.Builder()
                .generator(new MapGenerator.Builder()
                        .group("group")
                        .vertex("vertex")
                        .source("source")
                        .property("count", "total count")
                        .build())
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToMap",
    "elementGenerator" : {
      "class" : "uk.gov.gchq.gaffer.data.generator.MapGenerator",
      "fields" : {
        "GROUP" : "group",
        "VERTEX" : "vertex",
        "SOURCE" : "source",
        "count" : "total count"
      },
      "constants" : { }
    }
  } ]
}
```

Result:

```
{group=entity, vertex=1, total count=3}
{group=edge, source=1, total count=3}
{group=edge, source=1, total count=1}
{group=entity, vertex=2, total count=1}
{group=edge, source=2, total count=2}
{group=edge, source=2, total count=1}
{group=edge, source=2, total count=1}
{group=edge, source=1, total count=3}
```
-----------------------------------------------




ToSet example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToSet](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToSet.html).

Note - conversion into a Set is done using an in memory LinkedHashSet, so it is not advised for a large number of results.
#### Without to set operation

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
final GetElements operation = new GetElements.Builder()
        .input(new EntitySeed(1), new EntitySeed(2))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "input" : [ {
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  }, {
    "vertex" : 2,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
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
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------

#### With to set operation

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
final OperationChain<Set<? extends Element>> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToSet<>())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToSet"
  } ]
}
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
```
-----------------------------------------------




ToStream example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToStream](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToStream.html).

Note - conversion into a Stream is done in memory, so it is not advised for a large number of results.
#### To stream example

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
final OperationChain<Stream<? extends Element>> opChain = new Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToStream<>())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToStream"
  } ]
}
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
Edge{source=1, destination=2, directed=true, group='edge', properties={count=<java.lang.Integer>3}} 
```
-----------------------------------------------




ToVertices example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToVertices](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToVertices.html).

Note - conversion into a vertices is done using in memory Streams, so it is not advised for a large number of results.
#### To vertices example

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
final OperationChain<Iterable<?>> opChain = new Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new ToVertices())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "input" : [ {
      "vertex" : 1,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    }, {
      "vertex" : 2,
      "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.output.ToVertices",
    "edgeVertices" : "NONE"
  } ]
}
```

Result:

```
1
2
```
-----------------------------------------------




