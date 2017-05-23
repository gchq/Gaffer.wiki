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
16. [Max](#max-example)
17. [Min](#min-example)
18. [NamedOperation](#namedoperation-example)
19. [Sort](#sort-example)
20. [ToArray](#toarray-example)
21. [ToMap](#tomap-example)
22. [ToEntitySeeds](#toentityseeds-example)
23. [ToList](#tolist-example)
24. [ToMap](#tomap-example)
25. [ToSet](#toset-example)
26. [ToStream](#tostream-example)
27. [ToVertices](#tovertices-example)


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
uk.gov.gchq.gaffer.data.GroupCounts@69fb9b3d[entityGroups={entity=5},edgeGroups={edge=6},limitHit=false]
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
uk.gov.gchq.gaffer.data.GroupCounts@36f10141[entityGroups={entity=2},edgeGroups={edge=3},limitHit=true]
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
uk.gov.gchq.gaffer.data.element.Entity@69745222[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@58c3582a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@ca521b[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1a2fb749[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@34942736[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@248da8cc[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@76056ccc[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@11f708ba[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@4cf3025[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4dcd23b8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@10f345c1[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@39e82dbd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@445b6cbd[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@60af576d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@6af8cbf4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@128596d3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@d242eba[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@172a144c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3ba1ca36[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ace09f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@29515f6e[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6e1ea67c[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@67cc94f[jobId=765db108-6c82-4fa9-af16-f506751d5df8,userId=user01,status=RUNNING,startTime=1495548096606,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1a18187c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@12e7005, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@3780d7a, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@360c2e78, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@6c0d1b3d]],description=<null>]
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
    "jobId" : "765db108-6c82-4fa9-af16-f506751d5df8",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@737e9dbb[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@42ec0595[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@50087d3c[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@66cfd36d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@61db094a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@43397849[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@50cb1c8f[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4887e940[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6419349[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@e244ee2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@108eee2c[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c979833[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@36c68f33[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ab98457[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7d21f6a2[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7d77af35[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7fca08bf[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2987a02d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5b61c759[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1bafd507[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@340fa93d[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@201de159[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@65ddf1bc[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2f9d8cc3[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@7f49f6e1[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4ebd01f3[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@44674989[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@75f3e52[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@37113ea6[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1105032e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6fd02b86[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@11833580[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2f59dd18[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@167cb7ae[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6bdbc679[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@52613fbf[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@fffa36e[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@319200ec[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@44fe0a9[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5f88bb58[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2d1e8714[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@c2a773b[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@771b84bf[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d53b37f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@e6ff571[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@60a659ee[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@3aba5249[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23b4c907[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5201747d[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3a3efa[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@687a0cae[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d030c57[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@34f82f16[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@65e41a9d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5d4375f3[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@28d7bbb8[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5d22a12b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@185768e0[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@5e7d6af4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4be200f8[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@381db56[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2032a3ae[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@152d5796[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4e93600b[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@43c549e4[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@76dfade1[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@19b4dc74[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7fb7fcc2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@48a81cf2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@40679d8a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7f0fae8e[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f1e0c41[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@3759d8dc[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4b2e8870[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@49d72445[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6e4453a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7f02f202[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4050889a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@30d569d9[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@14bc276c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7cc6551b[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@38960641[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@23162b2b[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5664ff62[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@18c41638[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1068af6f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@235813a[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@73dbe1f1[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@163cf5a1[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@45297f28[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@35dbd342[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b69fdd2[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@108adb62[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2679a5d1[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@fbfa931[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c51172e[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@7a468a0d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@117affb9[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@63fe2a86[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@57a2a9b0[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@19fa47ab[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5fbbe41a[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@4d835f71[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@fae8058[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@44225919[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4439feb3[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@13964992[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6841a7f8[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@3efdd178[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@353a7c72[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@1441799e[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@715a7289[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@21fc0bcb[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@47c33a6a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@58d12685[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7a3dd92c[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@3b5e27f3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@65904a98[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@34a4ada1[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@20c4f6a0[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@6aef2cf4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@dcc6fbb[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1c941206[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1be296c2[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@87991c6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@662696c5[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5a9eac25[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@55c57532[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@11f629ed[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@43b415a8[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6ce4667f[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@12f6f234[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@326f18c6[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@51954276[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@1e8d01a5[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3bcf2712[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@25dff0f8[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1b67461f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4017394b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@51fd5ee4[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@ce06930[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7e51abe1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5afb3c27[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7cfed24a[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject1@78b6f95[a=6,c=1]
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject2@143a928[a=5,b=6,c=1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@132643d9[vertex3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@17d85ea7[vertex4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@53ed7e81[vertex5]
uk.gov.gchq.gaffer.operation.data.EntitySeed@9866ce0[vertex1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@68043f64[vertex3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1a30dc47[vertex4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@e90e623[vertex5]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@3d9b55a[vertex3]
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
uk.gov.gchq.gaffer.data.element.Entity@740965a3[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79587622[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@127a4fa3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5148d9ae[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6e539a59[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@548008d7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@14c742b3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d57c2c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7126af5d[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2534d71e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@b48cbd1[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@23d4e288[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@67ccede8[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64435a28[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@29181332[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2ddc643b[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2dff7fc5[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5393f248[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@3a7bea8b[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@74c8bc43[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@221ff448[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6e5243f1[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@56a8fa74[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f4d22e2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6b4cc1b7[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@54c7364c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@452d0dfa[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13216d8f[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@1eed5725[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@737567e2[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@c33475a[jobId=44a74d3a-aa35-4d56-ab33-0187dfa14308,userId=UNKNOWN,status=FINISHED,startTime=1495548096303,endTime=1495548096303,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3f392ce6[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3c68d07d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7cc3d2db]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@198af8e[jobId=4b7de9d2-c97f-470b-b68d-6beec7bef4d7,userId=user01,status=FINISHED,startTime=1495548096441,endTime=1495548096548,opChain=uk.gov.gchq.gaffer.operation.OperationChain@a144059[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@3f9bc348, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@5f735629, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@46d62671, uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@6ee8a07a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@670e0542[jobId=27027540-aad1-4a49-8dd6-b82c11630d0e,userId=user01,status=FINISHED,startTime=1495548077124,endTime=1495548077127,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6676f6a0[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@7cbd9d24]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@570ef6fe[jobId=87b78ea4-c289-4b33-b6d8-105132cb3951,userId=user01,status=FINISHED,startTime=1495548077853,endTime=1495548077854,opChain=uk.gov.gchq.gaffer.operation.OperationChain@550a1967[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@2a640157]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@15e85213[jobId=8601af75-515b-486f-8c7b-8aac7d3441d6,userId=privateUser,status=FINISHED,startTime=1495548083181,endTime=1495548083182,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7674b62c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@19e7a160]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@454d541c[jobId=51e2cc39-242e-42e2-8f33-f958d0e3f416,userId=user01,status=FINISHED,startTime=1495548083450,endTime=1495548083462,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1e44b638[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7393222f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@babafc2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7d6b455f[jobId=cc6e3a74-ae07-4385-89dd-6bd4360d6624,userId=user01,status=FINISHED,startTime=1495548097322,endTime=1495548097323,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7db3fa1e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@47cf2782]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@527e7de2[jobId=1ab92e61-afdc-4502-ad11-f17c2acfa1e5,userId=user01,status=FINISHED,startTime=1495548083098,endTime=1495548083125,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5c86dbc5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@461ad730, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4ee203eb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4531e23a[jobId=fc62d1b3-190e-49a6-8b22-d0cd741ae73f,userId=UNKNOWN,status=FINISHED,startTime=1495548092066,endTime=1495548092067,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2412c7ca[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@60c57a76, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2391ee25]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@595f81a6[jobId=2d9cf8a3-46cd-43c3-a58e-07e49350e99e,userId=user01,status=FINISHED,startTime=1495548096989,endTime=1495548096991,opChain=uk.gov.gchq.gaffer.operation.OperationChain@439c9ad[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@31204efd, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@daba3c, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@4887af38, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@2397324]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@72e7d855[jobId=c2d91aa7-bf0e-4023-a56d-3aabdf0ca4ab,userId=user01,status=FINISHED,startTime=1495548085402,endTime=1495548085402,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4fd4cae3[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4a067c25]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@59722df2[jobId=38fd14df-a193-42c9-a4b0-d91be45e11c4,userId=UNKNOWN,status=FINISHED,startTime=1495548097497,endTime=1495548097497,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2fa78441[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3ffa3a60, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1736cdf3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2a3e8bc[jobId=8161b2e0-7454-49f1-9b57-c77413c24f00,userId=UNKNOWN,status=FINISHED,startTime=1495548096195,endTime=1495548096196,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51fd19de[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4cfd3ea0, uk.gov.gchq.gaffer.operation.impl.add.AddElements@71744adb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@254874d0[jobId=55ae6342-3569-45e4-bc41-32a4ec2bfbd1,userId=user01,status=FINISHED,startTime=1495548077134,endTime=1495548077135,opChain=uk.gov.gchq.gaffer.operation.OperationChain@9573584[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@3370f42]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a0a29d1[jobId=bcdb1b28-7ced-448a-9c42-e320261d3aeb,userId=user01,status=FINISHED,startTime=1495548085624,endTime=1495548085625,opChain=uk.gov.gchq.gaffer.operation.OperationChain@349d0836[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6a714237]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@576eb650[jobId=a7f52330-6b26-458f-aac3-fdc51df1392a,userId=user01,status=FINISHED,startTime=1495548097315,endTime=1495548097315,opChain=uk.gov.gchq.gaffer.operation.OperationChain@281fce82[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@7d678040]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2bbac41f[jobId=6b2e7015-f276-4544-ab76-f3eefae1ef77,userId=user01,status=FINISHED,startTime=1495548085526,endTime=1495548085597,opChain=uk.gov.gchq.gaffer.operation.OperationChain@355e34c7[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@54709809, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2a2da905]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6753844d[jobId=1c8b8e78-8a94-4230-8f47-2b73df06bb5b,userId=user01,status=FINISHED,startTime=1495548076960,endTime=1495548076967,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4bbf6d0e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@30b6ffe0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3fce1117[jobId=1ecc4a21-5237-4b09-85f2-e09377a1d035,userId=UNKNOWN,status=FINISHED,startTime=1495548090703,endTime=1495548090704,opChain=uk.gov.gchq.gaffer.operation.OperationChain@247c6867[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@bb6af04, uk.gov.gchq.gaffer.operation.impl.add.AddElements@313bc1e6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@32029f4c[jobId=7a5eda97-a265-4f05-b415-006eb916fed2,userId=UNKNOWN,status=FINISHED,startTime=1495548091953,endTime=1495548091954,opChain=uk.gov.gchq.gaffer.operation.OperationChain@45a63a4f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@664c3540, uk.gov.gchq.gaffer.operation.impl.add.AddElements@65e0cbf8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1db9283[jobId=2854e9b8-71bc-400f-813c-f1609dbc2d92,userId=user01,status=FINISHED,startTime=1495548077747,endTime=1495548077756,opChain=uk.gov.gchq.gaffer.operation.OperationChain@22d7b4f8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@149dd36b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@38831718]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5a4477c8[jobId=d810bc1a-07b4-4d58-bf66-9e25b5884786,userId=user01,status=FINISHED,startTime=1495548083798,endTime=1495548083883,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51fadaff[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobResults@401f7633]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7099775b[jobId=f596b35c-73a9-48f8-a1cb-dd27ec85ecd3,userId=UNKNOWN,status=FINISHED,startTime=1495548090618,endTime=1495548090619,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b372a39[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@563ec2a0, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5a3b3ea6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f5267a1[jobId=bf085d50-6043-4d44-adb6-a417cc4f6f1f,userId=UNKNOWN,status=FINISHED,startTime=1495548091163,endTime=1495548091164,opChain=uk.gov.gchq.gaffer.operation.OperationChain@19d0dc74[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@790765dc, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3934bee1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@27a3caa3[jobId=ec7e8a12-6234-4ab5-9e0f-21fa81734100,userId=user01,status=FINISHED,startTime=1495548077617,endTime=1495548077618,opChain=uk.gov.gchq.gaffer.operation.OperationChain@48e92c5c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2e1ef60]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1d8a055c[jobId=6d9ebe49-e7ff-4e0a-b0b8-ce3db38ffec9,userId=UNKNOWN,status=FINISHED,startTime=1495548092184,endTime=1495548092185,opChain=uk.gov.gchq.gaffer.operation.OperationChain@626299bc[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1f08913d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@33f13380]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@fb2c7cc[jobId=3bea124f-7e97-404d-a591-3d13d2db95bc,userId=UNKNOWN,status=FINISHED,startTime=1495548090117,endTime=1495548090119,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5cc5c7ac[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7cd919a5, uk.gov.gchq.gaffer.operation.impl.add.AddElements@25a7ed59]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c2943f6[jobId=6023cfbb-bb5a-47b7-9c27-e99282f98cfc,userId=user01,status=FINISHED,startTime=1495548085236,endTime=1495548085237,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4218500f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4bff64c2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4e536165[jobId=66039082-6f8d-4819-8c10-a6e83668b862,userId=UNKNOWN,status=FINISHED,startTime=1495548090988,endTime=1495548090989,opChain=uk.gov.gchq.gaffer.operation.OperationChain@43da1ee[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@20d95a84, uk.gov.gchq.gaffer.operation.impl.add.AddElements@38e2b7f4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@56b10a11[jobId=c0388620-f38b-46ad-aeb7-7a954be95e31,userId=user01,status=FINISHED,startTime=1495548097183,endTime=1495548097184,opChain=uk.gov.gchq.gaffer.operation.OperationChain@a0ed88f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@7c05e04c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5be9380f[jobId=701ec15d-aa4e-45b1-8d21-200b90a43921,userId=UNKNOWN,status=FINISHED,startTime=1495548091254,endTime=1495548091255,opChain=uk.gov.gchq.gaffer.operation.OperationChain@272a9840[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@6a502f30, uk.gov.gchq.gaffer.operation.impl.add.AddElements@14622ee3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@20135721[jobId=1b99d6b6-f699-4284-87b4-1f72e5043f9f,userId=UNKNOWN,status=FINISHED,startTime=1495548091608,endTime=1495548091609,opChain=uk.gov.gchq.gaffer.operation.OperationChain@564116b6[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@124d5cf3, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2190c4a7]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1091edca[jobId=5ec243b5-9de8-4234-a657-d7ccf2d7cf99,userId=UNKNOWN,status=FINISHED,startTime=1495548090800,endTime=1495548090801,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5814caee[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2a5c756f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6f32f21e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1bb8d7a[jobId=5dba6eb1-6261-4f27-ba27-8c2d924a0a09,userId=user01,status=FINISHED,startTime=1495548077632,endTime=1495548077635,opChain=uk.gov.gchq.gaffer.operation.OperationChain@388526fb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@21a21c64]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@63bc9c0b[jobId=185acca4-3d2f-4595-9da4-89aa642a019f,userId=UNKNOWN,status=FINISHED,startTime=1495548090024,endTime=1495548090025,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3ba7bae2[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7f549315, uk.gov.gchq.gaffer.operation.impl.add.AddElements@584fb2ee]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@86efbfa[jobId=f549d4f3-5d76-4eef-b9e0-a78122a530f6,userId=UNKNOWN,status=FINISHED,startTime=1495548097179,endTime=1495548097180,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3597d2cd[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7920248b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@162dda14]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@78b850b2[jobId=9d97b350-e1c1-406e-aa2c-cb2da13a4098,userId=user01,status=FINISHED,startTime=1495548080480,endTime=1495548080531,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5f5ab1ad[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@4d99d7ac, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@23358a67, uk.gov.gchq.gaffer.operation.impl.output.ToSet@5ed84d6d, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@548548c2, uk.gov.gchq.gaffer.operation.impl.get.GetElements@5722c149, uk.gov.gchq.gaffer.operation.impl.output.ToCsv@58cb1f78]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1024586b[jobId=e2a77197-fdd3-4c12-98dc-44637b2a65f5,userId=UNKNOWN,status=FINISHED,startTime=1495548091432,endTime=1495548091432,opChain=uk.gov.gchq.gaffer.operation.OperationChain@27cb629b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2f2da33a, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7ed3682]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@8d2b471[jobId=5e4c1b6b-3d42-4a47-8f54-351c399ad080,userId=user01,status=FINISHED,startTime=1495548096344,endTime=1495548096346,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3a3671ca[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@f2127c2, uk.gov.gchq.gaffer.operation.impl.CountGroups@7ecd2cd4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@23ebf741[jobId=8db4c492-8758-4c11-a5f8-9fe1aa0d7dbd,userId=UNKNOWN,status=FINISHED,startTime=1495548097089,endTime=1495548097089,opChain=uk.gov.gchq.gaffer.operation.OperationChain@52108afd[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1b1e82a, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4c20e3c0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41f77bd4[jobId=61812502-9543-45c5-a3d9-b6f1643a903a,userId=user01,status=FINISHED,startTime=1495548085806,endTime=1495548085807,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2b59501e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@476e8796]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57d7a6ef[jobId=0ace0c06-5c5f-43d7-a846-ef1e282f448e,userId=user01,status=FINISHED,startTime=1495548083127,endTime=1495548083135,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51a9ad5e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5f20155b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a5a3132[jobId=2125d885-ba84-4e7c-80f1-a582ae64132b,userId=user01,status=FINISHED,startTime=1495548085597,endTime=1495548085598,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6569dded[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@466d49f0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57752190[jobId=765db108-6c82-4fa9-af16-f506751d5df8,userId=user01,status=FINISHED,startTime=1495548096606,endTime=1495548096696,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1a18187c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@12e7005, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@3780d7a, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@360c2e78, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@6c0d1b3d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@248625f8[jobId=c4610e5f-c4c2-4a77-8e17-cb10e1a8bbb3,userId=UNKNOWN,status=FINISHED,startTime=1495548092511,endTime=1495548092511,opChain=uk.gov.gchq.gaffer.operation.OperationChain@103a8966[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2ba82374, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1c0101c1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30dddd0b[jobId=509ebfdc-4668-4802-b621-38662f36b0ee,userId=user01,status=FINISHED,startTime=1495548085838,endTime=1495548085838,opChain=uk.gov.gchq.gaffer.operation.OperationChain@52d6cd34[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@715d6168]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@d9cb77c[jobId=b6ac1e93-eb9f-44d3-b958-54e196fbdcac,userId=user01,status=FINISHED,startTime=1495548097094,endTime=1495548097094,opChain=uk.gov.gchq.gaffer.operation.OperationChain@763a469a[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@25107664]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@75859c63[jobId=897fc0b1-bff2-41cd-b18f-d7d160e3bf4f,userId=UNKNOWN,status=FINISHED,startTime=1495548096986,endTime=1495548096986,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3f1c6299[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@939525a, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2bf3cbfc]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4a8e291f[jobId=80a0a543-683b-4732-8ad4-bd424379d640,userId=user01,status=FINISHED,startTime=1495548085149,endTime=1495548085159,opChain=uk.gov.gchq.gaffer.operation.OperationChain@75cd8043[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@33b1c5c5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@20041e7f[jobId=aaf38e84-c718-498a-8e4a-45721c739279,userId=user01,status=FINISHED,startTime=1495548077611,endTime=1495548077616,opChain=uk.gov.gchq.gaffer.operation.OperationChain@42039326[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@33308786, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4f9a2c08]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1f4bee59[jobId=672bbb95-12e3-4c12-a091-979c95c8dd84,userId=UNKNOWN,status=FINISHED,startTime=1495548091522,endTime=1495548091523,opChain=uk.gov.gchq.gaffer.operation.OperationChain@702c48f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@292e750c, uk.gov.gchq.gaffer.operation.impl.add.AddElements@750b4448]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b8c68ec[jobId=895b00b5-f099-489d-be15-4b5f55ef8e7e,userId=user01,status=FINISHED,startTime=1495548097409,endTime=1495548097409,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1b92c9c1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@517747c5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2567d713[jobId=ba96095d-83c8-409e-bf67-425d16bf6c7a,userId=user01,status=FINISHED,startTime=1495548077846,endTime=1495548077846,opChain=uk.gov.gchq.gaffer.operation.OperationChain@758705fa[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@ebaa6cb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1adda088[jobId=ca238842-bf89-4ab3-bf8f-15fe0a715f96,userId=user01,status=FINISHED,startTime=1495548096796,endTime=1495548096892,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3d012873[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@79319f8c, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@3644dd02, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@1930ae17, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2dc65ff2, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@58fe7839, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@48c212e9, uk.gov.gchq.gaffer.operation.impl.export.GetExports@541e5df0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3d6584ab[jobId=6d5ecf7b-cddb-4b43-9e4d-f893b72a4a7a,userId=user01,status=FINISHED,startTime=1495548096997,endTime=1495548097001,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1f7dfcae[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@5bbe15fe, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@6d8698e2, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@229b1faf, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@52f31fde, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@7949e19b, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@205137d8, uk.gov.gchq.gaffer.operation.impl.export.GetExports@5a4d221a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e9ad471[jobId=5943359e-775f-45a4-b861-df56459f529b,userId=user01,status=FINISHED,startTime=1495548077756,endTime=1495548077757,opChain=uk.gov.gchq.gaffer.operation.OperationChain@142269f2[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@331acdad]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f2f6d09[jobId=dde6262e-9e67-46e1-b02c-7df2108443b7,userId=UNKNOWN,status=FINISHED,startTime=1495548090299,endTime=1495548090300,opChain=uk.gov.gchq.gaffer.operation.OperationChain@669427d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2ac5f82e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2fde59bd]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e6dd63b[jobId=c58ba1b3-5f0b-43c3-a90e-edecb856b83d,userId=user01,status=FINISHED,startTime=1495548083672,endTime=1495548083672,opChain=uk.gov.gchq.gaffer.operation.OperationChain@481ba2cf[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@46b61c56]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6be0612[jobId=8490ff0f-42bb-492a-ba92-a01156b87f04,userId=user01,status=FINISHED,startTime=1495548077985,endTime=1495548078010,opChain=uk.gov.gchq.gaffer.operation.OperationChain@fc258b1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6ff65192, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@2dd80673, uk.gov.gchq.gaffer.operation.impl.output.ToVertices@4af0df05, uk.gov.gchq.gaffer.operation.impl.output.ToEntitySeeds@57ea113a, uk.gov.gchq.gaffer.operation.impl.get.GetElements@acdb094, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@674bd420, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@2b0f373b, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@2ceb80a1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1dfa8699[jobId=cdd9a8e1-926e-4421-98be-87d569abbf75,userId=user01,status=FINISHED,startTime=1495548077471,endTime=1495548077474,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ab7395e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@50d13246, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2bd08376]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4ac88fd8[jobId=c71c9ca3-d358-48b3-92c9-545b09075f88,userId=UNKNOWN,status=FINISHED,startTime=1495548091834,endTime=1495548091835,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6759b9e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@59b34e8c, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3e0ee1a0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@558be00b[jobId=dabd4cc3-101c-4c41-a314-e66dd3b43adb,userId=user01,status=FINISHED,startTime=1495548077256,endTime=1495548077259,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7922d892[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@457c9034]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25a7388f[jobId=d3896fa3-cdf9-4bee-bca9-73d8d60bce8e,userId=user01,status=FINISHED,startTime=1495548085637,endTime=1495548085642,opChain=uk.gov.gchq.gaffer.operation.OperationChain@72ba28ee[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2e3a5237]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@535f34bf[jobId=58319371-c688-4346-a9d0-db022b011937,userId=user01,status=FINISHED,startTime=1495548077859,endTime=1495548077862,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ff684e1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@23aa363a, uk.gov.gchq.gaffer.operation.impl.get.GetElements@5ef6ae06, uk.gov.gchq.gaffer.operation.impl.get.GetElements@55dfebeb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5a8afc72[jobId=3dcee485-72de-448a-b762-d2d9f26ef1b1,userId=UNKNOWN,status=FINISHED,startTime=1495548089875,endTime=1495548089901,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b436d8e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1f9f8683, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3de41291]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1a58ae03[jobId=14229222-49d9-4a1f-b939-0a29fcd93805,userId=user01,status=FINISHED,startTime=1495548085389,endTime=1495548085389,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7bb3a9fe[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7cbee484]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@10d99efb[jobId=17381188-8c3b-4ac4-b668-581de2253eeb,userId=user01,status=FINISHED,startTime=1495548076942,endTime=1495548076958,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1a5b6f42[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@5038d0b5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@c26bf2f[jobId=0b22574d-088b-45b8-b16e-89bc6b4e8c06,userId=user01,status=FINISHED,startTime=1495548085776,endTime=1495548085806,opChain=uk.gov.gchq.gaffer.operation.OperationChain@264c5d07[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@847f3e7, uk.gov.gchq.gaffer.operation.impl.add.AddElements@69cac930]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6e4ec39e[jobId=df231025-431f-4ccb-b497-3110a8543d0c,userId=UNKNOWN,status=FINISHED,startTime=1495548091077,endTime=1495548091078,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1d760c33[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5f9dac0e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7d213ae5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b5323f1[jobId=f84f40e1-a134-4e49-b79d-bfcab446f982,userId=UNKNOWN,status=FINISHED,startTime=1495548090386,endTime=1495548090388,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6982cb46[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@69bc985d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@283a7d7b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@26f698d8[jobId=62575db1-047e-4f98-b621-91857d3e547d,userId=user01,status=FINISHED,startTime=1495548083464,endTime=1495548083464,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3697186[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@1583741e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@73264f1[jobId=54bd08d0-59cf-4df5-b28c-6f9aafe93565,userId=user01,status=FINISHED,startTime=1495548097185,endTime=1495548097185,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6fdde773[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@47fdc1f1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@790112b3[jobId=c964745d-7c62-4572-a3ad-456ef3a07ca1,userId=publicUser,status=FINISHED,startTime=1495548083169,endTime=1495548083170,opChain=uk.gov.gchq.gaffer.operation.OperationChain@490caf5f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6337c201]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25f3752e[jobId=4c5d22bc-e7bf-4836-8584-fadcd582af52,userId=user01,status=FINISHED,startTime=1495548083566,endTime=1495548083566,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b367418[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@36060e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5da06817[jobId=ee0cd0f9-7eb2-49e1-a20f-fed446f821c9,userId=UNKNOWN,status=FINISHED,startTime=1495548097308,endTime=1495548097309,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1ad9cae7[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@29bccc09, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6de6bd47]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1c957978[jobId=49e0c714-56a6-43a6-913e-b9cf6f28c48a,userId=user01,status=FINISHED,startTime=1495548085372,endTime=1495548085389,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3f6db3fb[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@52de51b6, uk.gov.gchq.gaffer.operation.impl.add.AddElements@18c5069b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@eb7126a[jobId=d4763b64-03ed-499b-9470-aeeeeddc57dc,userId=user01,status=FINISHED,startTime=1495548077475,endTime=1495548077477,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7a1234bf[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@2f62ea70, uk.gov.gchq.gaffer.operation.impl.get.GetElements@24ba9639, uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@38aa816f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f520d85[jobId=ab8a54b2-9bfc-4fe1-8b85-a05546ac4091,userId=user01,status=FINISHED,startTime=1495548085048,endTime=1495548085149,opChain=uk.gov.gchq.gaffer.operation.OperationChain@10289886[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5c86dbc5, uk.gov.gchq.gaffer.operation.impl.add.AddElements@461ad730]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41365d44[jobId=4ddab0e1-c455-4881-bb4c-30115718c82c,userId=user01,status=FINISHED,startTime=1495548083778,endTime=1495548083779,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2e48362c[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@1efe439d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@76dfb2a3[jobId=51b34f3f-0919-434b-ab92-79b0d4829a90,userId=user01,status=FINISHED,startTime=1495548077259,endTime=1495548077259,opChain=uk.gov.gchq.gaffer.operation.OperationChain@345f69f3[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@50de186c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@404dca50[jobId=a6d3cc83-f98c-4eac-8173-580357ee28c8,userId=user01,status=FINISHED,startTime=1495548077625,endTime=1495548077626,opChain=uk.gov.gchq.gaffer.operation.OperationChain@53de625d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@535779e4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f9cd9f9[jobId=cece6b3c-6c39-4584-ae5b-11375a7420b3,userId=user01,status=FINISHED,startTime=1495548083780,endTime=1495548083796,opChain=uk.gov.gchq.gaffer.operation.OperationChain@12d2ce03[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@7e5c856f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5cb36d33[jobId=6b28aae7-a630-4a0f-a623-395f597437c0,userId=user01,status=FINISHED,startTime=1495548077127,endTime=1495548077128,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1672fe87[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5026735c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2c10eab9[jobId=fb43c7b9-4056-4822-b443-57d060f39ec8,userId=UNKNOWN,status=FINISHED,startTime=1495548096437,endTime=1495548096438,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6aa478e4[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@37797c18, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3782d71d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@465c9243[jobId=692fc39a-09a4-416b-8d80-c8120bbdb8c3,userId=user01,status=FINISHED,startTime=1495548097091,endTime=1495548097092,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7a543fff[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@679edcb9]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57f286ac[jobId=4dff82c0-bdae-4470-a9b0-aff49343028a,userId=user01,status=FINISHED,startTime=1495548078113,endTime=1495548080457,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7c1e2a2d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@333dd51e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@52d645b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79c3d948[jobId=0c4663c3-19d0-4450-a404-4847a4bb0b93,userId=user01,status=FINISHED,startTime=1495548077840,endTime=1495548077840,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6b8d96d9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@69653e16]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30d99498[jobId=3057e1d1-ef7b-4080-8d27-7ec35d113811,userId=user01,status=FINISHED,startTime=1495548077361,endTime=1495548077363,opChain=uk.gov.gchq.gaffer.operation.OperationChain@74589991[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@146dfe6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@77c4bd45[jobId=c2b0ca41-5fc6-4e28-83a0-b573d4dd5221,userId=UNKNOWN,status=FINISHED,startTime=1495548090894,endTime=1495548090895,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3575b06b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@19372b0b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2b6a79f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4eceb68e[jobId=a12afa2b-fb3a-48a0-a2d0-b720db6daf0c,userId=user01,status=FINISHED,startTime=1495548096698,endTime=1495548096786,opChain=uk.gov.gchq.gaffer.operation.OperationChain@22069e84[operations=[uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@5413f7f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34c082f7[jobId=44ca34c5-730b-4df0-a189-a9fd83a862d2,userId=user01,status=FINISHED,startTime=1495548085830,endTime=1495548085831,opChain=uk.gov.gchq.gaffer.operation.OperationChain@153cd6bb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@61d84e08]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3f54455f[jobId=71b7e3cf-e86d-4959-9e38-5e8f921bd395,userId=UNKNOWN,status=FINISHED,startTime=1495548097407,endTime=1495548097408,opChain=uk.gov.gchq.gaffer.operation.OperationChain@23902d4[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7d81b357, uk.gov.gchq.gaffer.operation.impl.add.AddElements@60e6a4cb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@53ae14be[jobId=a7fc40e2-3e5f-4a31-b8f7-c899a3b8aab9,userId=user01,status=FINISHED,startTime=1495548077369,endTime=1495548077372,opChain=uk.gov.gchq.gaffer.operation.OperationChain@632ceb35[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1c93f6e1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@76a016a7[jobId=d451b5f3-31fb-4f25-a510-e18c945afaca,userId=user01,status=FINISHED,startTime=1495548096311,endTime=1495548096342,opChain=uk.gov.gchq.gaffer.operation.OperationChain@61956436[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2623dc86, uk.gov.gchq.gaffer.operation.impl.CountGroups@686d854b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f2f3707[jobId=cd683a8e-6c86-4bbb-89db-5dae5374b485,userId=UNKNOWN,status=FINISHED,startTime=1495548092295,endTime=1495548092296,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3ae931b6[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1b6ebd7b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6612dbf4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3f252e98[jobId=9126bd16-46ba-41dd-a275-4e7a86ad5719,userId=user01,status=FINISHED,startTime=1495548096994,endTime=1495548096996,opChain=uk.gov.gchq.gaffer.operation.OperationChain@30c2ef0f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@1c3a448f, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@6536de10, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@7f71ee69, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@586ccc1f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7dd39932[jobId=f2e7a38e-9e5c-496a-a899-d049ae70fe6c,userId=UNKNOWN,status=FINISHED,startTime=1495548090481,endTime=1495548090483,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1cd3b4c8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@36572fad, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6d11f8c8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4d347b45[jobId=145ab0e8-87a5-4b2a-b8f6-a879969b5798,userId=UNKNOWN,status=FINISHED,startTime=1495548092408,endTime=1495548092408,opChain=uk.gov.gchq.gaffer.operation.OperationChain@68118674[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1a5d2c2f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@dd2fec4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6e1c9db9[jobId=bd19a55d-f887-44e5-ac21-169370df694f,userId=user01,status=FINISHED,startTime=1495548097312,endTime=1495548097313,opChain=uk.gov.gchq.gaffer.operation.OperationChain@632c5ab1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@702879c7]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@385d0872[jobId=1f1f9212-ba00-4237-b2c6-16c16ecd52bf,userId=user01,status=FINISHED,startTime=1495548077263,endTime=1495548077265,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bc407fd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@291f18]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@59a60c42[jobId=615e69d1-d925-4b3c-aa17-c3b7161af0b5,userId=UNKNOWN,status=FINISHED,startTime=1495548091723,endTime=1495548091724,opChain=uk.gov.gchq.gaffer.operation.OperationChain@25a5a278[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3de1de32, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5caebb63]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@37a6ba60[jobId=87ca45a4-01d5-48fc-ad15-2f6f20bea892,userId=user01,status=FINISHED,startTime=1495548096215,endTime=1495548096215,opChain=uk.gov.gchq.gaffer.operation.OperationChain@38b0e562[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@18484c41]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3ddd0878[jobId=6e9b11fd-700e-45b3-abd7-ea2c84553cb9,userId=user01,status=FINISHED,startTime=1495548097413,endTime=1495548097414,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1b52c8ec[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@561f9847]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6d938929[jobId=662e0c0c-d78b-47ff-bcba-fca121bedb95,userId=user01,status=FINISHED,startTime=1495548083462,endTime=1495548083567,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bc407fd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@291f18, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@17d88132]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@43e5cc5[jobId=18eda8e8-aecf-4e7c-b8ff-e31cc1860ced,userId=user01,status=FINISHED,startTime=1495548077977,endTime=1495548077984,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3700ec9c[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2002348, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5911e990]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6c99398[jobId=12091f8f-f4c8-44b8-9164-0037e049b992,userId=user01,status=FINISHED,startTime=1495548085227,endTime=1495548085228,opChain=uk.gov.gchq.gaffer.operation.OperationChain@302a07d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5cdd09b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5382d5f1[jobId=cc486191-e5e5-4e99-b33c-0e066a22bffe,userId=UNKNOWN,status=FINISHED,startTime=1495548090210,endTime=1495548090211,opChain=uk.gov.gchq.gaffer.operation.OperationChain@611cd34f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@329fdc4e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5408c68d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@22a9c469[jobId=3f2d609d-9165-4ad8-8578-4a933990d4e4,userId=user01,status=RUNNING,startTime=1495548097498,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7bd83340[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@5aa0209d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@54877c8d[jobId=c9ffd033-990c-44ab-91e1-825503b406e3,userId=UNKNOWN,status=FINISHED,startTime=1495548091348,endTime=1495548091349,opChain=uk.gov.gchq.gaffer.operation.OperationChain@69d7e75d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@b600e79, uk.gov.gchq.gaffer.operation.impl.add.AddElements@36acfcff]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e1870d6[jobId=19c9d6b6-e38e-4ed5-ba3b-f1a779f32b53,userId=user01,status=FINISHED,startTime=1495548077363,endTime=1495548077365,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4716be8b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1fc32e4f]],description=<null>]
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
uk.gov.gchq.gaffer.data.element.Entity@470341c9[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@170ae10e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6c7a6146[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@536175b5[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@e317b19[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ef3e940[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@713cd189[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29a8cec6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2cc49159[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d2cd468[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6a0be2dd[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5bacfa4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@d7cd813[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1668d240[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@2340c75a[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7054eb79[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@385a39de[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64477929[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2e187758[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29633dda[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@409e65e1[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1fcfd2ea[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7280d4fc[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@423dba9b[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@64d5bbc7[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4b933ca4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@41d48668[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64271a1f[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2de58edf[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7fc1e1db[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1a43cf8d[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4668d938[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@47fa245c[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3745ca41[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@2591f03e[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3c1f210f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7d043053[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31c1a4bc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1b7bb2ba[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5e29ef83[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@75fdd5c5[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@10e38253[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@770fca88[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@24f82cd7[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@1634d6a8[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@11f81a36[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@46d90fd4[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5a063d5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3511745f[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6469f161[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@6ac0f597[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6c788dd1[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5275bf8d[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79bcbe5b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@14bd80b6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c0381f5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@43f5d82f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5fa7f86c[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@27677b1e[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@74b5a2e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6a92ce48[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a962fee[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@16350a29[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4bf2a8eb[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@376edf53[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@cbc7f0f[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@3277bfaf[jobId=f3c2bd84-5cf0-4cd6-a746-caad84890255,userId=user01,status=RUNNING,startTime=1495548097802,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@32e648f3[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6c0d1bb4, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@2d58d521, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@42739382, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@4252eaef]],description=<null>]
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
    "jobId" : "f3c2bd84-5cf0-4cd6-a746-caad84890255",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@41035db0[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7b3c7ff2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@6d852fd0[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4caa620e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@179f58f6[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@fc46618[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@4b7b339f[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@54de92ec[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@39eb2869[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@15337dea[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7465318[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@27aff8ee[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@47673412[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4935cd39[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7c5e9994[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@246e7679[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5ad71142[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3dec4324[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@35f6ef34[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@627c9a4d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@c3da41[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5f694c1e[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@7f9ac158[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4d375f36[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@4f7f757a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@18dc124d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@3165900f[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@465ca7fa[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@723cdeee[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@a0af49e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@1772e838[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34b2fe5b[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@206d8d8d[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d1e331a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7dad27a9[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ece5e61[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@1203a1d0[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1e09c669[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@a0d2a6e[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@269c4018[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@299e783a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7974d9ee[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@1a49d2f4[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5e91cd25[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@f7a9448[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5f529867[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@7ae895f1[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@205fc4bf[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7bdcdc28[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3086f294[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@e7fae68[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@505bf924[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@4d7b429b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4a6e1bf2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@3911e039[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@368cbce6[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@21f45f36[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1bff7171[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@2dd94a1f[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7e61a8ce[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7d6f55db[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1dfbc7fe[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7a95ffec[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@9411fa8[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@e0752d6[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4d00b0df[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@1031ccbb[jobId=c630ca58-1527-4fbd-bc41-fb7e85ddd8d0,userId=user01,status=RUNNING,startTime=1495548098154,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@61f47a9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@5c074a7d, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@6702a12b, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@748801a9]],description=<null>]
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
  "jobId" : "c630ca58-1527-4fbd-bc41-fb7e85ddd8d0"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@28a90853[jobId=c630ca58-1527-4fbd-bc41-fb7e85ddd8d0,userId=user01,status=FINISHED,startTime=1495548098154,endTime=1495548098154,opChain=uk.gov.gchq.gaffer.operation.OperationChain@61f47a9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@5c074a7d, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@6702a12b, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@748801a9]],description=<null>]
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
  "jobId" : "8319bb8a-5cc4-472a-8aa9-e6c17844300c"
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@6fa5f43a[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79a00d5a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@416a8dc0[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@391b3783[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@795f10be[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ec0812[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@157d8142[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@753a1b41[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@74612fb8[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@14ad05be[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6da3f1f8[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@48e61f1e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3507e555[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@497b86be[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@3ba59258[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@43c374dd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@49640cbd[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5cbf3d59[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4b1f43c4[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13a2b3e6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@7aca44cb[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5fbafb3e[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@18921964[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5e4f4a90[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1d70ec58[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2de6e4e3[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@25379102[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18844fe[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@1b806abb[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1db44d4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@18fd7a6c[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5b917239[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@43dc1e42[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18fa1f09[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6ba72860[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3b779f97[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@187aa8b5[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@50b0eee4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@20628ba[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@58a844a[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@48f8bb4e[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1fe8bb7b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@2c9813c4[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7d617ac9[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@9f38982[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ad790b3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@64287ec0[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d21c2d7[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@6bd2a605[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@11473645[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@3b12859f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@258b4f18[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@5b173722[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@734ac71b[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@5c5b8a90[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2357fd8c[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@419b60e3[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64cc15d4[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@64430cd7[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@78e4264e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6262cdc9[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@668416e4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@1add9b57[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@43520814[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@372a9932[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@71df8a05[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@7aea04a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@54ef1a03[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@37effaa5[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3aedc1ff[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@48339a18[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6420ae1f[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@2cd24aec[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@786484b0[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@2c5322fe[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4d62213d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@73d98757[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2f44cc98[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1ab54f5c[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4682eefe[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@79de3a46[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@707709e9[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@40086714[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@11ac94f5[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@19a8808c[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5158ea11[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@52eb17e9[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@27153a7d[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@7a6472f3[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6cfa07cc[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@662401e5[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@686c098e[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@6c2ad153[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@421ff0cd[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@73d40f3b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6af01b13[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@506aef57[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6dcef40f[count=<java.lang.Integer>1]]
```
-----------------------------------------------




Max example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.compare.Max](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/compare/Max.html).

#### Max count

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
final OperationChain<Element> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new Max.Builder()
                .comparators(new ElementPropertyComparator.Builder()
                        .groups("entity", "edge")
                        .property("count")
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.compare.Max",
    "comparators" : [ {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "count",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Edge@33fb1ec3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2c80e8f1[count=<java.lang.Integer>3]]
```
-----------------------------------------------

#### Max count and transient property

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
final OperationChain<Element> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .transientProperty("score", Integer.class)
                                .transformer(new ElementTransformer.Builder()
                                        .select("VERTEX", "count")
                                        .execute(new ExampleScoreFunction())
                                        .project("score")
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .transientProperty("score", Integer.class)
                                .transformer(new ElementTransformer.Builder()
                                        .select("DESTINATION", "count")
                                        .execute(new ExampleScoreFunction())
                                        .project("score")
                                        .build())
                                .build())
                        .build())
                .build())
        .then(new Max.Builder()
                .comparators(
                        new ElementPropertyComparator.Builder()
                                .groups("entity", "edge")
                                .property("count")
                                .reverse(false)
                                .build(),
                        new ElementPropertyComparator.Builder()
                                .groups("entity", "edge")
                                .property("score")
                                .reverse(false)
                                .build()
                )
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "view" : {
      "edges" : {
        "edge" : {
          "transientProperties" : {
            "score" : "java.lang.Integer"
          },
          "transformFunctions" : [ {
            "function" : {
              "class" : "uk.gov.gchq.gaffer.doc.operation.function.ExampleScoreFunction"
            },
            "projection" : [ "score" ],
            "selection" : [ "DESTINATION", "count" ]
          } ]
        }
      },
      "entities" : {
        "entity" : {
          "transientProperties" : {
            "score" : "java.lang.Integer"
          },
          "transformFunctions" : [ {
            "function" : {
              "class" : "uk.gov.gchq.gaffer.doc.operation.function.ExampleScoreFunction"
            },
            "projection" : [ "score" ],
            "selection" : [ "VERTEX", "count" ]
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
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.compare.Max",
    "comparators" : [ {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "count",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    }, {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "score",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Edge@d0e6c29[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4c234ec5[score=<java.lang.Integer>6,count=<java.lang.Integer>3]]
```
-----------------------------------------------




Min example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.compare.Min](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/compare/Min.html).

#### Min count

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
final OperationChain<Element> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new Min.Builder()
                .comparators(new ElementPropertyComparator.Builder()
                        .groups("entity", "edge")
                        .property("count")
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.compare.Min",
    "comparators" : [ {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "count",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@2a9ade35[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@104aace6[count=<java.lang.Integer>1]]
```
-----------------------------------------------

#### Min count and transient property

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
final OperationChain<Element> opChain = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .transientProperty("score", Integer.class)
                                .transformer(new ElementTransformer.Builder()
                                        .select("VERTEX", "count")
                                        .execute(new ExampleScoreFunction())
                                        .project("score")
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .transientProperty("score", Integer.class)
                                .transformer(new ElementTransformer.Builder()
                                        .select("DESTINATION", "count")
                                        .execute(new ExampleScoreFunction())
                                        .project("score")
                                        .build())
                                .build())
                        .build())
                .build())
        .then(new Min.Builder()
                .comparators(
                        new ElementPropertyComparator.Builder()
                                .groups("entity", "edge")
                                .property("count")
                                .reverse(false)
                                .build(),
                        new ElementPropertyComparator.Builder()
                                .groups("entity", "edge")
                                .property("score")
                                .reverse(false)
                                .build()
                )
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "view" : {
      "edges" : {
        "edge" : {
          "transientProperties" : {
            "score" : "java.lang.Integer"
          },
          "transformFunctions" : [ {
            "function" : {
              "class" : "uk.gov.gchq.gaffer.doc.operation.function.ExampleScoreFunction"
            },
            "projection" : [ "score" ],
            "selection" : [ "DESTINATION", "count" ]
          } ]
        }
      },
      "entities" : {
        "entity" : {
          "transientProperties" : {
            "score" : "java.lang.Integer"
          },
          "transformFunctions" : [ {
            "function" : {
              "class" : "uk.gov.gchq.gaffer.doc.operation.function.ExampleScoreFunction"
            },
            "projection" : [ "score" ],
            "selection" : [ "VERTEX", "count" ]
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
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.compare.Min",
    "comparators" : [ {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "count",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    }, {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "score",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    } ]
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@1b4f3ab9[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1315005a[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@b6225b5[creatorId=user01,creatorId={"operations":[{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"},{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"}]},readAccessRoles=[read-user],writeAccessRoles=[write-user]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@151f60b1[vertex4]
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




Sort example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.compare.Sort](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/compare/Sort.html).

#### Sort on count

Using this simple directed graph:

```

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
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .build())
        .then(new Sort.Builder()
                .comparators(new ElementPropertyComparator.Builder()
                        .groups("entity", "edge")
                        .property("count")
                        .reverse(false)
                        .build())
                .resultLimit(10)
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
    "class" : "uk.gov.gchq.gaffer.operation.impl.compare.Sort",
    "comparators" : [ {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "count",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    } ],
    "resultLimit" : 10
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@6600642a[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@ee78f73[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6195e670[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@f65fd03[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6aa1f9f1[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@580f7fc1[count=<java.lang.Integer>3]]
```
-----------------------------------------------

#### Sort on count and transient property

Using this simple directed graph:

```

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
        .first(new GetElements.Builder()
                .input(new EntitySeed(1), new EntitySeed(2))
                .view(new View.Builder()
                        .entity("entity", new ViewElementDefinition.Builder()
                                .transientProperty("score", Integer.class)
                                .transformer(new ElementTransformer.Builder()
                                        .select("VERTEX", "count")
                                        .execute(new ExampleScoreFunction())
                                        .project("score")
                                        .build())
                                .build())
                        .edge("edge", new ViewElementDefinition.Builder()
                                .transientProperty("score", Integer.class)
                                .transformer(new ElementTransformer.Builder()
                                        .select("DESTINATION", "count")
                                        .execute(new ExampleScoreFunction())
                                        .project("score")
                                        .build())
                                .build())
                        .build())
                .build())
        .then(new Sort.Builder()
                .comparators(
                        new ElementPropertyComparator.Builder()
                                .groups("entity", "edge")
                                .property("count")
                                .reverse(false)
                                .build(),
                        new ElementPropertyComparator.Builder()
                                .groups("entity", "edge")
                                .property("score")
                                .reverse(false)
                                .build()
                )
                .resultLimit(4)
                .build())
        .build();
```

As JSON:


```json
{
  "operations" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
    "view" : {
      "edges" : {
        "edge" : {
          "transientProperties" : {
            "score" : "java.lang.Integer"
          },
          "transformFunctions" : [ {
            "function" : {
              "class" : "uk.gov.gchq.gaffer.doc.operation.function.ExampleScoreFunction"
            },
            "projection" : [ "score" ],
            "selection" : [ "DESTINATION", "count" ]
          } ]
        }
      },
      "entities" : {
        "entity" : {
          "transientProperties" : {
            "score" : "java.lang.Integer"
          },
          "transformFunctions" : [ {
            "function" : {
              "class" : "uk.gov.gchq.gaffer.doc.operation.function.ExampleScoreFunction"
            },
            "projection" : [ "score" ],
            "selection" : [ "VERTEX", "count" ]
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
    } ]
  }, {
    "class" : "uk.gov.gchq.gaffer.operation.impl.compare.Sort",
    "comparators" : [ {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "count",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    }, {
      "class" : "uk.gov.gchq.gaffer.data.element.comparison.ElementPropertyComparator",
      "property" : "score",
      "groups" : [ "entity", "edge" ],
      "reversed" : false
    } ],
    "resultLimit" : 4
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@1fc8ee67[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@372530[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4a999dd2[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c50a0ca[score=<java.lang.Integer>4,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2433d2f1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1d146de2[score=<java.lang.Integer>5,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@97d38e8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3a7938e3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@78346b3d[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1410c6e7[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@74ca06f5[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@70796af[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5c3178f1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4e84aa6e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6a5de0e5[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@51d4a1ef[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@6f5bdd4[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6dc9b0be[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@68963f2a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1c39200e[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@37893540[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@17653f4f[count=<java.lang.Integer>1]]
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
entity,2,1
edge,2,2
edge,2,1
edge,2,1
edge,1,3
entity,1,3
edge,1,3
edge,1,1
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@4b57708[vertexuk.gov.gchq.gaffer.data.element.Entity@1c71e56d[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4235e1f[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@488c2776[vertexuk.gov.gchq.gaffer.data.element.Edge@67ae0458[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@74e7cf4d[count=<java.lang.Integer>2]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6a2aa468[vertexuk.gov.gchq.gaffer.data.element.Edge@433499cc[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@542fd936[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1e78f959[vertexuk.gov.gchq.gaffer.data.element.Edge@21ce171a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46d30016[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6c9f8793[vertexuk.gov.gchq.gaffer.data.element.Edge@35f41968[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6453ae0b[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@3a5ed127[vertexuk.gov.gchq.gaffer.data.element.Entity@2aed6ae0[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f47098c[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@461dcb99[vertexuk.gov.gchq.gaffer.data.element.Edge@a06ed94[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4bfd3c5e[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@4c7157c4[vertexuk.gov.gchq.gaffer.data.element.Edge@64180cd0[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@594f378a[count=<java.lang.Integer>1]]]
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
uk.gov.gchq.gaffer.data.element.Entity@39725370[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@569ac4ea[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@231ff2aa[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6e75e28a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@4537c5e7[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@458ae43f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@19dcc486[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@58fc0485[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@231ffa80[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31a649c0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4e214386[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@76c1beeb[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2ad68149[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@293d359a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6d446e48[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1609a3ed[count=<java.lang.Integer>1]]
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
{group=entity, vertex=2, total count=1}
{group=edge, source=2, total count=2}
{group=edge, source=2, total count=1}
{group=edge, source=2, total count=1}
{group=edge, source=1, total count=3}
{group=entity, vertex=1, total count=3}
{group=edge, source=1, total count=3}
{group=edge, source=1, total count=1}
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
uk.gov.gchq.gaffer.data.element.Entity@4f032a60[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5691a370[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@44687cb2[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21f27379[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@77f41d0d[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2c25aaa0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2b2fde7a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@197409dd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4e3f638b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4fceb046[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1a477bcb[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23c4b3bf[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1652af77[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2ca4717b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@d9cce07[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@bc3cd40[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@71a86ee1[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79c329be[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@611cf5e8[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53cbdc28[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@61a67fd6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1c82485[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@77d32e1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ada94ba[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@58d002f8[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18fce96b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@76782aaf[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@28d90f9e[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@70c60fbf[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@f0e177d[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@7d9ce1ee[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@432473be[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5de22752[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13ee474e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@967574c[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@693e7c5d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@252a1e9f[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@441fe943[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@77710bbb[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d375d9c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@181c6843[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23f2dff2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5ca124e4[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@bad4951[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@70887617[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@45302abb[count=<java.lang.Integer>1]]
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
2
1
```
-----------------------------------------------




