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

_This page has been generated from code. To make any changes please update the walkthrough docs in the [doc](https://github.com/gchq/Gaffer/tree/master/doc/) module, run it and replace the content of this page with the output._


1. [Introduction](#introduction)
2. [Walkthroughs](#walkthroughs)
   1. [Visibilities](#visibilities)
   2. [Schemas](#schemas)
   3. [Jobs](#jobs)


## Introduction 

These developer examples will assume you have already read the user walkthroughs.
They aim to provide developers with a bit more information about how to configure a Gaffer Graph.

### Running the Examples

The example can be run in a similar way to the user examples. 

You can download the doc-jar-with-dependencies.jar from [maven central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22uk.gov.gchq.gaffer%22%20AND%20a%3A%22doc%22). Select the latest version and download the jar-with-dependencies.jar file.
Alternatively you can compile the code yourself by running:

```
mvn clean install -pl doc -am -Pquick
```

The doc-jar-with-dependencies.jar file will be located here: doc/target/doc-jar-with-dependencies.jar.

```bash
# Replace <Visibilities> with your example name.
java -cp doc-jar-with-dependencies.jar uk.gov.gchq.gaffer.doc.dev.walkthrough.Visibilities
```
## Walkthroughs
### Visibilities

The code for this example is [Visibilities](https://github.com/gchq/Gaffer/blob/master/doc/src/main/java/uk/gov/gchq/gaffer/doc/dev/walkthrough/Visibilities.java).

Another one of Gaffer's key features is visibility filtering, fine grained data access and query execution controls. 

In this example we'll add a visibility property to our edges so that we can control access to them.

Let's assume that any road use information about junctions greater than 20 is private and only users that have the `private` data access authorization are allowed to view them.

We will use the same data as before but we need to modify the schema to add the new visibility property.

Here is the new data schema:


```json
{
  "edges": {
    "RoadUse": {
      "description": "A directed edge representing vehicles moving from junction A to junction B.",
      "source": "junction",
      "destination": "junction",
      "directed": "true",
      "properties": {
        "visibility": "visibility",
        "count": "count.long"
      }
    },
    "RoadHasJunction": {
      "description": "A directed edge from each road to all the junctions on that road.",
      "source": "road",
      "destination": "junction",
      "directed": "true"
    }
  },
  "visibilityProperty": "visibility"
}
```


We've added the new `"visibility"` property to the RoadUse edge. We have also told Gaffer that whenever it sees a property called 'visibility' that this is a special property and should be used for restricting a user's visibility of the data.

We've defined a new `"visibility"` type in our DataTypes, which is a Java String and must be non-null in order for the related edge to be loaded into the Graph:


```json
{
  "types": {
    "junction": {
      "description": "A road junction represented by a String.",
      "class": "java.lang.String"
    },
    "road": {
      "description": "A road represented by a String.",
      "class": "java.lang.String"
    },
    "count.long": {
      "description": "A long count that must be greater than or equal to 0.",
      "class": "java.lang.Long",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
          "orEqualTo": true,
          "value": {
            "java.lang.Long": 0
          }
        }
      ]
    },
    "true": {
      "description": "A simple boolean that must always be true.",
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.IsTrue"
        }
      ]
    },
    "visibility": {
      "description": "A visibility string, either 'public' or 'private'. When a public and private visibility is aggregated together it will result in a private visibility.",
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.Exists"
        }
      ]
    }
  }
}
```


We've also updated the StoreTypes and specified that the visibility property is serialised using the custom [VisibilitySerialiser](https://github.com/gchq/Gaffer/blob/master/doc/src/main/java/uk/gov/gchq/gaffer/doc/dev/serialiser/VisibilitySerialiser.java) and aggregated using the [VisibilityAggregator](https://github.com/gchq/Gaffer/blob/master/doc/src/main/java/uk/gov/gchq/gaffer/doc/dev/aggregator/VisibilityAggregator.java) binary operator. In our example, the serialiser is responsible for writing the visibility property into the store. This includes the logic which determines any hierarchy associated with the visibility properties (for example, `public` edges may be viewed by users with the `public` or `private` visibility label). The aggregator is responsible for implementing the logic which ensures that edges maintain the correct visibility as they are combined (i.e that if a `public` edge is combined with a `private` edge, the result is also `private`).


```json
{
  "types": {
    "count.long": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.koryphe.impl.binaryoperator.Sum"
      }
    },
    "visibility": {
      "serialiserClass": "uk.gov.gchq.gaffer.doc.dev.serialiser.VisibilitySerialiser",
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.doc.dev.aggregator.VisibilityAggregator"
      }
    }
  }
}
```


We have updated the generator to add the visibility label as a new property (a Java String) on the edges:


```java
public class RoadAndRoadUseWithSecurityElementGenerator implements OneToManyElementGenerator<String> {
    @Override
    public Iterable<Element> _apply(final String line) {
        final String[] t = line.split(",");

        final String road = t[0];
        final String junctionA = t[1];
        final String junctionB = t[2];

        final int junctionAInt = Integer.parseInt(junctionA);
        final int junctionBInt = Integer.parseInt(junctionA);
        final String visibility;
        if (junctionAInt >= 20 || junctionBInt >= 20) {
            visibility = "private";
        } else {
            visibility = "public";
        }

        return Arrays.asList(
                new Edge.Builder()
                        .group("RoadHasJunction")
                        .source(road)
                        .dest(junctionA)
                        .directed(true)
                        .build(),

                new Edge.Builder()
                        .group("RoadHasJunction")
                        .source(road)
                        .dest(junctionB)
                        .directed(true)
                        .build(),

                new Edge.Builder()
                        .group("RoadUse")
                        .source(junctionA)
                        .dest(junctionB)
                        .directed(true)
                        .property("count", 1L)
                        .property("visibility", visibility)
                        .build()
        );
    }
}
```

After creating a Graph and adding our edges to it we run a simple query to get back all RoadUse edges containing vertex `"20"`... and we get nothing back.
This is because the user we ran the query as was not allowed to see edges with a visibility of `public` or `private`, so no edges were returned.

We can create a user that can see `public` edges only (and not `private` edges) and then run the query as this user.


```java
final User publicUser = new User.Builder()
        .userId("publicUser")
        .dataAuth("public")
        .build();

final GetElements getPublicRelatedEdges = new GetElements.Builder()
        .input(new EntitySeed("10"), new EntitySeed("23"))
        .view(new View.Builder()
                .edge("RoadUse")
                .build())
        .build();

final CloseableIterable<? extends Element> publicResults = graph.execute(getPublicRelatedEdges, publicUser);
```

If we rerun the query with a public user, we just get back the `public` edges:

```
uk.gov.gchq.gaffer.data.element.Edge@327bcebd[source=10,destination=11,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@19c65cdc[visibility=<java.lang.String>public,count=<java.lang.Long>3]]
uk.gov.gchq.gaffer.data.element.Edge@1339e7aa[source=11,destination=10,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@1fb669c3[visibility=<java.lang.String>public,count=<java.lang.Long>1]]

```

We can also create a user that can see `private` edges (and therefore `public` ones as well):


```java
final User privateUser = new User.Builder()
        .userId("privateUser")
        .dataAuth("private")
        .build();

final GetElements getPrivateRelatedEdges = new GetElements.Builder()
        .input(new EntitySeed("10"), new EntitySeed("23"))
        .view(new View.Builder()
                .edge("RoadUse")
                .build())
        .build();

final CloseableIterable<? extends Element> privateResults = graph.execute(getPrivateRelatedEdges, privateUser);
```

If we rerun the query as the private user, we get back all of the edges:

```
uk.gov.gchq.gaffer.data.element.Edge@7164ca4c[source=23,destination=24,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@4f3bbf68[visibility=<java.lang.String>private,count=<java.lang.Long>2]]
uk.gov.gchq.gaffer.data.element.Edge@5be46f9d[source=10,destination=11,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@3f91b517[visibility=<java.lang.String>public,count=<java.lang.Long>3]]
uk.gov.gchq.gaffer.data.element.Edge@68702e03[source=11,destination=10,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@7a220c9a[visibility=<java.lang.String>public,count=<java.lang.Long>1]]

```

Here we performed a query with just 2 seeds. You can provide as many seeds here as you like and the Gaffer store will handle it for you, batching them up if required.



### Schemas

The code for this example is [Schemas](https://github.com/gchq/Gaffer/blob/master/doc/src/main/java/uk/gov/gchq/gaffer/doc/dev/walkthrough/Schemas.java).

This example delves into more detail on Schemas. As we have seen previously there are 3 main components to schemas: the Data Schema, Data Types and Store Types.

It is worth remembering that your schema can be broken up further if required. 
For example if you have a Graph that is made up of 5 different data sources, you may find it easier to develop and maintain by splitting your schema into multiple parts, for example 5 Data Schemas, 1 Data Types and 1 Store Types. 
When you construct your Gaffer graph you must provide all the Schema parts. These will then be merged together to form a 'master' schema for the Graph.

We will talk through some more of the features you can add to your Schemas to make them more readable and to model your data more accurately.


#### Data Schema
The data schema is designed to be a high level document describing what information your Graph contains - like the different types of edges and entities and the list of properties associated with each.
Essentially this part of the schema should just be a list of all the entities and edges in the graph. 
Edges describe the relationship between a source vertex and a destination vertex. 
Entities describe a vertex. We use the term "element" to mean either and edge or and entity.

When defining an element we must provide a "group". This is a unique string that defines the type of an element.
Groups must be completely unique and cannot be shared between edges and entities.

Edges must have the following:
- source - this is the type of object that will be used as the source vertex in your graph. The value here is a string similar to a property type (it could be the same type as a property type).
- destination - similar to source, it can either be the same or a different type.
- directed - we need to tell Gaffer if the edge is directed or undirected. Currently, the easiest way to do this is to create a type called "true", "false" and define that type in the Data Type schema as being a boolean with a filter predicate to check the boolean is true or false

Entities must have a vertex field - this is similar to the source and destination fields on an edge.


Edges and Entities can optionally have the following fields:
- description - this is a simple string that should provide some context and explain what the element is.
- parents - this should be an array of parent group names. Note - the parent groups must relate to the same element type as the child, for example an edge cannot have an entity as a parent. Elements can inherit any information from multiple parent elements - fields will be merged/overridden so the order that you defined your parents is important. Any fields that are defined in the child element will also merge or override information taken from the parents.
- properties - Properties are be defined by a map of key-value pairs of property names to property types. The property type should be described in the Data Types and Store Types schema parts.
- groupBy - by default Gaffer will use the element group and it's vertices to group similar elements together in order to aggregate and summarise the elements. This groupBy field allows you to specify extra properties that should be used in addition to the element group and vertices to control when similar elements should be grouped together and summarised.
- validateFunctions - an array of predicates to be applied to the element as a whole. This allows you to validate based on multiple properties at once - like check a timestamp property together with a time to live property to check if the element should be aged off. Individual property validation is best done as a validateFunction in the property type definition in Data Types.
- visibilityProperty - if you are using visibility properties in your graph, then ensure the sensitive elements have a visibility property and then set this visibilityProperty field to that property name so Gaffer knows to restrict access to this element.
- timestampProperty - if you are using timestamp property in your graph, then set this timestampProperty field to that property name so Gaffer knows to treat that property specially.
- aggregate - this is true by default. If you would like to disable aggregation for this element group set this to false.

Here is an example of a Data Schema

```json
{
  "edges": {
    "RoadUse": {
      "description": "A directed edge representing vehicles moving from junction A to junction B.",
      "source": "junction",
      "destination": "junction",
      "directed": "true",
      "properties": {
        "startDate": "date.earliest",
        "endDate": "date.latest",
        "count": "count.long"
      },
      "groupBy": [
        "startDate",
        "endDate"
      ]
    },
    "RoadHasJunction": {
      "description": "A directed edge from each road to all the junctions on that road.",
      "source": "road",
      "destination": "junction",
      "directed": "true"
    }
  },
  "entities": {
    "Cardinality": {
      "description": "An entity that is added to every vertex representing the connectivity of the vertex.",
      "vertex": "anyVertex",
      "properties": {
        "edgeGroup": "set",
        "hllp": "hllp",
        "count": "count.long"
      },
      "groupBy": [
        "edgeGroup"
      ]
    }
  }
}
```



#### Types
All types used in the data schema must be defined in the types parts of the schema. We recommend splitting the types into 2 parts, Data Types and Store Types. These Types explain to Gaffer what types of properties to expect and how to deal with them.
The Data Types is simply the Java class of the type and how the type should be validated - e.g. a count has to be more than or equal to 0.

The Store Types contains all the information that the particular Gaffer Store implementation requires to be able to store the data and how to aggregate property values together. We suggest that this is kept separately so if you wish to use the same schema on multiple different Gaffer Stores you only need to write different Store Types files.


##### Data Types
For each type you must provide the following information:

- class - this is the Java class of the type

You can optionally provide the following:

- description - a string containing a description of the type
- validateFunctions - an array of predicates that will be executed against every type value to validate it. To improve performance put quicker/low cost functions first in the array.

Here are some example Data Types

```json
{
  "types": {
    "junction": {
      "description": "A road junction represented by a String.",
      "class": "java.lang.String"
    },
    "road": {
      "description": "A road represented by a String.",
      "class": "java.lang.String"
    },
    "anyVertex": {
      "description": "An String vertex - used for cardinalities",
      "class": "java.lang.String"
    },
    "count.long": {
      "description": "A long count that must be greater than or equal to 0.",
      "class": "java.lang.Long",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
          "orEqualTo": true,
          "value": {
            "java.lang.Long": 0
          }
        }
      ]
    },
    "true": {
      "description": "A simple boolean that must always be true.",
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.IsTrue"
        }
      ]
    },
    "date.earliest": {
      "description": "A Date that when aggregated together will be the earliest date.",
      "class": "java.util.Date",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.Exists"
        }
      ]
    },
    "date.latest": {
      "description": "A Date that when aggregated together will be the latest date.",
      "class": "java.util.Date",
      "validateFunctions": [
        {
          "class": "uk.gov.gchq.koryphe.impl.predicate.Exists"
        }
      ]
    },
    "set": {
      "class": "java.util.TreeSet"
    },
    "hllp": {
      "class": "com.clearspring.analytics.stream.cardinality.HyperLogLogPlus"
    }
  }
}
```


##### Store Types
These fields are optional:

- serialiserClass - the java class of the serialiser to use. If this is not provided Gaffer will attempt to select an appropriate one for you - this is only available for simple Java types.
- aggregateFunction - the aggregate binary operator to use to aggregate/summarise/merge property values of the same type together.

Here are some example Store Types

```json
{
  "types": {
    "count.long": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.koryphe.impl.binaryoperator.Sum"
      }
    },
    "date.earliest": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.koryphe.impl.binaryoperator.Min"
      }
    },
    "date.latest": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.koryphe.impl.binaryoperator.Max"
      }
    },
    "set": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.koryphe.impl.binaryoperator.CollectionConcat"
      }
    },
    "hllp": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.sketches.binaryoperator.HyperLogLogPlusAggregator"
      },
      "serialiserClass": "uk.gov.gchq.gaffer.sketches.serialisation.HyperLogLogPlusSerialiser"
    }
  }
}
```



#### Full Schema
Once the schema has been loaded into a graph the parent elements are merged into the children for performance reasons. This is what the full schema created from the above example schema parts looks like:

```json
{
  "edges" : {
    "RoadUse" : {
      "properties" : {
        "startDate" : "date.earliest",
        "endDate" : "date.latest",
        "count" : "count.long"
      },
      "groupBy" : [ "startDate", "endDate" ],
      "description" : "A directed edge representing vehicles moving from junction A to junction B.",
      "directed" : "true",
      "source" : "junction",
      "destination" : "junction"
    },
    "RoadHasJunction" : {
      "properties" : { },
      "groupBy" : [ ],
      "description" : "A directed edge from each road to all the junctions on that road.",
      "directed" : "true",
      "source" : "road",
      "destination" : "junction"
    }
  },
  "entities" : {
    "Cardinality" : {
      "properties" : {
        "edgeGroup" : "set",
        "hllp" : "hllp",
        "count" : "count.long"
      },
      "groupBy" : [ "edgeGroup" ],
      "description" : "An entity that is added to every vertex representing the connectivity of the vertex.",
      "vertex" : "anyVertex"
    }
  },
  "types" : {
    "junction" : {
      "description" : "A road junction represented by a String.",
      "class" : "java.lang.String"
    },
    "road" : {
      "description" : "A road represented by a String.",
      "class" : "java.lang.String"
    },
    "anyVertex" : {
      "description" : "An String vertex - used for cardinalities",
      "class" : "java.lang.String"
    },
    "count.long" : {
      "validateFunctions" : [ {
        "class" : "uk.gov.gchq.koryphe.impl.predicate.IsMoreThan",
        "orEqualTo" : true,
        "value" : {
          "java.lang.Long" : 0
        }
      } ],
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.koryphe.impl.binaryoperator.Sum"
      },
      "description" : "A long count that must be greater than or equal to 0.",
      "class" : "java.lang.Long"
    },
    "true" : {
      "validateFunctions" : [ {
        "class" : "uk.gov.gchq.koryphe.impl.predicate.IsTrue"
      } ],
      "description" : "A simple boolean that must always be true.",
      "class" : "java.lang.Boolean"
    },
    "date.earliest" : {
      "validateFunctions" : [ {
        "class" : "uk.gov.gchq.koryphe.impl.predicate.Exists"
      } ],
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.koryphe.impl.binaryoperator.Min"
      },
      "description" : "A Date that when aggregated together will be the earliest date.",
      "class" : "java.util.Date"
    },
    "date.latest" : {
      "validateFunctions" : [ {
        "class" : "uk.gov.gchq.koryphe.impl.predicate.Exists"
      } ],
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.koryphe.impl.binaryoperator.Max"
      },
      "description" : "A Date that when aggregated together will be the latest date.",
      "class" : "java.util.Date"
    },
    "set" : {
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.koryphe.impl.binaryoperator.CollectionConcat"
      },
      "class" : "java.util.TreeSet"
    },
    "hllp" : {
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.gaffer.sketches.binaryoperator.HyperLogLogPlusAggregator"
      },
      "serialiserClass" : "uk.gov.gchq.gaffer.sketches.serialisation.HyperLogLogPlusSerialiser",
      "class" : "com.clearspring.analytics.stream.cardinality.HyperLogLogPlus"
    }
  }
}

```




### Jobs

The code for this example is [Jobs](https://github.com/gchq/Gaffer/blob/master/doc/src/main/java/uk/gov/gchq/gaffer/doc/dev/walkthrough/Jobs.java).

This example explains how to configure your Gaffer Graph to allow Jobs to be executed.
This includes a Job Tracker to store the status of current and historic jobs and a cache to store job results in.
Jobs are useful if an operation chain takes a long time to return results or if you wish to cache the results of an operation chain.
When we refer to a 'Job' we are really just talking about an Operation Chain containing a long-running sequence of operations that is executed asynchronously.


#### Configuration

By default the Job Tracker is disabled. To enable the job tracker set this store.property:

```
gaffer.store.job.tracker.enabled=true
```

You will also need to configure what cache to use for the job tracker. The same cache is used for named operations and the job tracker.
For example, to use the JCS cache service, add a dependency on the jcs-cache-service and set these store.properties:

```xml
<dependency>
    <groupId>uk.gov.gchq.gaffer</groupId>
    <artifactId>jcs-cache-service</artifactId>
    <version>[gaffer.version]</version>
</dependency>
```

```
gaffer.cache.service.class=uk.gov.gchq.gaffer.cache.impl.JcsCacheService

# Optionally provide custom cache properties
gaffer.cache.config.file=/path/to/config/file
```

In addition to the job tracker, it is recommended that you enable a cache to store the job results in. The caching mechanism is implemented as operations and operation handlers. By default these are disabled.
The job result cache is simply a second Gaffer Graph. So, if you are running on Accumulo, this can just be a separate table in your existing Accumulo cluster.

Two operations are required for exporting and getting results from a Gaffer cache - ExportToGafferResultCache and GetGafferResultCacheExport.
These two operations need to be registered by providing an Operations Declarations JSON file in your store.properties file.
To use the Accumulo store as your Gaffer cache the operations declarations JSON file would need to look something like:


```json
{
  "operations": [
    {
      "operation": "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
      "handler": {
        "class": "uk.gov.gchq.gaffer.operation.export.resultcache.handler.ExportToGafferResultCacheHandler",
        "timeToLive": 86400000,
        "storePropertiesPath": "cache-store.properties",
        "jsonSerialiserClass": "uk.gov.gchq.gaffer.traffic.serialisation.CustomJsonSerialiser"
      }
    },
    {
      "operation": "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
      "handler": {
        "class": "uk.gov.gchq.gaffer.operation.export.resultcache.handler.GetGafferResultCacheExportHandler",
        "timeToLive": 86400000,
        "storePropertiesPath": "cache-store.properties",
        "jsonSerialiserClass": "uk.gov.gchq.gaffer.traffic.serialisation.CustomJsonSerialiser"
      }
    }
  ]
}
```


Here we are simply registering the fact that ExportToGafferResultCache operation should be handled by the ExportToGafferResultCacheHandler handler. We also provide a path to the Gaffer cache store properties for the cache handler to create a Gaffer graph.
Then to register this file in your store.properties file you will need to add the following:

```
gaffer.store.operation.declarations=/path/to/ResultCacheExportOperations.json
```

If you are also adding NamedOperation handlers you can just supply a comma separated list of operation declaration files:

```
gaffer.store.operation.declarations=/path/to/NamedOperationDeclarations,/path/to/ResultCacheExportOperations.json
```

The JSON files can either be placed on your file system or bundled as a resource in your JAR or WAR archive.

For this example the cache-store.properties just references another MockAccumuloStore table:


```
gaffer.store.class=uk.gov.gchq.gaffer.accumulostore.MockAccumuloStore
gaffer.store.properties.class=uk.gov.gchq.gaffer.accumulostore.AccumuloProperties
accumulo.instance=someInstanceName
accumulo.zookeepers=aZookeeper
accumulo.table=gafferResultCache
accumulo.user=user01
accumulo.password=password
gaffer.store.job.executor.threads=1

```



#### Using Jobs
OK, now for some examples of using Jobs.

We will use the same basic schema and data from the first developer walkthrough.

Start by creating your user instance and graph as you will have done previously:


```java
final User user = new User("user01");
```


```java
final Graph graph = new Graph.Builder()
        .addSchemas(StreamUtil.openStreams(getClass(), "RoadAndRoadUseWithTimesAndCardinalities/schema"))
        .storeProperties(StreamUtil.openStream(getClass(), "mockaccumulostore.properties"))
        .build();
```

Then create a job, otherwise known as an operation chain:


```java
final OperationChain<CloseableIterable<? extends Element>> job = new OperationChain.Builder()
        .first(new GetElements.Builder()
                .input(new EntitySeed("10"))
                .view(new View.Builder()
                        .edge("RoadUse")
                        .build())
                .build())
        .build();
```

When you execute your job, instead of using the normal execute method on Graph you will need to use the executeJob method.


```java
final JobDetail initialJobDetail = graph.executeJob(job, user);
final String jobId = initialJobDetail.getJobId();
```

and the results is:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@706c61df[jobId=816d575e-42c5-4d08-b197-c34c65306e3d,userId=user01,status=RUNNING,startTime=1497347233181,endTime=<null>,opChain=uk.gov.gchq.gaffer.operation.OperationChain@528c868[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@466276d8, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@5ce8d869]],description=<null>]

```

As you can see this returns a JobDetail object containing your job id. The GetJobDetails operation allows you to check the status of your Job, e.g:


```java
final JobDetail jobDetail = graph.execute(
        new GetJobDetails.Builder()
                .jobId(jobId)
                .build(),
        user);
```

and now you can see the job has finished:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@3e111fc5[jobId=816d575e-42c5-4d08-b197-c34c65306e3d,userId=user01,status=FINISHED,startTime=1497347233181,endTime=1497347233285,opChain=uk.gov.gchq.gaffer.operation.OperationChain@528c868[operations=[uk.gov.gchq.gaffer.operation.impl.get.GetElements@466276d8, uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache@5ce8d869]],description=<null>]

```

You can actually get the details of all running and completed jobs using the GetAllJobDetails operation:


```java
final CloseableIterable<JobDetail> jobDetails = graph.execute(new GetAllJobDetails(), user);
```

Then finally you can get the results of your job using the GetJobResults operation:


```java
final CloseableIterable<?> jobResults = graph.execute(new GetJobResults.Builder()
        .jobId(jobId)
        .build(), user);
```

and the results were:

```
uk.gov.gchq.gaffer.data.element.Edge@6e4566f1[source=11,destination=10,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@4b6e2263[endDate=<java.util.Date>Wed May 03 23:59:59 BST 2000,count=<java.lang.Long>1,startDate=<java.util.Date>Wed May 03 00:00:00 BST 2000]]
uk.gov.gchq.gaffer.data.element.Edge@1b7c473a[source=10,destination=11,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@5e4bd84a[endDate=<java.util.Date>Tue May 02 23:59:59 BST 2000,count=<java.lang.Long>1,startDate=<java.util.Date>Tue May 02 00:00:00 BST 2000]]
uk.gov.gchq.gaffer.data.element.Edge@648c94da[source=10,destination=11,directed=true,group=RoadUse,properties=uk.gov.gchq.gaffer.data.element.Properties@2a62b5bc[endDate=<java.util.Date>Mon May 01 23:59:59 BST 2000,count=<java.lang.Long>2,startDate=<java.util.Date>Mon May 01 00:00:00 BST 2000]]

```




