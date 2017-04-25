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

_This page has been generated from code. To make any changes please update the getting started example walkthroughs in the [example](https://github.com/gchq/Gaffer/tree/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example) module, run it and replace the content of this page with the output._


1. [A *Very* Short Introduction to Gaffer](#a-very-short-introduction-to-gaffer)
2. [Walkthroughs](#walkthroughs)
   1. [Load some data and run a simple query](#load-some-data-and-run-a-simple-query)
   2. [Querying for specific Groups](#querying-for-specific-groups)
   3. [Filtering](#filtering)
   4. [Transforms](#transforms)
   5. [Visibilities](#visibilities)
   6. [Operation Chains](#operation-chains)
   7. [Subgraphs](#subgraphs)
   8. [Aggregation](#aggregation)
   9. [Cardinalities](#cardinalities)
   10. [Using LongsSketch to estimate the frequency of longs seen on an Element](#using-longssketch-to-estimate-the-frequency-of-longs-seen-on-an-element)
   11. [Using DoublesUnion to estimate the quantiles of doubles seen on an Element](#using-doublesunion-to-estimate-the-quantiles-of-doubles-seen-on-an-element)
   12. [Using ReservoirItemsUnion to store a random sample of strings seen on an Element](#using-reservoiritemsunion-to-store-a-random-sample-of-strings-seen-on-an-element)
   13. [Using Union to estimate the size of the graph](#using-union-to-estimate-the-size-of-the-graph)
   14. [Schemas](#schemas)
   15. [Jobs](#jobs)


## A *Very* Short Introduction to Gaffer

Gaffer allows you to take data, convert it into a graph, store it in a database and then run graph queries and analytics on it.

To do this you need to do a few things:
 - Choose a database - called the Gaffer [Store](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/store/Store.html) We've provided a couple for you and in the following examples we'll be using the [MockAccumuloStore](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/MockAccumuloStore.html). The MockAccumuloStore behaves exactly the same as the full [AccumuloStore](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/AccumuloStore.html) but means that you can run the code on your local machine without having to have a full Accumulo cluster.
 - Write an [ElementGenerator](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/generator/ElementGenerator.html) to convert your data into Gaffer Graph [Element](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/element/Element.html). We've provided some interfaces for you.
 - Write a [Schema](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/store/schema/Schema.html). This is a json document that describes your graph and is made up of 3 parts:
  - DataSchema - the Elements in your Graph; what classes represent your vertices, what [Properties](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/element/Properties.html) your Elements have and so on.
  - DataTypes - list of all the data types that are used in your data schema. For each type it defines the java class and a list of validation functions.
  - StoreTypes - describes how your data types are mapped into your Store, how they are aggregated and how they are serialised.
 - Write a Store Properties file. This contains information and settings about the specific instance of your store, for example hostnames, ports and so on.

When you've done these things you can write java applications to load and query the data.

Gaffer is hosted on [Maven Central](https://mvnrepository.com/search?q=uk.gov.gchq.gaffer) and can easily be incorporated into your own projects.

To use Gaffer the only required dependencies are the Gaffer graph module and a store module which corresponds to the data storage framework to utilise (currently limited to Apache Accumulo):

```
<dependency>
    <groupId>uk.gov.gchq.gaffer.core</groupId>
    <artifactId>graph</artifactId>
    <version>[gaffer.version]</version>
</dependency>
<dependency>
    <groupId>uk.gov.gchq.gaffer</groupId>
    <artifactId>accumulo-store</artifactId>
    <version>[gaffer.version]</version>
</dependency>
```

This will include all other mandatory dependencies. Other (optional) components can be added to your project as required.

Alternatively, you can download the code and compile it yourself.

Start by cloning the gaffer GitHub project.

```bash
git clone https://github.com/gchq/Gaffer.git
```

Then from inside the Gaffer folder run the maven 'quick' profile. There are quite a few dependencies to download so it is not actually that quick.

```bash
mvn clean install -Pquick
```

We've written some [Examples](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic) to show you how to get started.

## Running the Examples

The section below provides an overview of a number of examples of working with a Gaffer graph, including a description of the input and output at each stage.

It is possible to run these examples yourself using one of two methods:

* The examples can be run directly from the IDE of your choice, or
* The examples JAR file can be compiled and the examples can be executed from the command line.

In order to run the examples from the command line, first the examples JAR must be compiled:

```bash
mvn clean install -Pquick -PexampleJar
```

The examples can then be run from the JAR, for instance

```bash
java -cp example/example-graph/target/example-jar-with-dependencies.jar uk.gov.gchq.gaffer.example.gettingstarted.analytic.LoadAndQuery1
```
### Load some data and run a simple query

The code for this example is [LoadAndQuery1](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery1.java)

We'll walk through it in some detail.

First, let’s do the most basic thing; take some data from a file, load it into a [MockAccumuloStore](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/accumulostore/MockAccumuloStore.html) and then run a very simple query to return some graph edges that contain specific vertices. We'll also look at specific examples of the [ElementGenerator](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/generator/ElementGenerator.html) and [Schema](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/store/schema/Schema.html) we introduced in the previous section.


```csv
1,2
1,2
1,2
1,3
1,3
1,4
2,3
```


#### Generating Graph Elements

We have written a simple data generator to convert a line in a the data file to a Gaffer Edge:


```java
public class DataGenerator1 extends OneToOneElementGenerator<String> {

    @Override
    public Element getElement(final String line) {
        final String[] t = line.split(",");
        final Edge edge = new Edge("data");
        edge.setSource(t[0]);
        edge.setDestination(t[1]);
        edge.setDirected(false);
        edge.putProperty("count", 1);
        return edge;
    }

    @Override
    public String getObject(final Element element) {
        throw new UnsupportedOperationException();
    }
}
```

The `getElement` method takes a line from the data file as a String and returns a Gaffer [Edge](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/element/Edge.html).

We can do the following to take our integer pairs from csv and create Edges from them.


```java
final List<Element> elements = new ArrayList<>();
final DataGenerator1 dataGenerator = new DataGenerator1();
for (final String s : DataUtils.loadData(getData())) {
    elements.add(dataGenerator.getElement(s));
}
```

First we take a line from the file as a String and split on `","` to get two Strings, one for each of the integers.
Then we create a new Edge object with a label `"data"`. This label is the Edge's `Group` (more on what the `Group` is a bit later in this section).

We set the source vertex of the Edge to be the first integer in the pair and the destination vertex to be the second integer in the pair.

Next we set the Edge's directed flag to false, indicating that in this case our Edges aren't directed.

Finally we add a property called 'count' to our Edge. This is an integer and is going to represent how many times we've seen a particular Edge between two vertices. We're initialising this to be 1.

Now if you run the example you'll see that the first thing that's printed out is the individual Edges generated from the data file.

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 

```

#### Creating a Graph Object

The next thing we do is create a Gaffer [Graph](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/graph/Graph.html).


```java
final Graph graph = new Graph.Builder()
        .addSchemas(getSchemas())
        .storeProperties(getStoreProperties())
        .build();
```

To do this we reference 4 files:

- [dataSchema.json](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/resources/example/gettingstarted/1/schema/dataSchema.json)
- [dataTypes.json](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/resources/example/gettingstarted/1/schema/dataTypes.json)
- [storeTypes.json](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/resources/example/gettingstarted/1/schema/storeTypes.json)
- [mockaccumulostore.properties](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/resources/example/gettingstarted/1/mockaccumulostore.properties)

You'll notice that the `DataSchema`, `DataTypes` and `StoreTypes` are added to the Graph using the same method, `addSchema`. They can all be combined into a single file or broken into multiple parts, each added to the Graph using the `addSchema` method. However in these examples we'll keep the logical separation into `DataSchema`, `DataTypes` and `StoreTypes` because this helps to illustrate the different roles that the schemas fulfil.

##### The DataSchema

The DataSchema is a json document that describes the Elements in the Graph.

The first section describes the Edges we just created in the DataGenerator:


```json
{
  "edges": {
    "data": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    }
  }
}
```


We have one Edge Group, `"data"`. The Group simply labels a particular type of Edge defined by its vertex types, directed flag and set of properties.

The `“data”` Edges have source and destination vertices of type `"vertex.string"` and a single property called `"count"` of type `"count.int"`. These types are defined in the DataType file.

##### The DataTypes

The DataTypes is a json document that describes the types of objects used by Elements


```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo": true,
            "value": 0
          }
        }
      ]
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


First we'll look at `"vertex.string"`. This basically says that any object of type `"vertex.string"` is a Java String. The [Exists](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Exists.html) says that the object must exist (i.e is not null). The validator ensures that when we load data into the Graph any `"data"` Edge where the source and destination vertices are not a non-null String will be rejected.

The property `"count"` on the `"data"` Edges is of type `"count.int"`. This says that any object of type `"count.int"` is a Java Integer. This time the validator mandates that the count object's value must be greater than or equal to 0. If we have a `"data"` Edge with a count that's not an Integer or is an Integer but has a value less than 0 it won't be loaded into the Graph.

##### The StoreTypes

The next file used to instantiate our Graph is StoreTypes. For this example it is quite simple:

```json
{
  "types": {
    "count.int": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Sum"
      }
    }
  }
}
```


The StoreTypes file is specific to a particular Store. In our example we are using an in-memory 'Mock' Accumulo Store. In simple terms, data in Accumulo is stored in rows as keys and values where the key has multiple parts.
It describes how the data types are mapped into the database that backs the Gaffer Store you've chosen.

In our StoreTypes file we supply an [AggregateFunction](https://github.com/gchq/Gaffer/blob/master/core/function/src/main/java/uk/gov/gchq/gaffer/function/AggregateFunction.java) for the count.int type. Gaffer allows Edges of the same Group to be aggregated at query time.

If you run this example you'll see that the last thing that's printed to the console is:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=false, group='data', properties={count=<java.lang.Integer>1}} 

```

You can see that the counts have been aggregated. If you look in the data file, the pair '1,2' appears 3 times. When we generated the Edges we added a count for each of these and set it to 1 so we had 3 Edges from 1 to 2, each with a count of 1.

We've used the [Sum](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/aggregate/Sum.html) Aggregate Function in the DataSchema for the `”count”` property so when we query for them these three Edges with counts of 1 are returned as a single Edge with a count of 3.

##### The StoreProperties


```properties

gaffer.store.class=uk.gov.gchq.gaffer.accumulostore.SingleUseMockAccumuloStore
gaffer.store.properties.class=uk.gov.gchq.gaffer.accumulostore.AccumuloProperties
accumulo.instance=someInstanceName
accumulo.zookeepers=aZookeeper
accumulo.table=table1
accumulo.user=user01
accumulo.password=password
gaffer.store.job.tracker.class=uk.gov.gchq.gaffer.jobtracker.JcsJobTracker
gaffer.store.operation.declarations=JCSNamedOperationDeclarations.json,ResultCacheExportOperations.json

```


Finally we have the StoreProperties. As we said previously, this contains information specific to the actual instance of the Store you are using. This is covered in more detail in the [Accumulo Store User Guide](https://github.com/gchq/Gaffer/wiki/Accumulo-Store-User-Guide).

#### Loading and Querying Data

Now we've generated some Graph Edges and created a Graph, let's put the Edges in the Graph.

Start by creating a user:


```java
final User user = new User("user01");
```

Then using that user we can add the elements:


```java
final AddElements addElements = new AddElements.Builder()
        .elements(elements)
        .build();
graph.execute(addElements, user);
```

To do anything with the Elements in a Gaffer Graph we use an [Operation](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/Operation.html). In this case our Operation is [AddElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/add/AddElements.html).

Finally, we run a query to return all Edges in our Graph that contain the vertex "1". To do this we use a [GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html) Operation.


```java
final GetEdges<EntitySeed> query = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed("1"))
        .build();
final CloseableIterable<Edge> results = graph.execute(query, user);
```

#### Summary

In this example we've taken some simple pairs of integers in a file and, using a DataGenerator, converted them into Gaffer Graph Edges with a `”count”` property:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 

```

Then we loaded the Edges into a Gaffer Graph backed by a MockAccumuloStore and returned only the Edges containing the Vertex `”1”`. In our DataSchema we specified that we should sum the "count" property on Edges of the same Group between the same pair of Vertices. We get the following Edges returned, with their "counts" summed:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=false, group='data', properties={count=<java.lang.Integer>1}} 

```



### Querying for specific Groups

The code for this example is [LoadAndQuery2](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery2.java)

This time we'll see at what happens when we have more than one Group.

The data file for this example has simple pairs of integers, as before, but now each pair has a colour as well. It's worth noting that in the data file the same pairs sometimes appear more than once but with different colour labels:


```csv
1,2,red
1,2,red
1,2,green
1,2,green
1,2,yellow
1,3,red
1,3,green
1,4,red
2,3,green
```


#### Graph Elements

Like the previous example, we use a DataGenerator to turn each line of the file into a Gaffer Edge. The generator for this example is:

```java
public class DataGenerator2 extends OneToOneElementGenerator<String> {
    @Override
    public Element getElement(final String line) {
        final String[] t = line.split(",");
        final Edge edge = new Edge(t[2]);
        edge.setSource(t[0]);
        edge.setDestination(t[1]);
        edge.setDirected(false);
        edge.putProperty("count", 1);
        return edge;
    }

    @Override
    public String getObject(final Element element) {
        throw new UnsupportedOperationException();
    }
}
```

As before, we add a "count" property to each Edge but this time we use the colour label on each row of the file as the Group of the Edge. We get these Gaffer Edges from our data file:

```
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='green', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='green', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='yellow', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='green', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=false, group='green', properties={count=<java.lang.Integer>1}} 

```

#### Schemas

Because we now have multiple Groups, the DataSchema, is different to the previous example. We've still got the same types defined in the DataTypes and StoreTypes files, but we've now got more Edges:


```json
{
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    },
    "yellow": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    },
    "green": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    }
  }
}
```


The StoreProperties haven't changed because we are using exactly the same Store as before, we're just putting different data into it.

#### Loading and Querying the Data

We create a Graph and load the data using the [AddElements](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/add/AddElements.html) Operation exactly the same as in the previous example.

This time we'll run 2 queries using [GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html).

The first one is exactly the same as last time. We ask for all of the Edges containing the Vertex "1". The result is:

```
Edge{source=1, destination=2, directed=false, group='green', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='yellow', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='green', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={count=<java.lang.Integer>1}} 

```

The `”count”` properties are still aggregated but only within each Group.

Our second query is to return all "red" Edges. We still use the [GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html) Operation like before but this time we add a [View](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/elementdefinition/view/View.html) to it:


```java
final View view = new View.Builder()
        .edge("red")
        .build();
final GetEdges<EntitySeed> getRelatedRedEdges = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed("1"))
        .view(view)
        .build();
final CloseableIterable<Edge> redResults = graph.execute(getRelatedRedEdges, user);
```

and only get the "red" Edges containing Vertex "1" with their counts aggregated:

```
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={count=<java.lang.Integer>1}} 

```

Compare these results with the ones from the previous query.

We'll explore the [View](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/elementdefinition/view/View.html) in more detail over the next few examples.



### Filtering

The code for this example is [LoadAndQuery3](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery3.java)

In this example we’ll query for some Edges and filter the results based on the aggregated value of a property.

The Edges we generate are similar to example 1. We’ll just take some pairs of integers, create Edges with Group `”data”` and a `”count”` property:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1}} 

```

If we query for the Edges containing vertex `”1”` we get the Edges back with their counts aggregated:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>5}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>3}} 

```

Now let’s look at how to filter which Edges are returned based on the aggregated value of their count. For example, only return Edges containing vertex `”1”` where the `”count”` > 3.

We do this using a [View](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/elementdefinition/view/View.html) and [ViewElementDefinition](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/elementdefinition/view/ViewElementDefinition.html) like this:


```java
final View view = new View.Builder()
        .edge("data", new ViewElementDefinition.Builder()
                .preAggregationFilter(new ElementFilter.Builder()
                        .select("count")
                        .execute(new IsMoreThan(3))
                        .build())
                .build())
        .build();
final GetEdges<EntitySeed> getRelatedEdgesWithCountMoreThan3 = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed("1"))
        .view(view)
        .build();
final CloseableIterable<Edge> filteredResults = graph.execute(getRelatedEdgesWithCountMoreThan3, user);
```

In the dataTypes file we specify validation conditions. You’ll see that we’ve specified there that the `”count”` property’s value must be >= 0:


```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo": true,
            "value": 0
          }
        }
      ]
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


Our ViewElementDefinition allows us to override this by using a [FilterFunction](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/FilterFunction.html) function.

If we run the query, we now get only those vertex `”1”` Edges where the `”count”` > 3:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>5}} 

```



### Transforms

The code for this example is [LoadAndQuery4](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery4.java)

In this example we’ll look at how to query for a some Edges and then add a new property to the Edges in the result set.

The consists of pairs of integers as usual, but this time we have an extra value associated with each pair:


```csv
1,2,6
1,2,9
1,2,12
1,2,5
1,2,77
1,2,99
1,2,3
1,2,12
1,3,2
1,3,77
1,3,51
```


From this we’ll create edges with a `”count”` property as usual and an additional property, we’ll call it `”thing”` derived from the third value in the data file:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>6}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>9}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>12}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>5}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>77}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>99}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>3}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>12}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>2}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>77}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>1, thing=<java.lang.Integer>51}} 

```

Then we run a [GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html) query for vertex `”1”` like we’ve done before to get the aggregated results:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>8, thing=<java.lang.Integer>223}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>3, thing=<java.lang.Integer>130}} 

```

Nothing we haven’t seen before.

Now we’ll add a new property to these results at query time. This is an example of a transient property - a property that is not persisted, just created at query time by transform functions. We’ll calculate the mean value of `”thing”` for each Edge summary.

To do this we create an [ElementTransformer](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/element/function/ElementTransformer.html):


```java
final ElementTransformer mean = new ElementTransformer.Builder()
        .select("thing", "count")
        .project("mean")
        .execute(new MeanTransform())
        .build();
```

This `select`s the `”count”` and `”thing”` properties and maps, or `projects`, them into the `”mean”` property. The [Function](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/Function.html) that does the mapping is a [TransformFunction](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/TransformFunction.html); in this case a [MeanTransform](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/function/transform/MeanTransform.java).

We add the new `”mean”` property to the result Edge set using a `View` and then execute the operation.


```java
final View view = new View.Builder()
        .edge("data", new ViewElementDefinition.Builder()
                .transientProperty("mean", Float.class)
                .transformer(mean)
                .build())
        .build();

final GetEdges<EntitySeed> getRelatedEdgesWithMean = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed("1"))
        .view(view)
        .build();
final CloseableIterable<Edge> transientResults = graph.execute(getRelatedEdgesWithMean, user);
```

If you run the query you’ll get:

```
Edge{source=1, destination=2, directed=false, group='data', properties={mean=<java.lang.Float>27.875, count=<java.lang.Integer>8, thing=<java.lang.Integer>223}} 
Edge{source=1, destination=3, directed=false, group='data', properties={mean=<java.lang.Float>43.333332, count=<java.lang.Integer>3, thing=<java.lang.Integer>130}} 

```

Comparing with the previous query we’ve now got a new `”mean”` property on the results.



### Visibilities

The code for this example is [LoadAndQuery5](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery5.java)

In this example we'll add a visibility to our Edges so that we can control access to them.

Each row in our data file is a pair of integers with a colour label and a visibility. The visibility is either `"public"` or `"private"`. Anyone should be able to see Edges labelled `"public"` but only those with the correct credentials should be able to see `"private"` Edges. Of course, those allowed to access `"private"` Edges can also see `"public"` Edges.

```csv
1,2,red,public
1,2,red,public
1,2,red,private
1,2,red,private
1,3,red,private
1,4,red,public
1,4,red,public
```


First we'll have a step through of the code and see what happens when we run it. Then we'll go into a bit more detail about how it all works.

We have updated the generated to add the visibility label as a new property, a Java String, on the Edges:

```java
public class DataGenerator5 extends OneToOneElementGenerator<String> {

    @Override
    public Element getElement(final String line) {
        final String[] t = line.split(",");
        final Edge edge = new Edge(t[2]);
        edge.setSource(t[0]);
        edge.setDestination(t[1]);
        edge.putProperty("count", 1);
        edge.putProperty("visibility", t[3]);
        return edge;
    }

    @Override
    public String getObject(final Element element) {
        throw new UnsupportedOperationException();
    }
}
```

The generated elements are:

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>1}} 

```

Because we've added an extra property we need to add it to the DataSchema - all the edges get a new `"visibility"` property. We have also told Gaffer that whenever it sees a property called 'visibility' this is a special property and should be used for restricting a user's visibility of the data.:

```json
{
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int",
        "visibility": "visibility.string"
      }
    },
    "yellow": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int",
        "visibility": "visibility.string"
      }
    },
    "green": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int",
        "visibility": "visibility.string"
      }
    }
  },
  "visibilityProperty": "visibility"
}
```


and we've defined a new `"visibility.string"` type in our DataTypes, which is a Java String and must be non-null to be loaded into the Graph.:

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo": true,
            "value": 0
          }
        }
      ]
    },
    "visibility.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


We've also updated the StoreTypes and specified that the visibility property is serialised using the custom [VisibilitySerialiser](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/serialiser/VisibilitySerialiser.java) aggregated using the [VisibilityAggregator](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/function/aggregate/VisibilityAggregator.java) function.

```json
{
  "types": {
    "count.int": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Sum"
      }
    },
    "visibility.string": {
      "serialiserClass": "uk.gov.gchq.gaffer.example.gettingstarted.serialiser.VisibilitySerialiser",
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.example.gettingstarted.function.aggregate.VisibilityAggregator"
      }
    }
  }
}
```



After creating a Graph and adding our Edges to it we run a simple query to get back all edges containing vertex `"1"`... and we get nothing back.
This is because the user we ran the query with was not allowed to see "public" or "private", no edges were returned.

We can create a user that can see `public` Edges (and therefore not `private` edges) and update the query to use this user.


```java
final User publicUser = new User.Builder()
        .userId("publicUser")
        .dataAuth("public")
        .build();

final GetEdges<EntitySeed> getPublicRelatedEdges = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed("1"))
        .build();

final CloseableIterable<Edge> publicResults = graph.execute(getPublicRelatedEdges, publicUser);
```

If we rerun the query with a public user, we just get back the `public` Edges:

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 

```

We can also create a user that can see `private` Edges (and therefore `public` ones as well):


```java
final User privateUser = new User.Builder()
        .userId("privateUser")
        .dataAuth("private")
        .build();

final GetEdges<EntitySeed> getPrivateRelatedEdges = new GetEdges.Builder<EntitySeed>()
        .addSeed(new EntitySeed("1"))
        .build();

final CloseableIterable<Edge> privateResults = graph.execute(getPrivateRelatedEdges, privateUser);
```

If we rerun the query with the private user, we get back all of the Edges:

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>4}} 
Edge{source=1, destination=3, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 

```

Notice that the Edges have been aggregated. The `public` and `private` edges have been merged into a single Edge with `private` visibility.



### Operation Chains

The code for this example is [LoadAndQuery6](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery6.java)

In the previous examples we have had several steps to get data into Gaffer.
In this example we will show you a way of using an operation chain to both generate the elements from the data file and add them directly to the graph.

The schema is very similar to the previous examples except that the edges are now directed and the data now also contains is:


```csv
1,2
1,2
1,2
1,3
1,3
1,4
2,3
3,4
3,1
4,1
4,1
4,2
```


Operation chains are simply a list of operations in which the operations are executed sequentially, using the output from the first operation as the input to the next operation.
This allows us to simplifying the addition of elements from the data file. It can now be done as follows:


```java
final DataGenerator6 dataGenerator = new DataGenerator6();
final List<String> data = DataUtils.loadData(getData());

final OperationChain addOpChain = new OperationChain.Builder()
        .first(new GenerateElements.Builder<String>()
                .generator(dataGenerator)
                .objects(data)
                .build())
        .then(new AddElements())
        .build();

graph.execute(addOpChain, user);
```

This chain consists of 2 operations.
The first, GenerateElements, which takes the data and a data generator and generates the Gaffer edges.
The second, AddElements, simply takes the generated elements and adds them to the graph.
This operation chain can then be executed on the graph as before.


Another example of using an operation chain is when we are traversing the graph.


```java
final OperationChain<CloseableIterable<String>> opChain =
        new OperationChain.Builder()
                .first(new GetAdjacentEntitySeeds.Builder()
                        .addSeed(new EntitySeed("1"))
                        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                        .build())
                .then(new GetEdges.Builder<EntitySeed>()
                        .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                        .build())
                .then(new GenerateObjects.Builder<Edge, String>()
                        .generator(dataGenerator)
                        .build())
                .build();

final CloseableIterable<String> results = graph.execute(opChain, user);
```

This operation chain takes starts with a seed (vertex) traverses down all outgoing edges using the [GetAdjacentEntitySeeds](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetAdjacentEntitySeeds.html) operation and then returns all the following connected edges using the [GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html) operation. Before returning the results the edges are converted back into the original csv data format using the [GenerateObjects](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/generate/GenerateObjects.html) operation.
In order to convert the edges back into the initial csv format we have implemented the getObjects method in [ElementGenerator](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/data/generator/ElementGenerator.html). The generator adds the count property as a third variable in the csv output.


```java
public class DataGenerator6 extends OneToOneElementGenerator<String> {

    @Override
    public Element getElement(final String line) {
        final String[] t = line.split(",");
        final Edge edge = new Edge("data");
        edge.setSource(t[0]);
        edge.setDestination(t[1]);
        edge.setDirected(true);

        final int count;
        if (t.length > 2 && null != t[2]) {
            count = Integer.parseInt(t[2]);
        } else {
            count = 1;
        }
        edge.putProperty("count", count);
        return edge;
    }

    @SuppressFBWarnings(value = "BC_UNCONFIRMED_CAST", justification = "If an element is not an Entity it must be an Edge")
    @Override
    public String getObject(final Element element) {
        if (element instanceof Entity) {
            throw new UnsupportedOperationException();
        } else {
            final Edge edge = ((Edge) element);
            return edge.getSource() + "," + edge.getDestination() + "," + edge.getProperty("count");
        }
    }
}
```

When we execute this query we get:

```csv
2,3,1
3,1,1
3,4,1
4,1,2
4,2,1

```

You can see the data has been converted straight back into csv.

Operation chains work with any combination of operations where sequential operations have compatible output/input formats.

For more examples of different types of operations see [Operation Examples](https://github.com/gchq/Gaffer/wiki/operation-examples).



### Subgraphs

The code for this example is [LoadAndQuery7](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery7.java)

This example extends the previous operation chain example and demonstrates how a subgraph could be create using a single operation chain.

The schema and data is the same as the previous example. We start by loading the data into the graph as we have done previously.

The operation chain is built up using several [GetEdges](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/get/GetEdges.html) operations. In between each of these operations we cache the results in memory using a LinkedHashSet (so this is only applicable to small subgraphs) by executing the [Export](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/Export.html) operation.
In order to chain the get related edges operations together we also have to extract the destination vertex of each edge first using an [EntitySeedExtractor](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/data/generator/EntitySeedExtractor.html):


```java
final EntitySeedExtractor destVerticesExtractor = new EntitySeedExtractor(
        new IsEdgeValidator(),
        new AlwaysValid<>(),
        true,
        IdentifierType.DESTINATION);
```

For each edge this will check the input is an edge, skipping any entities (we only have edges in our graph so this isn't a problem'), then return the destination vertex. Once we have a collection of vertices we are then able to pass the result into our next get related edges operation.

We can repeat this combination of operations for extract a subgraph contain 'x' number of hops around the graph. In this example we will just do 2 hops. We finish off by using a [GetExport](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/operation/impl/export/GetExport.html) operation to return the set of edges.

The full chain looks like:


```java
final OperationChain opChain = new OperationChain.Builder()
        .first(new GetEdges.Builder<EntitySeed>()
                .seeds(seeds)
                .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                .view(view)
                .build())
        .then(new ExportToSet())
        .then(new GenerateObjects<Edge, EntitySeed>(destVerticesExtractor))
        .then(new GetEdges.Builder<EntitySeed>()
                .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                .view(view)
                .build())
        .then(new ExportToSet())
        .then(new GetSetExport())
        .build();

final Iterable<Edge> subGraph = (Iterable<Edge>) graph.execute(opChain, user);
```

For each 'hop' we could use a different View, to specify the edges we wish to hop down and different filters to apply.

The result is:

```csv
Edge{source=1, destination=2, directed=true, group='data', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=3, directed=true, group='data', properties={count=<java.lang.Integer>2}} 

```



### Aggregation

The code for this example is [LoadAndQuery8](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery8.java)

This example demonstrates the aggregation functionality in Gaffer. Aggregation is applied at ingest and query time.

1. Ingest aggregation permanently aggregates similar elements together. Elements will be aggregated if:
    1. An entity has the same group, vertex, visibility and any specified groupBy property values are identical.
    2. An edge has the same group, source, destination, directed and any specified groupBy property values are identical.
2. Query aggregation allows additional summarisation depending on a user's visibility permissions and any overridden groupBy properties provided at query time.

The data file for this example has simple pairs of integers, as before and each pair has a timestamp and a visibility (public or private):


```csv
1,2,01/01/2016 00:00:00,public
1,2,01/01/2016 00:00:00,private
1,2,01/01/2016 01:00:00,public
1,2,01/01/2016 02:00:00,public
1,2,01/01/2016 03:00:00,public
1,2,02/01/2016 00:00:00,public
1,2,02/01/2016 01:00:00,public
1,2,02/01/2016 02:00:00,public
1,2,03/01/2016 00:00:00,private
1,2,04/01/2016 00:00:00,private
1,3,01/01/2016 00:00:00,public
1,3,01/01/2016 01:00:00,public
1,3,02/01/2016 00:00:00,public
1,3,03/01/2016 00:00:00,public
1,3,04/01/2016 00:00:00,public
```


The schema is similar to what we have seen before, but we have added a start date and a end date property. These properties have been added to the groupBy field. Properties in the groupBy will be used to determine whether elements should be aggregated together at ingest.

##### Data schema

```json
{
  "edges": {
    "data": {
      "source": "vertex",
      "destination": "vertex",
      "directed": "true",
      "properties": {
        "startDate": "date.earliest",
        "endDate": "date.latest",
        "count": "count.long",
        "visibility": "visibility"
      },
      "groupBy": [
        "startDate",
        "endDate"
      ]
    }
  },
  "visibilityProperty": "visibility"
}
```


##### Data types

```json
{
  "types": {
    "vertex": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "date.earliest": {
      "class": "java.util.Date",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "date.latest": {
      "class": "java.util.Date",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "count.long": {
      "class": "java.lang.Long",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "true": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsTrue"
          }
        }
      ]
    },
    "visibility": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    }
  }
}
```


##### Store types

```json
{
  "types": {
    "count.long": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Sum"
      }
    },
    "date.earliest": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.ComparableMin"
      }
    },
    "date.latest": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.ComparableMax"
      }
    },
    "visibility": {
      "serialiserClass": "uk.gov.gchq.gaffer.example.gettingstarted.serialiser.VisibilitySerialiser",
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.example.gettingstarted.function.aggregate.VisibilityAggregator"
      }
    }
  }
}
```


Once we have loaded the data into Gaffer, we can fetch all the edges using a user that can see both public and private data.

```java
final GetAllEdges allEdgesOperation = new GetAllEdges();

final Iterable<Edge> edges = graph.execute(allEdgesOperation, user);
```

All edges:

```
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>private, endDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016, count=<java.lang.Long>5, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Sun Jan 03 00:00:00 GMT 2016, count=<java.lang.Long>3, startDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016}} 
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>private, endDate=<java.util.Date>Mon Jan 04 00:00:00 GMT 2016, count=<java.lang.Long>1, startDate=<java.util.Date>Sun Jan 03 00:00:00 GMT 2016}} 
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>private, endDate=<java.util.Date>Tue Jan 05 00:00:00 GMT 2016, count=<java.lang.Long>1, startDate=<java.util.Date>Mon Jan 04 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016, count=<java.lang.Long>2, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Sun Jan 03 00:00:00 GMT 2016, count=<java.lang.Long>1, startDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Mon Jan 04 00:00:00 GMT 2016, count=<java.lang.Long>1, startDate=<java.util.Date>Sun Jan 03 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Tue Jan 05 00:00:00 GMT 2016, count=<java.lang.Long>1, startDate=<java.util.Date>Mon Jan 04 00:00:00 GMT 2016}} 

```

You will see in the results, the timestamp has been converted into start and end dates - the midnight before and after the timestamp. This effectively creates a time bucket with day granularity. So all edges with a timestamp on the same day have been aggregated together (ingest aggregation). These aggregated edges have had all their properties aggregated together using the aggregate functions specified in the schema. At query time, the query time aggregation merged together similar edges with the same visibility, so 'public' and 'private' edges have become 'private' edges.


Next we will further demonstrate query time aggregation and get all the 'data' edges with the same source to the same destination to be aggregated together, regardless of the start and end dates. This is achieved by overriding the groupBy field with empty array so no properties are grouped on. Here is the operation:

```java
final GetAllEdges edgesSummarisedOperation = new GetAllEdges.Builder()
        .view(new View.Builder()
                .edge("data", new ViewElementDefinition.Builder()
                        .groupBy() // set the group by properties to 'none'
                        .build())
                .build())
        .build();

final Iterable<Edge> edgesSummarised = graph.execute(edgesSummarisedOperation, user);
```

The summarised edges are as follows:

```
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>private, endDate=<java.util.Date>Tue Jan 05 00:00:00 GMT 2016, count=<java.lang.Long>10, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Tue Jan 05 00:00:00 GMT 2016, count=<java.lang.Long>5, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 

```

We now have 2 'data' edges, 1 to 2 and 1 to 3. These edges are summaries of all the 'data' edges from 1 to 2 or 1 to 3. You can see the count property has been aggregated.


If we apply some pre aggregation filtering, we can return a time window summary of the edges. The new operation looks like:

```java
final GetAllEdges edgesSummarisedInTimeWindowOperation = new GetAllEdges.Builder()
        .view(new View.Builder()
                .edge("data", new ViewElementDefinition.Builder()
                        .preAggregationFilter(new ElementFilter.Builder()
                                        .select("startDate")
                                        .execute(new IsMoreThan(JAN_01_16, true))
                                        .select("endDate")
                                        .execute(new IsLessThan(JAN_02_16, true))
                                        .build()
                        )
                        .groupBy() // set the group by properties to 'none'
                        .build())
                .build())
        .build();

final Iterable<Edge> edgesSummarisedInTimeWindow = graph.execute(edgesSummarisedInTimeWindowOperation, user);
```

The time window summaries are:

```
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>private, endDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016, count=<java.lang.Long>5, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016, count=<java.lang.Long>2, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 

```

Again we have 2 edges, but this time the edges only contain data from within the time window of Jan 01 2016 to Jan 02 2016 (inclusive), demonstrating all edges within that window have been summarised together.

Finally we can repeat the previous time window query, with a user who can only see public data (not private). In this case the summarised edges don't contain any private data.
The public time window summaries are:

```
Edge{source=1, destination=2, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016, count=<java.lang.Long>4, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 
Edge{source=1, destination=3, directed=true, group='data', properties={visibility=<java.lang.String>public, endDate=<java.util.Date>Sat Jan 02 00:00:00 GMT 2016, count=<java.lang.Long>2, startDate=<java.util.Date>Fri Jan 01 00:00:00 GMT 2016}} 

```




### Cardinalities

The code for this example is [LoadAndQuery9](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery9.java)

This example demonstrates how storing a HyperLogLogPlus object on each vertex in a graph allows us to quickly estimate its degree (i.e. the number of edges it is involved in). The estimate can be obtained without scanning through all the edges involving a node and so is very quick, even if the degree is very large.

To add properties to vertices we need to add an Entity to our schema. Entities are associated with a vertex and contain a set of properties about that vertex.

##### Data schema
This is our new data schema. You can we we have added a Cardinality Entity. This will be added to every vertex in the Graph. This Entity has a 'Cardinality' property that will hold the cardinality value.

```json
{
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    },
    "blue": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    }
  },
  "entities": {
    "Cardinality": {
      "vertex": "vertex.string",
      "properties": {
        "edgeGroup": "set",
        "hllp": "hllp",
        "count": "count.int"
      },
      "groupBy": [
        "edgeGroup"
      ]
    }
  }
}
```


The data schema now also has 2 different edges, a red edge and a blue edge. To allow users to differentiate between the cardinality of each edge we have added an edgeGroup property to the Cardinality Entity. This property is included in the groupBy so that it prevents Cardinalities for the different edge colours being merged together.

##### Data types
We have added a new data type - hllp. This is a HyperLogLogPlus object.

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo": true,
            "value": 0
          }
        }
      ]
    },
    "set": {
      "class": "java.util.TreeSet"
    },
    "hllp": {
      "class": "com.clearspring.analytics.stream.cardinality.HyperLogLogPlus"
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```



##### Store types
Here we have added in the serialiser and aggregator for the HyperLogLogPlus object. Gaffer will automatically aggregate the cardinalities, using the provided aggregator, so they will keep up to date as new elements are added to the graph.

```json
{
  "types": {
    "count.int": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Sum"
      }
    },
    "set": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.SetAggregator"
      }
    },
    "hllp": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.sketches.function.aggregate.HyperLogLogPlusAggregator"
      },
      "serialiserClass": "uk.gov.gchq.gaffer.sketches.serialisation.HyperLogLogPlusSerialiser"
    }
  }
}
```



Here are all the edges loaded into the graph:

```
Edge{source=1, destination=2, directed=false, group='blue', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=5, directed=false, group='blue', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=2, destination=6, directed=false, group='blue', properties={count=<java.lang.Integer>1}} 

```


We can fetch all cardinalities for all the vertices using the following operation:

```java
final GetAllEntities getAllCardinalities =
        new GetAllEntities.Builder()
                .view(new View.Builder()
                        .entity("Cardinality")
                        .build())
                .build();
```

If we look at the cardinality value of the HyperLogLogPlus property the values are:

```
Vertex 1 [red]: 3
Vertex 1 [blue]: 2
Vertex 2 [red]: 2
Vertex 2 [blue]: 2
Vertex 3 [red]: 2
Vertex 4 [red]: 1
Vertex 5 [blue]: 1
Vertex 6 [blue]: 1

```

You can see we get a different cardinality value for the different colour edges at each vertex. If we want to merge these cardinalities together we can add 'groupBy=[]' to the operation view to override the groupBy defined in the schema.

```java
final GetAllEntities getAllSummarisedCardinalities =
        new GetAllEntities.Builder()
                .view(new View.Builder()
                        .entity("Cardinality", new ViewElementDefinition.Builder()
                                .groupBy()
                                .build())
                        .build())
                .build();
```
Now you can see the cardinality values have been merged together at each vertex:

```
Vertex 1 [blue, red]: 4
Vertex 2 [blue, red]: 3
Vertex 3 [red]: 2
Vertex 4 [red]: 1
Vertex 5 [blue]: 1
Vertex 6 [blue]: 1

```

For large Graphs it is not recommended to use the 'Get All' methods as this could result in a full scan of the data and may return a lot of results. This next snippet shows you how you can query for a single cardinality value.

```java
final GetEntities<EntitySeed> getCardinalities =
        new GetEntities.Builder<EntitySeed>()
                .addSeed(new EntitySeed("1"))
                .view(new View.Builder()
                        .entity("Cardinality", new ViewElementDefinition.Builder()
                                .preAggregationFilter(new ElementFilter.Builder()
                                        .select("edgeGroup")
                                        .execute(new IsEqual(CollectionUtil.treeSet("red")))
                                        .build())
                                .build())
                        .build())
                .build();
```
As you can see the query just simply asks for an entities at vertex '1' and filters for only 'Cardinality' entities that have an edgeGroup property equal to 'red'. The result is:

```
Vertex 1 [red]: 3

```



### Using LongsSketch to estimate the frequency of longs seen on an Element

The code for this example is [LoadAndQuery10](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery10.java)

This example demonstrates how the LongsSketch sketch from the Data Sketches library can be used to maintain estimates of the frequencies of longs stored on on vertices and edges. For example suppose every time an edge is observed there is a long value associated with it which specifies the size of the interaction. Storing all the different longs on the edge could be expensive in storage. Instead we can use a LongsSketch which will give us approximate counts of the number of times a particular long was observed.

##### Data schema
This is our new data schema. The edge has a property called 'longsSketch'. This will store the LongsSketch object.

```json
{
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "longsSketch": "longs.sketch"
      }
    }
  }
}
```


##### Data types
We have added a new data type - 'longs.sketch'. This is a com.yahoo.sketches.frequencies.LongsSketch object.

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "longs.sketch": {
      "class": "com.yahoo.sketches.frequencies.LongsSketch"
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


##### Store types
Here we have added in the serialiser and aggregator for the LongsSketch object. Gaffer will automatically aggregate these sketches, using the provided aggregator, so they will keep up to date as new edges are added to the graph.

```json
{
  "types": {
    "longs.sketch": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.sketches.datasketches.frequencies.function.aggregate.LongsSketchAggregator"
      },
      "serialiserClass": "uk.gov.gchq.gaffer.sketches.datasketches.frequencies.serialisation.LongsSketchSerialiser"
    }
  }
}
```


Only one edge is in the graph. This was added 1000 times, and each time it had the 'longs.sketch' property containing a randomly generated long between 0 and 9 (inclusive). The sketch does not retain all the distinct occurrences of these long values, but allows one to estimate the number of occurrences of the different values. Here is the Edge:

```
Edge{source=A, destination=B, directed=false, group='red', properties={longsSketch=<com.yahoo.sketches.frequencies.LongsSketch>FrequentLongsSketch:
  Stream Length    : 1000
  Max Error Offset : 0
ReversePurgeLongHashMap:
         Index:     States              Values Keys
             0:          1                 112 0
             3:          1                  96 6
             5:          1                  98 9
             6:          2                  92 4
             7:          1                  91 2
             8:          2                  98 8
             9:          5                 103 5
            12:          1                 106 1
            13:          1                  99 7
            14:          1                 105 3
}} 

```

This is not very illuminating as this just shows the default `toString()` method on the sketch. To get value from it we need to call methods on the LongsSketch object. Let's get estimates of the frequencies of the values 1 and 9.

We can fetch all cardinalities for all the vertices using the following code:

```java
final GetEdges<EdgeSeed> query = new GetEdges.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed("A", "B", false))
        .build();
final Iterable<Edge> edges = graph.execute(query, user);
final Edge edge = edges.iterator().next();
final LongsSketch longsSketch = (LongsSketch) edge.getProperty("longsSketch");
final String estimates = "Edge A-B: 1L seen approximately " + longsSketch.getEstimate(1L)
    + " times, 9L seen approximately " + longsSketch.getEstimate(9L) + " times.";
```

The results are as follows. As 1000 edges were generated with a long randomly sampled from 0 to 9 then the occurrence of each is approximately 100.

```
Edge A-B: 1L seen approximately 106 times, 9L seen approximately 98 times.

```



### Using DoublesUnion to estimate the quantiles of doubles seen on an Element

The code for this example is [LoadAndQuery11](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery11.java)

This example demonstrates how the DoublesUnion sketch from the Data Sketches library can be used to maintain estimates of the quantiles of a distribution of doubles. Suppose that every time an edge is observed, there is a double value associated with it, for example a value between 0 and 1 giving the score of the edge. Instead of storing a property that contains all the doubles observed, we can store a DoublesUnion which will allow us to estimate the median double, the 99th percentile, etc.

##### Data schema
This is our new data schema. The edge has a property called 'doublesUnion'. This will store the DoublesUnion object.

```json
{
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "doublesUnion": "doubles.union"
      }
    }
  }
}
```


##### Data types
We have added a new data type - 'doubles.union'. This is a com.yahoo.sketches.quantiles.DoublesUnion object.

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "doubles.union": {
      "class": "com.yahoo.sketches.quantiles.DoublesUnion"
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


##### Store types
Here we have added in the serialiser and aggregator for the DoublesUnion object. Gaffer will automatically aggregate these sketches, using the provided aggregator, so they will keep up to date as new edges are added to the graph.

```json
{
  "types": {
    "doubles.union": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.sketches.datasketches.quantiles.function.aggregate.DoublesUnionAggregator"
      },
      "serialiserClass": "uk.gov.gchq.gaffer.sketches.datasketches.quantiles.serialisation.DoublesUnionSerialiser"
    }
  }
}
```


Only one edge is in the graph. This was added 1000 times, and each time it had the 'doublesUnion' property containing a randomly generated double from the normal distribution with mean 0 and standard distribution 1. The sketch does not retain all the distinct occurrences of these double values, but allows one to estimate the quantiles of the distribution of these values. Here is the Edge:

```
Edge{source=A, destination=B, directed=false, group='red', properties={doublesUnion=<com.yahoo.sketches.quantiles.HeapDoublesUnion>
### HeapDoublesSketch SUMMARY: 
   K                            : 128
   N                            : 1,000
   Levels (Total, Valid)        : 2, 2
   Level Bit Pattern            : 11
   BaseBufferCount              : 232
   Retained Items               : 488
   Storage Bytes                : 3,936
   Normalized Rank Error        : 1.725%
   Min Value                    : -3.148
   Max Value                    : 3.112
### END SKETCH SUMMARY
}} 

```

This is not very illuminating as this just shows the default `toString()` method on the sketch. To get value from it we need to call methods on the DoublesUnion object. We can get an estimate for the 25th, 50th and 75th percentiles on edge A-B using the following code:

```java
final GetEdges<EdgeSeed> query = new GetEdges.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed("A", "B", false))
        .build();
final Iterable<Edge> edges = graph.execute(query, user);
final Edge edge = edges.iterator().next();
final DoublesUnion doublesUnion = (DoublesUnion) edge.getProperty("doublesUnion");
final double[] quantiles = doublesUnion.getResult().getQuantiles(new double[]{0.25D, 0.5D, 0.75D});
final String quantilesEstimate = "Edge A-B with percentiles of double property - 25th percentile: " + quantiles[0]
        + ", 50th percentile: " + quantiles[1]
        + ", 75th percentile: " + quantiles[2];
```

The results are as follows. This means that 25% of all the doubles on edge A-B had value less than -0.66, 50% had value less than -0.01 and 75% had value less than 0.64 (the results of the estimation are not deterministic so there may be small differences between the values below and those just quoted).

```
Edge A-B with percentiles of double property - 25th percentile: -0.6622310432085671, 50th percentile: -0.013715972925253405, 75th percentile: 0.6412871980097263

```

We can also get the cumulative density function of the distribution of the doubles:

```java
final GetEdges<EdgeSeed> query2 = new GetEdges.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed("A", "B", false))
        .build();
final Iterable<Edge> edges2 = graph.execute(query2, user);
final Edge edge2 = edges2.iterator().next();
final DoublesSketch doublesSketch2 = ((DoublesUnion) edge2.getProperty("doublesUnion")).getResult();
final double[] cdf = doublesSketch2.getCDF(new double[]{0.0D, 1.0D, 2.0D});
final String cdfEstimate = "Edge A-B with CDF values at 0: " + cdf[0]
        + ", at 1: " + cdf[1]
        + ", at 2: " + cdf[2];
```

The results are:

```
Edge A-B with CDF values at 0: 0.507, at 1: 0.843, at 2: 0.986

```



### Using ReservoirItemsUnion to store a random sample of strings seen on an Element

The code for this example is [LoadAndQuery12](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery12.java)

This example demonstrates how the ReservoirItemsUnion<String> sketch from the Data Sketches library can be used to maintain estimates of properties on vertices and edges. The ReservoirItemsUnion<String> sketch allows a sample of a set of strings to be maintained. We give two examples of this. The first is if when an edge is observed there is a string property associated to it, and there are a lot of different values of that string. We may not want to store all the different values of the string, but we may want to see a random sample of them. The second example is to store on an Entity a sketch which gives a sample of the vertices that are connected to the vertex. Even if we are storing all the edges then producing a random sample of the vertices attached to a vertex may not be quick (for example if a vertex has degree 10,000 then producing a sample of a random 10 neighbours would require scanning all the edges - storing the sketch on the Entity means that the sample will be precomputed and can be returned without scanning the edges).

##### Data schema
This is our new data schema. The edge has a property called 'stringsSample'. This will store the ReservoirItemsUnion<String> object. The entity has a property called 'neighboursSample'. This will also store a ReservoirItemsUnion<String> object.

```json
{
  "entities": {
    "blueEntity": {
      "vertex": "vertex.string",
      "properties": {
        "neighboursSample": "reservoir.strings.union"
      }
    }
  },
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "stringsSample": "reservoir.strings.union"
      }
    },
    "blue": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false"
    }
  }
}
```


##### Data types
We have added a new data type - 'reservoir.strings.union'. This is a com.yahoo.sketches.sampling.ReservoirItemsUnion object.

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "reservoir.strings.union": {
      "class": "com.yahoo.sketches.sampling.ReservoirItemsUnion"
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


##### Store types
Here we have added in the serialiser and aggregator for the ReservoirItemsUnion object. Gaffer will automatically aggregate these sketches, using the provided aggregator, so they will keep up to date as new edges are added to the graph.

```json
{
  "types": {
    "reservoir.strings.union": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.sketches.datasketches.sampling.function.aggregate.ReservoirItemsUnionAggregator"
      },
      "serialiserClass": "uk.gov.gchq.gaffer.sketches.datasketches.sampling.serialisation.ReservoirStringsUnionSerialiser"
    }
  }
}
```


An edge A-B of group "red" was added to the graph 1000 times. Each time it had the stringsSample property containing a randomly generated string. Here is the edge:
```
Edge{source=A, destination=B, directed=false, group='red', properties={stringsSample=<com.yahoo.sketches.sampling.ReservoirItemsUnion>
### ReservoirItemsUnion SUMMARY: 
   Max k: 20
   Gadget summary: 
### ReservoirItemsSketch SUMMARY: 
   k            : 20
   n            : 1000
   Current size : 20
   Resize factor: X8
### END SKETCH SUMMARY
### END UNION SUMMARY
}} 

```

This is not very illuminating as this just shows the default `toString()` method on the sketch. To get value from it we need to call a method on the ReservoirItemsUnion object:

```java
final GetEdges<EdgeSeed> query = new GetEdges.Builder<EdgeSeed>()
        .addSeed(new EdgeSeed("A", "B", false))
        .build();
final Iterable<Edge> edges = graph.execute(query, user);
final Edge edge = edges.iterator().next();
final ReservoirItemsSketch<String> stringsSketch = ((ReservoirItemsUnion<String>) edge.getProperty("stringsSample"))
        .getResult();
final String[] samples = stringsSketch.getSamples();
final StringBuilder sb = new StringBuilder("10 samples: ");
for (int i = 0; i < 10 && i < samples.length; i++) {
    if (i > 0) {
        sb.append(", ");
    }
    sb.append(samples[i]);
}
```

The results contain a random sample of the strings added to the edge:
```
10 samples: FDJCBBGJEE, EJJFCFDIGD, FDIAGEIDJG, AHFEEHCEJF, IEHCECCJBI, IAFFFGGADB, DAIEACFCBB, DHFADACFIH, CGBBIEDBJB, HDEACAIFFB

```

500 edges of group "blue" were also added to the graph (edges X-Y0, X-Y1, ..., X-Y499). For each of these edges, an Entity was created for both the source and destination. Each Entity contained a 'neighboursSample' property that contains the vertex at the other end of the edge. We now get the Entity for the vertex X and display the sample of its neighbours:

```java
final GetEntities<EntitySeed> query2 = new GetEntities.Builder<EntitySeed>()
        .addSeed(new EntitySeed("X"))
        .build();
final Iterable<Entity> entities = graph.execute(query2, user);
final Entity entity = entities.iterator().next();
final ReservoirItemsSketch<String> neighboursSketch = ((ReservoirItemsUnion<String>) entity.getProperty("neighboursSample"))
        .getResult();
final String[] neighboursSample = neighboursSketch.getSamples();
sb.setLength(0);
sb.append("10 samples: ");
for (int i = 0; i < 10 && i < neighboursSample.length; i++) {
    if (i > 0) {
        sb.append(", ");
    }
    sb.append(neighboursSample[i]);
}
```

The results are:

```
10 samples: Y437, Y439, Y413, Y435, Y71, Y245, Y242, Y112, Y259, Y194

```



### Using Union to estimate the size of the graph

The code for this example is [LoadAndQuery13](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery13.java)

This example demonstrates how the Union sketch from the Data Sketches library can be used to maintain estimates of the cardinalities of sets. The Union sketch is similar to a HyperLogLogPlusPlus, but it can also be used to create the intersections of sets. We give an example of how this can be used to monitor the changes to the number of edges in the graph over time.

##### Data schema
This is our new data schema. The edge has properties called 'startDate' and 'endDate'. These will be set to the midnight before the time of the occurrence of the edge and to midnight after the time of the occurrence of the edge. There is also a size property which will be a Union. This property will be aggregated over the 'groupBy' properties of startDate and endDate.

```json
{
  "entities": {
    "size": {
      "vertex": "vertex.string",
      "properties": {
        "startDate": "date.earliest",
        "endDate": "date.latest",
        "size": "union"
      },
      "groupBy": [
        "startDate",
        "endDate"
      ]
    }
  },
  "edges": {
    "red": {
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "startDate": "date.earliest",
        "endDate": "date.latest",
        "count": "long.count"
      },
      "groupBy": [
        "startDate",
        "endDate"
      ]
    }
  }
}
```


##### Data types
We have added a new data type - 'union'. This is a com.yahoo.sketches.theta.Union object.

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "date.earliest": {
      "class": "java.util.Date",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "date.latest": {
      "class": "java.util.Date",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.Exists"
          }
        }
      ]
    },
    "long.count": {
      "class": "java.lang.Long"
    },
    "union": {
        "class": "com.yahoo.sketches.theta.Union"
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


##### Store types
Here we have added in the serialiser and aggregator for the Union object. Gaffer will automatically aggregate these sketches, using the provided aggregator, so they will keep up to date as new edges are added to the graph.

```json
{
  "types": {
    "union": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.sketches.datasketches.theta.function.aggregate.UnionAggregator"
      },
      "serialiserClass": "uk.gov.gchq.gaffer.sketches.datasketches.theta.serialisation.UnionSerialiser"
    },
    "date.earliest": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.ComparableMin"
      }
    },
    "date.latest": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.ComparableMax"
      }
    },
    "long.count": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Sum"
      }
    }
  }
}
```


1000 different edges were added to the graph for the day 09/01/2017 (i.e. the startDate was the midnight at the start of the 9th, and the endDate was the midnight at the end of the 9th). For each edge, an Entity was created, with a vertex called "graph". This contained a Union object to which a string consisting of the source and destination was added. 500 edges were added to the graph for the day 10/01/2017. Of these, 250 were the same as edges that had been added in the previous day, but 250 were new. Again, for each edge, an Entity was created for the vertex called "graph".

Here is the Entity for the different days:
```
Entity{vertex=graph, group='size', properties={size=<com.yahoo.sketches.theta.UnionImpl>com.yahoo.sketches.theta.UnionImpl@5e3def9e, endDate=<java.util.Date>Tue Jan 10 00:00:00 GMT 2017, startDate=<java.util.Date>Mon Jan 09 00:00:00 GMT 2017}} 
Entity{vertex=graph, group='size', properties={size=<com.yahoo.sketches.theta.UnionImpl>com.yahoo.sketches.theta.UnionImpl@273cca1e, endDate=<java.util.Date>Wed Jan 11 00:00:00 GMT 2017, startDate=<java.util.Date>Tue Jan 10 00:00:00 GMT 2017}} 

```

This is not very illuminating as this just shows the default `toString()` method on the sketch. To get value from it we need to call a method on the Union object:

```java
final GetAllEntities getAllEntities2 = new GetAllEntities();
final Iterable<Entity> allEntities2 = graph.execute(getAllEntities2, user);
final Iterator<Entity> it = allEntities2.iterator();
final Entity entityDay1 = it.next();
final CompactSketch sketchDay1 = ((Union) entityDay1.getProperty("size")).getResult();
final Entity entityDay2 = it.next();
final CompactSketch sketchDay2 = ((Union) entityDay2.getProperty("size")).getResult();
final double estimateDay1 = sketchDay1.getEstimate();
final double estimateDay2 = sketchDay2.getEstimate();
```
The result is:
```
1000.0
500.0

```

Now we can get an estimate for the number of edges in common across the two days:

```java
final Intersection intersection = Sketches.setOperationBuilder().buildIntersection();
intersection.update(sketchDay1);
intersection.update(sketchDay2);
final double intersectionSizeEstimate = intersection.getResult().getEstimate();
```
The result is:
```
250.0

```

We now get an estimate for the number of edges in total across the two days, by simply aggregating overall the properties:

```java
final GetAllEntities getAllEntities = new GetAllEntities.Builder()
        .view(new View.Builder().entity("size", new ViewElementDefinition.Builder()
                .groupBy() // set the group by properties to 'none'
                .build())
                .build())
        .build();
final Iterable<Entity> allEntities = graph.execute(getAllEntities, user);
final Entity entity = allEntities.iterator().next();
final double unionSizeEstimate = ((Union) entity.getProperty("size")).getResult().getEstimate();
```

The result is:

```
1250.0

```



### Schemas

The code for this example is [LoadAndQuery14](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery14.java)

This example goes into a bit more detail on Schemas. As we have seen previously there are 3 main components to schemas: Data Schema, Data Types and Store Types. We will talk through some more of the features you can add to your Schemas to make them more readable and to model your data more accurately.


### Data Schema
The data schema is designed to be a high level document describing what information your Graph contains - like the different types of edges and the list of properties associated with each. Essentially this part of the schema should just be a list of all the entities and edges in the graph. Edges describe the relationship between a source vertex and a destination vertex. Entities describe a vertex. We use the term "Element" to mean either and Edge or and Entity.

When defining an Element we must provide a "group". This is a unique string that defines the type of Element. Groups must be completely unique and cannot be shared between Edges and Entities.

Edges must have the following:
- source - this is the type of object that will be used as the source vertex in your graph. The value here is just a string similar to a property type (it could actually be the same type as a property type).
- destination - similar to source, it can either be the same or a different type.
- directed - we need to tell Gaffer if the edge is directed or undirected. The easiest way to currently do that is to create a type called "true", "false" and define that type in the Data Type schema as being a boolean with a filter function to check the boolean is true or false

Entities must have a vertex field - again this is similar to the source and destination fields on an Edge.


Edges and Entities can optionally have the following fields:
- description - this is a simple string that should provide some context and explain what the element is.
- parents - this should be an array of parent group names. Note - the parent groups must relate to the same Element type as the child, for example an Edge cannot have an Entity as a parent. Elements can inherit any information from multiple parent elements - fields will be merged/overridden so the order that you defined your parents is important. Any fields that are defined in the child Element will also merge or override information taken from the parents.
- properties - Elements don't actually have to have any properties. These properties should be defined in a map of property name to property type. The property type should then be described in the Data Types and Store Types schema parts.
- groupBy - by default Gaffer will use the Element group and it's vertices to group similar elements together in order to aggregate and summarise the elements. This groupBy field allows you to specify extra properties that should be used in addition to the Element group and vertices to limit when similar elements should be grouped together and summarised.
- validateFunctions - an array of validation functions to be applied to the element as a whole. This allows you to validate based on multiple properties at once - like check a timestamp property together with a time to live property to check if the element should be aged off. Individual property validation is best done as a validateFunction in the property type definition in Data Types.
- visibilityProperty - if you are using visibility properties in your graph, then ensure the sensitive edges have a visibility property (any name) and then set this visibilityProperty field to that property name so Gaffer knows to treat that property specially.
- timestampProperty - if you are using timestamp property in your graph, then set this timestampProperty field to that property name so Gaffer knows to treat that property specially.

Here is an example of a Data Schema

```json
{
  "edges": {
    "black": {
      "description": "A simple black undirected edge.",
      "source": "vertex.string",
      "destination": "vertex.string",
      "directed": "false",
      "properties": {
        "count": "count.int"
      }
    },
    "red": {
      "description": "A red undirected edge.",
      "parents": ["black"]
    },
    "yellow": {
      "description": "A yellow undirected edge.",
      "parents": ["black"],
      "properties": {
        "score": "score.int"
      },
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsXLessThanY"
          },
          "selection": ["count", "score"]
        }
      ]
    },
    "green": {
      "description": "A green directed edge.",
      "parents": ["black"],
      "directed": "true"
    }
  }
}
```



### Types
All types used in the data schema must be defined in the types parts of the schema. We recommend splitting the types into 2 parts, Data Types and Store Types. These Types explain to Gaffer what types of properties to expect and how to deal with them.
The Data Types is simply the java class of the type and how the type should be validated - e.g. a count has to be more than or equal to 0.
The Store Types contains all the information that the particular Gaffer Store implementation requires to be able to store the data and how to aggregate property values together. This is kept separate so if you wish to use the same schema on more than 1 different Gaffer Store you only need to write different Store Types files.


#### Data Types
For each type you must provide the following information:

- class - this is the java class of the type

You can optionally provide the following:

- description - a string containing a description of the type
- validateFunctions - an array of functions that will be executed against every type value to validate it. To improve performance put quicker/low cost functions first in the array.

Here are some example Data Types

```json
{
  "types": {
    "vertex.string": {
      "class": "java.lang.String"
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo": true,
            "value": 0
          }
        }
      ]
    },
    "score.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
            "orEqualTo": true,
            "value": 0
          }
        }
      ]
    },
    "true": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsTrue"
          }
        }
      ]
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "uk.gov.gchq.gaffer.function.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```


#### Store Types
These fields are optional:

- serialiserClass - the java class of the serialiser to use. If this is not provided Gaffer will attempt to select an appropriate one for you - this is only available for simple java types.
- aggregateFunction - the aggregate function to use to aggregate/summarise/merge property values of the same type together.

Here are some example Store Types

```json
{
  "types": {
    "count.int": {
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Sum"
      }
    },
    "score.int": {
      "serialiserClass": "uk.gov.gchq.gaffer.serialisation.implementation.raw.RawIntegerSerialiser",
      "aggregateFunction": {
        "class": "uk.gov.gchq.gaffer.function.aggregate.Max"
      }
    }
  }
}
```



### Full Schema
Once the schema has been loaded into a graph the parent elements are merged into the children for performance reasons. This is what the full schema created from the above example schema parts looks like:

```json
{
  "edges" : {
    "black" : {
      "properties" : {
        "count" : "count.int"
      },
      "groupBy" : [ ],
      "description" : "A simple black undirected edge.",
      "destination" : "vertex.string",
      "source" : "vertex.string",
      "directed" : "false"
    },
    "red" : {
      "properties" : {
        "count" : "count.int"
      },
      "groupBy" : [ ],
      "description" : "A red undirected edge.",
      "destination" : "vertex.string",
      "source" : "vertex.string",
      "directed" : "false"
    },
    "yellow" : {
      "properties" : {
        "count" : "count.int",
        "score" : "score.int"
      },
      "groupBy" : [ ],
      "description" : "A yellow undirected edge.",
      "destination" : "vertex.string",
      "source" : "vertex.string",
      "directed" : "false",
      "validateFunctions" : [ {
        "function" : {
          "class" : "uk.gov.gchq.gaffer.function.filter.IsXLessThanY"
        },
        "selection" : [ "count", "score" ]
      } ]
    },
    "green" : {
      "properties" : {
        "count" : "count.int"
      },
      "groupBy" : [ ],
      "description" : "A green directed edge.",
      "destination" : "vertex.string",
      "source" : "vertex.string",
      "directed" : "true"
    }
  },
  "entities" : { },
  "types" : {
    "count.int" : {
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.gaffer.function.aggregate.Sum",
        "mode" : "AUTO"
      },
      "validateFunctions" : [ {
        "function" : {
          "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
          "orEqualTo" : true,
          "value" : 0
        }
      } ],
      "class" : "java.lang.Integer"
    },
    "score.int" : {
      "aggregateFunction" : {
        "class" : "uk.gov.gchq.gaffer.function.aggregate.Max",
        "mode" : "AUTO"
      },
      "serialiserClass" : "uk.gov.gchq.gaffer.serialisation.implementation.raw.RawIntegerSerialiser",
      "validateFunctions" : [ {
        "function" : {
          "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
          "orEqualTo" : true,
          "value" : 0
        }
      } ],
      "class" : "java.lang.Integer"
    },
    "vertex.string" : {
      "class" : "java.lang.String"
    },
    "true" : {
      "validateFunctions" : [ {
        "function" : {
          "class" : "uk.gov.gchq.gaffer.function.filter.IsTrue"
        }
      } ],
      "class" : "java.lang.Boolean"
    },
    "false" : {
      "validateFunctions" : [ {
        "function" : {
          "class" : "uk.gov.gchq.gaffer.function.filter.IsFalse"
        }
      } ],
      "class" : "java.lang.Boolean"
    }
  }
}

```




### Jobs

The code for this example is [LoadAndQuery15](https://github.com/gchq/Gaffer/blob/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example/gettingstarted/analytic/LoadAndQuery15.java)

This example explains how to configure your Gaffer Graph to allow Jobs to be executed.
This includes a Job Tracker to store the status of current and historic jobs and a cache to store job results in.
Jobs are useful if an operation chain takes a long time to return results or if you wish to cache the results of an operation chain.
When we refer to a 'Job' we are really just talking about an Operation Chain that is executed asynchronously.


#### Configuration

By default the Job Tracker is disabled. To enable the job tracker you will need to add a dependency on the
job tracker implementation you want e.g. job-tracker-jcs:

```xml
<dependency>
    <groupId>uk.gov.gchq.gaffer</groupId>
    <artifactId>job-tracker-jcs</artifactId>
    <version>gaffer.version</version>
</dependency>
```

You will then need to register the job tracker in your store.properties file.

```
gaffer.store.job.tracker.class=uk.gov.gchq.gaffer.jobtracker.JcsJobTracker
```

you can optionally provide a config file (e.g a cache.ccf file):

```
gaffer.store.job.tracker.config.path=/path/to/config/file
```

In addition to the job tracker you will probably also want to enable a cache to store the job results in. The caching mechanism is implemented as operations and operation handlers. Again, by default these are disabled.
The job result cache is actually just a second Gaffer Graph. So if you are running on Accumulo then this can just be a separate table in you Accumulo cluster.

2 operations are required for exporting and getting results from a Gaffer cache. ExportToGafferResultCache and GetGafferResultCacheExport.
These 2 operations need to be registered by providing an Operations Declarations json file in your store.properties file.
To use the Accumulo store as your Gaffer cache the operations declarations json file would need to look something like:


```json
{
  "operations": [
    {
      "operation": "uk.gov.gchq.gaffer.operation.impl.export.resultcache.ExportToGafferResultCache",
      "handler": {
        "class": "uk.gov.gchq.gaffer.operation.export.resultcache.handler.ExportToGafferResultCacheHandler",
        "timeToLive": 86400000,
        "storePropertiesPath": "cache-store.properties"
      }
    },
    {
      "operation": "uk.gov.gchq.gaffer.operation.impl.export.resultcache.GetGafferResultCacheExport",
      "handler": {
        "class": "uk.gov.gchq.gaffer.operation.export.resultcache.handler.GetGafferResultCacheExportHandler",
        "timeToLive": 86400000,
        "storePropertiesPath": "cache-store.properties"
      }
    }
  ]
}
```


Here we are simply registering the fact that ExportToGafferResultCache operation should be handled by the ExportToGafferResultCacheHandler handler. We also provide a path to the gaffer cache store properties for the cache handler to create a Gaffer graph.
Then to register this file in your store.properties file you will need to add the following:

```
gaffer.store.operation.declarations=/path/to/ResultCacheExportOperations.json
```

If you are also adding NamedOperation handlers you can just supply a comma separated list of operation declaration files:

```
gaffer.store.operation.declarations=/path/to/JCSNamedOperationDeclarations,/path/to/ResultCacheExportOperations.json
```

The json files can either be placed on your file system or bundled as a resource in your jar or war file.

The cache-store.properties file is:


```
gaffer.store.class=uk.gov.gchq.gaffer.accumulostore.MockAccumuloStore
gaffer.store.properties.class=uk.gov.gchq.gaffer.accumulostore.AccumuloProperties
accumulo.instance=someInstanceName
accumulo.zookeepers=aZookeeper
accumulo.table=gafferResultCache
accumulo.user=user01
accumulo.password=password

```


An example of all of this can be seen in the example/example-rest module. So you you launch the example rest api it will have the Job Tracker and Gaffer cache configured.

#### Using Jobs
OK, now for some examples of using Jobs.

We will use the same basic schema and data from the first walkthrough.

Start by creating your user instance and graph as you will have done previously:


```java
final User user = new User("user01");
```


```java
final Graph graph = new Graph.Builder()
        .addSchemas(getSchemas())
        .storeProperties(getStoreProperties())
        .build();
```

Then create a job, otherwise known as an operation chain:


```java
final OperationChain<CloseableIterable<Edge>> job = new OperationChain.Builder()
        .first(new GetEdges.Builder<EntitySeed>()
                .addSeed(new EntitySeed("1"))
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
uk.gov.gchq.gaffer.jobtracker.JobDetail@75f4ea13[jobId=7fa78da3-b5be-4c11-945d-5d326f536663,userId=user01,status=RUNNING,startTime=1491230085939,endTime=<null>,opChain=OperationChain[GetEdges->ExportToGafferResultCache],description=<null>]

```

As you can see this returns a JobDetail object containing your job id. The GetJobDetails operation allows you to check the status of you Job, e.g:


```java
final JobDetail jobDetail = graph.execute(
        new GetJobDetails.Builder()
                .jobId(jobId)
                .build(),
        user);
```

and now you can see the job has finished:

```
uk.gov.gchq.gaffer.jobtracker.JobDetail@5210a2b4[jobId=7fa78da3-b5be-4c11-945d-5d326f536663,userId=user01,status=FINISHED,startTime=1491230085939,endTime=1491230086056,opChain=OperationChain[GetEdges->ExportToGafferResultCache],description=<null>]

```

You can actually get the job details of all running and completed jobs using the GetAllJobDetails operation:


```java
final CloseableIterable<JobDetail> jobDetails = graph.execute(new GetAllJobDetails(), user);
```

Then finally you can get the results of you job using the GetJobResults operation:


```java
final CloseableIterable<?> jobResults = graph.execute(new GetJobResults.Builder()
        .jobId(jobId)
        .build(), user);
```

and the results were:

```
Edge{source=1, destination=4, directed=false, group='data', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>3}} 

```



