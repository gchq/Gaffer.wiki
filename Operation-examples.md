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
21. [ToCsv](#tocsv-example)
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

### Required fields
No required fields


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

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.GroupCounts@6841a7f8[entityGroups={entity=5},edgeGroups={edge=6},limitHit=false]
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
uk.gov.gchq.gaffer.data.GroupCounts@47c33a6a[entityGroups={entity=2},edgeGroups={edge=3},limitHit=true]
```
-----------------------------------------------




ExportToGafferResultCache example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/resultcache/ExportToGafferResultCache.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@3078e361[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@134f5770[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@57ccc593[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3ed1fccd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@27313dfe[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@45c3f0d3[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@749255a5[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4514f86e[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6b64f3ff[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31fbd328[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@572287cf[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3597d2cd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7920248b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@162dda14[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@55723be1[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5ef88a38[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2684e910[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5e017aae[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1a68ffbc[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@db1f83[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@196bae1[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@54977477[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@3d92f089[jobId=a7b1ec2b-bfe1-42ab-b73c-a6c28d12b0ed,userId=user01,status=RUNNING,startTime=1498573286301,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@65d53c8e[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@a0ed88f, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@7c05e04c, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@2bdd6db8, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@67a01501]],description=<null>]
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
    "jobId" : "a7b1ec2b-bfe1-42ab-b73c-a6c28d12b0ed",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@115adba9[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2667e784[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@2eb63b0d[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@39bac2ce[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7e7ad1c3[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@67b8424f[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@784963e6[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@170a7293[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6de6bd47[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@60d6801e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@348cf011[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7b9fbe0d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@234b38bc[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@77498abb[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@2496f03b[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@227f5d72[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@580b0f59[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@632c5ab1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@702879c7[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@28643e7d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@28958def[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@29edb39e[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@656dc2b9[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5e68de42[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@421be437[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@416d8dfd[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4a1ee763[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@521caaac[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@4fbbc684[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6214b8eb[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@5f0c6e35[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68f2e6b2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@796c92ce[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3e78bee8[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@517747c5[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@211c4db7[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@740965a3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79587622[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@127a4fa3[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5148d9ae[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6e539a59[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@548008d7[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@14c742b3[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3d57c2c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@64435a28[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@29181332[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@2ddc643b[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2dff7fc5[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@5393f248[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3a7bea8b[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@74c8bc43[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@221ff448[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6e5243f1[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@b18d302[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@3a835c86[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@67e3422a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1b52c8ec[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@561f9847[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@76d8996e[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@b57678d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@64fcba3[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2c38a68d[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1e19598d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2e423ecc[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@56a8fa74[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3f4d22e2[count=<java.lang.Integer>3]]
```
-----------------------------------------------




ExportToSet example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.set.ExportToSet](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/set/ExportToSet.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@570ef6fe[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@15e85213[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@454d541c[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@527e7de2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@72e7d855[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@254874d0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@a0a29d1[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2bbac41f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6753844d[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1db9283[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5a4477c8[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@27a3caa3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5c2943f6[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1bb8d7a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@78b850b2[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@41f77bd4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@57d7a6ef[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a5a3132[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@30dddd0b[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4a8e291f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@20041e7f[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7b8c68ec[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@535f34bf[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a58ae03[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@10d99efb[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@c26bf2f[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@5cb36d33[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@57f286ac[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@79c3d948[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@30d99498[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@77c4bd45[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34c082f7[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@53ae14be[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2f2f3707[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7dd39932[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4d347b45[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6e1c9db9[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@385d0872[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@59a60c42[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@37a6ba60[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@3ddd0878[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d938929[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@43e5cc5[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6c99398[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@5382d5f1[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@22a9c469[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@54877c8d[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1e1870d6[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@5b7013b9[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@37160e32[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@581a7f49[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5d92a5c[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@5e6f1c85[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@598feee4[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@52e422ab[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1ea36961[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@380ec504[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1e50e42f[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@6dd26c34[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68bfe88e[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@26573678[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3fbfdf01[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@41f2b70e[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@561edc26[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@4965c46b[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@8634d91[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@5cfdd154[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7ca2c901[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@1b030c62[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@99ec556[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GenerateElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/generate/GenerateElements.html).

### Required fields
The following fields are required: 
- elementGenerator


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
uk.gov.gchq.gaffer.data.element.Entity@64477929[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2e187758[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@29633dda[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@409e65e1[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@1a43cf8d[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4668d938[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@47fa245c[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3745ca41[count=<java.lang.Integer>1]]
```
-----------------------------------------------




GenerateObjects example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.generate.GenerateObjects](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/generate/GenerateObjects.html).

### Required fields
The following fields are required: 
- elementGenerator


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
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject1@38eceb88[a=6,c=1]
uk.gov.gchq.gaffer.doc.operation.GenerateObjectsExample$DomainObject2@566e029[a=5,b=6,c=1]
```
-----------------------------------------------




GetAdjacentIds example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAdjacentIds.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.operation.data.EntitySeed@5b7f4e20[vertex=3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@41035db0[vertex=4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@7b3c7ff2[vertex=5]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6d852fd0[vertex=1]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@39eb2869[vertex=3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@15337dea[vertex=4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@7465318[vertex=5]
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
uk.gov.gchq.gaffer.operation.data.EntitySeed@5ad71142[vertex=3]
```
-----------------------------------------------




GetAllElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetAllElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAllElements.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@5ece5e61[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1203a1d0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@1e09c669[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a0d2a6e[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@269c4018[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@299e783a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7974d9ee[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1a49d2f4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5e91cd25[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4943165[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5bf023b0[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@f7a9448[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5f529867[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7ae895f1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@205fc4bf[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7bdcdc28[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@3086f294[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@e7fae68[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@505bf924[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4d7b429b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@4a6e1bf2[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3911e039[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@183f4c0c[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1982acfc[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2da7dcf8[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@656907db[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7d46856[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@b3dc11c[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@18ee9c9f[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@35140786[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetAllJobDetails example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/job/GetAllJobDetails.html).

### Required fields
No required fields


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
final GetAllJobDetails operation = new GetAllJobDetails();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@3dd8e96[jobId=2fa0328d-ea8f-4f22-a06f-a401c975e253,userId=UNKNOWN,status=FINISHED,startTime=1498573287468,endTime=1498573287469,opChain=uk.gov.gchq.gaffer.operation.OperationChain@6ee4d55b[operations=[uk.gov.gchq.gaffer.operation.impl.generate.GenerateElements@1c1d2a55, uk.gov.gchq.gaffer.operation.impl.add.AddElements@28acf536]],description=<null>]
uk.gov.gchq.gaffer.jobtracker.JobDetail@16d68258[jobId=cf155b66-92fa-4cbe-9510-1e819a4b4d07,userId=user01,status=RUNNING,startTime=1498573287470,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@2ceb77ee[operations=[uk.gov.gchq.gaffer.operation.impl.job.GetAllJobDetails@63213200]],description=<null>]
```
-----------------------------------------------




GetElements example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.get.GetElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetElements.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@56e6f4be[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1bb80c16[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@686412f8[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ec1d679[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2f63981b[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7460e95d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3c5bc6fb[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c69bd17[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4f7941c1[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3c206372[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@5e2e1613[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6f1e99c4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@6aecbaaf[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@55e87f73[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@7b586553[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@60930345[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Edge@ec0812[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@157d8142[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@753a1b41[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@74612fb8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@14ad05be[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6da3f1f8[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@48e61f1e[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3507e555[count=<java.lang.Integer>2]]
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
uk.gov.gchq.gaffer.data.element.Entity@43c374dd[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@49640cbd[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5cbf3d59[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4b1f43c4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@13a2b3e6[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7aca44cb[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5fbafb3e[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6e0a826e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@68b131ca[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@40f5dc0b[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@13e30e53[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7d189da0[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@40da419f[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@580a270d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@53903bc9[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6a5c4986[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@12d9a650[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@79dc53b8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@216ae8ed[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@32e3911b[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetGafferResultCacheExport example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/resultcache/GetGafferResultCacheExport.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@780bf968[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1ebfacd2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@39461fbb[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5a92453e[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7d7537bd[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1ecfddfd[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@17fda258[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5f8ebe2c[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@b92a2bf[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6bd2a605[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@11473645[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3b12859f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@258b4f18[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5b173722[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@734ac71b[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5c5b8a90[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@2357fd8c[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@419b60e3[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@64cc15d4[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64430cd7[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@78e4264e[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6262cdc9[count=<java.lang.Integer>3]]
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
final OperationChain<JobDetail> opChain = new OperationChain.Builder()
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@544d437a[jobId=cdc00619-ff93-465b-93d7-ad96bc61bcdd,userId=user01,status=RUNNING,startTime=1498573287806,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@668416e4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@1add9b57, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@43520814, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@372a9932, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@71df8a05]],description=<null>]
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
    "jobId" : "cdc00619-ff93-465b-93d7-ad96bc61bcdd",
    "key" : "ALL"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@662401e5[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@686c098e[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@31461d9a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@d3ea819[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4bd3ab72[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@43fbebff[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@42d094d7[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3a5682f4[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@6c8826f7[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@70308c8a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3680c877[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@38cfad71[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@15dd8b01[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@61fd11ec[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@510ebed4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@14ef25a1[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6d1331be[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64682f81[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4034d5c6[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2d1b324c[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@59f17890[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7c405008[count=<java.lang.Integer>3]]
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
    uk.gov.gchq.gaffer.data.element.Entity@73d40f3b[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6af01b13[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@506aef57[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6dcef40f[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@3e30935a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@54722f0c[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@53e57282[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@49119a7d[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@73816a46[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@36ce3175[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@4ec7344c[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@b409d9b[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@736b05ef[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34e9d76e[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@437bf0eb[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4c58115a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@67373143[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1d9fd86c[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1ff8f9c[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@d218c38[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@53c209f6[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@307df75a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@f0c35a5[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5014d439[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@52f8db0[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5972147f[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@37bda3e9[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@417e0c3b[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@38c54ba9[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@71dd6122[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@2ba5261b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1a0bf880[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@801606b[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@124fd438[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@1058bd94[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@55d298e7[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Entity@5653b80e[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3ad148e8[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6f30e63b[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2e645e9a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@653c0090[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@551a82d7[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Entity@3df3b771[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@316fbedb[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetJobDetails example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/job/GetJobDetails.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.jobtracker.JobDetail@567f41db[jobId=b29749f8-ae04-403c-af9e-e435d0c1d3d3,userId=user01,status=RUNNING,startTime=1498573288221,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7652cea4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@51e41314, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@318ff98, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@7f9cf0de]],description=<null>]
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
final GetJobDetails operation = new GetJobDetails.Builder()
        .jobId(jobId)
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails",
  "jobId" : "b29749f8-ae04-403c-af9e-e435d0c1d3d3"
}
```

Result:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@6d17ff5b[jobId=b29749f8-ae04-403c-af9e-e435d0c1d3d3,userId=user01,status=FINISHED,startTime=1498573288221,endTime=1498573288221,opChain=uk.gov.gchq.gaffer.operation.OperationChain@7652cea4[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetAllElements@51e41314, uk.gov.gchq.gaffer.operation.impl.DiscardOutput@318ff98, uk.gov.gchq.gaffer.operation.impl.job.GetJobDetails@7f9cf0de]],description=<null>]
```
-----------------------------------------------




GetJobResults example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.job.GetJobResults](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/job/GetJobResults.html).

### Required fields
No required fields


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
final GetJobResults operation = new GetJobResults.Builder()
        .jobId(jobId)
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.operation.impl.job.GetJobResults",
  "jobId" : "98953ba1-a2c5-43b6-aa26-54e1f5e95249"
}
```

Result:

```
uk.gov.gchq.gaffer.data.element.Entity@4d16b7fb[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@1b4f3ab9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@1315005a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@7310b9dc[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@bc1612a[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@69391819[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@5295c2b4[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@243d4f63[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@2475b2ff[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5ad8fb8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@79d17ddb[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@375963d5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@3eb2dd8b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@578b55aa[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Entity@2546c525[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@597d5d93[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@710b9db2[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7c20a03c[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6fdc3d70[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5c7e64dd[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@713584ed[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@8edfbb7[count=<java.lang.Integer>3]]
```
-----------------------------------------------




GetSetExport example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/set/GetSetExport.html).

### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@50fc39f5[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@583c3465[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@194dd9fb[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@41f2437a[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7070f920[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@49567457[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@3e23ee87[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6d9993aa[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1ad7dec0[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6059f501[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@412f685b[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@608ab717[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@448f4418[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6b514075[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@518690f4[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6481b7dc[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@5a1080d0[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3ba3210f[count=<java.lang.Integer>4]]
uk.gov.gchq.gaffer.data.element.Entity@5e4717bf[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@379164fc[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@69d974de[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4b508bb3[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@783b1aa3[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4edbdad4[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Entity@7804fb6a[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6f0eba09[count=<java.lang.Integer>1]]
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
    uk.gov.gchq.gaffer.data.element.Entity@716cf027[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@23b551bf[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@57b3d35a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@62040002[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@74ff39ad[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7dceb624[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@342e83c4[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@76e89153[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@7bd7ec72[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@73201aba[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@335087b9[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@180ea89[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@457032b7[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@36f61569[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@12c2141[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@77e574f[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@43df289d[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@458430d2[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@25c2270a[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5073d8d2[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@6ad29981[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@e3426a9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.operation.impl.export.set.GetSetExport: entities:
    uk.gov.gchq.gaffer.data.element.Entity@3a7aaa12[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@748140c7[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@ae1d147[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@254fafdc[count=<java.lang.Integer>3]]
    uk.gov.gchq.gaffer.data.element.Edge@4a0abb5d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@34734da3[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@309cd983[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@68f5a103[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@773a2f13[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@590a6a02[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@f8cf061[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4ab4a52a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Edge@6c5059d8[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6600642a[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@ee78f73[vertex=3,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@6195e670[count=<java.lang.Integer>2]]
    uk.gov.gchq.gaffer.data.element.Edge@f65fd03[source=3,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6aa1f9f1[count=<java.lang.Integer>4]]
    uk.gov.gchq.gaffer.data.element.Entity@580f7fc1[vertex=4,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@16e7b4d6[count=<java.lang.Integer>1]]
    uk.gov.gchq.gaffer.data.element.Entity@36cadeec[vertex=5,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@53c1d7b5[count=<java.lang.Integer>3]]
```
-----------------------------------------------




Limit example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.Limit](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/Limit.html).

### Required fields
The following fields are required: 
- resultLimit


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
uk.gov.gchq.gaffer.data.element.Entity@27f014a6[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2a5ee4bb[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@512f3b33[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@36955e31[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@11e72961[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4cc16cda[count=<java.lang.Integer>1]]
```
-----------------------------------------------




Max example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.compare.Max](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/compare/Max.html).

### Required fields
The following fields are required: 
- comparators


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
uk.gov.gchq.gaffer.data.element.Edge@2251c4a9[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@ad7f77b[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Edge@78ca455e[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@68a7d6[score=<java.lang.Integer>6,count=<java.lang.Integer>3]]
```
-----------------------------------------------




Min example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.compare.Min](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/compare/Min.html).

### Required fields
The following fields are required: 
- comparators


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
uk.gov.gchq.gaffer.data.element.Entity@488c2776[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@67ae0458[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@3a5ed127[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2aed6ae0[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
```
-----------------------------------------------




NamedOperation example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.named.operation.NamedOperation](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/named/operation/NamedOperation.html).

### Required fields
The following fields are required: 
- operationName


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
  "operationName" : "2-hop",
  "description" : "2 hop query",
  "readAccessRoles" : [ "read-user" ],
  "writeAccessRoles" : [ "write-user" ],
  "overwriteFlag" : true,
  "operationChain" : "{\"operations\":[{\"class\":\"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds\",\"includeIncomingOutGoing\":\"OUTGOING\"},{\"class\":\"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds\",\"includeIncomingOutGoing\":\"OUTGOING\"}]}"
}
```

-----------------------------------------------

#### Add named operation with parameter

As Java:


```java
final String opChainString = "{" +
        "    \"operations\" : [ {" +
        "      \"class\" : \"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds\"," +
        "      \"includeIncomingOutGoing\" : \"OUTGOING\"" +
        "    }, {" +
        "      \"class\" : \"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds\"," +
        "      \"includeIncomingOutGoing\" : \"OUTGOING\"" +
        "    }, {" +
        "      \"class\" : \"uk.gov.gchq.gaffer.operation.impl.Limit\"," +
        "      \"resultLimit\" : \"${param1}\"" +
        "    }" +
        " ]" +
        "}";

ParameterDetail param = new ParameterDetail.Builder()
        .defaultValue(1L)
        .description("Limit param")
        .valueClass(Long.class)
        .build();
Map<String, ParameterDetail> paramMap = Maps.newHashMap();
paramMap.put("param1", param);

final AddNamedOperation operation = new AddNamedOperation.Builder()
        .operationChain(opChainString)
        .description("2 hop query with settable limit")
        .name("2-hop-with-limit")
        .readAccessRoles("read-user")
        .writeAccessRoles("write-user")
        .parameters(paramMap)
        .overwrite()
        .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.named.operation.AddNamedOperation",
  "operationName" : "2-hop-with-limit",
  "description" : "2 hop query with settable limit",
  "readAccessRoles" : [ "read-user" ],
  "writeAccessRoles" : [ "write-user" ],
  "overwriteFlag" : true,
  "parameters" : {
    "param1" : {
      "description" : "Limit param",
      "defaultValue" : 1,
      "valueClass" : "java.lang.Long",
      "required" : false
    }
  },
  "operationChain" : "{    \"operations\" : [ {      \"class\" : \"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds\",      \"includeIncomingOutGoing\" : \"OUTGOING\"    }, {      \"class\" : \"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds\",      \"includeIncomingOutGoing\" : \"OUTGOING\"    }, {      \"class\" : \"uk.gov.gchq.gaffer.operation.impl.Limit\",      \"resultLimit\" : \"${param1}\"    } ]}"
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
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@246b83b3[creatorId=user01,operations={"operations":[{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"},{"class":"uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds","includeIncomingOutGoing":"OUTGOING"}]},readAccessRoles=[read-user],writeAccessRoles=[write-user],parameters=<null>]
uk.gov.gchq.gaffer.named.operation.NamedOperationDetail@494f6e7b[creatorId=user01,operations={    "operations" : [ {      "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",      "includeIncomingOutGoing" : "OUTGOING"    }, {      "class" : "uk.gov.gchq.gaffer.operation.impl.get.GetAdjacentIds",      "includeIncomingOutGoing" : "OUTGOING"    }, {      "class" : "uk.gov.gchq.gaffer.operation.impl.Limit",      "resultLimit" : "${param1}"    } ]},readAccessRoles=[read-user],writeAccessRoles=[write-user],parameters={param1=uk.gov.gchq.gaffer.named.operation.ParameterDetail@88fdcdc[description=Limit param,valueClass=class java.lang.Long,required=false,defaultValue=1]}]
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
                .input(new EntitySeed(1))
                .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.named.operation.NamedOperation",
  "operationName" : "2-hop",
  "input" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.operation.data.EntitySeed@293d359a[vertex=3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6d446e48[vertex=4]
uk.gov.gchq.gaffer.operation.data.EntitySeed@1609a3ed[vertex=5]
```
-----------------------------------------------

#### Run named operation with parameter

Using this simple directed graph:

```

    --> 4 <--
  /     ^     \
 /      |      \
1  -->  2  -->  3
         \
           -->  5
```

As Java:


```java
Map<String, Object> paramMap = Maps.newHashMap();
paramMap.put("param1", 2L);

final NamedOperation<EntityId, CloseableIterable<EntityId>> operation =
        new NamedOperation.Builder<EntityId, CloseableIterable<EntityId>>()
                .name("2-hop-with-limit")
                .input(new EntitySeed(1))
                .parameters(paramMap)
                .build();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.named.operation.NamedOperation",
  "operationName" : "2-hop-with-limit",
  "parameters" : {
    "param1" : 2
  },
  "input" : [ {
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed",
    "vertex" : 1,
    "class" : "uk.gov.gchq.gaffer.operation.data.EntitySeed"
  } ]
}
```

Result:

```
uk.gov.gchq.gaffer.operation.data.EntitySeed@5d2f1d55[vertex=3]
uk.gov.gchq.gaffer.operation.data.EntitySeed@8142c98[vertex=4]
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

### Required fields
The following fields are required: 
- comparators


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
uk.gov.gchq.gaffer.data.element.Entity@75d21645[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2eed7c1d[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@53f829c5[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@442a61b0[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@212f374e[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@64e7aae2[count=<java.lang.Integer>3]]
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
uk.gov.gchq.gaffer.data.element.Entity@38fd5ca3[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@60210d05[score=<java.lang.Integer>2,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5628e7d2[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@30618162[score=<java.lang.Integer>4,count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@622bdb89[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@a8abbec[score=<java.lang.Integer>5,count=<java.lang.Integer>1]]
```
-----------------------------------------------




ToArray example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToArray](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToArray.html).

Note - conversion into an array is done in memory, so it is not advised for a large number of results.
### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@182a7340[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@67602ac7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7ca4883b[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2d845289[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@66ff840a[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@afac00[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5812197e[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@578d18ef[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4dc809c0[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@307a63d5[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@786b554d[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@479e60cf[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4a15e7f5[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@299241a9[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@bf1a8eb[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3fdd2942[count=<java.lang.Integer>1]]
```
-----------------------------------------------




ToCsv example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToCsv](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToCsv.html).

### Required fields
The following fields are required: 
- elementGenerator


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

### Required fields
No required fields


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
uk.gov.gchq.gaffer.operation.data.EntitySeed@2fd1869b[vertex=uk.gov.gchq.gaffer.data.element.Entity@6407619f[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@68b70be7[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@ae1eb4e[vertex=uk.gov.gchq.gaffer.data.element.Edge@29a751d7[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@7673d6e5[count=<java.lang.Integer>2]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@26cb03ff[vertex=uk.gov.gchq.gaffer.data.element.Edge@237527f3[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@30cfe3a3[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@58e3cfa1[vertex=uk.gov.gchq.gaffer.data.element.Edge@2649ebb9[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2c891a3c[count=<java.lang.Integer>1]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@639426f5[vertex=uk.gov.gchq.gaffer.data.element.Edge@254c73e1[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4c3140d2[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@288deb92[vertex=uk.gov.gchq.gaffer.data.element.Entity@6aecd3f8[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2c79763f[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@6a8894b2[vertex=uk.gov.gchq.gaffer.data.element.Edge@2d9e230a[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@21e14652[count=<java.lang.Integer>3]]]
uk.gov.gchq.gaffer.operation.data.EntitySeed@46ce04df[vertex=uk.gov.gchq.gaffer.data.element.Edge@684d35b0[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3417cdc0[count=<java.lang.Integer>1]]]
```
-----------------------------------------------




ToList example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToList](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToList.html).

Note - conversion into a List is done using an in memory ArrayList, so it is not advised for a large number of results.
### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@78172164[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@352f525[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@54dfd64a[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@1927d173[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@587adf32[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4c15e2c5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6652008b[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@4159e97b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@4fd43d2d[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@2c34edd8[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@5a94e68d[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@5488de95[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@3adbac7c[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@310accd2[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@4cd7e4f0[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@5e39e789[count=<java.lang.Integer>1]]
```
-----------------------------------------------




ToMap example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToMap](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToMap.html).

### Required fields
The following fields are required: 
- elementGenerator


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
### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@588ed031[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@67d0171b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@7d7e244[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@9a9d289[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@270884d5[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@408737e0[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@787a3876[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3f00906a[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@5ccd9573[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@258c813d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@c9ca472[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@3724e64b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@7f28bd1[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@46b6777b[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@2fe0f4eb[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3fe649e2[count=<java.lang.Integer>1]]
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
uk.gov.gchq.gaffer.data.element.Entity@63ff0de8[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@165317bf[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@6a397a94[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6d30987c[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@763b587f[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@78db57e8[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@59976fbd[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@300dff8b[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@1c59b155[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@3e9fc121[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@5c17bbc8[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@339f666[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@523b3c4d[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@12ed79e2[count=<java.lang.Integer>1]]
```
-----------------------------------------------




ToStream example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToStream](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToStream.html).

Note - conversion into a Stream is done in memory, so it is not advised for a large number of results.
### Required fields
No required fields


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
uk.gov.gchq.gaffer.data.element.Entity@4abd03b9[vertex=2,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@4f9764e5[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@32ae8c54[source=2,destination=3,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@433e4d5c[count=<java.lang.Integer>2]]
uk.gov.gchq.gaffer.data.element.Edge@61bc2e49[source=2,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@15f8ded7[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@53f22c10[source=2,destination=5,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@6217df9f[count=<java.lang.Integer>1]]
uk.gov.gchq.gaffer.data.element.Edge@62596bf2[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@31040f08[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Entity@73543794[vertex=1,group=entity,properties=uk.gov.gchq.gaffer.data.element.Properties@2fe3e546[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@64c0db3[source=1,destination=2,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@17213e3d[count=<java.lang.Integer>3]]
uk.gov.gchq.gaffer.data.element.Edge@459b43da[source=1,destination=4,directed=true,group=edge,properties=uk.gov.gchq.gaffer.data.element.Properties@75e257fa[count=<java.lang.Integer>1]]
```
-----------------------------------------------




ToVertices example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.operation.impl.output.ToVertices](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/output/ToVertices.html).

Note - conversion into a vertices is done using in memory Streams, so it is not advised for a large number of results.
### Required fields
No required fields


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




