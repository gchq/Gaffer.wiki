Copyright 2016 Crown Copyright

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

_This page has been generated from code. To make any changes please updated the getting started example walkthroughs in the [example](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/tree/master/example/src/main/java/gaffer/example) module, run it and replace the content of this page with the output._


1. [A *Very* Short Introduction to Gaffer](#a-very-short-introduction-to-gaffer)
2. [Examples](#examples)
  1. [Example 1 - Load some data and run a simple query](#example-1---load-some-data-and-run-a-simple-query)
  2. [Example 2 - Querying for specific Groups](#example-2---querying-for-specific-groups)
  3. [Example 3 - Filtering](#example-3---filtering)
  4. [Example 4 - Transforms](#example-4---transforms)
  5. [Example 5 - Visibilities](#example-5---visibilities)
  6. [Example 6 - Operation Chains](#example-6---operation-chains)
  7. [Example 7 - Subgraphs](#example-7---subgraphs)


## A *Very* Short Introduction to Gaffer

Gaffer allows you to take data, convert it into a graph, store it in a database and then run graph queries and analytics on it.

To do this you need to do a few things:
 - Choose a database - called the Gaffer [Store](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/store/Store.html) We've provided a couple for you and in the following examples we'll be using the [MockAccumuloStore](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/accumulostore/MockAccumuloStore.html). The MockAccumuloStore behaves exactly the same as the full [AccumuloStore](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/accumulostore/AccumuloStore.html) but means that you can run the code on your local machine without having to have a full Accumulo cluster.
 - Write an [ElementGenerator](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/generator/ElementGenerator.html) to convert your data into Gaffer Graph [Element](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/element/Element.html). We've provided some interfaces for you.
 - Write a [Schema](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/store/schema/Schema.html). This is a json document that describes your graph and is made up of 3 parts:
  - DataSchema - the Elements in your Graph; what classes represent your vertices, what [Properties](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/element/Properties.html) your Elements have and so on.
  - DataTypes - list of all the data types that are used in your data schema. For each type it defines the java class and a list of validation functions.
  - StoreTypes - describes how your data types are mapped into your Store, how they are aggregated and how they are serialised.
 - Write a Store Properties file. This contains information and settings about the specific instance of your store, for example hostnames, ports and so on.

When you've done these things you can write java applications to load and query the data.

We've written some [Examples](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic) to show you how to get started.


### Example 1 - Load some data and run a simple query

The code for this example is [LoadAndQuery1](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery1.java)

We'll walk through it in some detail.

First, let’s do the most basic thing; take some data from a file, load it into a [MockAccumuloStore](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/accumulostore/MockAccumuloStore.html) and then run a very simple query to return some graph edges that contain specific vertices. We'll also look at specific examples of the [ElementGenerator](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/generator/ElementGenerator.html) and [Schema](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/store/schema/Schema.html) we introduced in the previous section.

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

The `getElement` method takes a line from the data file as a String and returns a Gaffer [Edge](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/element/Edge.html).

We can do the following to take our integer pairs from csv and create Edges from them.

```java
List<Element> elements = new ArrayList<>();
DataGenerator1 data1Generator = new DataGenerator1();
for (String s : DataUtils.getDataFromFile(DATA_1_PATH)) {
        elements.add(data1Generator.getElement(s));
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

The next thing we do is create a Gaffer [Graph](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/graph/Graph.html).

```java
Graph graph = new Graph.Builder()
      .addSchemas(schemas)
      .storeProperties(storeProperties)
      .build();
```

To do this we reference 4 files:

- [dataSchema.json](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/resources/example/gettingstarted/1/schema/dataSchema.json)
- [dataTypes.json](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/resources/example/gettingstarted/1/schema/dataTypes.json)
- [storeTypes.json](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/resources/example/gettingstarted/1/schema/storeTypes.json)
- [mockaccumulostore.properties](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/resources/example/gettingstarted/1/mockaccumulostore.properties)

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
            "class": "gaffer.function.simple.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "gaffer.function.simple.filter.IsMoreThan",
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
            "class": "gaffer.function.simple.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```

First we'll look at `"vertex.string"`. This basically says that any object of type `"vertex.string"` is a Java String. The [Exists](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/Exists.html) says that the object must exist (i.e is not null). The validator ensures that when we load data into the Graph any `"data"` Edge where the source and destination vertices are not a non-null String will be rejected.

The property `"count"` on the `"data"` Edges is of type `"count.int"`. This says that any object of type `"count.int"` is a Java Integer. This time the validator mandates that the count object's value must be greater than or equal to 0. If we have a `"data"` Edge with a count that's not an Integer or is an Integer but has a value less than 0 it won't be loaded into the Graph.

##### The StoreTypes

The next file used to instantiate our Graph is StoreTypes. For this example it is quite simple:
```json
{
  "types": {
    "count.int": {
      "position": "VALUE",
      "aggregateFunction": {
        "class": "gaffer.function.simple.aggregate.Sum"
      }
    }
  }
}
```

The StoreTypes file is specific to a particular Store. In our example we are using an in-memory 'Mock' Accumulo Store. In simple terms, data in Accumulo is stored in rows as keys and values where the key has multiple parts.

Our StoreTypes basically says 'in each row in the database, for the type `"count.int"` put the value into the `"value"` position in Accumulo. Other positions are explained in the [Accumulo Store User Guide](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/wiki/Accumulo-Store-User-Guide).

The StoreTypes file describes how the data types are mapped into the database that backs the Gaffer Store you've chosen.

For the count type we also supply an [AggregateFunction](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/gaffer-core/function/src/main/java/gaffer/function/AggregateFunction.java). Gaffer allows Edges of the same Group to be aggregated at query time.

If you run this example you'll see that the last thing that's printed to the console is:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>3}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=4, directed=false, group='data', properties={count=<java.lang.Integer>1}} 

```

You can see that the counts have been aggregated. If you look in the data file, the pair '1,2' appears 3 times. When we generated the Edges we added a count for each of these and set it to 1 so we had 3 Edges from 1 to 2, each with a count of 1.

We've used the [Sum](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/aggregate/Sum.html) Aggregate Function in the DataSchema for the `”count”` property so when we query for them these three Edges with counts of 1 are returned as a single Edge with a count of 3.

##### The StoreProperties

```properties

gaffer.store.class=gaffer.accumulostore.SingleUseMockAccumuloStore
gaffer.store.properties.class=gaffer.accumulostore.AccumuloProperties
accumulo.instance=someInstanceName
accumulo.zookeepers=aZookeeper
accumulo.table=table1
accumulo.user=user01
accumulo.password=password

```

Finally we have the StoreProperties. As we said previously, this contains information specific to the actual instance of the Store you are using. This is covered in more detail in the [Accumulo Store User Guide](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/wiki/Accumulo-Store-User-Guide).

#### Loading and Querying Data

Now we've generated some Graph Edges and created a Graph, let's put the Edges in the Graph.

```java
AddElements addElements = new AddElements.Builder()
        .elements(elements)
        .build();

graph.execute(addElements);
```

To do anything with the Elements in a Gaffer Graph we use an [Operation](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/Operation.html). In this case our Operation is [AddElements](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/add/AddElements.html).

Finally, we run a query to return all Edges in our Graph that contain the vertex "1". To do this we use a [GetRelatedEdges](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEdges.html) Operation.

```java
GetRelatedEdges query = new GetRelatedEdges.Builder()
        .addSeed(new EntitySeed("1"))
        .build();

for (Element e : graph.execute(query)) {
    System.out.println(e.toString());
}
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



### Example 2 - Querying for specific Groups

The code for this example is [LoadAndQuery2](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery2.java)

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

We create a Graph and load the data using the [AddElements](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/add/AddElements.html) Operation exactly the same as in the previous example.

This time we'll run 2 queries using [GetRelatedEdges](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEdges.html).

The first one is exactly the same as last time. We ask for all of the Edges containing the Vertex "1"

```java
GetRelatedEdges getRelatedEdges = new GetRelatedEdges.Builder()
         .addSeed(new EntitySeed("1"))
         .build();

 for (Element e : graph.execute(getRelatedEdges)) {
     System.out.println(e.toString());
 }
```

and get

```
Edge{source=1, destination=2, directed=false, group='green', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='yellow', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='green', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={count=<java.lang.Integer>1}} 

```

The `”count”` properties are still aggregated but only within each Group.

Our second query is to return all "red" Edges. We still use the [GetRelatedEdges](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEdges.html) Operation like before but this time we add a [View](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/elementdefinition/view/View.html) to it:

```java
View view = new View.Builder()
        .edge("red")
        .build();
getRelatedEdges.setView(view);

for (Element e : graph.execute(getRelatedEdges)) {
    System.out.println(e.toString());
}
```

and only get the "red" Edges containing Vertex "1" with their counts aggregated:

```
Edge{source=1, destination=2, directed=false, group='red', properties={count=<java.lang.Integer>2}} 
Edge{source=1, destination=3, directed=false, group='red', properties={count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={count=<java.lang.Integer>1}} 

```

Compare these results with the ones from the previous query.

We'll explore the [View](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/elementdefinition/view/View.html) in more detail over the next few examples.



### Example 3 - Filtering

The code for this example is [LoadAndQuery3](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery3.java)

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

We do this using a [View](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/elementdefinition/view/View.html) and [ViewElementDefinition](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/elementdefinition/view/ViewElementDefinition.html) like this:

```java
    ViewElementDefinition viewElementDefinition = new ViewElementDefinition.Builder()
                .filter(new ElementFilter.Builder()
                        .select("count")
                        .execute(new IsMoreThan(3))
                        .build())
                .build();


        View view = new View.Builder()
                .edge("data", viewElementDefinition)
                .build();

        getRelatedEdges.setView(view);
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
            "class": "gaffer.function.simple.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "gaffer.function.simple.filter.IsMoreThan",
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
            "class": "gaffer.function.simple.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```

Our ViewElementDefinition allows us to override this by using a [FilterFunction](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/FilterFunction.html) function.

If we run the query, we now get only those vertex `”1”` Edges where the `”count”` > 3:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>5}} 

```



### Example 4 - Transforms

The code for this example is [LoadAndQuery4](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery4.java)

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

Then we run a [GetRelatedEdges](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEdges.html) query for vertex `”1”` like we’ve done before to get the aggregated results:

```
Edge{source=1, destination=2, directed=false, group='data', properties={count=<java.lang.Integer>8, thing=<java.lang.Integer>223}} 
Edge{source=1, destination=3, directed=false, group='data', properties={count=<java.lang.Integer>3, thing=<java.lang.Integer>130}} 

```

Nothing we haven’t seen before.

Now we’ll add a new property to these results at query time. This is an example of a transient property - a property that is not persisted, just created at query time by transform functions. We’ll calculate the mean value of `”thing”` for each Edge summary.

To do this we create an [ElementTransformer](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/element/function/ElementTransformer.html):

```java
ElementTransformer mean = new ElementTransformer.Builder()
    .select("thing", "count")
    .project("mean")
    .execute(new MeanTransform())
    .build();
```
This `select`s the `”count”` and `”thing”` properties and maps, or `projects`, them into the `”mean”` property. The [Function](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/Function.html) that does the mapping is a [TransformFunction](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/TransformFunction.html); in this case a [MeanTransform](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/function/transform/MeanTransform.java).

We add the new `”mean”` property to the result Edge set using a `ViewElementDefinition`:

```java
ViewElementDefinition viewElementDefinition = new ViewElementDefinition.Builder()
    .transientProperty("mean", Float.class)
    .transformer(mean)
    .build();
```

and then creating a `View` as we’ve done before:

```java
View view = new View.Builder()
        .edge("data", viewElementDefinition)
        .build();

getRelatedEdges.setView(view);
```
If you run the query you’ll get:

```
Edge{source=1, destination=2, directed=false, group='data', properties={mean=<java.lang.Float>27.875, count=<java.lang.Integer>8, thing=<java.lang.Integer>223}} 
Edge{source=1, destination=3, directed=false, group='data', properties={mean=<java.lang.Float>43.333332, count=<java.lang.Integer>3, thing=<java.lang.Integer>130}} 

```

Comparing with the previous query we’ve now got a new `”mean”` property on the results.



### Example 5 - Visibilities

The code for this example is [LoadAndQuery5](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery5.java)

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

Because we've added an extra property we need to add it to the DataSchema - all the edges get a new `"visibility"` property:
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
  }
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
            "class": "gaffer.function.simple.filter.Exists"
          }
        }
      ]
    },
    "count.int": {
      "class": "java.lang.Integer",
      "validateFunctions": [
        {
          "function": {
            "class": "gaffer.function.simple.filter.IsMoreThan",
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
            "class": "gaffer.function.simple.filter.Exists"
          }
        }
      ]
    },
    "false": {
      "class": "java.lang.Boolean",
      "validateFunctions": [
        {
          "function": {
            "class": "gaffer.function.simple.filter.IsFalse"
          }
        }
      ]
    }
  }
}
```

We've also updated the StoreTypes and specified that the visibility property is aggregated using the [VisibilityAggregator](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/function/aggregate/VisibilityAggregator.java) function.
```json
{
  "types": {
    "count.int": {
      "position": "VALUE",
      "aggregateFunction": {
        "class": "gaffer.function.simple.aggregate.Sum"
      }
    },
    "visibility.string": {
      "position": "VISIBILITY",
      "serialiserClass": "gaffer.example.gettingstarted.serialiser.VisibilitySerialiser",
      "aggregateFunction": {
        "class": "gaffer.example.gettingstarted.function.aggregate.VisibilityAggregator"
      }
    }
  }
}
```


After creating a Graph and adding our Edges to it we run a simple query to get back all edges containing vertex `"1"`

```java
GetRelatedEdges getRelatedEdges = new GetRelatedEdges.Builder()
        .addSeed(new EntitySeed("1"))
        .build();

for (Element e : graph5.execute(getRelatedEdges)) {
    System.out.println(e.toString());
}
```

and we get nothing back. This is because the user we ran the query with was not allowed to see "public" or "private", no edges were returned.

We can create a user that can see "private" Edges (and therefore "public" ones as well):

```java
final User privateUser = new User.Builder()
    .userId("privateUser")
    .dataAuth("private")
    .build();
```

If we rerun the query now, we get back all of the Edges:

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>2}} 
Edge{source=1, destination=3, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 

```

Notice that the Edges have been aggregated within their visibilities but not across them.

Let's look in a bit more detail at what's going on here.

####Accumulo, Visibilities and Aggregation

So far, we haven't really had to know much about the store that we are using behind our Graph.

We're running our Graph on top of [Accumulo] (https://accumulo.apache.org), which is a distributed key value store. 

In this section we'll go into a bit more detail about Accumulo. That said, this is not intended as an in depth exploration of what Accumulo is or how it works, but more of a general overview of the parts important for understanding this example. Sometimes we will forego accuracy for the sake of clarity. The link above goes into much more depth.

Accumulo is interesting mainly because it does two things:
* Manages row level security.
* Aggregates data as a background process and at query time.

#####Accumulo

Accumulo is a key value store, but the key has some structure, consisting of a number of 'columns':

* RowId
* Column Family
* Column Qualifier
* Column Visibility
* TimeStamp

The AccumuloStore requires some way of mapping parts of a Gaffer Element into an Accumulo Row. This is done using a [AccumuloKeyPackage](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/accumulo-store/src/main/java/gaffer/accumulostore/key/AccumuloKeyPackage.java) and the `storeTypes.json`. Let’s take another look at the `storeTypes.json` file for this example:
```json
{
  "types": {
    "count.int": {
      "position": "VALUE",
      "aggregateFunction": {
        "class": "gaffer.function.simple.aggregate.Sum"
      }
    },
    "visibility.string": {
      "position": "VISIBILITY",
      "serialiserClass": "gaffer.example.gettingstarted.serialiser.VisibilitySerialiser",
      "aggregateFunction": {
        "class": "gaffer.example.gettingstarted.function.aggregate.VisibilityAggregator"
      }
    }
  }
}
```

You’ll see that there’s a `position` that tells Gaffer where to put the property of a given type in the Accumulo key. In this example, the `count` property goes into the Accumulo value and the `visibility` property goes into the Accumulo Column Visibility. The `AccumuloKeyPackage` is then used to do the work to serialise these objects into the Accumulo rows. By default standard Java serialisation is used. 

The `AccumuloKeyPackage` fixes what’s written into the RowId and Column Family. For an Edge, the vertices go in the RowId and the group goes in the Column Family. For an Entity, the vertex goes in the RowId and the Group in the Column Family. (More on Entities in future examples). 

We’ve override the default serialisation for the `visibility.string` type to use our own custom serialiser for the visibility property: [`gaffer.example.gettingstarted.serialiser.VisibilitySerialiser`](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/serialiser/VisibilitySerialiser.java). To see how this works we need to understand how Accumulo’s row level security works, at least at a high level.

#####Accumulo's Visibility Column and Visibility Serialisers

The full detail is [here](https://accumulo.apache.org/1.4/user_manual/Security.html) and [here](https://accumulo.apache.org/1.5/apidocs/org/apache/accumulo/core/security/ColumnVisibility.html). Basically,  Accumulo decides what a user can or can’t see based on some strings that it holds in its visibility column and some boolean operators that are applied to them. The strings are tokens that represent visibility labels. Boolean operators define what combinations are allowed. Connections to Accumulo are via an Accumulo user who has a particular set of ‘authorisations’. These authorisations are matched against the tokens and boolean operations held in the visibility column for each row and the row is returned if there is a positive match. 

In our example, we have elements with either `public` or `private` labels and we want people with `public` authorisations to only be able to see the `public` elements and those with `private` to see both `public` and `private`.

If we look at the VisibilitySerialiser class:


```java
public class VisibilitySerialiser implements Serialisation {
    private static final long serialVersionUID = -8830741085664334048L;

    public boolean canHandle(final Class clazz) {
        return String.class.equals(clazz);
    }

    public byte[] serialise(final Object object) throws SerialisationException {
        String value = (String) object;
        try {
            if (value.equals("public")) {
                value = "(private|public)";
            }
            return value.getBytes(CommonConstants.UTF_8);
        } catch (UnsupportedEncodingException e) {
            throw new SerialisationException(e.getMessage(), e);
        }
    }

    public Object deserialise(final byte[] bytes) throws SerialisationException {
        try {
            String value = new String(bytes, CommonConstants.UTF_8);
            if (value.equals("(private|public)")) {
                value = "public";
            }
            return value;
        } catch (UnsupportedEncodingException e) {
            throw new SerialisationException(e.getMessage(), e);
        }
    }
}
```
 
We can see that in the `serialise()` method a `public` label on an element gets converted into an Accumulo token that allows access to users with either `public` or `private` access. That means the element is returned to anyone with either `public` or `private` credentials. If the element is `public` then we simply pass that value through to Accumulo. Crucially, if a user has no credentials, they see nothing at all. The `deserialise()` method converts back to the label on the element (which is the value held inside the `visibility` property).

So if we run the example we see that for the first query, where we haven’t passed any authorisations through to Accumulo, we get nothing back.

For the second query we have added some user Authorisations to our operation and we get back the public and private edges.

Notice that the `count`s for these edges have been aggregated within visibilities - we have aggregated the `private` and `public` ones separately. 

Clearly, we should be able to override this and just get the aggregated `count` for all of the edges we are allowed to see and give the resulting edge some sort of merged visibility representing the aggregate. 

This brings us on to the next topic.

#####Accumulo compactions and aggregations.

So if we want to aggregate our edges _across_ visibilities we need to describe how we merge visibilities together. 

In our case using `public` and `private`, we might suggest that if any of the edges that we are merging have the `private` label, then we label the merged (aggregated) edge as `private`. If the set we are merging are all at `public`, we simply label the result `public`.

So we would take these edges

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>2}} 
Edge{source=1, destination=3, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 

```

and get these

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>4}} 
Edge{source=1, destination=3, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 

```

To do this we need to use a custom aggregator function: [VisibilityAggregator](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/function/aggregate/VisibilityAggregator.java). If you look at this function you’ll see that it does just what we described above - takes a set of visibilities and returns `private` if one or more are `private` and public otherwise. (Notice it also complains if there is a visibility which is not `public` or `private`).

We supply this aggregator function in `storeTypes.json` with the `visibility.string` type:

```json
"visibility.string": {
      "position": "VISIBILITY",
      "serialiserClass": "gaffer.example.gettingstarted.serialiser.VisibilitySerialiser",
      "aggregateFunction": {
        "class": "gaffer.example.gettingstarted.function.VisibilityAggregator"
      }
    }
```

You might say, ‘But we had already supplied that when we ran the previous query but we still didn’t aggregate across visibilities’. And you are correct.

First let’s look at how to make the Gaffer Operation merge across visibilities and then explain what’s going on.

If we add this to the query:

```java
getRelatedEdges.setSummarise(true);
```

and rerun it we get these Edges

```
Edge{source=1, destination=2, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>4}} 
Edge{source=1, destination=3, directed=false, group='red', properties={visibility=<java.lang.String>private, count=<java.lang.Integer>1}} 
Edge{source=1, destination=4, directed=false, group='red', properties={visibility=<java.lang.String>public, count=<java.lang.Integer>2}} 

```

which is exactly what we wanted.

I grant that this can be confusing. On the one hand we get some properties aggregated for free whenever we run a query (the `count`s for example). But for some of the properties, we have to explicitly tell the query to summarise the results using the `setSummarise(true)` flag.

This is a quirk of Accumulo. But a powerful quirk.

Accumulo runs things called ‘compactions’ on the data in it. The full details are in the Accumulo documentation but we will describe it briefly here.

If we have several rows where the _whole_ key is _identical_ , Accumulo will, as a background process, merge the values together. The logic for doing the merge is supplied via an Accumulo [iterator](http://accumulo.apache.org/1.6/accumulo_user_manual.html#_iterators). 

At query time, Accumulo gives us a bit more flexibility in which keys we define as equal. We have to have equal RowIds (although we can do [range scans](https://accumulo.apache.org/user_manual_1.3-incubating/Writing_Accumulo_Clients.html#a-idscannera-scanner)) but we can be flexible on the rest, as long as we can tell Accumulo how to merge rows with the different keys. To do this we again use an Iterator.

So Accumulo can summarise our data for us as a background process or, in a slightly more flexible way, at query time.

What does this mean for a Gaffer graph stored in Accumulo? Well, any of the properties on our Elements that we put in the Accumulo value will always be summarised, using the compaction time iterator logic. Those that we put in the key (outside of the RowId and Column Family) we can _choose_ to summarise at query time as long as we supply functions that can describe how to do it. If we don’t choose to summarise at query time, we just get the compaction time logic applied.

So in this example, because we put the `count` property in the Accumulo value, it always gets merged. The visibility only gets merged when we specify full summarisation using the `setSummarise(true)` flag.



### Example 6 - Operation Chains

The code for this example is [LoadAndQuery6](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery6.java)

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
final OperationChain addOpChain = new OperationChain.Builder()
    .first(new GenerateElements.Builder<String>()
            .generator(dataGenerator)
            .objects(data)
            .build())
    .then(new AddElements())
    .build();
```

This chain consists of 2 operations.
The first, GenerateElements, which takes the data and a data generator and generates the Gaffer edges.
The second, AddElements, simply takes the generated elements and adds them to the graph.

This is executed on the graph as before using:

```java
graph.execute(addOpChain, user);
```

Another example of using an operation chain is when we are traversing the graph.
```java
final OperationChain<Iterable<String>> opChain =
    new OperationChain.Builder()
            .first(new GetAdjacentEntitySeeds.Builder()
                    .addSeed(new EntitySeed("1"))
                    .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                    .build())
            .then(new GetRelatedEdges.Builder<EntitySeed>()
                    .inOutType(IncludeIncomingOutgoingType.OUTGOING)
                    .build())
            .then(new GenerateObjects.Builder<Edge, String>()
                    .generator(dataGenerator)
                    .build())
            .build();
```
This operation chain takes starts with a seed (vertex) traverses down all outgoing edges using the [GetAdjacentEntitySeeds](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetAdjacentEntitySeeds.html) operation and then returns all the following connected edges using the [GetRelatedEdges](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/get/GetRelatedEdges.html) operation. Before returning the results the edges are converted back into the original csv data format using the [GenerateObjects](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/operation/impl/generate/GenerateObjects.html) operation.
In order to convert the edges back into the initial csv format we have implemented the getObjects method in [ElementGenerator](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/data/generator/ElementGenerator.html). The generator adds the count property as a third variable in the csv output.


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
3,1,1
3,4,1
4,1,2
4,2,1
2,3,1

```

You can see the data has been converted straight back into csv.

Operation chains work with any combination of operations where sequential operations have compatible output/input formats.

For more examples of different types of operations see [Operation Examples](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/wiki/operation-examples).



### Example 7 - Subgraphs

The code for this example is [LoadAndQuery7](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/blob/master/example/src/main/java/gaffer/example/gettingstarted/analytic/LoadAndQuery7.java)

Walkthrough coming soon.