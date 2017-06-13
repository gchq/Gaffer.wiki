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
uk.gov.gchq.gaffer.data.GroupCounts@6e674a88[entityGroups={entity=5},edgeGroups={edge=6},limitHit=false]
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
uk.gov.gchq.gaffer.data.GroupCounts@1be8135f[entityGroups={entity=2},edgeGroups={edge=3},limitHit=true]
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
uk.gov.gchq.gaffer.data.element.Entity@7eb7735b[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3a609847[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4b29f276[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@75b5f9f4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6d1ff00e[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68718366[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@6ccf665c[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@366f5868[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2462412b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@406c8c72[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5706efa5[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1be65135[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2d3b207b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@99026b2[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@698b9be2[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@40cd001f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3481c885[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3cacdd11[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@9cd15ed[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21283133[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1bd70073[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4149024d[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@4d9b40bd[jobId=d66fabaa-d8cf-4814-8ca0-948c2ed61e07,userId=user01,status=RUNNING,startTime=1497347248545,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@637c4d8d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6a2e70c5, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@1abbadc1, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@263cf50, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@3f2eab4]],description=<null>]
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
    "jobId" : "d66fabaa-d8cf-4814-8ca0-948c2ed61e07",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@3fea0eb1[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@d439ec5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@43fe4500[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@728b29b1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1dfb3ed7[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@c5f2e1b[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@3d38acd5[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@16d5cc62[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@676eb92c[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@576d0b25[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@440a4bb1[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1df04876[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@f45353d[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@30ce23d3[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@260fa1b8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3923eef7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1fe9c833[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ef8b0a6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5a1d8a0[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2353dab5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@722a36bc[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@69ccc5df[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@4a23c4b1[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@d440b23[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@8b7396e[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f46ccf2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6b1491e7[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@462482b5[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@7769af56[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7ec1cc15[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@3115f183[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53c6ec3e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@696ffa0f[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@19be3253[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@506bc0f7[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64734413[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@f125127[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2839cf3c[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@26dbceb4[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@587645a0[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@45f0ace0[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@23d6db4d[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@5b800fed[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@31b11a78[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@5e4f037c[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@39656fca[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@3a0a49b7[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@a077f83[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2c75c95c[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3efce827[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@56d349be[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6719cf80[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@65a4c516[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c40a455[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@709284da[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@59de2087[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1a11d2df[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@234abfc4[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@471a5b23[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6f68815f[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7b7b2147[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@db91573[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@186f84a4[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@33268c8f[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@1175f2b5[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@54227f65[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@364684b2[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@24cb901d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7e9d7744[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ddaacb1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4fbbc2ac[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3708e83e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@22ba9ecc[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3a1d110e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2ba20a43[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5b9b4e11[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2da1e750[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7f66068b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@442dfb36[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@45c7de64[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@67fe2aeb[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@28633ac1[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3bc80b0[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@78f34a5d[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@6e4c9eda[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5fc814e0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@3896a6a9[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5ad5b244[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@58457e39[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@520c91f6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@3c28bd8a[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6e95d160[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@44a98c0a[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4be0fe34[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@4a53b469[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4b325a33[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@43f35683[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@f2e0197[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@58090ce7[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1b33617[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@58ad2fec[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@27f0afd7[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@370ee1fa[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2f156a82[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1e76f2c3[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3cda78cd[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@7c9b5f9d[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@785e7bf6[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@51977ed4[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3ee4783b[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@18a5afcd[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@13afe6e4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@79244b9b[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@641cc124[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@51f2d1ad[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d8685b1[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@66a57909[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64329118[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@238a5b8a[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2aa8e947[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@6708b02a[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@17424782[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@66e518eb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@b6a37a1[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@29414f06[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2c3a63fb[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@62d604d7[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@38dbf013[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@1bc1b171[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@641b2c49[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@36b97ca1[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5105590d[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@47592065[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7a1d35a3[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@73c1235[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7c8aeeee[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@8f78981[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6e227742[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1fc67a21[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7e045b0d[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@224209a9[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b542863[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@b0bdcff[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5bcb46f3[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject1@485c856b[a=6,c=1]
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject2@3c52fdd7[a=5,b=6,c=1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@7548e075[vertex=3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@45ab5c39[vertex=4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@5e8c2ebf[vertex=5]
uk.gov.gchq.gaffer.operation.data.EntitySeed@42a6477[vertex=1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@70b9b1bd[vertex=3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@62445d56[vertex=4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@51fd19de[vertex=5]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@7e4c5938[vertex=3]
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
uk.gov.gchq.gaffer.data.element.Entity@30a8a85[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@944f8b3[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@224a4fb8[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29e28dd9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7eeb64c2[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@50c49acc[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@208328e3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1db2e56f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@38da4f6f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4cbca042[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@75415d06[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7fd2575c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1599cefe[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c8ed2bf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@43581145[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2eddc6c5[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@756803de[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f392ce6[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@3c68d07d[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7cc3d2db[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@4900586e[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f2803b4[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@67549058[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@62dbde04[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5f7f451a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@d28a4c7[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4ebd336a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@72aaff47[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@5758239d[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1f9ebb2d[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e5390ef[jobId=5d1e50fd-2aa3-4872-8858-c74b21111793,userId=user01,status=FINISHED,startTime=1497347227977,endTime=1497347227980,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5443d039[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@63787180]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@12155350[jobId=38018aee-d866-43ff-b443-c0ed1cf5ec72,userId=user01,status=FINISHED,startTime=1497347235932,endTime=1497347235933,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4d192aef[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1416cf9f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@725414ef[jobId=1122dd65-3831-4018-8c21-8168a3917be6,userId=user01,status=FINISHED,startTime=1497347235748,endTime=1497347235749,opChain=uk.gov.gchq.gaffer.operation.OperationChain@29314cc9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@4e38d975]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2605e4dd[jobId=82667a12-f691-4a57-9a12-49724a476cbd,userId=user01,status=FINISHED,startTime=1497347227980,endTime=1497347227981,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7d1cfb8b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@48e92c5c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2453dc1a[jobId=8711e1fa-add2-47d0-859c-fa4abbdb1ca6,userId=user01,status=FINISHED,startTime=1497347233391,endTime=1497347233408,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3ad2e17[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@8c3619e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1c649413[jobId=270722e6-e46a-408c-9c2a-b041651fa147,userId=user01,status=FINISHED,startTime=1497347228231,endTime=1497347228235,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1fdf1c5[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2d96543c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@32f07835[jobId=6789ec0a-d8d1-47f2-a71e-455bbf06a4f8,userId=UNKNOWN,status=FINISHED,startTime=1497347242160,endTime=1497347242161,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7264ae98[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2eb1085e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@116c8532]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4e45081c[jobId=765ab74d-882c-4566-be99-73900e5d3da0,userId=user01,status=FINISHED,startTime=1497347228224,endTime=1497347228225,opChain=uk.gov.gchq.gaffer.operation.OperationChain@67304a40[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@49c6c24f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@476f3e05[jobId=b71bfaca-6586-41ef-ac62-8d2dd46e5e6e,userId=user01,status=FINISHED,startTime=1497347235763,endTime=1497347235766,opChain=uk.gov.gchq.gaffer.operation.OperationChain@48ea2003[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6b1e7ad3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4afe8857[jobId=1f581ccc-e6b8-4e15-97fc-90dd79e7c746,userId=UNKNOWN,status=FINISHED,startTime=1497347241739,endTime=1497347241740,opChain=uk.gov.gchq.gaffer.operation.OperationChain@28fb4ee9[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3b3a4f9c, uk.gov.gchq.gaffer.operation.impl.add.AddElements@af644de]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7de699fe[jobId=816d575e-42c5-4d08-b197-c34c65306e3d,userId=user01,status=FINISHED,startTime=1497347233181,endTime=1497347233285,opChain=uk.gov.gchq.gaffer.operation.OperationChain@528c868[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@466276d8, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@5ce8d869]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4500d27b[jobId=ad88a200-51f8-459d-b7d2-6f04ec36b4db,userId=UNKNOWN,status=FINISHED,startTime=1497347241026,endTime=1497347241027,opChain=uk.gov.gchq.gaffer.operation.OperationChain@128746ba[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5808ae18, uk.gov.gchq.gaffer.operation.impl.add.AddElements@48b9b060]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@451a4e5d[jobId=03c8261f-4fa6-4921-a0ff-69adc0858e50,userId=user01,status=FINISHED,startTime=1497347235942,endTime=1497347235942,opChain=uk.gov.gchq.gaffer.operation.OperationChain@fb6097b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@2dfe5525]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@68c59d4e[jobId=ebc32805-398a-4328-82b6-8c407da92b64,userId=user01,status=FINISHED,startTime=1497347248820,endTime=1497347248922,opChain=uk.gov.gchq.gaffer.operation.OperationChain@42c225e8[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7752f6f0, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@4d25f7a6, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@61892da8, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@3237a914, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@52323cd4, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@304879f3, uk.gov.gchq.gaffer.operation.impl.export.GetExports@1884f63f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1494fd3d[jobId=eec1c166-690a-448c-be11-bba7fc401eec,userId=UNKNOWN,status=FINISHED,startTime=1497347242037,endTime=1497347242038,opChain=uk.gov.gchq.gaffer.operation.OperationChain@15b638bb[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7798de33, uk.gov.gchq.gaffer.operation.impl.add.AddElements@478fcc24]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4f35738c[jobId=215e6730-8899-441f-aa22-a569090837d6,userId=UNKNOWN,status=FINISHED,startTime=1497347243566,endTime=1497347243567,opChain=uk.gov.gchq.gaffer.operation.OperationChain@355217f3[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1ca69382, uk.gov.gchq.gaffer.operation.impl.add.AddElements@201867c8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@23f9bb0a[jobId=af2edee7-cc6b-40b4-b319-7444b5e817e1,userId=user01,status=FINISHED,startTime=1497347235539,endTime=1497347235540,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1cf2fed4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@3af4e0bf]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1dd83666[jobId=6efdc532-5d02-41dc-87ea-d32495581bfa,userId=user01,status=FINISHED,startTime=1497347228217,endTime=1497347228217,opChain=uk.gov.gchq.gaffer.operation.OperationChain@25bfcafd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@4b6690c0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5438654a[jobId=6e01378e-f226-4e03-935b-58975e813758,userId=user01,status=FINISHED,startTime=1497347228340,endTime=1497347228349,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b619d14[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@66746f57, uk.gov.gchq.gaffer.operation.impl.add.AddElements@447a020]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4361a623[jobId=8fc7e21d-ebc3-473c-ad7e-08a7d4243c48,userId=UNKNOWN,status=FINISHED,startTime=1497347248231,endTime=1497347248231,opChain=uk.gov.gchq.gaffer.operation.OperationChain@21d79881[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@48ef6e5d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1560ee53]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@778ceab7[jobId=bd92f964-fe6b-4b09-9fab-3758d9ef7308,userId=user01,status=FINISHED,startTime=1497347249047,endTime=1497347249049,opChain=uk.gov.gchq.gaffer.operation.OperationChain@42bb78d7[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@350ba556, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@4f78a760, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@2968e451, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@308c5c6b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1a397fc3[jobId=5baaa7de-32fa-43c7-9d5c-6b8308457ce8,userId=UNKNOWN,status=FINISHED,startTime=1497347249692,endTime=1497347249693,opChain=uk.gov.gchq.gaffer.operation.OperationChain@258046b8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@26230ef5, uk.gov.gchq.gaffer.operation.impl.add.AddElements@65527791]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6083a100[jobId=d1c949e1-2121-4d33-8f3b-01fdfcdd48c0,userId=user01,status=FINISHED,startTime=1497347249501,endTime=1497347249503,opChain=uk.gov.gchq.gaffer.operation.OperationChain@134ce442[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@18c61058]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4347a136[jobId=5b9abc26-c56c-4516-9324-7cb6172bf6e9,userId=user01,status=FINISHED,startTime=1497347235526,endTime=1497347235527,opChain=uk.gov.gchq.gaffer.operation.OperationChain@73511076[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7927bd9f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2d8863bf[jobId=165e92c2-e385-46e9-b431-82b45ce0c497,userId=user01,status=FINISHED,startTime=1497347249156,endTime=1497347249156,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4a095acc[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2dcfbbe6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5d9c43d5[jobId=d66fabaa-d8cf-4814-8ca0-948c2ed61e07,userId=user01,status=FINISHED,startTime=1497347248545,endTime=1497347248640,opChain=uk.gov.gchq.gaffer.operation.OperationChain@637c4d8d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6a2e70c5, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@1abbadc1, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@263cf50, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@3f2eab4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@71bf1b6e[jobId=2d84de30-1f19-463a-b8e9-be82de9969e2,userId=user01,status=FINISHED,startTime=1497347227872,endTime=1497347227875,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ab7395e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@50d13246]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@663a2226[jobId=1dab8c00-841d-4031-9c9f-f8d692870c9c,userId=user01,status=FINISHED,startTime=1497347228349,endTime=1497347228350,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5a9d6f02[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@362045c0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1bc18f75[jobId=c72e4b2e-6dc5-4d7e-bc12-f2d189808029,userId=user01,status=FINISHED,startTime=1497347249051,endTime=1497347249055,opChain=uk.gov.gchq.gaffer.operation.OperationChain@525a435b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@120496a1, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@192c81fa, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@9a1f0e0, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@9e12a14, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@3fe60417, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@42386140, uk.gov.gchq.gaffer.operation.impl.export.GetExports@4418bf17]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@180a71c6[jobId=154698f4-0c93-461c-a364-f91e4ec5ba8d,userId=user01,status=FINISHED,startTime=1497347235506,endTime=1497347235525,opChain=uk.gov.gchq.gaffer.operation.OperationChain@75390459[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7756c3cd, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2313052e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@76717ce3[jobId=ec335a3b-6941-4dbc-888d-53391a2b3e7c,userId=user01,status=FINISHED,startTime=1497347248136,endTime=1497347248136,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4472b572[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@7e89f0be]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f1c6d28[jobId=75c276d1-0cde-457d-9fa4-c7a36054d288,userId=user01,status=FINISHED,startTime=1497347227868,endTime=1497347227868,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2c4d1ac[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@7f0d96f2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@22ddf116[jobId=369fa3ee-48f5-4b58-85eb-ec8b9ef9aa2f,userId=user01,status=FINISHED,startTime=1497347248421,endTime=1497347248529,opChain=uk.gov.gchq.gaffer.operation.OperationChain@469a8efa[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@34a6745, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@5e05aab, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@1239f2e0, uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@c64303]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@48804bff[jobId=93224065-0e0b-4c57-96ec-445e3184d35d,userId=publicUser,status=FINISHED,startTime=1497347232862,endTime=1497347232864,opChain=uk.gov.gchq.gaffer.operation.OperationChain@17d88132[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5ddcc487]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1a4e7a81[jobId=22aa9ed0-6e0c-410c-80cc-543be9333269,userId=UNKNOWN,status=FINISHED,startTime=1497347241130,endTime=1497347241132,opChain=uk.gov.gchq.gaffer.operation.OperationChain@34984413[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@36ab683, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1f57dbd0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@23dbca0e[jobId=b0afb532-8b24-4916-b519-89a5664d8226,userId=UNKNOWN,status=FINISHED,startTime=1497347242677,endTime=1497347242679,opChain=uk.gov.gchq.gaffer.operation.OperationChain@71e170d5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@77fa31b7, uk.gov.gchq.gaffer.operation.impl.add.AddElements@64664211]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7d733660[jobId=b15fb254-04cb-4bca-9779-83e77f9d5b0a,userId=user01,status=FINISHED,startTime=1497347248641,endTime=1497347248811,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2fc888fc[operations=[uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@6dbbf26b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@565d22a7[jobId=cfac5e58-2f8e-4092-b3f1-b34af6016ecb,userId=UNKNOWN,status=FINISHED,startTime=1497347242807,endTime=1497347242808,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7fa3a543[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@789aa7db, uk.gov.gchq.gaffer.operation.impl.add.AddElements@44d58089]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7c957f1[jobId=e60e83da-8eb2-4dad-b1ec-c38926ea9933,userId=UNKNOWN,status=FINISHED,startTime=1497347249373,endTime=1497347249375,opChain=uk.gov.gchq.gaffer.operation.OperationChain@120cd6d7[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@671bd847, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5031a736]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34f8768[jobId=ad04835d-69c3-4ef9-ad70-39d70cbbe25c,userId=user01,status=RUNNING,startTime=1497347233287,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bffbc6d[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@1b84f475]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7ea47586[jobId=9f222378-5a60-4105-86f3-37c0d8b1c8ee,userId=user01,status=RUNNING,startTime=1497347233182,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@38aa816f[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@53f6fd09]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30ab776f[jobId=81a9a894-eca6-47fb-9b6a-569d70e32585,userId=UNKNOWN,status=FINISHED,startTime=1497347243064,endTime=1497347243065,opChain=uk.gov.gchq.gaffer.operation.OperationChain@74320dce[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1cb4ae8, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5e3aa20f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@aaef49a[jobId=edf4f05c-af1e-41db-a139-5b396c97c282,userId=UNKNOWN,status=FINISHED,startTime=1497347248417,endTime=1497347248419,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1bacc256[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2eeca6ce, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3aab3ac1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@75aa3d77[jobId=a4828b54-cda9-4ad1-b9a4-050c5c38a1b8,userId=UNKNOWN,status=FINISHED,startTime=1497347249150,endTime=1497347249151,opChain=uk.gov.gchq.gaffer.operation.OperationChain@bcfa013[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@24eb1c0b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5a62f089]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@62cd2257[jobId=85b4631d-7045-4188-9fc1-b1c3a35aac5f,userId=user01,status=FINISHED,startTime=1497347228093,endTime=1497347228096,opChain=uk.gov.gchq.gaffer.operation.OperationChain@f316aeb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@6aa3a905, uk.gov.gchq.gaffer.operation.impl.get.GetElements@a22cb6a, uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@5dd1c9f2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@28584242[jobId=aa6e00b9-6963-4cbf-8470-be4f1d4c6b18,userId=user01,status=FINISHED,startTime=1497347228659,endTime=1497347230561,opChain=uk.gov.gchq.gaffer.operation.OperationChain@25bc0606[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5d1659ea, uk.gov.gchq.gaffer.operation.impl.add.AddElements@793138bd]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5753f4e6[jobId=b40f13f5-4953-4611-b74d-49e06afc0d6e,userId=user01,status=FINISHED,startTime=1497347233170,endTime=1497347233181,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2c4d1ac[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7f0d96f2, uk.gov.gchq.gaffer.operation.impl.add.AddElements@545b995e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a06b3cf[jobId=9a47c8b7-d3e9-4aa1-9718-5895f983286e,userId=user01,status=FINISHED,startTime=1497347227495,endTime=1497347227502,opChain=uk.gov.gchq.gaffer.operation.OperationChain@27508c5d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4f704591]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3ad9ce68[jobId=22b6ba31-3ae4-4910-8bd4-4da7d41edc9c,userId=UNKNOWN,status=FINISHED,startTime=1497347242417,endTime=1497347242418,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7fd2c566[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@79db3f2d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@12dda1b8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1d2f742[jobId=d033c235-9f96-442b-b95a-4886efda304a,userId=user01,status=FINISHED,startTime=1497347235880,endTime=1497347235908,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51751e5f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2b0b4d53, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7068f7ca]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3243a1d[jobId=ac9cca4d-f1f4-4249-98be-10b8e8eabbc3,userId=user01,status=FINISHED,startTime=1497347248240,endTime=1497347248320,opChain=uk.gov.gchq.gaffer.operation.OperationChain@37fc24f4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@62bcdbcf, uk.gov.gchq.gaffer.operation.impl.CountGroups@39c4fb2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6b72ef68[jobId=ac2e3ea5-26a3-4348-87ef-69433bababa8,userId=user01,status=FINISHED,startTime=1497347227985,endTime=1497347227988,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1f3f02ee[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1fde5d22]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@416e0dc9[jobId=00b149a3-4e89-4c5f-ab03-b5d68ac76111,userId=UNKNOWN,status=FINISHED,startTime=1497347240862,endTime=1497347240893,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1f172f16[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@11e02b0, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7a8aa326]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c33f5f7[jobId=d601a023-0b05-4caf-8266-305d79e88ab6,userId=UNKNOWN,status=FINISHED,startTime=1497347248114,endTime=1497347248114,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4516fcdf[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@11d876b1, uk.gov.gchq.gaffer.operation.impl.add.AddElements@307e9a4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@baec779[jobId=3c03b335-1921-4349-9bd2-6fcfe49b9f9a,userId=user01,status=FINISHED,startTime=1497347249261,endTime=1497347249261,opChain=uk.gov.gchq.gaffer.operation.OperationChain@64bbbbac[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@23c97e86]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@211fe840[jobId=d672cfb3-1fb5-4274-8cd9-736c504cb848,userId=user01,status=RUNNING,startTime=1497347249694,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@662be14c[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@1033ece7]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@234ec224[jobId=760a5d7d-e4c1-44d4-841c-25edb189e517,userId=user01,status=FINISHED,startTime=1497347228515,endTime=1497347228520,opChain=uk.gov.gchq.gaffer.operation.OperationChain@35e5d0e5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@73173f63, uk.gov.gchq.gaffer.operation.impl.add.AddElements@55562aa9]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1cc422d7[jobId=d162b6bb-6187-4064-84e4-a8e11522c3cb,userId=UNKNOWN,status=FINISHED,startTime=1497347241231,endTime=1497347241232,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b192531[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@28d34bab, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6cd61804]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1ce99549[jobId=8742aa1d-3987-4459-8838-5efb80272501,userId=user01,status=FINISHED,startTime=1497347228089,endTime=1497347228092,opChain=uk.gov.gchq.gaffer.operation.OperationChain@22d7b4f8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@149dd36b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@38831718]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6ee65e84[jobId=09b7130f-c4ad-4660-a685-f17d3fec8a8e,userId=UNKNOWN,status=FINISHED,startTime=1497347249038,endTime=1497347249038,opChain=uk.gov.gchq.gaffer.operation.OperationChain@14894041[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5e7e7c5d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@67bf01fc]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5f3357ac[jobId=5023ec1d-1d7f-4506-9879-213530a8d63c,userId=UNKNOWN,status=FINISHED,startTime=1497347249494,endTime=1497347249495,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5571344b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@528fda40, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7f237019]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a171971[jobId=80690962-1d4b-44ee-b80c-d7e9b81a5cc7,userId=user01,status=FINISHED,startTime=1497347227476,endTime=1497347227493,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7c3fdb62[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@205d38da]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6d81ec05[jobId=47c2c72d-c53c-4466-bbc7-2b36f0b1e69a,userId=user01,status=FINISHED,startTime=1497347248322,endTime=1497347248324,opChain=uk.gov.gchq.gaffer.operation.OperationChain@448d70a4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@10ea51b7, uk.gov.gchq.gaffer.operation.impl.CountGroups@2e27c9b2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1aad209d[jobId=2c4c8a31-2ff5-4795-8dcd-1fe2640002a6,userId=UNKNOWN,status=FINISHED,startTime=1497347242543,endTime=1497347242544,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1245ca50[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@22b543f8, uk.gov.gchq.gaffer.operation.impl.add.AddElements@326d4f0f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7662aef4[jobId=2797267d-3ab5-4bd3-ba8f-dd1bd040846c,userId=privateUser,status=FINISHED,startTime=1497347232911,endTime=1497347232912,opChain=uk.gov.gchq.gaffer.operation.OperationChain@49c66ade[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6239aba6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@799f73be[jobId=f4c7d534-8014-400d-b292-165240f025f3,userId=UNKNOWN,status=FINISHED,startTime=1497347243170,endTime=1497347243171,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5c57d12b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@36040337, uk.gov.gchq.gaffer.operation.impl.add.AddElements@29dbc7b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@151cf846[jobId=1bb9edcc-f5ba-4bf9-a109-5837d7aac26c,userId=user01,status=FINISHED,startTime=1497347249385,endTime=1497347249385,opChain=uk.gov.gchq.gaffer.operation.OperationChain@365367cf[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@2986bfa8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@23680dfe[jobId=a6877203-e075-4563-b086-7104f7f62614,userId=user01,status=FINISHED,startTime=1497347232726,endTime=1497347232759,opChain=uk.gov.gchq.gaffer.operation.OperationChain@27912e3[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@34b9f960, uk.gov.gchq.gaffer.operation.impl.add.AddElements@43015c69]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6feda09a[jobId=b44a81f2-acdc-4763-a2cc-c8065dda4225,userId=UNKNOWN,status=FINISHED,startTime=1497347243269,endTime=1497347243270,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4f75de5d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@15d3e2d4, uk.gov.gchq.gaffer.operation.impl.add.AddElements@b781ac4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34dce7aa[jobId=dd3d21b8-e08c-48a0-9675-e12d6d91f253,userId=UNKNOWN,status=FINISHED,startTime=1497347249256,endTime=1497347249257,opChain=uk.gov.gchq.gaffer.operation.OperationChain@447dfac0[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@37c71eb1, uk.gov.gchq.gaffer.operation.impl.add.AddElements@dc1a029]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2e9e22e3[jobId=1fd94ea0-f7a8-4056-a75e-dff6261c7b4d,userId=UNKNOWN,status=FINISHED,startTime=1497347242290,endTime=1497347242291,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3b688205[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1f7b3b3, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3592235a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@737b8707[jobId=ca537f96-94d8-4861-8513-7e737cb72faf,userId=user01,status=FINISHED,startTime=1497347230584,endTime=1497347230644,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3543df7d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@7c541c15, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@3542162a, uk.gov.gchq.gaffer.operation.impl.output.ToSet@698122b2, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@4212a0c8, uk.gov.gchq.gaffer.operation.impl.get.GetElements@1e7aa82b, uk.gov.gchq.gaffer.operation.impl.output.ToCsv@3b2c0e88]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@623cb7a4[jobId=ea189f17-6c5d-4c40-a48e-aa2903316ea0,userId=UNKNOWN,status=FINISHED,startTime=1497347241529,endTime=1497347241532,opChain=uk.gov.gchq.gaffer.operation.OperationChain@49edaf24[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5ff58a7, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6e4abb58]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@52187744[jobId=f15faa2a-bd92-49af-8d5a-1be533154da4,userId=UNKNOWN,status=FINISHED,startTime=1497347241636,endTime=1497347241638,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2f0001bd[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@577a1f29, uk.gov.gchq.gaffer.operation.impl.add.AddElements@66b4a0e4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4195d488[jobId=f4a752cb-a948-41e5-aa15-372afadd9725,userId=user01,status=FINISHED,startTime=1497347235726,endTime=1497347235727,opChain=uk.gov.gchq.gaffer.operation.OperationChain@79767781[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@78411116]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4a393159[jobId=5991028c-349f-4b7d-8ab4-50a2201b117d,userId=user01,status=FINISHED,startTime=1497347249381,endTime=1497347249382,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7f5e3882[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@2997eb7b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2263d740[jobId=e88c7d8d-a3d4-4955-a769-5d9e1e563292,userId=user01,status=FINISHED,startTime=1497347235655,endTime=1497347235725,opChain=uk.gov.gchq.gaffer.operation.OperationChain@681aad3b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1a6f2363, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2427e004]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4187290f[jobId=d6d2ecea-904c-4b33-bf5e-5c701a788699,userId=user01,status=FINISHED,startTime=1497347228367,endTime=1497347228368,opChain=uk.gov.gchq.gaffer.operation.OperationChain@45815ffc[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@732f29af]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@49594f9d[jobId=634fc0ad-d517-4afb-b588-52b9e811b901,userId=user01,status=FINISHED,startTime=1497347249394,endTime=1497347249395,opChain=uk.gov.gchq.gaffer.operation.OperationChain@890db4a[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@2dbdecc6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6eebcd87[jobId=4dfd7cd8-86b7-45d2-9909-11e1393cf0bd,userId=user01,status=FINISHED,startTime=1497347228361,endTime=1497347228362,opChain=uk.gov.gchq.gaffer.operation.OperationChain@35a9782c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@70a36a66]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1b57546[jobId=985f4e4a-a9bd-4798-bf4f-8a1a5c44f2ed,userId=user01,status=FINISHED,startTime=1497347227866,endTime=1497347227868,opChain=uk.gov.gchq.gaffer.operation.OperationChain@c94fd30[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@36328d33]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3d506be7[jobId=55f77afa-bf8b-4691-b0f6-5e9ed5be5383,userId=user01,status=FINISHED,startTime=1497347227726,endTime=1497347227730,opChain=uk.gov.gchq.gaffer.operation.OperationChain@b4711e2[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@1fa1cab1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@18c88286[jobId=e3221128-91b9-4ac4-8c71-03dd17dcf380,userId=user01,status=FINISHED,startTime=1497347249496,endTime=1497347249496,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1733bee1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@4bbc0320]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7cc8a44[jobId=b37b132e-ed28-4562-b491-3ad081380bb5,userId=UNKNOWN,status=FINISHED,startTime=1497347242934,endTime=1497347242936,opChain=uk.gov.gchq.gaffer.operation.OperationChain@303529f6[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@276abaad, uk.gov.gchq.gaffer.operation.impl.add.AddElements@756705ed]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4567e213[jobId=e36f1679-3903-4f9d-9f8a-50e044e5ba7d,userId=user01,status=FINISHED,startTime=1497347228521,endTime=1497347228549,opChain=uk.gov.gchq.gaffer.operation.OperationChain@555cf22[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6bb2d00b, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@3c9bfddc, uk.gov.gchq.gaffer.operation.impl.output.ToVertices@1a9c38eb, uk.gov.gchq.gaffer.operation.impl.output.ToEntitySeeds@319bc845, uk.gov.gchq.gaffer.operation.impl.get.GetElements@4c5474f5, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@2f4205be, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@54e22bdd, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@3bd418e4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5db4000[jobId=02a50161-65c8-4e82-8995-6467711cca99,userId=UNKNOWN,status=FINISHED,startTime=1497347241835,endTime=1497347241836,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6a7cd14c[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@21ecf90d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5236aa4a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@755098cd[jobId=af5b3406-df7b-4283-86e7-11a26b2416fb,userId=user01,status=FINISHED,startTime=1497347235380,endTime=1497347235381,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6b44435b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@2ccca26f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5f65dc64[jobId=6ac56290-70db-4f76-86a3-3fd6800efe57,userId=user01,status=RUNNING,startTime=1497347233391,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7749bf93[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@13330ac6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@61549b3c[jobId=4cbed404-6faa-41dc-a6a8-852163239350,userId=user01,status=FINISHED,startTime=1497347228383,endTime=1497347228386,opChain=uk.gov.gchq.gaffer.operation.OperationChain@43b6123e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@260e86a1, uk.gov.gchq.gaffer.operation.impl.get.GetElements@19648c40, uk.gov.gchq.gaffer.operation.impl.get.GetElements@12bd8a64]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1b598a7f[jobId=a8bef554-c651-479d-b06d-6e4286f77340,userId=user01,status=FINISHED,startTime=1497347232761,endTime=1497347232773,opChain=uk.gov.gchq.gaffer.operation.OperationChain@398dada8[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@7cb502c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6abeff29[jobId=6690a0a2-eee8-4a7e-bdea-1c5bd41c0a73,userId=user01,status=FINISHED,startTime=1497347249153,endTime=1497347249153,opChain=uk.gov.gchq.gaffer.operation.OperationChain@31b815a2[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@28e92955]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1bc998e6[jobId=b2a4e97d-609c-482b-8eb9-6f537a19188e,userId=user01,status=FINISHED,startTime=1497347249263,endTime=1497347249263,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6e26d271[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@2e675e17]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41500a2f[jobId=08a4549a-ee45-454a-be41-35eaea3ab579,userId=UNKNOWN,status=FINISHED,startTime=1497347243658,endTime=1497347243658,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5e40bbed[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@370f0a97, uk.gov.gchq.gaffer.operation.impl.add.AddElements@614c226f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3304534b[jobId=1865892e-3867-4daa-a3b7-07c7d60ce9da,userId=UNKNOWN,status=FINISHED,startTime=1497347241934,endTime=1497347241936,opChain=uk.gov.gchq.gaffer.operation.OperationChain@f3e3cb1[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@68f027a, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4ed2dced]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5e016dd8[jobId=25f48c58-e276-4bbc-a221-915be1bb85ab,userId=user01,status=FINISHED,startTime=1497347235371,endTime=1497347235372,opChain=uk.gov.gchq.gaffer.operation.OperationChain@aeab9a1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@40f70521]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@95c1e15[jobId=d1d33ca4-1c64-422e-b973-5481c200b98c,userId=user01,status=FINISHED,startTime=1497347228212,endTime=1497347228216,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7a1a3478[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@495b0487, uk.gov.gchq.gaffer.operation.impl.add.AddElements@55dfcc6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1406efa0[jobId=9ac80bd3-5eab-430a-ab78-1a681a4233b6,userId=user01,status=FINISHED,startTime=1497347233410,endTime=1497347233506,opChain=uk.gov.gchq.gaffer.operation.OperationChain@19b93fa8[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobResults@7e6ef134]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@435f4b6e[jobId=2af409cd-c136-4249-90c2-07e17c30bbfc,userId=user01,status=FINISHED,startTime=1497347235115,endTime=1497347235212,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5e17553a[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3eb91815, uk.gov.gchq.gaffer.operation.impl.add.AddElements@56dc1551]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@16658170[jobId=f70076bd-2833-4e81-8dcf-26914b84f5cd,userId=UNKNOWN,status=FINISHED,startTime=1497347243465,endTime=1497347243466,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5efff4c8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2608f139, uk.gov.gchq.gaffer.operation.impl.add.AddElements@8f8f19b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f20991f[jobId=7812a1e2-17f9-435e-9705-766d69c0d3c5,userId=user01,status=FINISHED,startTime=1497347227737,endTime=1497347227738,opChain=uk.gov.gchq.gaffer.operation.OperationChain@78d6692f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@7a55af6b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c7812b4[jobId=c869c6fe-6204-4708-9c0c-07cb7f757fc7,userId=UNKNOWN,status=FINISHED,startTime=1497347241333,endTime=1497347241334,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1712d998[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@49c38305, uk.gov.gchq.gaffer.operation.impl.add.AddElements@52ac730b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@65c5366e[jobId=088ac6ea-8317-4f84-a92c-ddb88282d431,userId=user01,status=FINISHED,startTime=1497347235213,endTime=1497347235223,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4983159f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@44e3a2b2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5f9155a7[jobId=9a7c17c2-8899-433a-8e3d-3185253b6365,userId=user01,status=FINISHED,startTime=1497347228376,endTime=1497347228378,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6b00f608[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@2f17e30d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2482d72b[jobId=7280cd5d-ba78-47be-9a93-062d4a4ee395,userId=user01,status=FINISHED,startTime=1497347227730,endTime=1497347227731,opChain=uk.gov.gchq.gaffer.operation.OperationChain@70f02c32[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@62010f5c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@38739cbd[jobId=ad87607f-52f6-4071-8801-d35c49adbeae,userId=user01,status=FINISHED,startTime=1497347249041,endTime=1497347249044,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2ad54daa[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@35fa19ed, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@60734e6f, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@451e27d3, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@45269ac7]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7449bb9b[jobId=a2d993ff-b724-43ac-badd-978647cdcf32,userId=UNKNOWN,status=FINISHED,startTime=1497347241427,endTime=1497347241429,opChain=uk.gov.gchq.gaffer.operation.OperationChain@34e422c6[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@43cc56e9, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1f86afc0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@21a0f4d8[jobId=19e947f7-3760-459c-b2d6-21f13c224b12,userId=user01,status=FINISHED,startTime=1497347235908,endTime=1497347235909,opChain=uk.gov.gchq.gaffer.operation.OperationChain@524a2ffb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2f61d591]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@13294448[jobId=f9f8ef13-f63b-42f4-b8c6-ed7322c5e1bf,userId=UNKNOWN,status=FINISHED,startTime=1497347243369,endTime=1497347243369,opChain=uk.gov.gchq.gaffer.operation.OperationChain@34564e35[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@57f4f2aa, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1e548b5b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@379bb4e4[jobId=88e751de-0df4-4b07-912d-a259736372e7,userId=UNKNOWN,status=FINISHED,startTime=1497347243759,endTime=1497347243759,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7f04c13d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1ec39b5b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5dc5c213]],description=<null>]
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
        .input(new EntitySeed(2), new EdgeSeed(2, 3, DirectedType.EITHER))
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
    "directedType" : "EITHER",
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@6ea9e1f9[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@282f8eaf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3e28ae6a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@577cfc51[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@76fb796e[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@22f5dbe8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@59d57a22[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@69fb9b3d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4466bf65[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@48c0069a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3a3671ca[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@f2127c2[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7ecd2cd4[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@36f10141[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@3fc08e74[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@39d9a179[count=<java.lang.Integer>1]]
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
        .input(new EntitySeed(2), new EdgeSeed(2, 3, DirectedType.EITHER))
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
    "directedType" : "EITHER",
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Edge@4e66f9bb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@226cefce[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@f723759[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5945dfb0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@20174e02[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@65c0c751[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7b96ec4f[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@cd904d2[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@3905e5b3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7dbe89d5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4acd46f3[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53374f86[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@4509102e[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4c70c97b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6caaf4d8[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@508ddb4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@88d355b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@42fc1e20[count=<java.lang.Integer>3]]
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
        .input(new EdgeSeed(1, 2, DirectedType.EITHER))
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetElements",
  "input" : [ {
    "source" : 1,
    "destination" : 2,
    "directedType" : "EITHER",
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@5bab7498[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79047cd3[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@599bfad6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@eea76a7[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@e65cc56[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@54dddbad[count=<java.lang.Integer>1]]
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
        .input(new EdgeSeed(1, 2, DirectedType.EITHER))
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
    "directedType" : "EITHER",
    "class" : "uk.gov.gchq.gaffer.operation.data.EdgeSeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@71ce26ac[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@581b91c1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6aa478e4[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@37797c18[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@505763ff[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@bf202cd[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@73026762[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1d05d70f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@76a617cb[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6dd997b8[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@d00c416[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3e0ed716[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@78509753[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5915bbb6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@523ef4f6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a403fc0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@66d6d9d4[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@126a16b3[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@37d6c94c[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2c734e49[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7cbb2a6a[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3e2664c0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3f3b46e1[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@98c4649[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2c41c568[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@21ccb444[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@2e2aff25[jobId=b5b15f7c-0923-438b-b938-95da06934649,userId=user01,status=RUNNING,startTime=1497347250062,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4425f2d2[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2f705a11, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@db8b012, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@49925b75, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@22ca93f7]],description=<null>]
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
    "jobId" : "b5b15f7c-0923-438b-b938-95da06934649",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@2228e3ea[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6a2f1253[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2cf582bb[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@aec92e3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6fbe07e7[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d112dc9[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@7d71888a[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@13e4764d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@c7adae9[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7871d1ca[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@9b52396[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@39536af3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@63a442a2[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@152d209d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@3524083d[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1702f898[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@56721988[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2aa7e213[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3fd7629a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f119bc0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@79e97bf3[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6c4bb9a7[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@1a18187c[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@12e7005[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@3780d7a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@360c2e78[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6c0d1b3d[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ed1e0e1[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@5d812d9c[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@a29b7ba[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@ef98131[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1fbeaee7[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4b078d41[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@c5477fc[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4ee69f4e[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@24c5d9e3[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@53df35bf[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7c1b43af[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6fdbf8d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@cfd6470[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2625ca9d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@85f3cd[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@6bef3587[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@c56126e[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@394a8b71[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5b33b54[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@7be00e31[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@e8a1e45[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@63761de6[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7f03e347[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@4e9fb10[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5a4fb5fe[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@9051a7c[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@697cd9c0[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@22069e84[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5413f7f[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@24b60351[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2b8b7cde[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@3d6f3595[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@31594f80[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@25e17e71[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@55fc8b9f[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@117bcf28[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6a25b7c8[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@44994e0b[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@75089574[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@7e178e90[jobId=b67ff9ab-4468-4fc9-9e8c-763453cb294b,userId=user01,status=RUNNING,startTime=1497347250494,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@602c37b0[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@38a13406, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@1ef60f3f, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@104a6f7e]],description=<null>]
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
  "jobId" : "b67ff9ab-4468-4fc9-9e8c-763453cb294b"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@2596cb1e[jobId=b67ff9ab-4468-4fc9-9e8c-763453cb294b,userId=user01,status=FINISHED,startTime=1497347250494,endTime=1497347250495,opChain=uk.gov.gchq.gaffer.operation.OperationChain@602c37b0[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@38a13406, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@1ef60f3f, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@104a6f7e]],description=<null>]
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
  "jobId" : "07f7dad4-3a2a-42b5-b1ce-eced0b90e1fb"
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@9b1c54b[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5c776f4e[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@3514874d[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3eaf84ab[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@39b395a8[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5e5980cf[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@4f665aa6[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@d2e153d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2895dfe5[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3ad86dc0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4796a357[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3a6cd165[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3c004b3a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@45cf9717[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@37b108e2[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6b0a0088[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@556ddf48[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6c239ddd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@53ea6ea3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@685f3a16[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@53733fca[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@234e9d0c[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@6e4453a[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7f02f202[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4050889a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@30d569d9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@14bc276c[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7cc6551b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@38960641[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23162b2b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5664ff62[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18c41638[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1068af6f[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@235813a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@73dbe1f1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4b165c64[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@1ed091be[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@30c2ef0f[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1c3a448f[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6536de10[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@7f71ee69[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@586ccc1f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@163cf5a1[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@45297f28[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@6d8698e2[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@229b1faf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@52f31fde[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7949e19b[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@57a2a9b0[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@19fa47ab[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@5fbbe41a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4d835f71[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@fae8058[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@44225919[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@4439feb3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@13964992[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6841a7f8[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3efdd178[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@353a7c72[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1441799e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@715a7289[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21fc0bcb[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@47c33a6a[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@58d12685[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@7a3dd92c[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3b5e27f3[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@65904a98[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@34a4ada1[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@20c4f6a0[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6aef2cf4[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@dcc6fbb[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1c941206[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@1be296c2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@87991c6[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@662696c5[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5a9eac25[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@55c57532[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@11f629ed[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@43b415a8[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6ce4667f[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@12f6f234[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@326f18c6[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@51954276[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1e8d01a5[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@3bcf2712[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@71acb185[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@ad1cb34[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7ca773e2[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@3e923cd3[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2aa6921d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@2e2a6416[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@69552a52[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@2a89c4dd[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@53ad6da6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@689c1349[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a71b5fd[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7e3a2542[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46c2b77e[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@51a0d5e9[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@65d53c8e[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@6eab3422[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31d731d4[score=<java.lang.Integer>6,count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@182f2116[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@514a7d68[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@44350e6e[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@74ee1146[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@2356731a[creatorId=user01,creatorId={"operations":[{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"},{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"}]},readAccessRoles=[read-user],writeAccessRoles=[write-user]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@3f4d22e2[vertex=4]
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
uk.gov.gchq.gaffer.data.element.Entity@30dddd0b[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4a8e291f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@20041e7f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7b8c68ec[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2567d713[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1e9ad471[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@1a58ae03[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@10d99efb[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@c26bf2f[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@26f698d8[score=<java.lang.Integer>4,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@790112b3[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@25f3752e[score=<java.lang.Integer>5,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@1b030c62[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@99ec556[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3b5bd240[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@515bfeeb[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@523898be[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2df343da[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@48df4df6[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@467d4ea0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5096d3b9[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@674ca7e2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@554ee600[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79eaba47[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1f07a5d8[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1d76726d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3faaf925[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13be4415[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@5ebbbc51[vertex=uk.gov.gchq.gaffer.data.element.Entity@6cee7807[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79afeaf7[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@c217d4d[vertex=uk.gov.gchq.gaffer.data.element.Edge@ffb11ac[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@10ca6e14[count=<java.lang.Integer>2]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1634d6a8[vertex=uk.gov.gchq.gaffer.data.element.Edge@11f81a36[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46d90fd4[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@5a063d5[vertex=uk.gov.gchq.gaffer.data.element.Edge@3511745f[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6469f161[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6ac0f597[vertex=uk.gov.gchq.gaffer.data.element.Edge@6c788dd1[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5275bf8d[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@79bcbe5b[vertex=uk.gov.gchq.gaffer.data.element.Entity@14bd80b6[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3c0381f5[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@43f5d82f[vertex=uk.gov.gchq.gaffer.data.element.Edge@5fa7f86c[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@27677b1e[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@74b5a2e[vertex=uk.gov.gchq.gaffer.data.element.Edge@6a92ce48[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a962fee[count=<java.lang.Integer>1]]]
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
uk.gov.gchq.gaffer.data.element.Entity@45431871[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@505fa57b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@29feb03f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@140bf503[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@49d6e763[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@640fe75f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@38accca9[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@73448552[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@d5799a6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@16f9a24c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@486eedbe[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1f579ff4[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2efcaf11[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@75cc8340[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4af0835a[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@69fb0dcf[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@1c1d2a55[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@28acf536[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@11d7f06f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@59d1b103[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2ceb77ee[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@63213200[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4ddbf283[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@19560b92[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6e754b51[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@42ed5ad[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@16f37041[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3fd0f396[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7bbb08fe[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@94a2999[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4363189[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c422eda[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@469396a9[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@71dbc947[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@221ef17f[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@b70cada[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@510c23c3[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7e325954[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2b72cae4[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2659e34a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@16fbde79[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7aefdd0b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@47f70d58[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2edde55f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@661deeeb[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@629e60a6[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@4b1f43c4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@13a2b3e6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7aca44cb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5fbafb3e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6e0a826e[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68b131ca[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@40f5dc0b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@489ebc20[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@72bd5eaf[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13e30e53[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@7d189da0[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@40da419f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@580a270d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53903bc9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6a5c4986[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@78183beb[count=<java.lang.Integer>1]]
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




