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
uk.gov.gchq.gaffer.data.GroupCounts@698019ce[entityGroups={entity=5},edgeGroups={edge=6},limitHit=false]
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
uk.gov.gchq.gaffer.data.GroupCounts@6ea9e1f9[entityGroups={entity=2},edgeGroups={edge=3},limitHit=true]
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
uk.gov.gchq.gaffer.data.element.Entity@39536af3[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@63a442a2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@56721988[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2aa7e213[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3fd7629a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f119bc0[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@79e97bf3[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6c4bb9a7[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@680cc506[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5b708c5c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@69745222[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@58c3582a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@566982c1[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@9a4e63c[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@428a4068[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@ca521b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1a2fb749[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34942736[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@248da8cc[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@76056ccc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@11f708ba[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4cf3025[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@6b3279e6[jobId=5d8dff8f-3b91-4a8b-b54d-8dbfed85ef48,userId=user01,status=RUNNING,startTime=1495049145751,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@39e82dbd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@445b6cbd, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@60af576d, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@6af8cbf4, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@128596d3]],description=<null>]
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
    "jobId" : "5d8dff8f-3b91-4a8b-b54d-8dbfed85ef48",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@5413f7f[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@24b60351[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2b8b7cde[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d6f3595[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@31594f80[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@25e17e71[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@55fc8b9f[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@117bcf28[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3a451672[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d197d05[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@737e9dbb[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@42ec0595[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@50087d3c[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@66cfd36d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@61db094a[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@43397849[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@50cb1c8f[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4887e940[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@712f3843[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79dced1f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@717bb9cf[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6419349[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@41bb0a0[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1777036d[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@34f708d9[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b5db81b[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@529a8760[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7d599a35[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@71e4e487[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@171f17c0[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@11b833c4[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@20818bf4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@761783bf[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@19592baa[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4ebd01f3[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@44674989[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@75f3e52[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@37113ea6[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1105032e[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6fd02b86[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@11833580[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2f59dd18[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@167cb7ae[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@789e22fc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@fffa36e[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@319200ec[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@44fe0a9[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5f88bb58[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2d1e8714[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@c2a773b[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@771b84bf[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d53b37f[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@34acafe6[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6be095e7[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@40f5ca58[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@304d5172[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@61cf0b02[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@e6ff571[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@60a659ee[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3aba5249[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@23b4c907[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5201747d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@3a3efa[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@687a0cae[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@6d030c57[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@34f82f16[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@4887af38[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2397324[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@31dd9238[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6483c565[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@110858a2[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@58e1a9f4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@570bc82[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7fa2e9a4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2c3c73ba[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@79c7c1c0[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7953e6d6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1154df91[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5ebadfa2[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@19b4dc74[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7fb7fcc2[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@48a81cf2[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@40679d8a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7f0fae8e[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@3f1e0c41[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3759d8dc[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@4b2e8870[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@49d72445[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@23162b2b[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5664ff62[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@18c41638[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1068af6f[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@45297f28[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@35dbd342[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@b69fdd2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7a8990e3[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@745770a5[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1f7dfcae[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@5bbe15fe[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d8698e2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@229b1faf[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@52f31fde[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@7949e19b[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@205137d8[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5a4d221a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@108adb62[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@2679a5d1[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@fbfa931[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@3c51172e[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7a468a0d[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@117affb9[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@63fe2a86[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@57a2a9b0[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@19fa47ab[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@5fbbe41a[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4d835f71[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@fae8058[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@44225919[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@4439feb3[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13964992[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@6841a7f8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3efdd178[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@353a7c72[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1441799e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@715a7289[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21fc0bcb[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@47c33a6a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@58d12685[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@7a3dd92c[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3b5e27f3[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@65904a98[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34a4ada1[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@20c4f6a0[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6aef2cf4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@dcc6fbb[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1c941206[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@7f9fc46a[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@fa62225[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6066628f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d241f1b[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@4017394b[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@51fd5ee4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@b7f2c13[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a89c4dd[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject1@51a0d5e9[a=6,c=1]
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject2@7c05e04c[a=5,b=6,c=1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@348cf011[vertex3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@7b9fbe0d[vertex4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@234b38bc[vertex5]
uk.gov.gchq.gaffer.operation.data.EntitySeed@77498abb[vertex1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@28643e7d[vertex3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@28958def[vertex4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@29edb39e[vertex5]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@281fce82[vertex3]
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
uk.gov.gchq.gaffer.data.element.Entity@521caaac[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4fbbc684[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@6214b8eb[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5f0c6e35[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@68f2e6b2[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@796c92ce[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@3e78bee8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23902d4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7d81b357[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@60e6a4cb[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1b92c9c1[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@517747c5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@211c4db7[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@740965a3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@79587622[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@127a4fa3[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5148d9ae[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6e539a59[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@548008d7[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@14c742b3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@3d57c2c[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7126af5d[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@221ff448[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6e5243f1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@b18d302[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3a835c86[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@67e3422a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1b52c8ec[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@561f9847[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@76d8996e[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@14720e16[jobId=daf744db-c732-4524-8567-61ac12d278a5,userId=user01,status=FINISHED,startTime=1495049145931,endTime=1495049146019,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2987a02d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@5b61c759, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@1bafd507, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@340fa93d, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@201de159, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@7593a10c, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@10f14554, uk.gov.gchq.gaffer.operation.impl.export.GetExports@59fe4036]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3ffa3a60[jobId=04878bb2-2a79-4a25-9a9f-08486b0c2069,userId=user01,status=FINISHED,startTime=1495049132916,endTime=1495049132933,opChain=uk.gov.gchq.gaffer.operation.OperationChain@be68757[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@7d446ed1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1736cdf3[jobId=ccb6b24d-bb83-4e70-b19d-33d14ef81467,userId=user01,status=FINISHED,startTime=1495049126698,endTime=1495049126699,opChain=uk.gov.gchq.gaffer.operation.OperationChain@345f69f3[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@50de186c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2772cd97[jobId=25e6a6c3-f133-44c4-ad57-40582070a99d,userId=user01,status=FINISHED,startTime=1495049146325,endTime=1495049146325,opChain=uk.gov.gchq.gaffer.operation.OperationChain@db1f83[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@196bae1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@67e75eb9[jobId=4b24ccf7-9ef8-49c5-9d11-0eb2ff124e04,userId=user01,status=FINISHED,startTime=1495049145363,endTime=1495049145363,opChain=uk.gov.gchq.gaffer.operation.OperationChain@47dd49bd[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@2e090e3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6893bb5[jobId=fb38fe03-7dc5-434d-a58a-e0bea8f7929f,userId=user01,status=FINISHED,startTime=1495049126558,endTime=1495049126559,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1672fe87[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5026735c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@159f32a9[jobId=c3f399e3-0689-4eb3-96b3-a2c64431653a,userId=user01,status=FINISHED,startTime=1495049127202,endTime=1495049127210,opChain=uk.gov.gchq.gaffer.operation.OperationChain@22d7b4f8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@149dd36b, uk.gov.gchq.gaffer.operation.impl.add.AddElements@38831718]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7bd83340[jobId=76b4b5d4-bb51-4018-9d86-872823e10219,userId=user01,status=FINISHED,startTime=1495049132935,endTime=1495049133021,opChain=uk.gov.gchq.gaffer.operation.OperationChain@70f02c32[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobResults@62010f5c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5aa0209d[jobId=dd064020-2e3f-41f2-a385-ae3cae03d15a,userId=user01,status=FINISHED,startTime=1495049126555,endTime=1495049126558,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6676f6a0[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@7cbd9d24]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@288ee48e[jobId=3697a623-8c37-4857-b88a-b90a73c3bef0,userId=user01,status=FINISHED,startTime=1495049146228,endTime=1495049146228,opChain=uk.gov.gchq.gaffer.operation.OperationChain@185eee30[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7d3e1e36]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3eead1c3[jobId=9a7b140c-1200-4604-a304-d74bc2f6f6f3,userId=UNKNOWN,status=FINISHED,startTime=1495049139406,endTime=1495049139407,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7e2e0b34[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2c591408, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4551aa4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@15bbfcef[jobId=7c5daab7-d966-4110-acc3-f53879f0bae7,userId=user01,status=FINISHED,startTime=1495049132809,endTime=1495049132809,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5b367418[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@36060e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79dd9e8b[jobId=04f2b860-ba03-4b9f-8c57-4688eb820ed0,userId=user01,status=FINISHED,startTime=1495049132366,endTime=1495049132374,opChain=uk.gov.gchq.gaffer.operation.OperationChain@51a9ad5e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@5f20155b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@43a5f0c3[jobId=723bdff5-c6aa-4381-8947-c062337ee6b7,userId=user01,status=FINISHED,startTime=1495049134530,endTime=1495049134531,opChain=uk.gov.gchq.gaffer.operation.OperationChain@a77614d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4fd4cae3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4b7c50fc[jobId=b74e9938-c821-4b86-8c36-13388fd0a8a1,userId=user01,status=FINISHED,startTime=1495049146463,endTime=1495049146463,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2496f03b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@227f5d72]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@18da84e2[jobId=0bd69269-7959-44a2-80ce-e50966754b13,userId=user01,status=FINISHED,startTime=1495049127307,endTime=1495049127309,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ff684e1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@23aa363a, uk.gov.gchq.gaffer.operation.impl.get.GetElements@5ef6ae06, uk.gov.gchq.gaffer.operation.impl.get.GetElements@55dfebeb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@52cc5f92[jobId=998a09e3-a629-4d23-a47b-d994b7c040d2,userId=user01,status=FINISHED,startTime=1495049134358,endTime=1495049134360,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5829e4f4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@4218500f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@27e12344[jobId=7ff4d0c7-8f6b-4038-9647-ccdd4257125b,userId=UNKNOWN,status=FINISHED,startTime=1495049140646,endTime=1495049140647,opChain=uk.gov.gchq.gaffer.operation.OperationChain@426792b1[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@6ad9cc6d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6f982340]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@453cebb7[jobId=403ce80c-35d3-4e82-b3b0-cec24d4ad4a8,userId=UNKNOWN,status=FINISHED,startTime=1495049145594,endTime=1495049145594,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3aeda973[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5bab7498, uk.gov.gchq.gaffer.operation.impl.add.AddElements@79047cd3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@19ce4c84[jobId=b18180f0-7bfe-4134-8554-b6ad5d49047c,userId=UNKNOWN,status=FINISHED,startTime=1495049139908,endTime=1495049139909,opChain=uk.gov.gchq.gaffer.operation.OperationChain@422decda[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@17f3d5e2, uk.gov.gchq.gaffer.operation.impl.add.AddElements@50ef69d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@47f0ba86[jobId=f7bea5f8-7896-4482-a8c4-ffcf20eed84d,userId=user01,status=FINISHED,startTime=1495049126385,endTime=1495049126393,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4bbf6d0e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@30b6ffe0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7a37ff60[jobId=e2ab8888-e2f7-4072-959b-a0ab37d7e7aa,userId=UNKNOWN,status=FINISHED,startTime=1495049140460,endTime=1495049140461,opChain=uk.gov.gchq.gaffer.operation.OperationChain@10048bd9[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7bd5bb91, uk.gov.gchq.gaffer.operation.impl.add.AddElements@41cd93f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2b3f7953[jobId=474a4b28-16bb-4f02-84d3-ff378db937be,userId=user01,status=FINISHED,startTime=1495049132337,endTime=1495049132363,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5c86dbc5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@461ad730, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4ee203eb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@670e0542[jobId=a753c462-708a-4014-92eb-e98ea817709a,userId=user01,status=FINISHED,startTime=1495049132689,endTime=1495049132702,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1e44b638[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@7393222f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@babafc2]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@570ef6fe[jobId=0eab5cd1-4b67-4ca8-bc22-3090b69270a8,userId=user01,status=FINISHED,startTime=1495049127425,endTime=1495049127430,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3700ec9c[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2002348, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5911e990]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6b41206d[jobId=9fd84bd4-0f1c-410d-b094-44f434e20993,userId=UNKNOWN,status=FINISHED,startTime=1495049146559,endTime=1495049146560,opChain=uk.gov.gchq.gaffer.operation.OperationChain@28157c1d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@656dc2b9, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5e68de42]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@15e85213[jobId=1a32d666-de21-40e0-8563-4eccd8f71990,userId=user01,status=FINISHED,startTime=1495049127065,endTime=1495049127066,opChain=uk.gov.gchq.gaffer.operation.OperationChain@48e92c5c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2e1ef60]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@454d541c[jobId=e2319bd1-a59d-4517-8d84-bc1eb1faddc4,userId=user01,status=FINISHED,startTime=1495049126814,endTime=1495049126815,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4716be8b[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1fc32e4f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@527e7de2[jobId=a11d1e09-cc4e-4a29-bd96-6716f0805468,userId=user01,status=FINISHED,startTime=1495049134515,endTime=1495049134516,opChain=uk.gov.gchq.gaffer.operation.OperationChain@611f8234[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@7bb3a9fe]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@72e7d855[jobId=18e2aaf8-8b72-4626-8b46-6c253233c150,userId=user01,status=FINISHED,startTime=1495049127569,endTime=1495049129906,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7c1e2a2d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@333dd51e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@52d645b1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@76353745[jobId=5931c798-28cf-4930-a732-35bb3065b4ac,userId=UNKNOWN,status=FINISHED,startTime=1495049140549,endTime=1495049140550,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6f07db50[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@409a9400, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2575b373]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2a227ea5[jobId=5d2acec3-ba2d-40c8-aeeb-91baa59231e2,userId=UNKNOWN,status=FINISHED,startTime=1495049139594,endTime=1495049139595,opChain=uk.gov.gchq.gaffer.operation.OperationChain@30ab9b0d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2b1a52b4, uk.gov.gchq.gaffer.operation.impl.add.AddElements@69587ec9]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@254874d0[jobId=1b2bd826-668f-4063-824c-d451df12cee1,userId=user01,status=FINISHED,startTime=1495049127210,endTime=1495049127211,opChain=uk.gov.gchq.gaffer.operation.OperationChain@142269f2[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@331acdad]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a0a29d1[jobId=775e894b-0051-44bc-b6b6-470bb30a85a6,userId=user01,status=FINISHED,startTime=1495049134499,endTime=1495049134515,opChain=uk.gov.gchq.gaffer.operation.OperationChain@64a8c844[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@3f6db3fb, uk.gov.gchq.gaffer.operation.impl.add.AddElements@52de51b6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2bbac41f[jobId=c1d8d052-0269-44de-b9ef-06bbf72e47fa,userId=user01,status=FINISHED,startTime=1495049127289,endTime=1495049127290,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6b8d96d9[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@69653e16]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6753844d[jobId=4da0c334-cda8-41a7-b050-ed71bee9549b,userId=user01,status=FINISHED,startTime=1495049127301,endTime=1495049127302,opChain=uk.gov.gchq.gaffer.operation.OperationChain@550a1967[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@2a640157]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4dcbeab0[jobId=1e3c06ce-a023-4aac-9600-f9de3d45ac99,userId=UNKNOWN,status=FINISHED,startTime=1495049146320,endTime=1495049146321,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3078e361[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@134f5770, uk.gov.gchq.gaffer.operation.impl.add.AddElements@25878fd6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f0e2c8e[jobId=1b8b0d68-d599-4653-86ad-a750e640edd7,userId=user01,status=FINISHED,startTime=1495049146459,endTime=1495049146460,opChain=uk.gov.gchq.gaffer.operation.OperationChain@170a7293[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@3f565d78]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@47fa4c96[jobId=85072644-21df-4fa5-92f5-da82b00db161,userId=UNKNOWN,status=FINISHED,startTime=1495049140196,endTime=1495049140197,opChain=uk.gov.gchq.gaffer.operation.OperationChain@79238d14[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@16d337f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@8394219]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57a757ed[jobId=a5a91df7-59c7-4098-bb31-9d50de496f15,userId=UNKNOWN,status=FINISHED,startTime=1495049140857,endTime=1495049140858,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5173b584[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@99bfe14, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4b7a64ca]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@28996540[jobId=91d5eaeb-9694-4f3f-a8f9-502c1b01e742,userId=UNKNOWN,status=FINISHED,startTime=1495049139721,endTime=1495049139723,opChain=uk.gov.gchq.gaffer.operation.OperationChain@150a7e0[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@35884aff, uk.gov.gchq.gaffer.operation.impl.add.AddElements@6c3c2718]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1db9283[jobId=f084a1bf-88c1-485f-a7e5-71d2b468470d,userId=user01,status=FINISHED,startTime=1495049134274,endTime=1495049134284,opChain=uk.gov.gchq.gaffer.operation.OperationChain@59d2400d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@75cd8043]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5fe2867d[jobId=3e6be13d-6a81-4960-86a2-7593bbdd5785,userId=user01,status=FINISHED,startTime=1495049145597,endTime=1495049145693,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5296c6aa[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@f94cd11, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@2f33a7c9, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@15091131, uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@71ce26ac]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5a4477c8[jobId=7afe5cf1-5876-43a6-9676-4d4fd9b3648f,userId=publicUser,status=FINISHED,startTime=1495049132406,endTime=1495049132408,opChain=uk.gov.gchq.gaffer.operation.OperationChain@490caf5f[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6337c201]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@27a3caa3[jobId=3aa9d2c7-5e18-49e3-9059-15775a23bd45,userId=user01,status=FINISHED,startTime=1495049126819,endTime=1495049126822,opChain=uk.gov.gchq.gaffer.operation.OperationChain@632ceb35[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@1c93f6e1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7366081e[jobId=eff16f73-9ddd-4b5e-a57e-dca4e83e7019,userId=UNKNOWN,status=FINISHED,startTime=1495049140368,endTime=1495049140369,opChain=uk.gov.gchq.gaffer.operation.OperationChain@17e23aa8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@272193ee, uk.gov.gchq.gaffer.operation.impl.add.AddElements@51d38c91]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@17480386[jobId=0bd92f41-7c67-4ce2-9baf-ae4b07225a2e,userId=UNKNOWN,status=FINISHED,startTime=1495049139120,endTime=1495049139121,opChain=uk.gov.gchq.gaffer.operation.OperationChain@19369afb[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@63925c05, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3a7fd90a]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5c2943f6[jobId=fd409fa1-3bfc-47db-aa94-d89cbedf4f17,userId=user01,status=FINISHED,startTime=1495049134773,endTime=1495049134777,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3e134896[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@72ba28ee]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1bb8d7a[jobId=e9c68fe5-1e30-48fc-a5cd-7b88bf3f7692,userId=user01,status=FINISHED,startTime=1495049127080,endTime=1495049127084,opChain=uk.gov.gchq.gaffer.operation.OperationChain@388526fb[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@21a21c64]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@36c3baac[jobId=975c3ea5-2ee6-401e-91bc-e8f372c9d84a,userId=UNKNOWN,status=FINISHED,startTime=1495049141636,endTime=1495049141637,opChain=uk.gov.gchq.gaffer.operation.OperationChain@179d0438[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@87ffc8f, uk.gov.gchq.gaffer.operation.impl.add.AddElements@12252194]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@356e12d6[jobId=57db527c-e143-493f-92cc-445fb104b6ab,userId=user01,status=FINISHED,startTime=1495049146323,endTime=1495049146324,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7920248b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@162dda14]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f1593b5[jobId=c0d3e4d1-27ff-459c-8cdd-576906eb6f98,userId=user01,status=FINISHED,startTime=1495049145493,endTime=1495049145495,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4b91aa21[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@22b694f4, uk.gov.gchq.gaffer.operation.impl.CountGroups@27f9d896]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@75dc76d3[jobId=4cc6c10d-88ef-4790-b964-f5f1e932f5e0,userId=UNKNOWN,status=FINISHED,startTime=1495049140006,endTime=1495049140007,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4270d80f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4046e87d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@34b30bad]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@78b850b2[jobId=0196c63b-2ca4-4f60-8824-c99da3d3f195,userId=user01,status=FINISHED,startTime=1495049126564,endTime=1495049126565,opChain=uk.gov.gchq.gaffer.operation.OperationChain@9573584[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@3370f42]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41f77bd4[jobId=436a3b07-735f-4e31-98c3-3c4251eb68c3,userId=user01,status=FINISHED,startTime=1495049134919,endTime=1495049134945,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2b9b7f1f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@264c5d07, uk.gov.gchq.gaffer.operation.impl.add.AddElements@847f3e7]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79b31871[jobId=01325289-527d-4d7f-a6c4-761086cf2c21,userId=UNKNOWN,status=FINISHED,startTime=1495049139214,endTime=1495049139215,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7f182c24[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@44b9f6c9, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3df3a9f8]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@772268d3[jobId=eb887f94-1ff6-42c5-81a6-bcf493b56256,userId=UNKNOWN,status=FINISHED,startTime=1495049146120,endTime=1495049146121,opChain=uk.gov.gchq.gaffer.operation.OperationChain@72109dac[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1302e125, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3b282978]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@cf3c1d4[jobId=abbf76f4-ef91-45b9-9756-95c1eca1b0b0,userId=UNKNOWN,status=FINISHED,startTime=1495049140103,endTime=1495049140104,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5140f549[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@4407991d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@741a0b56]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1ddc0fa2[jobId=9a96eae0-2d57-4036-8553-ffc2684546a1,userId=UNKNOWN,status=FINISHED,startTime=1495049146225,endTime=1495049146226,opChain=uk.gov.gchq.gaffer.operation.OperationChain@52270d9d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@31a6b78c, uk.gov.gchq.gaffer.operation.impl.add.AddElements@393774c9]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@69a151a3[jobId=cfabc6d5-fa14-4a91-8fa3-4793cfae8103,userId=UNKNOWN,status=FINISHED,startTime=1495049140282,endTime=1495049140283,opChain=uk.gov.gchq.gaffer.operation.OperationChain@531d59a9[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@6f2b9d66, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3b9b658f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@49e3e475[jobId=ea64d382-d960-4b17-a9e4-3a1c13f9c182,userId=user01,status=FINISHED,startTime=1495049146131,endTime=1495049146135,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4b165c64[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@1ed091be, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@30c2ef0f, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@1c3a448f, uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6536de10, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@7f71ee69, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@586ccc1f, uk.gov.gchq.gaffer.operation.impl.export.GetExports@163cf5a1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57d7a6ef[jobId=aa3605bc-8890-4c86-81cf-549c8d17681e,userId=user01,status=FINISHED,startTime=1495049134179,endTime=1495049134273,opChain=uk.gov.gchq.gaffer.operation.OperationChain@10289886[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5c86dbc5, uk.gov.gchq.gaffer.operation.impl.add.AddElements@461ad730]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7fcd525c[jobId=62bfaec6-930d-4c1e-a4a9-563f909665b7,userId=user01,status=RUNNING,startTime=1495049146655,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@72421f6a[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@12a68791]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@a5a3132[jobId=3e8efe03-33b9-4d76-b6e8-2918a81ec990,userId=user01,status=FINISHED,startTime=1495049126368,endTime=1495049126383,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1a5b6f42[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@5038d0b5]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@30dddd0b[jobId=9e53556e-181d-4b62-8446-47b016215b47,userId=user01,status=FINISHED,startTime=1495049132702,endTime=1495049132799,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bc407fd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@291f18, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@17d88132]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@585ff152[jobId=fd22f92a-9a4d-406b-93a4-4532496cddda,userId=user01,status=FINISHED,startTime=1495049145460,endTime=1495049145491,opChain=uk.gov.gchq.gaffer.operation.OperationChain@472f46db[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2ebf875d, uk.gov.gchq.gaffer.operation.impl.CountGroups@67549058]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@60c12b3e[jobId=60093080-acaf-4355-b14a-dae6cf3e96a4,userId=user01,status=FINISHED,startTime=1495049145843,endTime=1495049145921,opChain=uk.gov.gchq.gaffer.operation.OperationChain@c56126e[operations=[uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport@42f505b]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5b67223f[jobId=4397e07d-cad3-423e-9b8e-75425a3610bf,userId=UNKNOWN,status=FINISHED,startTime=1495049146654,endTime=1495049146654,opChain=uk.gov.gchq.gaffer.operation.OperationChain@59757da0[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5e3328e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@68511aa1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2a6d1c35[jobId=b09a863d-182d-4d7a-935c-85516cbdde2e,userId=UNKNOWN,status=FINISHED,startTime=1495049139305,endTime=1495049139307,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7cb70671[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@55bc4134, uk.gov.gchq.gaffer.operation.impl.add.AddElements@290f5bf1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4a8e291f[jobId=b26a5e55-0eac-4815-ae58-4f8633d143b1,userId=user01,status=FINISHED,startTime=1495049126930,endTime=1495049126932,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7a1234bf[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@2f62ea70, uk.gov.gchq.gaffer.operation.impl.get.GetElements@24ba9639, uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects@38aa816f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@20041e7f[jobId=234abac6-300d-47dc-85bb-623833715318,userId=user01,status=FINISHED,startTime=1495049127059,endTime=1495049127064,opChain=uk.gov.gchq.gaffer.operation.OperationChain@42039326[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@33308786, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4f9a2c08]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7b8c68ec[jobId=79176e12-c45a-45a7-9477-502ad5ba5de9,userId=user01,status=FINISHED,startTime=1495049127073,endTime=1495049127074,opChain=uk.gov.gchq.gaffer.operation.OperationChain@53de625d[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@535779e4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2567d713[jobId=05fe455b-d6d5-42fb-bebb-673821e828a8,userId=user01,status=FINISHED,startTime=1495049134971,endTime=1495049134972,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4339e0de[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@153cd6bb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@4c318425[jobId=691c4ca4-fbdb-47a9-b1d7-e50371a75c86,userId=user01,status=FINISHED,startTime=1495049146470,endTime=1495049146471,opChain=uk.gov.gchq.gaffer.operation.OperationChain@53ed7e81[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@9866ce0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@716989a3[jobId=32376d63-4908-4f50-aef3-d3383792832f,userId=user01,status=FINISHED,startTime=1495049146565,endTime=1495049146566,opChain=uk.gov.gchq.gaffer.operation.OperationChain@67ccede8[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@64435a28]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e9ad471[jobId=ac6fd254-21ae-4d8e-8f53-7c17026880ae,userId=user01,status=FINISHED,startTime=1495049134945,endTime=1495049134946,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7a904f32[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@2b59501e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6126c813[jobId=ac0715b0-c517-49d1-92f6-3635c581a277,userId=user01,status=FINISHED,startTime=1495049146123,endTime=1495049146126,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4804bf97[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@329d2c06, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@bbb8e85, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@1c80973c, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@71957b3c]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1e6dd63b[jobId=7ea317a2-8817-49ea-87c1-ceab5c277206,userId=user01,status=FINISHED,startTime=1495049126703,endTime=1495049126705,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6bc407fd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@291f18]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6711dd05[jobId=e5e31197-00e6-407b-876b-abf9ebef2144,userId=UNKNOWN,status=FINISHED,startTime=1495049141407,endTime=1495049141408,opChain=uk.gov.gchq.gaffer.operation.OperationChain@20b9dc53[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@2935c968, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7b0b55ad]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@75163d1[jobId=ee0cffe9-4147-4832-9cac-c5dd796b2ff0,userId=UNKNOWN,status=FINISHED,startTime=1495049145451,endTime=1495049145452,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7eeb64c2[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@50c49acc, uk.gov.gchq.gaffer.operation.impl.add.AddElements@208328e3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@530d235d[jobId=72bc78cb-b9ff-41d1-9eb1-6a4a00c3c8ae,userId=UNKNOWN,status=FINISHED,startTime=1495049141298,endTime=1495049141299,opChain=uk.gov.gchq.gaffer.operation.OperationChain@638c2bd9[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@60d1bf43, uk.gov.gchq.gaffer.operation.impl.add.AddElements@3209e3de]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@78aba3c2[jobId=263a0ec2-5847-49bd-b1f7-5e2e96864507,userId=UNKNOWN,status=FINISHED,startTime=1495049140965,endTime=1495049140966,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1a3e48ed[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@5c536b2e, uk.gov.gchq.gaffer.operation.impl.add.AddElements@357d5c80]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6be0612[jobId=5ab3d08d-f1ce-4653-ad16-dd77da12b680,userId=privateUser,status=FINISHED,startTime=1495049132419,endTime=1495049132420,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7674b62c[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@19e7a160]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1dfa8699[jobId=a1702010-1ef2-499b-b495-f513d3827bad,userId=user01,status=FINISHED,startTime=1495049134349,endTime=1495049134350,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2c7b5824[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@302a07d]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@558be00b[jobId=a06f9610-c8d5-4d1a-9e59-871266dd6c1f,userId=user01,status=FINISHED,startTime=1495049132703,endTime=1495049132703,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3697186[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@1583741e]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25a7388f[jobId=c44b0f23-9ce1-4c75-a076-c8e007906f8b,userId=user01,status=FINISHED,startTime=1495049134731,endTime=1495049134732,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3fbfa96[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@6569dded]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@27373ab5[jobId=5d8dff8f-3b91-4a8b-b54d-8dbfed85ef48,userId=user01,status=FINISHED,startTime=1495049145751,endTime=1495049145841,opChain=uk.gov.gchq.gaffer.operation.OperationChain@39e82dbd[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@445b6cbd, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@60af576d, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@6af8cbf4, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@128596d3]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@535f34bf[jobId=f3b816c7-fc9d-4016-b161-9b8bbcd662f1,userId=user01,status=FINISHED,startTime=1495049127431,endTime=1495049127455,opChain=uk.gov.gchq.gaffer.operation.OperationChain@fc258b1[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@6ff65192, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@2dd80673, uk.gov.gchq.gaffer.operation.impl.output.ToVertices@4af0df05, uk.gov.gchq.gaffer.operation.impl.output.ToEntitySeeds@57ea113a, uk.gov.gchq.gaffer.operation.impl.get.GetElements@acdb094, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@674bd420, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@2b0f373b, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@2ceb80a1]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1a58ae03[jobId=3ff0adae-eb65-4d2a-a484-6e333cc0237c,userId=user01,status=FINISHED,startTime=1495049134659,endTime=1495049134731,opChain=uk.gov.gchq.gaffer.operation.OperationChain@1133ec6e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@355e34c7, uk.gov.gchq.gaffer.operation.impl.add.AddElements@54709809]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@52ebc79[jobId=bc59e9aa-e9e1-406e-aade-551667f58526,userId=UNKNOWN,status=FINISHED,startTime=1495049141074,endTime=1495049141075,opChain=uk.gov.gchq.gaffer.operation.OperationChain@585670a5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@704d01a8, uk.gov.gchq.gaffer.operation.impl.add.AddElements@747af665]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@3d2fb83[jobId=72956dc0-14bb-4998-b87e-019b2a34a0ec,userId=UNKNOWN,status=FINISHED,startTime=1495049140740,endTime=1495049140741,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6d58674f[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@18a740b6, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5483015]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@10d99efb[jobId=952cae0c-dedc-47a1-b109-4d2c805281b6,userId=user01,status=FINISHED,startTime=1495049134979,endTime=1495049134979,opChain=uk.gov.gchq.gaffer.operation.OperationChain@21ac5eb4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@52d6cd34]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@6cd0edc[jobId=54cc0429-493f-433c-adc1-6971cf43c881,userId=UNKNOWN,status=FINISHED,startTime=1495049146456,endTime=1495049146456,opChain=uk.gov.gchq.gaffer.operation.OperationChain@3552013e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@6eab3422, uk.gov.gchq.gaffer.operation.impl.add.AddElements@31d731d4]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@c26bf2f[jobId=cc90c5b8-eae5-4491-8746-7d68746dc6a0,userId=UNKNOWN,status=FINISHED,startTime=1495049138974,endTime=1495049139001,opChain=uk.gov.gchq.gaffer.operation.OperationChain@cd0c71e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@201c808d, uk.gov.gchq.gaffer.operation.impl.add.AddElements@67e8b62f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1f0c4001[jobId=a4e60689-0db2-4bb1-bda4-22c4a85e7fea,userId=user01,status=FINISHED,startTime=1495049146561,endTime=1495049146561,opChain=uk.gov.gchq.gaffer.operation.OperationChain@421be437[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@416d8dfd]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@ad29989[jobId=8f7473e2-cfc5-4adc-8392-d9c1ab63692c,userId=user01,status=FINISHED,startTime=1495049146128,endTime=1495049146130,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4050889a[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@30d569d9, uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet@14bc276c, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@7cc6551b, uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport@38960641]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@26f698d8[jobId=ff1a9102-f3a1-4916-875a-60a60ed85d99,userId=UNKNOWN,status=FINISHED,startTime=1495049139810,endTime=1495049139811,opChain=uk.gov.gchq.gaffer.operation.OperationChain@10163670[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@451ee4a1, uk.gov.gchq.gaffer.operation.impl.add.AddElements@30d3e6da]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@790112b3[jobId=794543db-3c9b-4833-a37d-7b8d1fdb9d80,userId=user01,status=FINISHED,startTime=1495049126926,endTime=1495049126929,opChain=uk.gov.gchq.gaffer.operation.OperationChain@ab7395e[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@50d13246, uk.gov.gchq.gaffer.operation.impl.add.AddElements@2bd08376]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@25f3752e[jobId=b36c70d4-b00d-489e-bd9a-caf28bb5a794,userId=user01,status=FINISHED,startTime=1495049126811,endTime=1495049126814,opChain=uk.gov.gchq.gaffer.operation.OperationChain@74589991[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@146dfe6]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@1c957978[jobId=9037e699-f912-4ed8-bee2-6d22afb4ba04,userId=user01,status=FINISHED,startTime=1495049132915,endTime=1495049132915,opChain=uk.gov.gchq.gaffer.operation.OperationChain@481ba2cf[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@46b61c56]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@eb7126a[jobId=96cad9c5-8ce2-48d9-982e-14f4a533ab76,userId=user01,status=FINISHED,startTime=1495049127294,endTime=1495049127295,opChain=uk.gov.gchq.gaffer.operation.OperationChain@758705fa[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@ebaa6cb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@7f520d85[jobId=71e99072-4c15-41e1-82e4-308219a142de,userId=UNKNOWN,status=FINISHED,startTime=1495049139502,endTime=1495049139504,opChain=uk.gov.gchq.gaffer.operation.OperationChain@4fe38779[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@13a7d728, uk.gov.gchq.gaffer.operation.impl.add.AddElements@4578b8cb]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@41365d44[jobId=21cd2180-caa2-4831-ba25-1af2d5fc3316,userId=user01,status=FINISHED,startTime=1495049146231,endTime=1495049146231,opChain=uk.gov.gchq.gaffer.operation.OperationChain@25dff0f8[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1b67461f]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@76dfb2a3[jobId=02193c55-917b-4561-ad7e-54f81e0ef1e1,userId=UNKNOWN,status=FINISHED,startTime=1495049145344,endTime=1495049145344,opChain=uk.gov.gchq.gaffer.operation.OperationChain@60cf7e65[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@76158d34, uk.gov.gchq.gaffer.operation.impl.add.AddElements@7548e075]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@404dca50[jobId=df0218cc-a6b2-4a39-970a-7df6f3fb4c79,userId=UNKNOWN,status=FINISHED,startTime=1495049141187,endTime=1495049141188,opChain=uk.gov.gchq.gaffer.operation.OperationChain@451ec36d[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@32d5f0be, uk.gov.gchq.gaffer.operation.impl.add.AddElements@5c431a04]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@2f9cd9f9[jobId=f52681ed-6e92-43b1-9bce-7d2c719fac3a,userId=UNKNOWN,status=FINISHED,startTime=1495049141533,endTime=1495049141533,opChain=uk.gov.gchq.gaffer.operation.OperationChain@649d9cc5[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@51474bb1, uk.gov.gchq.gaffer.operation.impl.add.AddElements@76f099c0]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@5cb36d33[jobId=bc4888a2-7fd4-4b55-98a9-550f7f50d6f9,userId=user01,status=FINISHED,startTime=1495049126696,endTime=1495049126698,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7922d892[operations=[uk.gov.gchq.gaffer.operation.impl.add.AddElements@457c9034]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@57f286ac[jobId=eae727d4-080b-4862-93e9-bea20e651980,userId=user01,status=FINISHED,startTime=1495049134760,endTime=1495049134760,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6a74d228[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@349d0836]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@79c3d948[jobId=ba8fff72-ffba-460f-9211-c46f7ab583f0,userId=user01,status=FINISHED,startTime=1495049129928,endTime=1495049129974,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5f5ab1ad[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@4d99d7ac, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@23358a67, uk.gov.gchq.gaffer.operation.impl.output.ToSet@5ed84d6d, uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds@548548c2, uk.gov.gchq.gaffer.operation.impl.get.GetElements@5722c149, uk.gov.gchq.gaffer.operation.impl.output.ToCsv@58cb1f78]],description=<null>]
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
uk.gov.gchq.gaffer.data.element.Entity@554ee600[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79eaba47[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1f07a5d8[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1d76726d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3faaf925[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@13be4415[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@31350adf[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ffee38e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@77f54285[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@168a2e82[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@ff0bd7e[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@677acd9d[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@3ac64a9d[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7d7f8d79[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@77eed4e5[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4649f9a0[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@6c7a6146[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@536175b5[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@e317b19[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ef3e940[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@713cd189[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@29a8cec6[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@2cc49159[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7d2cd468[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@d7cd813[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1668d240[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2340c75a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7054eb79[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1b830920[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4b2932c2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6e7646ea[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@392e777e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3a67a372[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@385a39de[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@29633dda[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@409e65e1[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1fcfd2ea[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7280d4fc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@423dba9b[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@713f6e50[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@64271a1f[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2de58edf[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7fc1e1db[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a43cf8d[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@4f8c084d[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@742050b7[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@53639342[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4d15d17e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@62f466f1[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@142737f0[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@5b115fb5[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@38eceb88[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@796ec18a[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@545be1e0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@566e029[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5a89fba6[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@55e403ec[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ebbbc51[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@6cee7807[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79afeaf7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@c217d4d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ffb11ac[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@10ca6e14[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1634d6a8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@11f81a36[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@46d90fd4[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@7e427afd[jobId=445efa9d-ef2e-4beb-b50e-fdc9c809a98c,userId=user01,status=RUNNING,startTime=1495049146959,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@5a063d5[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@3511745f, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@6469f161, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@6ac0f597, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@6c788dd1]],description=<null>]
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
    "jobId" : "445efa9d-ef2e-4beb-b50e-fdc9c809a98c",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@1c7cac83[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@16dc75c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@4d356e60[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3b5b341d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@42ba8f41[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2d82f76d[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@4ba2dad3[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@293bf466[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3f6db687[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@56e0798[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@584721a4[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2e29660e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7c2234c2[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@985be19[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@682ef48c[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@d52e691[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@603b57dd[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@446a58b5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5b7f4e20[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@41035db0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@7b3c7ff2[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d852fd0[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@d5799a6[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@16f9a24c[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@486eedbe[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1f579ff4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@2efcaf11[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@75cc8340[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@4af0835a[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@69fb0dcf[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@22b4a3c6[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@33f3e253[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7d575d24[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4c73b234[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4bde92ef[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@679310bd[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@20eadf16[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@71593b2d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4e2f8603[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31c67183[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@47220ac2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7f9ac158[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@4d375f36[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4f7f757a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@465ca7fa[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@723cdeee[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@a0af49e[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1772e838[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@34b2fe5b[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@206d8d8d[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@7d1e331a[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7dad27a9[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@5ece5e61[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1203a1d0[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1e09c669[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a0d2a6e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@269c4018[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@299e783a[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@7974d9ee[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1a49d2f4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5e91cd25[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4943165[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5bf023b0[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@f7a9448[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@5f529867[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7ae895f1[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@2df6a2cb[jobId=fdc3a49e-6f6b-4b75-9898-99e8bef71306,userId=user01,status=RUNNING,startTime=1495049147327,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@75d43cf0[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@4b9bb8f5, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@206ee00d, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@10233b0f]],description=<null>]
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
  "jobId" : "fdc3a49e-6f6b-4b75-9898-99e8bef71306"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@2e457bcd[jobId=fdc3a49e-6f6b-4b75-9898-99e8bef71306,userId=user01,status=FINISHED,startTime=1495049147327,endTime=1495049147327,opChain=uk.gov.gchq.gaffer.operation.OperationChain@75d43cf0[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@4b9bb8f5, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@206ee00d, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@10233b0f]],description=<null>]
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
  "jobId" : "735da9ae-be31-47d6-9523-27bef11f8b93"
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@175b5905[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@207a6aab[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2d116257[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@56e6f4be[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1bb80c16[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@686412f8[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@4ec1d679[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2f63981b[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7460e95d[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c5bc6fb[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7c69bd17[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4f7941c1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3c206372[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5e2e1613[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@6f1e99c4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6aecbaaf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@55e87f73[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7b586553[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@60930345[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6fa5f43a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@79a00d5a[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@416a8dc0[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@257db5c6[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5889d4f0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1c0a4967[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@18288ad0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5033df96[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@468bbf34[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@88487f3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@54a6f239[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1a275854[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@14e363b[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2dd992fe[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4e8d9a46[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6e488e3b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ec79227[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7f68bd63[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5d155762[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@770623ad[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5572c1c0[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@6f4bfda8[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@18921964[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@5e4f4a90[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1d70ec58[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@5b917239[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@43dc1e42[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@18fa1f09[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6ba72860[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@70ce8ce0[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2a27d2e1[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@464df252[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@300c6f60[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@34a14c0d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@208520a2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@9f38982[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5ad790b3[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@64287ec0[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d21c2d7[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@780bf968[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ebfacd2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@39461fbb[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5a92453e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@7d7537bd[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1ecfddfd[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@17fda258[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5f8ebe2c[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@b92a2bf[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6bd2a605[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@11473645[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3b12859f[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@258b4f18[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5b173722[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@734ac71b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5c5b8a90[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@2357fd8c[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@419b60e3[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@64cc15d4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@64430cd7[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@78e4264e[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6262cdc9[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@668416e4[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1add9b57[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@43520814[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@372a9932[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@71df8a05[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7aea04a[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@54ef1a03[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@37effaa5[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@3aedc1ff[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@48339a18[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@6420ae1f[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2cd24aec[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@3e331d6f[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@cc3bfa9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7b26f43b[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@10a1644d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@365fdb53[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@277014c6[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@345210e6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@35df3081[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@318ff98[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7f9cf0de[score=<java.lang.Integer>6,count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@2347fa36[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@42ccb41e[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@2c45235d[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@53176167[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@763a8d7[creatorId=user01,creatorId={"operations":[{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"},{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"}]},readAccessRoles=[read-user],writeAccessRoles=[write-user]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@614fff7b[vertex4]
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
uk.gov.gchq.gaffer.data.element.Entity@43df289d[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@458430d2[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@25c2270a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5073d8d2[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6ad29981[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@e3426a9[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@773a2f13[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@590a6a02[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@f8cf061[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ab4a52a[score=<java.lang.Integer>4,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6c5059d8[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6600642a[score=<java.lang.Integer>5,count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@175c1f73[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@835da8d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@29a43aa8[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7e9e67a4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@94e5883[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2f091a95[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@27f014a6[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a5ee4bb[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@512f3b33[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@36955e31[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@11e72961[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4cc16cda[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@641f30d2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@78e78eb6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@50631cea[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@17831d80[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@42febbdb[vertexuk.gov.gchq.gaffer.data.element.Entity@5a82ee7f[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1a74ba4[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@673b2465[vertexuk.gov.gchq.gaffer.data.element.Edge@50ac7b3a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1d909646[count=<java.lang.Integer>2]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@2651143b[vertexuk.gov.gchq.gaffer.data.element.Edge@18771498[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2b31d907[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@320a4881[vertexuk.gov.gchq.gaffer.data.element.Edge@1cd46237[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c2776e1[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@19fb7983[vertexuk.gov.gchq.gaffer.data.element.Edge@7955647d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46af74ba[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@41b892f0[vertexuk.gov.gchq.gaffer.data.element.Entity@3cddc25[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@516936ad[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6c5e929e[vertexuk.gov.gchq.gaffer.data.element.Edge@6974a2f7[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4b57708[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1c71e56d[vertexuk.gov.gchq.gaffer.data.element.Edge@4235e1f[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@488c2776[count=<java.lang.Integer>1]]]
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
uk.gov.gchq.gaffer.data.element.Entity@37f004f4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@66c198ba[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@32b25f29[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@38c59bba[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@fa5fff2[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@654bb2f4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@45a0f263[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@512ca926[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7156869e[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@49325652[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@b4386fd[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f927b2a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7ab57830[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21ee21f2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@368d3f5c[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1aea598c[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@442a61b0[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@212f374e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@64e7aae2[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@76c301ba[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@61f3c933[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@393e1704[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@60571a7b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ef7191a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@71b2e3a6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@38fd5ca3[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@60210d05[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5628e7d2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@30618162[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@622bdb89[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@a8abbec[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1b0dcb18[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@4e3f638b[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4fceb046[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1a477bcb[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@23c4b3bf[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@1652af77[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2ca4717b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@d9cce07[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@bc3cd40[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@8e9e258[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c97597[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@6c4e7f9f[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7972069b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3e4ed0cf[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@72e76f5c[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@6287595c[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1e657254[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@668c9ed0[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@23e8aac9[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@7b7d5a51[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4e3f60b8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4cc70db1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2a1f4802[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3ba120c2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@e2eadae[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@7a70835f[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2a7f9b4b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@186a19f6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@63528488[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1d4699c6[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4bb5fce6[count=<java.lang.Integer>1]]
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




