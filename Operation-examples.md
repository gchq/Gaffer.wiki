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
uk.gov.gchq.gaffer.data.GroupCounts@5c5b2226[entityGroups={entity=5},edgeGroups={edge=6},limitHit=false]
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
uk.gov.gchq.gaffer.data.GroupCounts@282f8eaf[entityGroups={entity=2},edgeGroups={edge=3},limitHit=true]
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
uk.gov.gchq.gaffer.data.element.Entity@63a442a2[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@152d209d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2aa7e213[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3fd7629a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3f119bc0[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79e97bf3[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@6c4bb9a7[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@680cc506[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5b708c5c[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@69745222[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@58c3582a[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@566982c1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@9a4e63c[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@428a4068[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@ca521b[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1a2fb749[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@34942736[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@248da8cc[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@76056ccc[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@11f708ba[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4cf3025[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4dcd23b8[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@4778997e[jobId=f05a8fb6-2ceb-4530-871c-ac30880ff048,userId=user01,status=RUNNING,startTime=1495467771798,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@445b6cbd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@60af576d, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@6af8cbf4, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@128596d3, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@d242eba]],description=<null>]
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
    "jobId" : "f05a8fb6-2ceb-4530-871c-ac30880ff048",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@24b60351[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2b8b7cde[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@3d6f3595[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@31594f80[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@25e17e71[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@55fc8b9f[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@117bcf28[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6a25b7c8[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7d197d05[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@737e9dbb[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@42ec0595[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@50087d3c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@66cfd36d[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@61db094a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@43397849[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@50cb1c8f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4887e940[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@712f3843[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@79dced1f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@717bb9cf[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@6419349[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@e244ee2[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@1777036d[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@34f708d9[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@b5db81b[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@529a8760[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7d599a35[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@71e4e487[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@171f17c0[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@11b833c4[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@20818bf4[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@761783bf[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@19592baa[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@49af1d56[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@44674989[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@75f3e52[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@37113ea6[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1105032e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6fd02b86[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@11833580[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2f59dd18[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@167cb7ae[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@789e22fc[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@70b9375a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@319200ec[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@44fe0a9[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@5f88bb58[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2d1e8714[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@c2a773b[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@771b84bf[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@6d53b37f[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@34acafe6[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6be095e7[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@40f5ca58[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@304d5172[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@61cf0b02[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@e6ff571[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@60a659ee[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@3aba5249[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23b4c907[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5201747d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3a3efa[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@687a0cae[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d030c57[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@34f82f16[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@65e41a9d[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@2397324[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@31dd9238[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6483c565[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@110858a2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@58e1a9f4[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@570bc82[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7fa2e9a4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2c3c73ba[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@79c7c1c0[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7953e6d6[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1154df91[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ebadfa2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@19b4dc74[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7fb7fcc2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@48a81cf2[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@40679d8a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7f0fae8e[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f1e0c41[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@3759d8dc[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4b2e8870[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@49d72445[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6e4453a[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@5664ff62[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18c41638[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@1068af6f[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@235813a[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@35dbd342[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b69fdd2[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@7a8990e3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@745770a5[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@1f7dfcae[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5bbe15fe[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@6d8698e2[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@229b1faf[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@52f31fde[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7949e19b[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@205137d8[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5a4d221a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@108adb62[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2679a5d1[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@fbfa931[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3c51172e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@7a468a0d[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@117affb9[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@63fe2a86[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@57a2a9b0[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@19fa47ab[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5fbbe41a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@4d835f71[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@fae8058[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@44225919[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4439feb3[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@13964992[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6841a7f8[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@3efdd178[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@353a7c72[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1441799e[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@715a7289[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@21fc0bcb[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@47c33a6a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@58d12685[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7a3dd92c[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@3b5e27f3[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@65904a98[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@34a4ada1[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@20c4f6a0[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@6aef2cf4[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@dcc6fbb[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@1c941206[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1be296c2[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@fa62225[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6066628f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6d241f1b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6c993a41[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@51fd5ee4[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b7f2c13[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2a89c4dd[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@53ad6da6[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject1@65d53c8e[a=6,c=1]
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject2@2bdd6db8[a=5,b=6,c=1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@7b9fbe0d[vertex3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@234b38bc[vertex4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@77498abb[vertex5]
uk.gov.gchq.gaffer.operation.data.EntitySeed@2496f03b[vertex1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@28958def[vertex3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@29edb39e[vertex4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1ab81125[vertex5]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@7d678040[vertex3]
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
uk.gov.gchq.gaffer.data.element.Entity@4fbbc684[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6214b8eb[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5f0c6e35[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68f2e6b2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@796c92ce[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3e78bee8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@23902d4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7d81b357[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@60e6a4cb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1b92c9c1[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@517747c5[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@211c4db7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@740965a3[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79587622[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@127a4fa3[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5148d9ae[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6e539a59[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@548008d7[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@14c742b3[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d57c2c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7126af5d[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2534d71e[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@6e5243f1[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b18d302[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3a835c86[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@67e3422a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1b52c8ec[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@561f9847[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@76d8996e[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b57678d[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@1736cdf3[jobId=6d5b147f-7dfc-4592-b426-6118b765e261,userId=user01,status=FINISHED,startTime=1495467760691,endTime=1495467760692,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2b59501e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@476e8796]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6893bb5[jobId=c7ffdc08-06a3-47e5-a00c-ba0465a5cccc,userId=user01,status=FINISHED,startTime=1495467752127,endTime=1495467752130,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7922d892[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@457c9034]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@77ba2ed0[jobId=15f931a0-2a7d-4134-9a45-bc784201759d,userId=UNKNOWN,status=FINISHED,startTime=1495467765932,endTime=1495467765933,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4407991d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@741a0b56, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2ab652b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@159f32a9[jobId=49411aad-8cef-400a-851a-7055b259a4a1,userId=user01,status=FINISHED,startTime=1495467758307,endTime=1495467758320,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1e44b638[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7393222f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@babafc2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@159b782f[jobId=df811255-90b4-4c12-8638-55020febe121,userId=user01,status=FINISHED,startTime=1495467772500,endTime=1495467772501,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3f565d78[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@1ad9cae7]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@59b81f61[jobId=9255436e-bfb6-4d67-87a9-509c0e21a8fe,userId=user01,status=FINISHED,startTime=1495467772174,endTime=1495467772177,opChain=uk.gov.gchq.gaffer.operation.OperationChain@329d2c06[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@bbb8e85, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@1c80973c, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@71957b3c, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@2ab39414]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7bd83340[jobId=5fc613f6-d834-4c1f-84a5-2c3bfcbd8932,userId=privateUser,status=FINISHED,startTime=1495467758054,endTime=1495467758055,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7674b62c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@19e7a160]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5aa0209d[jobId=b26845b3-7a45-4d3a-a1cd-e6f6a364c838,userId=user01,status=FINISHED,startTime=1495467752350,endTime=1495467752352,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7a1234bf[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@2f62ea70, uk.gov.gchq.gaffer.operation.impl.get.GetElements@24ba9639, uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@38aa816f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@15bbfcef[jobId=8e1fd172-a83e-41a5-b9ff-7aed25fde248,userId=user01,status=FINISHED,startTime=1495467752134,endTime=1495467752137,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bc407fd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@291f18]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@77c0c80b[jobId=5c706eec-23b2-4564-8c0d-db1e9fce60fb,userId=UNKNOWN,status=FINISHED,startTime=1495467766876,endTime=1495467766877,opChain=uk.gov.gchq.gaffer.operation.OperationChain@704d01a8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@747af665, uk.gov.gchq.gaffer.operation.impl.add.AddElements@36c6ad3c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79dd9e8b[jobId=3b4301c8-e96e-47bf-9c4f-5084999c7abf,userId=user01,status=FINISHED,startTime=1495467760243,endTime=1495467760261,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3f6db3fb[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@52de51b6, uk.gov.gchq.gaffer.operation.impl.add.AddElements@18c5069b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@43a5f0c3[jobId=8f25247c-4b6a-4295-ab9f-d70e04e82209,userId=user01,status=FINISHED,startTime=1495467752705,endTime=1495467752705,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6b8d96d9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@69653e16]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3a70dc8[jobId=1db804c2-abc8-45e4-9003-1cb9610c35b8,userId=user01,status=FINISHED,startTime=1495467772370,endTime=1495467772370,opChain=uk.gov.gchq.gaffer.operation.OperationChain@196bae1[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@54977477]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@18da84e2[jobId=0375221e-e6d2-4eda-be76-191a5c7565fd,userId=user01,status=FINISHED,startTime=1495467751991,endTime=1495467751992,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1672fe87[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5026735c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4e30aac2[jobId=1f50c6a6-9384-46f8-9289-bfa91964fc02,userId=UNKNOWN,status=FINISHED,startTime=1495467766643,endTime=1495467766644,opChain=uk.gov.gchq.gaffer.operation.OperationChain@99bfe14[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4b7a64ca, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3f8bd4b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3f164799[jobId=adce1ad7-1353-4921-b04a-627afe397497,userId=user01,status=FINISHED,startTime=1495467771979,endTime=1495467772070,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b61c759[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@1bafd507, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@340fa93d, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@201de159, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7593a10c, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@10f14554, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@59fe4036, uk.gov.gchq.gaffer.operation.impl.export.GetExports@16a67579]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5fbad34a[jobId=4330fde1-ac14-4c00-9872-72a93dbd6f9f,userId=user01,status=RUNNING,startTime=1495467772691,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@12a68791[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@10ee2e92]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@52cc5f92[jobId=1aeb98ca-7e29-4499-9bc5-2164f4c7ac03,userId=user01,status=FINISHED,startTime=1495467757997,endTime=1495467758006,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51a9ad5e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5f20155b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c3949ed[jobId=744f0b66-e94d-4800-89f3-bd7264222653,userId=UNKNOWN,status=FINISHED,startTime=1495467766986,endTime=1495467766987,opChain=uk.gov.gchq.gaffer.operation.OperationChain@32d5f0be[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5c431a04, uk.gov.gchq.gaffer.operation.impl.add.AddElements@ae93fd4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@47f0ba86[jobId=44a2cf4f-e631-4ff6-8405-03c3648b0894,userId=user01,status=FINISHED,startTime=1495467752487,endTime=1495467752488,opChain=uk.gov.gchq.gaffer.operation.OperationChain@48e92c5c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2e1ef60]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@779afe6e[jobId=1ba65247-ce31-4d3c-ac4d-4024a8288366,userId=UNKNOWN,status=FINISHED,startTime=1495467772598,endTime=1495467772599,opChain=uk.gov.gchq.gaffer.operation.OperationChain@656dc2b9[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5e68de42, uk.gov.gchq.gaffer.operation.impl.add.AddElements@421be437]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2b3f7953[jobId=18329bb6-205b-46e5-b5f2-28e813cbf8a8,userId=user01,status=FINISHED,startTime=1495467751797,endTime=1495467751814,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1a5b6f42[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@5038d0b5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@670e0542[jobId=409a441d-7d82-489d-88ab-57f867c47776,userId=user01,status=FINISHED,startTime=1495467758322,endTime=1495467758322,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3697186[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@1583741e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@570ef6fe[jobId=80482ef9-0b7c-4b9a-aea0-99d790243bd4,userId=user01,status=FINISHED,startTime=1495467759920,endTime=1495467760018,opChain=uk.gov.gchq.gaffer.operation.OperationChain@10289886[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5c86dbc5, uk.gov.gchq.gaffer.operation.impl.add.AddElements@461ad730]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@8e5e67f[jobId=469e7515-b142-4deb-8e2f-6eb40d607cc1,userId=UNKNOWN,status=FINISHED,startTime=1495467764835,endTime=1495467764861,opChain=uk.gov.gchq.gaffer.operation.OperationChain@cd0c71e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@201c808d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@67e8b62f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@73c68284[jobId=25b2005b-b952-4452-b440-5e09bf239910,userId=user01,status=FINISHED,startTime=1495467772285,endTime=1495467772285,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1b67461f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4017394b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7d9c4d10[jobId=c0924b55-f34b-4fd2-98c3-44df7ba303d5,userId=user01,status=FINISHED,startTime=1495467772503,endTime=1495467772503,opChain=uk.gov.gchq.gaffer.operation.OperationChain@227f5d72[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@580b0f59]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@15e85213[jobId=545176fe-3126-46ad-8495-9df71f36f3c3,userId=user01,status=FINISHED,startTime=1495467758654,endTime=1495467758738,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51fadaff[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobResults@401f7633]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@454d541c[jobId=d039dddd-b18a-4264-ab70-f3e228e22354,userId=user01,status=FINISHED,startTime=1495467758423,endTime=1495467758424,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b367418[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@36060e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@cf1d288[jobId=a5ed022f-9d6c-4a78-9dfd-3948139e5918,userId=UNKNOWN,status=FINISHED,startTime=1495467765756,endTime=1495467765757,opChain=uk.gov.gchq.gaffer.operation.OperationChain@17f3d5e2[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@50ef69d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7ca73193]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@527e7de2[jobId=53e7ba46-7d1f-46cd-8555-c45aa3c33749,userId=user01,status=FINISHED,startTime=1495467760274,endTime=1495467760274,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4fd4cae3[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4a067c25]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@72e7d855[jobId=a2bf8e33-3bb0-486c-8f57-6df5a058542d,userId=user01,status=FINISHED,startTime=1495467751816,endTime=1495467751823,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4bbf6d0e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@30b6ffe0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@254874d0[jobId=40cc3866-85ab-4d1d-8dd4-809e9bebf525,userId=user01,status=FINISHED,startTime=1495467760717,endTime=1495467760718,opChain=uk.gov.gchq.gaffer.operation.OperationChain@153cd6bb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@61d84e08]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@221a4ba[jobId=3a921231-6121-48ae-a3f2-658692c7fb8d,userId=UNKNOWN,status=FINISHED,startTime=1495467772171,endTime=1495467772171,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1302e125[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3b282978, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3a8063eb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a0a29d1[jobId=25bb749e-5537-4319-8ee9-ff2cec9b3a5e,userId=user01,status=FINISHED,startTime=1495467760098,endTime=1495467760099,opChain=uk.gov.gchq.gaffer.operation.OperationChain@302a07d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5cdd09b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b34061[jobId=d0391e18-143b-4b70-827a-d26898ec658d,userId=UNKNOWN,status=FINISHED,startTime=1495467766533,endTime=1495467766534,opChain=uk.gov.gchq.gaffer.operation.OperationChain@18a740b6[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5483015, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5a0d3c69]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2bbac41f[jobId=b5a514f1-0cb0-4ad5-a00e-0af183165bd9,userId=user01,status=FINISHED,startTime=1495467752243,endTime=1495467752246,opChain=uk.gov.gchq.gaffer.operation.OperationChain@632ceb35[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1c93f6e1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@607ae5a1[jobId=0f17e8ec-b02e-424a-9a31-de2917459ed2,userId=UNKNOWN,status=FINISHED,startTime=1495467766194,endTime=1495467766195,opChain=uk.gov.gchq.gaffer.operation.OperationChain@272193ee[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@51d38c91, uk.gov.gchq.gaffer.operation.impl.add.AddElements@a0e9849]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@51532784[jobId=aa855b4e-294c-4e59-9ac8-c2472b0e6489,userId=user01,status=FINISHED,startTime=1495467772603,endTime=1495467772604,opChain=uk.gov.gchq.gaffer.operation.OperationChain@64435a28[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@29181332]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57f10407[jobId=a3793a14-4cf9-4af8-988c-203528934907,userId=user01,status=FINISHED,startTime=1495467771542,endTime=1495467771544,opChain=uk.gov.gchq.gaffer.operation.OperationChain@22b694f4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@27f9d896, uk.gov.gchq.gaffer.operation.impl.CountGroups@6ea9e1f9]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6753844d[jobId=7b66fb7a-cdff-4ef8-b701-48378fce123a,userId=user01,status=FINISHED,startTime=1495467760465,endTime=1495467760466,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6569dded[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@466d49f0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@14dd24f[jobId=e9cdeb0d-0ff3-40a4-9561-4bafb4521b34,userId=user01,status=FINISHED,startTime=1495467772511,endTime=1495467772512,opChain=uk.gov.gchq.gaffer.operation.OperationChain@9866ce0[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@281fce82]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1db9283[jobId=191a7afe-4af5-4615-be3f-2602853b1f20,userId=user01,status=FINISHED,startTime=1495467752987,endTime=1495467755457,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7c1e2a2d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@333dd51e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@52d645b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5a4477c8[jobId=1b5eefd7-98ef-4602-8157-d1daf0199c0d,userId=publicUser,status=FINISHED,startTime=1495467758040,endTime=1495467758042,opChain=uk.gov.gchq.gaffer.operation.OperationChain@490caf5f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6337c201]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@16a7bda1[jobId=375f1cc5-8549-4742-9b6c-0ee74a874427,userId=UNKNOWN,status=FINISHED,startTime=1495467771396,endTime=1495467771397,opChain=uk.gov.gchq.gaffer.operation.OperationChain@76158d34[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7548e075, uk.gov.gchq.gaffer.operation.impl.add.AddElements@45ab5c39]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@27a3caa3[jobId=6bd20f1a-fadb-4183-a3a0-782de9736774,userId=user01,status=FINISHED,startTime=1495467752346,endTime=1495467752350,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ab7395e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@50d13246, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2bd08376]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c2943f6[jobId=d9d9d387-2aad-46a8-b0ce-3b8564f52e51,userId=user01,status=FINISHED,startTime=1495467757969,endTime=1495467757995,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5c86dbc5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@461ad730, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4ee203eb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6e13bb6a[jobId=b5bd7e19-9c26-493b-b20d-f122b956acb9,userId=UNKNOWN,status=FINISHED,startTime=1495467771634,endTime=1495467771635,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5bab7498[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@79047cd3, uk.gov.gchq.gaffer.operation.impl.add.AddElements@599bfad6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1bb8d7a[jobId=a3715823-2038-497f-a0e8-a8e582e24e4d,userId=user01,status=FINISHED,startTime=1495467755479,endTime=1495467755531,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5f5ab1ad[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@4d99d7ac, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@23358a67, uk.gov.gchq.gaffer.operation.impl.output.ToSet@5ed84d6d, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@548548c2, uk.gov.gchq.gaffer.operation.impl.get.GetElements@5722c149, uk.gov.gchq.gaffer.operation.impl.output.ToCsv@58cb1f78]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@78b850b2[jobId=b539e6bb-8fed-43e2-ade6-c6512c596413,userId=user01,status=FINISHED,startTime=1495467751988,endTime=1495467751990,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6676f6a0[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@7cbd9d24]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3ad9afc4[jobId=35620211-a074-4640-88ec-16ef7affdad1,userId=UNKNOWN,status=FINISHED,startTime=1495467765845,endTime=1495467765846,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4046e87d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@34b30bad, uk.gov.gchq.gaffer.operation.impl.add.AddElements@673ad27]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41f77bd4[jobId=522d3c87-8d99-4869-8291-34b49d36c61f,userId=user01,status=FINISHED,startTime=1495467758634,endTime=1495467758634,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2e48362c[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@1efe439d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4d50cb2a[jobId=09371136-88ef-4dc1-b400-dcf23e324cc7,userId=UNKNOWN,status=FINISHED,startTime=1495467765080,endTime=1495467765082,opChain=uk.gov.gchq.gaffer.operation.OperationChain@44b9f6c9[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3df3a9f8, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6906142b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@670d8ae[jobId=d8cb2a6b-d658-46be-a4f1-7e4299c62739,userId=UNKNOWN,status=FINISHED,startTime=1495467765357,endTime=1495467765358,opChain=uk.gov.gchq.gaffer.operation.OperationChain@13a7d728[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4578b8cb, uk.gov.gchq.gaffer.operation.impl.add.AddElements@173acfae]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@266b70be[jobId=af48da0c-122a-4b2a-be5e-6949da84c8e0,userId=UNKNOWN,status=FINISHED,startTime=1495467766017,endTime=1495467766018,opChain=uk.gov.gchq.gaffer.operation.OperationChain@16d337f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@8394219, uk.gov.gchq.gaffer.operation.impl.add.AddElements@10c64b0b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1b757b3b[jobId=5efa0afa-d107-4c8b-80fb-486705b35866,userId=UNKNOWN,status=FINISHED,startTime=1495467765448,endTime=1495467765449,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2b1a52b4[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@69587ec9, uk.gov.gchq.gaffer.operation.impl.add.AddElements@93a54e3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@533a8ff6[jobId=43349c8f-c0bc-478d-bcfb-97d20167bf73,userId=user01,status=FINISHED,startTime=1495467772368,endTime=1495467772369,opChain=uk.gov.gchq.gaffer.operation.OperationChain@162dda14[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@55723be1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6717465d[jobId=ff910f47-6e61-4389-a9a2-616bb58f6edc,userId=UNKNOWN,status=FINISHED,startTime=1495467765178,endTime=1495467765179,opChain=uk.gov.gchq.gaffer.operation.OperationChain@55bc4134[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@290f5bf1, uk.gov.gchq.gaffer.operation.impl.add.AddElements@125e85fd]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4fb473d8[jobId=42bb6862-353f-456e-985b-f642aebfc639,userId=user01,status=FINISHED,startTime=1495467771638,endTime=1495467771739,opChain=uk.gov.gchq.gaffer.operation.OperationChain@f94cd11[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2f33a7c9, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@15091131, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@71ce26ac, uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@581b91c1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57d7a6ef[jobId=1552473f-aff1-46bd-9af9-2f8562996e21,userId=user01,status=FINISHED,startTime=1495467758529,endTime=1495467758530,opChain=uk.gov.gchq.gaffer.operation.OperationChain@481ba2cf[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@46b61c56]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@38e360d[jobId=790e86e5-a025-4edb-8ddc-94468f11aec9,userId=UNKNOWN,status=FINISHED,startTime=1495467767106,endTime=1495467767107,opChain=uk.gov.gchq.gaffer.operation.OperationChain@60d1bf43[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3209e3de, uk.gov.gchq.gaffer.operation.impl.add.AddElements@d743428]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a5a3132[jobId=a36dd943-d79a-41d2-ad52-7f8265f0c4b4,userId=user01,status=FINISHED,startTime=1495467760019,endTime=1495467760027,opChain=uk.gov.gchq.gaffer.operation.OperationChain@75cd8043[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@33b1c5c5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@77fdbf1e[jobId=57f76cae-9e00-460a-83b1-157418db1ac9,userId=UNKNOWN,status=FINISHED,startTime=1495467767444,endTime=1495467767445,opChain=uk.gov.gchq.gaffer.operation.OperationChain@87ffc8f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@12252194, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1895e169]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3a23c8b1[jobId=6dd68a21-3215-4de4-bd6d-360927a57893,userId=UNKNOWN,status=FINISHED,startTime=1495467765579,endTime=1495467765580,opChain=uk.gov.gchq.gaffer.operation.OperationChain@35884aff[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@6c3c2718, uk.gov.gchq.gaffer.operation.impl.add.AddElements@28f48fbe]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30dddd0b[jobId=c0ece345-ea2d-4480-ab94-fc19d094709f,userId=user01,status=FINISHED,startTime=1495467752505,endTime=1495467752509,opChain=uk.gov.gchq.gaffer.operation.OperationChain@388526fb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@21a21c64]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1496a96e[jobId=ee53d2f4-ce1d-479b-ae3c-99406afe90f5,userId=user01,status=FINISHED,startTime=1495467772179,endTime=1495467772181,opChain=uk.gov.gchq.gaffer.operation.OperationChain@30d569d9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@14bc276c, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@7cc6551b, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@38960641, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@23162b2b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@55d40560[jobId=7d12d0e3-f5a5-4df7-a8d1-5f1a1fef5728,userId=UNKNOWN,status=FINISHED,startTime=1495467771500,endTime=1495467771501,opChain=uk.gov.gchq.gaffer.operation.OperationChain@50c49acc[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@208328e3, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1db2e56f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4a8e291f[jobId=ea49f37c-1d38-4d5a-8327-17e2cc689124,userId=user01,status=FINISHED,startTime=1495467758635,endTime=1495467758651,opChain=uk.gov.gchq.gaffer.operation.OperationChain@12d2ce03[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@7e5c856f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@20041e7f[jobId=dcf541d7-df59-492b-a22e-6375ff10a9a0,userId=user01,status=FINISHED,startTime=1495467760541,endTime=1495467760545,opChain=uk.gov.gchq.gaffer.operation.OperationChain@72ba28ee[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2e3a5237]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b8c68ec[jobId=67677f4b-d21f-4f56-bb75-112bcd829f8f,userId=user01,status=FINISHED,startTime=1495467752723,endTime=1495467752726,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ff684e1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@23aa363a, uk.gov.gchq.gaffer.operation.impl.get.GetElements@5ef6ae06, uk.gov.gchq.gaffer.operation.impl.get.GetElements@55dfebeb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2567d713[jobId=d2d1caf7-4f92-4353-8a4e-3075c826a7f1,userId=user01,status=FINISHED,startTime=1495467752236,endTime=1495467752238,opChain=uk.gov.gchq.gaffer.operation.OperationChain@74589991[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@146dfe6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@31f90032[jobId=53d37d33-92dd-42d3-abf5-ab4195fe1560,userId=UNKNOWN,status=FINISHED,startTime=1495467766767,endTime=1495467766768,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5c536b2e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@357d5c80, uk.gov.gchq.gaffer.operation.impl.add.AddElements@29a9ce74]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e9ad471[jobId=f3d37a0b-fc34-4f81-b5e3-0ba3cd32b967,userId=user01,status=FINISHED,startTime=1495467760261,endTime=1495467760261,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7bb3a9fe[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7cbee484]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e6dd63b[jobId=ce4f1da3-ea6f-4a7f-8816-caae7e1c719e,userId=user01,status=FINISHED,startTime=1495467760107,endTime=1495467760108,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4218500f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4bff64c2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6be0612[jobId=d78e4dc1-5c57-4b42-932c-e86796c3055f,userId=user01,status=FINISHED,startTime=1495467752613,endTime=1495467752622,opChain=uk.gov.gchq.gaffer.operation.OperationChain@22d7b4f8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@149dd36b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@38831718]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7aa3a181[jobId=a864e0bb-d74d-4933-9950-ac91277cc355,userId=UNKNOWN,status=FINISHED,startTime=1495467766448,endTime=1495467766449,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6ad9cc6d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@6f982340, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5d102d2c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1dfa8699[jobId=50c1c3fd-16b4-46bb-86c3-42787aa2807c,userId=user01,status=FINISHED,startTime=1495467751997,endTime=1495467752001,opChain=uk.gov.gchq.gaffer.operation.OperationChain@9573584[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@3370f42]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@558be00b[jobId=7c2c365e-df78-49c9-86b9-20bcdc2b62e4,userId=user01,status=FINISHED,startTime=1495467758321,endTime=1495467758428,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bc407fd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@291f18, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@17d88132]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25a7388f[jobId=2c4782a1-f1f9-4983-84de-b498ed6cadf6,userId=user01,status=FINISHED,startTime=1495467760395,endTime=1495467760464,opChain=uk.gov.gchq.gaffer.operation.OperationChain@355e34c7[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@54709809, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2a2da905]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@535f34bf[jobId=87eb0304-1bc3-4989-a319-64212106e4e7,userId=user01,status=FINISHED,startTime=1495467752482,endTime=1495467752487,opChain=uk.gov.gchq.gaffer.operation.OperationChain@42039326[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@33308786, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4f9a2c08]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4e82b9af[jobId=d136609b-b1aa-4b08-8fc6-3d0523e58a83,userId=UNKNOWN,status=FINISHED,startTime=1495467772689,endTime=1495467772690,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5e3328e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@68511aa1, uk.gov.gchq.gaffer.operation.impl.add.AddElements@1c43d136]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1a58ae03[jobId=f5758260-64f2-4ed7-ae76-f55e659ffc6c,userId=user01,status=FINISHED,startTime=1495467752717,endTime=1495467752718,opChain=uk.gov.gchq.gaffer.operation.OperationChain@550a1967[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@2a640157]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@10d99efb[jobId=e66ef38e-1016-4f4c-a4e7-7572f2bb5f9a,userId=user01,status=FINISHED,startTime=1495467752710,endTime=1495467752710,opChain=uk.gov.gchq.gaffer.operation.OperationChain@758705fa[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@ebaa6cb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@407f09c1[jobId=d99c5d5d-6056-4b92-bf08-ee004a262874,userId=user01,status=FINISHED,startTime=1495467771508,endTime=1495467771540,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2ebf875d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@67549058, uk.gov.gchq.gaffer.operation.impl.CountGroups@62dbde04]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@b089eea[jobId=001e7937-dc20-4abd-bb16-cd9653aa0390,userId=UNKNOWN,status=FINISHED,startTime=1495467772496,endTime=1495467772497,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6eab3422[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@31d731d4, uk.gov.gchq.gaffer.operation.impl.add.AddElements@34a477f2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@777044cb[jobId=a6a766a0-a3c1-41f4-b2be-b0cd988662f3,userId=user01,status=FINISHED,startTime=1495467772182,endTime=1495467772185,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1ed091be[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@30c2ef0f, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@1c3a448f, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@6536de10, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7f71ee69, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@586ccc1f, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@163cf5a1, uk.gov.gchq.gaffer.operation.impl.export.GetExports@45297f28]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@500f0d3e[jobId=0bf0bc11-a57a-432c-ba73-e1944eb2984c,userId=UNKNOWN,status=FINISHED,startTime=1495467765666,endTime=1495467765668,opChain=uk.gov.gchq.gaffer.operation.OperationChain@451ee4a1[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@30d3e6da, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3771a8dc]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@67dcdd42[jobId=b8fbcdd1-2a5d-4ad3-a7b7-34898f2dfabe,userId=UNKNOWN,status=FINISHED,startTime=1495467766281,endTime=1495467766282,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7bd5bb91[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@41cd93f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@b66d2f8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@640dd4aa[jobId=4d3e5059-1b5a-4cbb-8649-62b9dcb73ee8,userId=UNKNOWN,status=FINISHED,startTime=1495467772365,endTime=1495467772365,opChain=uk.gov.gchq.gaffer.operation.OperationChain@134f5770[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@25878fd6, uk.gov.gchq.gaffer.operation.impl.add.AddElements@20584912]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@c26bf2f[jobId=c98b3255-9f83-46b6-8f14-0e10af2cdd69,userId=UNKNOWN,status=FINISHED,startTime=1495467764979,endTime=1495467764980,opChain=uk.gov.gchq.gaffer.operation.OperationChain@63925c05[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3a7fd90a, uk.gov.gchq.gaffer.operation.impl.add.AddElements@67681a93]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7c100320[jobId=6286560f-48ef-45ad-a7c9-f36858dee1e0,userId=user01,status=FINISHED,startTime=1495467772282,endTime=1495467772282,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7d3e1e36[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7f9fc46a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@46998830[jobId=2c78fdc7-21dd-4002-b38b-db81c97295bc,userId=UNKNOWN,status=FINISHED,startTime=1495467767223,endTime=1495467767223,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2935c968[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7b0b55ad, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5325c496]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@26f698d8[jobId=0bb1196f-01e3-478c-9343-104b06d86eed,userId=user01,status=FINISHED,startTime=1495467752238,endTime=1495467752239,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4716be8b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1fc32e4f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@556f0c29[jobId=799e127e-6b8f-4843-a326-a27b53c41867,userId=user01,status=FINISHED,startTime=1495467772599,endTime=1495467772600,opChain=uk.gov.gchq.gaffer.operation.OperationChain@416d8dfd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@4a1ee763]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@790112b3[jobId=df4c444c-6564-4fd8-83f3-c44626e8f597,userId=UNKNOWN,status=FINISHED,startTime=1495467765267,endTime=1495467765269,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2c591408[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4551aa4, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6c8d3271]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25f3752e[jobId=ce1cc9ba-3cdf-441c-863e-171a43bd7d99,userId=user01,status=FINISHED,startTime=1495467760726,endTime=1495467760726,opChain=uk.gov.gchq.gaffer.operation.OperationChain@52d6cd34[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@715d6168]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1c957978[jobId=b088629a-f226-4510-ab2c-d3ad59392ec7,userId=user01,status=FINISHED,startTime=1495467752847,endTime=1495467752852,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3700ec9c[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2002348, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5911e990]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@eb7126a[jobId=fb84ce41-8d61-406a-b7d1-59d3e4bc4b37,userId=user01,status=FINISHED,startTime=1495467771416,endTime=1495467771416,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2e090e3[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@29252bd5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f520d85[jobId=7456addf-b362-4f25-a8f8-d78e175feed9,userId=user01,status=FINISHED,startTime=1495467760663,endTime=1495467760691,opChain=uk.gov.gchq.gaffer.operation.OperationChain@264c5d07[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@847f3e7, uk.gov.gchq.gaffer.operation.impl.add.AddElements@69cac930]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41365d44[jobId=eb4618ae-daa3-4266-a6f0-33567f3daec4,userId=user01,status=FINISHED,startTime=1495467771888,endTime=1495467771969,opChain=uk.gov.gchq.gaffer.operation.OperationChain@42f505b[operations=[uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@2b9bc088]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@76dfb2a3[jobId=66233025-518f-401a-81c7-bb938b162c33,userId=user01,status=FINISHED,startTime=1495467760488,endTime=1495467760488,opChain=uk.gov.gchq.gaffer.operation.OperationChain@349d0836[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6a714237]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@404dca50[jobId=f05a8fb6-2ceb-4530-871c-ac30880ff048,userId=user01,status=FINISHED,startTime=1495467771798,endTime=1495467771886,opChain=uk.gov.gchq.gaffer.operation.OperationChain@445b6cbd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@60af576d, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@6af8cbf4, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@128596d3, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@d242eba]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f9cd9f9[jobId=7cdaea63-fb5f-44c1-8565-1f307b282aba,userId=user01,status=FINISHED,startTime=1495467752496,endTime=1495467752497,opChain=uk.gov.gchq.gaffer.operation.OperationChain@53de625d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@535779e4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5cb36d33[jobId=c78969f0-3518-46c0-90c7-3bdc547e7bdb,userId=UNKNOWN,status=FINISHED,startTime=1495467766113,endTime=1495467766114,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6f2b9d66[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3b9b658f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@13ca672a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57f286ac[jobId=c0ff4912-118c-4433-ba94-d83cc3aca3da,userId=user01,status=FINISHED,startTime=1495467752622,endTime=1495467752622,opChain=uk.gov.gchq.gaffer.operation.OperationChain@142269f2[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@331acdad]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79c3d948[jobId=9a8327cf-f996-4e48-8683-64cd6510deec,userId=UNKNOWN,status=FINISHED,startTime=1495467766365,endTime=1495467766366,opChain=uk.gov.gchq.gaffer.operation.OperationChain@409a9400[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2575b373, uk.gov.gchq.gaffer.operation.impl.add.AddElements@62695025]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30d99498[jobId=f9641bf7-52a2-47d7-9bae-657b580f0d2f,userId=user01,status=FINISHED,startTime=1495467752854,endTime=1495467752879,opChain=uk.gov.gchq.gaffer.operation.OperationChain@fc258b1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6ff65192, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@2dd80673, uk.gov.gchq.gaffer.operation.impl.output.ToVertices@4af0df05, uk.gov.gchq.gaffer.operation.impl.output.ToEntitySeeds@57ea113a, uk.gov.gchq.gaffer.operation.impl.get.GetElements@acdb094, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@674bd420, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@2b0f373b, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@2ceb80a1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@77c4bd45[jobId=c239dfc1-5182-429e-a5fd-828337eb62da,userId=user01,status=FINISHED,startTime=1495467752130,endTime=1495467752130,opChain=uk.gov.gchq.gaffer.operation.OperationChain@345f69f3[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@50de186c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@34c082f7[jobId=861e61c1-b494-47a1-8706-19ff9372802f,userId=UNKNOWN,status=FINISHED,startTime=1495467767332,endTime=1495467767333,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51474bb1[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@76f099c0, uk.gov.gchq.gaffer.operation.impl.add.AddElements@b138169]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@53ae14be[jobId=6435c0c4-4a7c-47ac-a5fc-6e8a7dc5ec2c,userId=UNKNOWN,status=FINISHED,startTime=1495467772280,endTime=1495467772280,opChain=uk.gov.gchq.gaffer.operation.OperationChain@31a6b78c[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@393774c9, uk.gov.gchq.gaffer.operation.impl.add.AddElements@74722efb]],description=<null>]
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
uk.gov.gchq.gaffer.data.element.Entity@3faaf925[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@13be4415[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@31350adf[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ffee38e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@77f54285[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@168a2e82[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@ff0bd7e[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@677acd9d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3ac64a9d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d7f8d79[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@77eed4e5[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4649f9a0[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@4ed3c156[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4f4699b0[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@4e8e3541[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@470341c9[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@713cd189[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29a8cec6[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2cc49159[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d2cd468[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6a0be2dd[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5bacfa4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@d7cd813[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1668d240[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@1b830920[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4b2932c2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6e7646ea[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@392e777e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3a67a372[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@385a39de[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@64477929[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2e187758[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@29633dda[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@409e65e1[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@423dba9b[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@713f6e50[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1086aa1f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64d5bbc7[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4b933ca4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@41d48668[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@4668d938[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@47fa245c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3745ca41[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@337e4483[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@62f466f1[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@142737f0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@5b115fb5[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@38eceb88[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@796ec18a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@545be1e0[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@566e029[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5a89fba6[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@55e403ec[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ebbbc51[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6cee7807[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79afeaf7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@c217d4d[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ffb11ac[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@10ca6e14[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1634d6a8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@11f81a36[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46d90fd4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5a063d5[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3511745f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@6469f161[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6ac0f597[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@7fa791e[jobId=382bceab-be61-40c6-8ec6-2909d5c913fd,userId=user01,status=RUNNING,startTime=1495467773033,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6c788dd1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@5275bf8d, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@79bcbe5b, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@14bd80b6, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@3c0381f5]],description=<null>]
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
    "jobId" : "382bceab-be61-40c6-8ec6-2909d5c913fd",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@42ba8f41[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2d82f76d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4ba2dad3[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@293bf466[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3f6db687[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@56e0798[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@584721a4[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2e29660e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7c2234c2[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@985be19[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@682ef48c[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@d52e691[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@603b57dd[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@446a58b5[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@5b7f4e20[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@41035db0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7b3c7ff2[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d852fd0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4caa620e[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@179f58f6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@fc46618[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4b7b339f[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@2efcaf11[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@75cc8340[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@4af0835a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@69fb0dcf[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@22b4a3c6[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@33f3e253[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@7d575d24[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4c73b234[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@4bde92ef[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@679310bd[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@20eadf16[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@71593b2d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4e2f8603[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31c67183[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@47220ac2[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7f9ac158[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4d375f36[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4f7f757a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@18dc124d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3165900f[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@465ca7fa[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@723cdeee[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@34b2fe5b[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@206d8d8d[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@7d1e331a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7dad27a9[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5ece5e61[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1203a1d0[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@1e09c669[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@a0d2a6e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@269c4018[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@299e783a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7974d9ee[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a49d2f4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5e91cd25[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4943165[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@5bf023b0[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@f7a9448[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5f529867[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7ae895f1[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@205fc4bf[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7bdcdc28[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@3086f294[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@e7fae68[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@1418a40c[jobId=88bb0765-871b-4327-bdab-d813ba5d9328,userId=user01,status=RUNNING,startTime=1495467773454,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@44c4b647[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@528ee23a, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@5371eee, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@cc5a604]],description=<null>]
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
  "jobId" : "88bb0765-871b-4327-bdab-d813ba5d9328"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@43ca719d[jobId=88bb0765-871b-4327-bdab-d813ba5d9328,userId=user01,status=FINISHED,startTime=1495467773454,endTime=1495467773454,opChain=uk.gov.gchq.gaffer.operation.OperationChain@44c4b647[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@528ee23a, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@5371eee, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@cc5a604]],description=<null>]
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
  "jobId" : "3c91566d-9e5a-40a8-af93-df92fbeb92d1"
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@1bb80c16[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@686412f8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4ec1d679[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2f63981b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7460e95d[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c5bc6fb[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@7c69bd17[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4f7941c1[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3c206372[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5e2e1613[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6f1e99c4[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6aecbaaf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@55e87f73[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7b586553[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@60930345[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6fa5f43a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@79a00d5a[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@416a8dc0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@391b3783[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@795f10be[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@ec0812[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@157d8142[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@5033df96[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@468bbf34[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@88487f3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@54a6f239[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1a275854[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@14e363b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@2dd992fe[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4e8d9a46[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6e488e3b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ec79227[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7f68bd63[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5d155762[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@770623ad[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5572c1c0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@6f4bfda8[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@18921964[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5e4f4a90[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1d70ec58[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@2de6e4e3[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@25379102[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@18844fe[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1b806abb[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@3b779f97[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@187aa8b5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@50b0eee4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@20628ba[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@34a14c0d[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@208520a2[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@9f38982[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ad790b3[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@64287ec0[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d21c2d7[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@780bf968[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1ebfacd2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@39461fbb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5a92453e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@7d7537bd[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ecfddfd[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@17fda258[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5f8ebe2c[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@b92a2bf[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6bd2a605[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@11473645[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3b12859f[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@258b4f18[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5b173722[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@734ac71b[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5c5b8a90[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@2357fd8c[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@419b60e3[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@64cc15d4[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64430cd7[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@78e4264e[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6262cdc9[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@668416e4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1add9b57[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@43520814[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@372a9932[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@71df8a05[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7aea04a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@54ef1a03[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@37effaa5[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@3aedc1ff[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@48339a18[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6420ae1f[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2cd24aec[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@786484b0[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2c5322fe[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@4d62213d[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@73d98757[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@365fdb53[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@277014c6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6bbbbb3f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@70233909[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@386ef11d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1f1f14f2[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@7d135285[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31842e9e[count=<java.lang.Integer>3]]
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
            "selection" : [ "DESTINATION", "count" ],
            "projection" : [ "score" ]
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
            "selection" : [ "VERTEX", "count" ],
            "projection" : [ "score" ]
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
uk.gov.gchq.gaffer.data.element.Edge@2a763c46[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@327433d6[score=<java.lang.Integer>6,count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@1ac8b4d1[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d039fd2[count=<java.lang.Integer>1]]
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
            "selection" : [ "DESTINATION", "count" ],
            "projection" : [ "score" ]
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
            "selection" : [ "VERTEX", "count" ],
            "projection" : [ "score" ]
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
uk.gov.gchq.gaffer.data.element.Entity@2942751d[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@41b6350b[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@11b98086[creatorId=user01,creatorId={"operations":[{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"},{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"}]},readAccessRoles=[read-user],writeAccessRoles=[write-user]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@37aeb78[vertex4]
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
uk.gov.gchq.gaffer.data.element.Entity@6ad29981[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@e3426a9[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3a7aaa12[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@748140c7[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@ae1d147[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@254fafdc[count=<java.lang.Integer>3]]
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
            "selection" : [ "DESTINATION", "count" ],
            "projection" : [ "score" ]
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
            "selection" : [ "VERTEX", "count" ],
            "projection" : [ "score" ]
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
uk.gov.gchq.gaffer.data.element.Entity@6c5059d8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6600642a[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@ee78f73[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6195e670[score=<java.lang.Integer>4,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@f65fd03[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6aa1f9f1[score=<java.lang.Integer>5,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@94e5883[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2f091a95[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@27f014a6[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a5ee4bb[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@512f3b33[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@36955e31[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@11e72961[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4cc16cda[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@641f30d2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@78e78eb6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@50631cea[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@17831d80[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@a873602[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ed19bda[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@69d4aa6[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@97d38e8[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@50ac7b3a[vertexuk.gov.gchq.gaffer.data.element.Entity@1d909646[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2651143b[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@18771498[vertexuk.gov.gchq.gaffer.data.element.Edge@2b31d907[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@320a4881[count=<java.lang.Integer>2]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1cd46237[vertexuk.gov.gchq.gaffer.data.element.Edge@3c2776e1[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@19fb7983[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@7955647d[vertexuk.gov.gchq.gaffer.data.element.Edge@46af74ba[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@41b892f0[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@3cddc25[vertexuk.gov.gchq.gaffer.data.element.Edge@516936ad[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6c5e929e[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6974a2f7[vertexuk.gov.gchq.gaffer.data.element.Entity@4b57708[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1c71e56d[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@4235e1f[vertexuk.gov.gchq.gaffer.data.element.Edge@488c2776[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@67ae0458[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@74e7cf4d[vertexuk.gov.gchq.gaffer.data.element.Edge@6a2aa468[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@433499cc[count=<java.lang.Integer>1]]]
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
uk.gov.gchq.gaffer.data.element.Entity@fa5fff2[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@654bb2f4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@45a0f263[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@512ca926[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7156869e[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@49325652[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@b4386fd[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f927b2a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7ab57830[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21ee21f2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@368d3f5c[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1aea598c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4bcfd619[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1b7e8f23[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@445624cf[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@c3833f0[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@61f3c933[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@393e1704[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@60571a7b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ef7191a[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@71b2e3a6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@38fd5ca3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@60210d05[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5628e7d2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@30618162[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@622bdb89[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@a8abbec[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1b0dcb18[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@275b338a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1b90537b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@441ade3e[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@313a98ae[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@1652af77[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2ca4717b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@d9cce07[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@bc3cd40[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@8e9e258[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c97597[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6c4e7f9f[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7972069b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3e4ed0cf[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@72e76f5c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@6dca5418[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@465d1e4[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4c65b10f[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5b1ba50[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@7b7d5a51[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4e3f60b8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4cc70db1[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a1f4802[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3ba120c2[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@e2eadae[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7a70835f[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a7f9b4b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@186a19f6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@63528488[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1d4699c6[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4bb5fce6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@358f9cf[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@74d94be8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5d78741c[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@39cef199[count=<java.lang.Integer>1]]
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




