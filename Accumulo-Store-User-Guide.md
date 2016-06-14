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

## Setting up
Firstly to use the accumulo-store you will need an Accumulo cluster setup and working; to do this please follow the Accumulo guides https://accumulo.apache.org/1.6/accumulo_user_manual.html once you have a working Accumulo cluster you must create the accumulo-store-iterators jar

clone the project with:

```sh
git clone https://github.com/GovernmentCommunicationsHeadquarters/Gaffer
```

Then run:

```sh
mvn clean package
```

You can then find the desired jar in the accumulo-store projects target directory.

Place the iterators jar into the /lib/ext folder in Accumulo on each tablet server. These will be produced by the default maven build:
- accumulo-store-iterators-[version].jar                  (required)
- simple-serialisation-[version]-library-serialisers.jar  (optional)
- simple-function-[version]-library-functions.jar         (optional)
- any other custom functions, serialisers or generators   (optional)

 You may wish to set-up a puppet script to automate this for you see: https://puppetlabs.com/puppet/what-is-puppet

You have now deployed the core of gaffer and it is ready to be used, however before you go any further you need to think about your data as you might wish to deploy serialisers to serialise your data efficiently (the accumulo-store uses java serialisation by default) and functions to aggregate your data if your data contains any properties,

It is recommended you deploy the simple-functions-library and the simple-serialisation-library these libraries contain common components that can be used for a wide range of filtering and aggregation functions as well as serialisation methods for commonly used data types.

Which serialisers and function to use should become apparent while you write your schemas see [Getting Started](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/wiki/Getting-Started#creating-a-graph-object).

The next thing to do is to set-up your store properties for Accumulo,
There are many properties that can be added to the store properties but many have sensible defaults in case they are not provided.
You should consider and set these options yourself in order for the accumulo-store to properly function

#### Required:
```
accumulo.instance - The name of the Accumulo cluster you wish to connect to.

accumulo.zookeepers - A comma separated list of zookeeper servers and ports in the format {hostname}:{port}.

accumulo.table - The name of the Accumulo table to be used by gaffer.

accumulo.user - The Accumulo user you wish to connect as.

accumulo.password - The password for the Accumulo user provided above.
```

#### Optional:

```
gaffer.store.accumulo.keypackage.class - The qualified name (package.subpackage.className.class) of the Class to be used as the keypackage. By default the ByteEntityKeyPackage will be used.

accumulo.ageOffTimeInDays - The number of day's data should be retained. By default this will be 365.

accumulo.batchScannerThreads - The number of threads to use in the Accumulo batch scanners. By default this will be 10.

accumulo.entriesForBatchScanner - The max number of items that should be read into an Accumulo batch scanner at any one time. By default this will be 50000.

accumulo.clientSideBloomFilterSize - The size in bytes that should be used for the creation of bloom filters on the client's side. By default this will be 838860800.

accumulo.falsePositiveRate - The allowable rate of false positives for bloom filter. By default this will be 0.0002.

accumulo.maxBloomFilterToPassToAnIterator - The size in bytes that should be used for the creation of bloom filters on the server side. By default this will be 8388608.

accumulo.maxBufferSizeForBatchWriterInBytes - The memory buffer size in bytes that should be used for the Accumulo batch writers. By default this will be 1000000.

accumulo.maxTimeOutForBatchWriterInMilliseconds - The time out/latency that should be used for the Accumulo batch writers. By default this value will be 1000 (1 second).

accumulo.numThreadsForBatchWriter - The number of threads that should be used for the Accumulo batch writers. By default this will be 10.

accumulo.splits.file.path - The path in HDFS of a splits file to be created/overwritten when doing a bulk load operation when using the accumulo-store's built in partitioner strategy. By default this file will be written to /data/splits.txt.

accumulo.file.replication - The replication factor to be applied to tables created by gaffer (when loading into a table the first time). By default the table will use your general Accumulo settings value.
```

## Accumulo Store features

The accumulo-store has many features in gaffer terms the Accumulo is capable of the following.

### Aggregation
The accumulo-store is capable of aggregating Data both within the table and at query time.
Aggregation that takes place within the table occurs on any compaction, data will be aggregated where the whole Accumulo key (Minus timestamp) is equal, in gaffer terms this means where the Identifier(s), direction (if an edge, group and the features in the column qualifier are equal. To have a better understanding of this read ahead to Data Model(s) and considerations.
The result of the merged Accumulo records is what is kept in the Accumulo table, not the original component records.

Aggregation at query time is more flexible and means that data will be aggregated where only the Identifier(s), direction (if an edge) and group are equal, in order to create a meaningful aggregation result, you should combine the query time aggregation option with filters, such as filtering out column qualifier values. Because filtering is performed before query time aggregation if a record fails a filter check none of its properties will affect the merged result.

### Filtering
Filters can be applied to a query after results are found by Accumulo and aggregated on the table, you can use any function that implements the filter interface, any element that fails validation will not be passed on to any future iterator i.e. to the Query Time Aggregator.

### Transformations
Transformations can be applied as the last stage in a query, transformations can change properties or create new properties by running functions over existing properties.

### Accumulo Specific Operations
As standard with gaffer all operations that can be run on the accumulo-store should be passed through the graph interface, we will detail the additional options that can be applied on all operations here as well as the additional operations the accumulo-store can run.

When using the accumulo-store all operations must have the option,
accumulostore.operation.authorisations (AccumuloStore Constant OPERATION_AUTHORISATIONS)
This will set the Accumulo authorisations to be applied to the current operation, these may be the same as or less than the authorisations of the current user connected to Accumulo as, but not more or an Accumulo exception will be thrown.

Additionally all operations performed on the accumulo-store have the following option available,
accumulostore.operation.return_matched_id_as_edge_source (AccumuloStore Constant OPERATION_RETURN_MATCHED_SEEDS_AS_EDGE_SOURCE)

This option will ensure that all returned edges have the seed that was queried for as their source the identifier that was found when querying.
I.e. if you search for B and find the edge A-B, the edge will be returned as B-A, this can be useful in some circumstances, one of these is
If you wish to traverse an edge then use the other end of the edge as the seeds of the next query to continue traversal.

For example, you have a very simple graph of A-B, B-C

If you give a seed of B

You will get the edges back as

B-A

B-C

Which means if you take the "Destination" of these edges you have traversed out one step from B in both directions to get A and C and from here can traverse out from A and C.

Without this option you would have the edges returned as

A-B

B-C

And you would have to do more complex inspection of your results before using them as seeds for a new query. You would need in this case to compare the destination against your initial seed, and if they were equal you would then need to pick out the source. The option does this more efficiently by de-serialising the values into set positons based on their key order rather than doing potentially large comparisons.

The Accumulo implementation of the addElementsFromHdfsOperation has two options of its own that do things particular to Accumulo,

The first option for this operation is the option

    accumulostore.operation.hdfs.use_accumulo_partitioner (AccumuloStore Constant OPERATION_HDFS_USE_ACCUMULO_PARTITONER)

This option will make the accumulo-store use Accumulo's KeyRangePartitioner for the addElementsFromHdfs operation the number of reducers in this case will be the number of spits in a splits file +1 and the splits file will be passed to the partitioner. Which splits file will be used by the partitioner and how many reducers are set will depend if the accumulostore.operation.hdfs.user_provided_splits_file option is set,

If that option is set, the splits file used by the partitioner will be one provided with the operation and the number of reducers will be the number of splits in this file +1.
Otherwise the accumulo-store will ask the table for its split points, write a file to the location specified in the store properties and the number of reducers will become the number of splits in table +1.

It is generally recommended to use this option for the reasons described in the Accumulo Bulk Import Documentation, using a partitioner that is not the Accumulo range partitioner can cause load issues.
accumulostore.operation.hdfs.user_provided_splits_file (AccumuloStore Constant OPERATION_HDFS_SPLITS_FILE)
This option is used with the addElementsFromHdfs operation, when it is set, the value of the option will be used by the operation as the splits file to use with the KeyRangePartitioner.


### addElementsFromHdfsOperation:

There are a few things to be aware of when using the addElementsFromHdfsOperation.

The first is this will only function if the client sending this operation did so by using the Hadoop jar command, the store's handler will not automatically run over the map/reduce framework.

When creating the job you must specify the input path, the output path and the failure path.

The input path must be to a folder which contains the files to be loaded in it, the input path will not be scanned recursively to any level to ensure users have a reasonable idea of the data that is loaded in.

The output path must not exist on HDFS, as this folder is temporary it can be specified by the user will be created for you, you should clean this up after you are done however, the reason the folder must not already exist is that in cases of multiple users loading, specifying the same folder as the output for two different bulk loads would cause interference between the bulk loads and may even load in data that does not match the gaffer schemas into the table causing errors/unreadable/un maintainable data.

The failure path must exist on HDFS unlike the output path, this is so that user's don't write files at arbitrary places on HDFS in the event of failure, your system administrator should decide on a folder structure for failed files so alerts can be set up an failures can be monitored appropriately.

It is important to be aware of is if you are loading for the first time and choosing not to use the Accumulo KeyRangePartitioner (either by not setting it through the accumulo-store option or by not setting a partitioner on the operation its-self) be aware that this may result in files that are too large for any one Accumulo tablet to handle and Accumulo may struggle or even in extreme cases fail to adopt the file.

Also to note is that the number of records output form the reducer of the map/reduce job of the addElementsFromHdfsOperation may not reflect what will appear in your table during/after import. This is because the map/reduce job reduces Accumulo keys where the Accumulo keys are exactly the same (Are fields are equal). However in the table inside Accumulo the aggregator uses the Accumulo combiner iterator which will reduce Accumulo keys where the timestamp is not equal (but every other field is equal), this aggregator is used whenever a compaction takes place, which can occur during an import meaning your table may show fewer entries than the number of records output by the reduce phase of your map/reduce job.

The accumulo-store also comes packaged with a few of its own operations they are:

### GetEdgesInRanges

This operation takes a pair of Element Seeds

And Returns all Edges that occur between the Identifiers Given in the table

What is between the two Identifiers depends not just on what the logical expectation is but also on how data is ordered in the table (Based on your chosen serialiser)

For example if you pick String serialisation the String 01 is not in the range String 1 - String 100 but is in the range String 01 - String 100
But if you used Integer Serialisation for your tables vertex's the Integer 01 does lie in the range Integer 1- Integer 100.

Example: If you have a graph of A, A-B, B, B-C, C and you provide a seed a pair of Entity Seeds A, B if you would expect back
A-B, B-C.

Note because of the way the accumulo-store store's its edges in your store you will have the graph A, A-B, B, B-A, B-C, C, C-B.
So doing a range scan A,B will get 2x the edge A-B, because the scan will find the edge B-A in the range scan as well as the edge A-B but one will be re-flipped to the originally inserted edge when returning it to the user.

### GetEdgesBetweenSets

This operation takes two iterables (ideally sets) of Entity Seeds and will return all Edges where both ends exist in a different sets.

E.g. If you provide set1 as A,B and set 2 as C.

And in the store you have put the Edges A-B, A-C and B-C.
You will get the Edges A-C and B-C from the query but not the Edge A-B.

### GetEdgesWithinSet

This operation takes an iterable (ideally a set) of Entity Seeds and will return all Edges where both ends of the Edge exist in the set.

E.g. If you provide the set as A,B

And in the store you have put the Edges A-B, A-C and B-C.

You will get the Edge A-B from the query but not the Edges A-C or B-C.

### GetElementsBetweenSets

This operation takes two iterables (ideally sets) of Entity Seeds and will return all Edges where both ends exist in a different sets and all Entities matching the seeds in the first set.

E.g. If you provide set1 as A,B and set 2 as C.

And in the store you have put the Edges A-B, A-C and B-C and the Entities A,B and C. You will get the Edges A-C and B-C and the Entities A and B from the query but not the Edge A-B or the Entity C.

### GetElementsInRanges

This operation takes a pair of Element Seeds

And Returns all Edges and Entities that occur between the Identifiers Given in the table.

What is between the two Identifiers depends not just on what the logical expectation is but also on how data is ordered in the table (Based on your chosen serialiser)

For example if you pick String serialisation the String 01 is not in the range String 1 - String 100 but is in the range String 01 - String 100

But if you used Integer Serialisation for your tables vertex's the Integer 01 does lie in the range Integer 1- Integer 100.

### GetElementsWithinSet

This operation takes an iterable (ideally a set) of Entity Seeds and will return all Edges where both ends Exist within the set and all Entities matching the seeds in the set.

E.g. If you provide the set as A,B

And in the store you have put the Edges A-B, A-C and B-C.

You will get the Edge A-B from the query but not the Edges A-C or B-C.

### GetEntitiesInRanges

This operation takes a pair of Element Seeds

And Returns all Edges and Entities that occur between the Identifiers Given in the table.

What is between the two Identifiers depends not just on what the logical expectation is but also on how data is ordered in the table (Based on your chosen serialiser)

For example if you pick String serialisation the String 01 is not in the range String 1 - String 100 but is in the range String 01 - String 100

But if you used Integer Serialisation for your tables vertex's the Integer 01 does lie in the range Integer 1- Integer 100.

## Data Model(s) and considerations

The accumulo-store has its own data model,

This model is almost completely flexible, with different approaches being pluggable with the idea Accumulo Key Package.

The accumulo-store comes packaged with an example of two different key models.

The way they are constructed and why will be explained in the following pages

Common to both provided key package implementations are:

Edges Are Inserted Twice, One Source First One Destination First.

I.e. if you Insert the Edge A-B, the edge will be stored as A-B and B-A,

So that the edge can be scanned for from either end.

Values are stored as writeable maps of StringWritable, BytesWritable, the serialisers specified for each property define for the BytesWritable will be converted back to their original objects.

The byte character 0 is used as a delimiter within key fields,

So in the following pages when you see 0 it denotes the delimiter within the key, all other occurrences of the byte 0 are escaped.

The following models are specific ways of structuring Accumulo keys.

### The byteEntity key package

The byte Entity package constructs its Accumulo keys in the following fashion;

For Entities:
<table>
<tr>
    <th>Row ID</th>
    <th>Col Fam</th>
    <th>Col Qualifier</th>
    <th>Visibility</th>
    <th>Timestamp</th>
</tr>
<tr>
    <td>The vertex identifier 0 1</td>
    <td>Gaffer Schema Group</td>
    <td>User Defined Property (Multiple values separated by 0 may be here)</td>
    <td>User Defined Property</td>
    <td>User Defined Property DEFAULT: The system time at the point of key creation</td>
</tr>
</table>

The purpose of the 1 at the end of the Row ID is that when doing filtering or conversions when trying to determine what type of Element (Edge or Entity) the returned Accumulo Key is you can inspect the last byte of the Row ID only rather than doing any deeper inspection.

Also when doing a query, if only entities are desired for a query the range only has to be, The Identifier to The Identifier 0 1 1 inclusive, in extra 1 is inserted at the end of the upper range to ensure everything within the desired range is properly returned.

For Edges:

The process is more complicated, although the way the Accumulo key is constructed is the same, the value of the Row ID is different depending on the type of Edge;

A value denoting the type of Edge has been inserted is placed after the Source Identifier and after the Destination Identifier;

If An Edge is Undirected then this Value is 4 for both Edges Inserted.

If An Edge is directed then the Edge that is inserted the right way around has the value 2 and the flipped edge has the value set to 3. This is so that later when returning the edge if the value is 3 the converter can flip the edge back to the correct way, returning the edge as it was inserted.

<table>
<tr>
    <th>Row ID</th>
    <th>Col Fam</th>
    <th>Col Qualifier</th>
    <th>Visibility</th>
    <th>Timestamp</th>
</tr>
<tr>
    <td>The Source vertex Identifier 0 (4 or 2 or 3) 0 the Destination vertex identifier 0 (4 or 2 or 3)</td>
    <td>Gaffer Schema Group</td>
    <td>User Defined Property (Multiple values separated by 0 may be here)</td>
    <td>User Defined Property</td>
    <td>User Defined Property DEFAULT: The system time at the point of key creation</td>
</tr>
</table>

The purpose of having the flag twice once after the source and once after the destination is twofold, having it at the end means when doing filtering or conversions when trying to determine what type of Element (Edge or Entity) the returned Accumulo Key is you can inspect the last byte only rather than doing any deeper inspection.

Having it after the source means you can do a lot of filtering of Edge Types based on how you create your range(s),
For example to search for only edges with a source of A where the edges are directed
You create the inclusive Range A 0 3 to A 0 4 1

The 1 at the end is to include all edges in the range, as they should all be less than this range, because the Key structure of the Edges means all the desired edges should have the form A 0 4 0

Similarly for Undirected Edges you would do A 0 2 to A 0 2 1
And for all edges A 0 2 to A 0 4 1

Note if you're doing a range query (I.e. Not looking up a single values and using a wider range) these filtering options need to be done in an iterator.

### The classic key package:

This key package is based on the design used by gaffer version 0.30

It constructs its Accumulo keys in the following fashion;

For Entities:

The method of constructing an entity here is simple.
<table>
<tr>
    <th>Row ID</th>
    <th>Col Fam</th>
    <th>Col Qualifier</th>
    <th>Visibility</th>
    <th>Timestamp</th>
</tr>
<tr>
    <td>The vertex identifier 0 1</td>
    <td>Gaffer Schema Group</td>
    <td>User Defined Property (Multiple values separated by 0 may be here)</td>
    <td>User Defined Property</td>
    <td>User Defined Property DEFAULT: The system time at the point of key creation</td>
</tr>
</table>

For Edges:

The process is more complicated, although the way the Accumulo key is constructed is the same, the value of the Row ID is different depending on the type of Edge;

A value denoting the type of Edge has been inserted is placed after the Source Identifier and after the Destination Identifier;

If An Edge is Undirected then this Value is 1 for both Edges Inserted.

If An Edge is directed then the Edge that is inserted the right way around has the value 2 and the flipped edge has the value set to 3. This is so that later when returning the edge if the value is 3 the converter can flip the edge back to the correct way, returning the edge as it was inserted.

<table>
<tr>
    <th>Row ID</th>
    <th>Col Fam</th>
    <th>Col Qualifier</th>
    <th>Visibility</th>
    <th>Timestamp</th>
</tr>
<tr>
    <td>The Source vertex Identifier 0 the Destination vertex identifier 0 (1 or 2 or 3) </td>
    <td>Gaffer Schema Group</td>
    <td>User Defined Property (Multiple values separated by 0 may be here)</td>
    <td>User Defined Property</td>
    <td>User Defined Property DEFAULT: The system time at the point of key creation</td>
</tr>
</table>

This Implementation takes less space in the Row ID than the previously shown implementation, but means for the gaffer standard operations more filtering has to be done by Accumulo because more items will be initially returned by the query range.
Also in order to determine during filtering if a Key is a gaffer Edge or Entity the whole Row ID must be iterated though checking if the delimiter character 0 is present.

## Iterators

Due to the accumulo stores pluggable key packages, the iterators used may vary depending on which is used, the common iterators that should be used across implementation are detailed here.

### Common Iterators

#### Aggregator

The aggregator applies a reduce function to elements with identical (rowKey, column family, column qualifier, visibility) the new value will be determined by the aggregation instructions given in your schema.

#### ElementFilter

The ElementFilter makes sure only returns elements that pass validation against a provided view are returned, this view can contain user provided filter functions that will be executed in this iterator.

## Administration

### Updating the table aggregator after a schema change.

If your schema's have changed for any reason such as updating the aggregation or serialisation used (Note any new serialisation mechanism must be able to also convert your old serialised values) you can apply the changes to the tables aggregator by using the main method of the AddUpdateTableIterator class under the gaffer.accumulostore.utils package.

You will need to build an executable jar containing both the accumulo-store and any functions/serialisation libraries you are using setting the main class as gaffer.accumulostore.utils.AddUpdateTableIterator

You can then call the main method and update the tables aggregator with the command //TO BE UPDATED

## Common Issues

### I've tried to bulk load data in but got nothing!

The thing to check is that your mapper output records was >0

If not check that the group name in your schema matches the group name of the data you are trying to ingest, note that group names are case sensitive.

After checking your group name, check the validation applied at ingest in your schema your data may be failing the criteria you set here.

### I've tried to bulk load but there are fewer entries than I was expecting.

The accumulo-store merges any records where their keys are the same (minus timestamp), first check your data model to see what is being stored in your key to see if you are just seeing a normal reduction.

If you are basing your expected number of entries on the reduce phase output records of a bulk import job see the operation notes: addElementsFromHdfsOperation:

For reasons why your expected and actual entries number may validly differ.


### My hadoop cluster has lost a file due to a NameNode failure. How can I remove the file?

There's a utility that will check every file reference and ensure that the file exists in HDFS. Optionally, it will remove the reference:
```bash
/bin/accumulo org.apache.accumulo.server.util.RemoveEntriesForMissingFiles
```