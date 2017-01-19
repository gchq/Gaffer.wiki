example.util.ExamplesRunner INFO  - Copyright 2016 Crown Copyright

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

_This page has been generated from code. To make any changes please update the function examples in the [example](https://github.com/gchq/Gaffer/tree/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example) module, run it and replace the content of this page with the output._


org.reflections.Reflections INFO  - Reflections took 3406 ms to scan 12 urls, producing 10290 keys and 61994 values 
example.util.ExamplesRunner INFO  - 1. [AgeOff](#ageoff-example)
example.util.ExamplesRunner INFO  - 2. [And](#and-example)
example.util.ExamplesRunner INFO  - 3. [AreEqual](#areequal-example)
example.util.ExamplesRunner INFO  - 4. [Exists](#exists-example)
example.util.ExamplesRunner INFO  - 5. [HyperLogLogPlusIsLessThan](#hyperloglogplusislessthan-example)
example.util.ExamplesRunner INFO  - 6. [IsA](#isa-example)
example.util.ExamplesRunner INFO  - 7. [IsEqual](#isequal-example)
example.util.ExamplesRunner INFO  - 8. [IsFalse](#isfalse-example)
example.util.ExamplesRunner INFO  - 9. [IsIn](#isin-example)
example.util.ExamplesRunner INFO  - 10. [IsLessThan](#islessthan-example)
example.util.ExamplesRunner INFO  - 11. [IsMoreThan](#ismorethan-example)
example.util.ExamplesRunner INFO  - 12. [IsShorterThan](#isshorterthan-example)
example.util.ExamplesRunner INFO  - 13. [IsTrue](#istrue-example)
example.util.ExamplesRunner INFO  - 14. [IsXLessThanY](#isxlessthany-example)
example.util.ExamplesRunner INFO  - 15. [IsXMoreThanY](#isxmorethany-example)
example.util.ExamplesRunner INFO  - 16. [MapContains](#mapcontains-example)
example.util.ExamplesRunner INFO  - 17. [MapFilter](#mapfilter-example)
example.util.ExamplesRunner INFO  - 18. [MultiRegex](#multiregex-example)
example.util.ExamplesRunner INFO  - 19. [Not](#not-example)
example.util.ExamplesRunner INFO  - 20. [Or](#or-example)
example.util.ExamplesRunner INFO  - 21. [Regex](#regex-example)
example.util.ExamplesRunner INFO  - 

org.reflections.Reflections INFO  - Reflections took 2454 ms to scan 12 urls, producing 10290 keys and 61994 values 
org.reflections.Reflections INFO  - Reflections took 2048 ms to scan 12 urls, producing 10290 keys and 61994 values 
function.filter.AgeOffExample INFO  - AgeOff example
function.filter.AgeOffExample INFO  - -----------------------------------------------
function.filter.AgeOffExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.AgeOff](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/AgeOff.html).

function.filter.AgeOffExample INFO  - #### Age off in milliseconds

function.filter.AgeOffExample INFO  - As Java:
function.filter.AgeOffExample INFO  - 
```java
function.filter.AgeOffExample INFO  - final AgeOff function = new AgeOff(100000L);
function.filter.AgeOffExample INFO  - ```

function.filter.AgeOffExample INFO  - As JSON:
function.filter.AgeOffExample INFO  - 
```json
function.filter.AgeOffExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.AgeOff",
  "ageOffTime" : 100000
}
function.filter.AgeOffExample INFO  - ```

function.filter.AgeOffExample INFO  - Input type:
function.filter.AgeOffExample INFO  - 
```
function.filter.AgeOffExample INFO  - java.lang.Long
function.filter.AgeOffExample INFO  - ```

function.filter.AgeOffExample INFO  - Example inputs:
function.filter.AgeOffExample INFO  - <table>
function.filter.AgeOffExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.AgeOffExample INFO  - <tr><td>java.lang.String</td><td></td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.AgeOffExample INFO  - <tr><td>java.lang.Long</td><td>1484838018545</td><td>true</td></tr>
function.filter.AgeOffExample INFO  - <tr><td>java.lang.Long</td><td>1484837918545</td><td>false</td></tr>
function.filter.AgeOffExample INFO  - <tr><td>java.lang.Long</td><td>1484838118545</td><td>true</td></tr>
function.filter.AgeOffExample INFO  - <tr><td>java.lang.String</td><td>1484838018545</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.AgeOffExample INFO  - </table>

function.filter.AgeOffExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.AndExample INFO  - And example
function.filter.AndExample INFO  - -----------------------------------------------
function.filter.AndExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.And](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/And.html).

function.filter.AndExample INFO  - #### Is less than 3 and is more than 0

function.filter.AndExample INFO  - As Java:
function.filter.AndExample INFO  - 
```java
function.filter.AndExample INFO  - final And function = new And(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(3))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsMoreThan(0))
                .build()));
function.filter.AndExample INFO  - ```

function.filter.AndExample INFO  - As JSON:
function.filter.AndExample INFO  - 
```json
function.filter.AndExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.And",
  "functions" : [ {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
      "orEqualTo" : false,
      "value" : 3
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
      "orEqualTo" : false,
      "value" : 0
    },
    "selection" : [ 0 ]
  } ]
}
function.filter.AndExample INFO  - ```

function.filter.AndExample INFO  - Input type:
function.filter.AndExample INFO  - 
```
function.filter.AndExample INFO  - java.lang.Comparable
function.filter.AndExample INFO  - ```

function.filter.AndExample INFO  - Example inputs:
function.filter.AndExample INFO  - <table>
function.filter.AndExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Integer</td><td>0</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Integer</td><td>2</td><td>true</td></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Integer</td><td>3</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Long</td><td>2</td><td>false</td></tr>
function.filter.AndExample INFO  - </table>

function.filter.AndExample INFO  - -----------------------------------------------

function.filter.AndExample INFO  - #### Property 1 is less than 2 and property 2 is more than 2

function.filter.AndExample INFO  - As Java:
function.filter.AndExample INFO  - 
```java
function.filter.AndExample INFO  - final And function = new And(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(2))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(1) // select second property
                .execute(new IsMoreThan(2))
                .build()));
function.filter.AndExample INFO  - ```

function.filter.AndExample INFO  - As JSON:
function.filter.AndExample INFO  - 
```json
function.filter.AndExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.And",
  "functions" : [ {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
      "orEqualTo" : false,
      "value" : 2
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
      "orEqualTo" : false,
      "value" : 2
    },
    "selection" : [ 1 ]
  } ]
}
function.filter.AndExample INFO  - ```

function.filter.AndExample INFO  - Input type:
function.filter.AndExample INFO  - 
```
function.filter.AndExample INFO  - java.lang.Comparable, java.lang.Comparable
function.filter.AndExample INFO  - ```

function.filter.AndExample INFO  - Example inputs:
function.filter.AndExample INFO  - <table>
function.filter.AndExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.AndExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 3]</td><td>true</td></tr>
function.filter.AndExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 1]</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 3]</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 1]</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 3]</td><td>false</td></tr>
function.filter.AndExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>java.lang.ArrayIndexOutOfBoundsException: 1</td></tr>
function.filter.AndExample INFO  - </table>

function.filter.AndExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.AreEqualExample INFO  - AreEqual example
function.filter.AreEqualExample INFO  - -----------------------------------------------
function.filter.AreEqualExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.AreEqual](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/AreEqual.html).

function.filter.AreEqualExample INFO  - #### Are equal

function.filter.AreEqualExample INFO  - As Java:
function.filter.AreEqualExample INFO  - 
```java
function.filter.AreEqualExample INFO  - final AreEqual function = new AreEqual();
function.filter.AreEqualExample INFO  - ```

function.filter.AreEqualExample INFO  - As JSON:
function.filter.AreEqualExample INFO  - 
```json
function.filter.AreEqualExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.AreEqual"
}
function.filter.AreEqualExample INFO  - ```

function.filter.AreEqualExample INFO  - Input type:
function.filter.AreEqualExample INFO  - 
```
function.filter.AreEqualExample INFO  - java.lang.Object, java.lang.Object
function.filter.AreEqualExample INFO  - ```

function.filter.AreEqualExample INFO  - Example inputs:
function.filter.AreEqualExample INFO  - <table>
function.filter.AreEqualExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.AreEqualExample INFO  - <tr><td>[java.lang.Integer, java.lang.Double]</td><td>[1, 1.0]</td><td>false</td></tr>
function.filter.AreEqualExample INFO  - <tr><td>[java.lang.Double, java.lang.Double]</td><td>[2.5, 2.5]</td><td>true</td></tr>
function.filter.AreEqualExample INFO  - <tr><td>[java.lang.String, ]</td><td>[, null]</td><td>false</td></tr>
function.filter.AreEqualExample INFO  - <tr><td>[java.lang.String, java.lang.String]</td><td>[abc, abc]</td><td>true</td></tr>
function.filter.AreEqualExample INFO  - </table>

function.filter.AreEqualExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.ExistsExample INFO  - Exists example
function.filter.ExistsExample INFO  - -----------------------------------------------
function.filter.ExistsExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.Exists](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Exists.html).

function.filter.ExistsExample INFO  - #### Exists

function.filter.ExistsExample INFO  - As Java:
function.filter.ExistsExample INFO  - 
```java
function.filter.ExistsExample INFO  - final Exists function = new Exists();
function.filter.ExistsExample INFO  - ```

function.filter.ExistsExample INFO  - As JSON:
function.filter.ExistsExample INFO  - 
```json
function.filter.ExistsExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.Exists"
}
function.filter.ExistsExample INFO  - ```

function.filter.ExistsExample INFO  - Input type:
function.filter.ExistsExample INFO  - 
```
function.filter.ExistsExample INFO  - java.lang.Object
function.filter.ExistsExample INFO  - ```

function.filter.ExistsExample INFO  - Example inputs:
function.filter.ExistsExample INFO  - <table>
function.filter.ExistsExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.ExistsExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.ExistsExample INFO  - <tr><td></td><td>null</td><td>false</td></tr>
function.filter.ExistsExample INFO  - <tr><td>java.lang.String</td><td></td><td>true</td></tr>
function.filter.ExistsExample INFO  - <tr><td>java.lang.String</td><td>abc</td><td>true</td></tr>
function.filter.ExistsExample INFO  - </table>

function.filter.ExistsExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.HyperLogLogPlusIsLessThanExample INFO  - HyperLogLogPlusIsLessThan example
function.filter.HyperLogLogPlusIsLessThanExample INFO  - -----------------------------------------------
function.filter.HyperLogLogPlusIsLessThanExample INFO  - See javadoc - [uk.gov.gchq.gaffer.sketches.function.filter.HyperLogLogPlusIsLessThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/sketches/function/filter/HyperLogLogPlusIsLessThan.html).

function.filter.HyperLogLogPlusIsLessThanExample INFO  - #### Hyper log log plus is less than 2

function.filter.HyperLogLogPlusIsLessThanExample INFO  - As Java:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - 
```java
function.filter.HyperLogLogPlusIsLessThanExample INFO  - final HyperLogLogPlusIsLessThan function = new HyperLogLogPlusIsLessThan(2);
function.filter.HyperLogLogPlusIsLessThanExample INFO  - ```

function.filter.HyperLogLogPlusIsLessThanExample INFO  - As JSON:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - 
```json
function.filter.HyperLogLogPlusIsLessThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.sketches.function.filter.HyperLogLogPlusIsLessThan",
  "orEqualTo" : false,
  "value" : 2
}
function.filter.HyperLogLogPlusIsLessThanExample INFO  - ```

function.filter.HyperLogLogPlusIsLessThanExample INFO  - Input type:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - 
```
function.filter.HyperLogLogPlusIsLessThanExample INFO  - com.clearspring.analytics.stream.cardinality.HyperLogLogPlus
function.filter.HyperLogLogPlusIsLessThanExample INFO  - ```

function.filter.HyperLogLogPlusIsLessThanExample INFO  - Example inputs:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <table>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@4b666d01</td><td>true</td></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@7d18b361</td><td>false</td></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@28b7b5e9</td><td>false</td></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - </table>

function.filter.HyperLogLogPlusIsLessThanExample INFO  - -----------------------------------------------

function.filter.HyperLogLogPlusIsLessThanExample INFO  - #### Hyper log log plus is less than or equal to 2

function.filter.HyperLogLogPlusIsLessThanExample INFO  - As Java:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - 
```java
function.filter.HyperLogLogPlusIsLessThanExample INFO  - final HyperLogLogPlusIsLessThan function = new HyperLogLogPlusIsLessThan(2, true);
function.filter.HyperLogLogPlusIsLessThanExample INFO  - ```

function.filter.HyperLogLogPlusIsLessThanExample INFO  - As JSON:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - 
```json
function.filter.HyperLogLogPlusIsLessThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.sketches.function.filter.HyperLogLogPlusIsLessThan",
  "orEqualTo" : true,
  "value" : 2
}
function.filter.HyperLogLogPlusIsLessThanExample INFO  - ```

function.filter.HyperLogLogPlusIsLessThanExample INFO  - Input type:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - 
```
function.filter.HyperLogLogPlusIsLessThanExample INFO  - com.clearspring.analytics.stream.cardinality.HyperLogLogPlus
function.filter.HyperLogLogPlusIsLessThanExample INFO  - ```

function.filter.HyperLogLogPlusIsLessThanExample INFO  - Example inputs:
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <table>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@4b666d01</td><td>true</td></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@7d18b361</td><td>true</td></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - <tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@28b7b5e9</td><td>false</td></tr>
function.filter.HyperLogLogPlusIsLessThanExample INFO  - </table>

function.filter.HyperLogLogPlusIsLessThanExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsAExample INFO  - IsA example
function.filter.IsAExample INFO  - -----------------------------------------------
function.filter.IsAExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.IsA](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/IsA.html).

function.filter.IsAExample INFO  - #### Is a string

function.filter.IsAExample INFO  - As Java:
function.filter.IsAExample INFO  - 
```java
function.filter.IsAExample INFO  - final IsA function = new IsA(String.class);
function.filter.IsAExample INFO  - ```

function.filter.IsAExample INFO  - As JSON:
function.filter.IsAExample INFO  - 
```json
function.filter.IsAExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.IsA",
  "type" : "java.lang.String"
}
function.filter.IsAExample INFO  - ```

function.filter.IsAExample INFO  - Input type:
function.filter.IsAExample INFO  - 
```
function.filter.IsAExample INFO  - java.lang.Object
function.filter.IsAExample INFO  - ```

function.filter.IsAExample INFO  - Example inputs:
function.filter.IsAExample INFO  - <table>
function.filter.IsAExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsAExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsAExample INFO  - <tr><td>java.lang.Double</td><td>2.5</td><td>false</td></tr>
function.filter.IsAExample INFO  - <tr><td>java.lang.String</td><td>abc</td><td>true</td></tr>
function.filter.IsAExample INFO  - </table>

function.filter.IsAExample INFO  - -----------------------------------------------

function.filter.IsAExample INFO  - #### Is a number

function.filter.IsAExample INFO  - As Java:
function.filter.IsAExample INFO  - 
```java
function.filter.IsAExample INFO  - final IsA function = new IsA(Number.class);
function.filter.IsAExample INFO  - ```

function.filter.IsAExample INFO  - As JSON:
function.filter.IsAExample INFO  - 
```json
function.filter.IsAExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.IsA",
  "type" : "java.lang.Number"
}
function.filter.IsAExample INFO  - ```

function.filter.IsAExample INFO  - Input type:
function.filter.IsAExample INFO  - 
```
function.filter.IsAExample INFO  - java.lang.Object
function.filter.IsAExample INFO  - ```

function.filter.IsAExample INFO  - Example inputs:
function.filter.IsAExample INFO  - <table>
function.filter.IsAExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsAExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.IsAExample INFO  - <tr><td>java.lang.Double</td><td>2.5</td><td>true</td></tr>
function.filter.IsAExample INFO  - <tr><td>java.lang.String</td><td>abc</td><td>false</td></tr>
function.filter.IsAExample INFO  - </table>

function.filter.IsAExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsEqualExample INFO  - IsEqual example
function.filter.IsEqualExample INFO  - -----------------------------------------------
function.filter.IsEqualExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsEqual](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsEqual.html).

function.filter.IsEqualExample INFO  - #### Is equal to 5

function.filter.IsEqualExample INFO  - As Java:
function.filter.IsEqualExample INFO  - 
```java
function.filter.IsEqualExample INFO  - final IsEqual function = new IsEqual(5);
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - As JSON:
function.filter.IsEqualExample INFO  - 
```json
function.filter.IsEqualExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsEqual",
  "value" : 5
}
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - Input type:
function.filter.IsEqualExample INFO  - 
```
function.filter.IsEqualExample INFO  - java.lang.Object
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - Example inputs:
function.filter.IsEqualExample INFO  - <table>
function.filter.IsEqualExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.String</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - </table>

function.filter.IsEqualExample INFO  - -----------------------------------------------

function.filter.IsEqualExample INFO  - #### Is equal to string 5

function.filter.IsEqualExample INFO  - As Java:
function.filter.IsEqualExample INFO  - 
```java
function.filter.IsEqualExample INFO  - final IsEqual function = new IsEqual("5");
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - As JSON:
function.filter.IsEqualExample INFO  - 
```json
function.filter.IsEqualExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsEqual",
  "value" : "5"
}
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - Input type:
function.filter.IsEqualExample INFO  - 
```
function.filter.IsEqualExample INFO  - java.lang.Object
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - Example inputs:
function.filter.IsEqualExample INFO  - <table>
function.filter.IsEqualExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.String</td><td>5</td><td>true</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - </table>

function.filter.IsEqualExample INFO  - -----------------------------------------------

function.filter.IsEqualExample INFO  - #### Is equal long 5

function.filter.IsEqualExample INFO  - As Java:
function.filter.IsEqualExample INFO  - 
```java
function.filter.IsEqualExample INFO  - final IsEqual function = new IsEqual(5L);
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - As JSON:
function.filter.IsEqualExample INFO  - 
```json
function.filter.IsEqualExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsEqual",
  "value" : {
    "java.lang.Long" : 5
  }
}
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - Input type:
function.filter.IsEqualExample INFO  - 
```
function.filter.IsEqualExample INFO  - java.lang.Object
function.filter.IsEqualExample INFO  - ```

function.filter.IsEqualExample INFO  - Example inputs:
function.filter.IsEqualExample INFO  - <table>
function.filter.IsEqualExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>true</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.String</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - <tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
function.filter.IsEqualExample INFO  - </table>

function.filter.IsEqualExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsFalseExample INFO  - IsFalse example
function.filter.IsFalseExample INFO  - -----------------------------------------------
function.filter.IsFalseExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsFalse](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsFalse.html).

function.filter.IsFalseExample INFO  - #### Is false

function.filter.IsFalseExample INFO  - As Java:
function.filter.IsFalseExample INFO  - 
```java
function.filter.IsFalseExample INFO  - final IsFalse function = new IsFalse();
function.filter.IsFalseExample INFO  - ```

function.filter.IsFalseExample INFO  - As JSON:
function.filter.IsFalseExample INFO  - 
```json
function.filter.IsFalseExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsFalse"
}
function.filter.IsFalseExample INFO  - ```

function.filter.IsFalseExample INFO  - Input type:
function.filter.IsFalseExample INFO  - 
```
function.filter.IsFalseExample INFO  - java.lang.Boolean
function.filter.IsFalseExample INFO  - ```

function.filter.IsFalseExample INFO  - Example inputs:
function.filter.IsFalseExample INFO  - <table>
function.filter.IsFalseExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsFalseExample INFO  - <tr><td>java.lang.Boolean</td><td>true</td><td>false</td></tr>
function.filter.IsFalseExample INFO  - <tr><td>java.lang.Boolean</td><td>false</td><td>true</td></tr>
function.filter.IsFalseExample INFO  - <tr><td></td><td>null</td><td>false</td></tr>
function.filter.IsFalseExample INFO  - <tr><td>java.lang.String</td><td>true</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.IsFalseExample INFO  - </table>

function.filter.IsFalseExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsInExample INFO  - IsIn example
function.filter.IsInExample INFO  - -----------------------------------------------
function.filter.IsInExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsIn](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsIn.html).

function.filter.IsInExample INFO  - #### Is in set

function.filter.IsInExample INFO  - As Java:
function.filter.IsInExample INFO  - 
```java
function.filter.IsInExample INFO  - final IsIn function = new IsIn(5, 5L, "5", '5');
function.filter.IsInExample INFO  - ```

function.filter.IsInExample INFO  - As JSON:
function.filter.IsInExample INFO  - 
```json
function.filter.IsInExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsIn",
  "values" : [ 5, {
    "java.lang.Long" : 5
  }, "5", {
    "java.lang.Character" : "5"
  } ]
}
function.filter.IsInExample INFO  - ```

function.filter.IsInExample INFO  - Input type:
function.filter.IsInExample INFO  - 
```
function.filter.IsInExample INFO  - java.lang.Object
function.filter.IsInExample INFO  - ```

function.filter.IsInExample INFO  - Example inputs:
function.filter.IsInExample INFO  - <table>
function.filter.IsInExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>true</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.String</td><td>5</td><td>true</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.Character</td><td>5</td><td>true</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
function.filter.IsInExample INFO  - <tr><td>java.lang.Character</td><td>1</td><td>false</td></tr>
function.filter.IsInExample INFO  - </table>

function.filter.IsInExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsLessThanExample INFO  - IsLessThan example
function.filter.IsLessThanExample INFO  - -----------------------------------------------
function.filter.IsLessThanExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsLessThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsLessThan.html).

function.filter.IsLessThanExample INFO  - #### Is less than 5

function.filter.IsLessThanExample INFO  - As Java:
function.filter.IsLessThanExample INFO  - 
```java
function.filter.IsLessThanExample INFO  - final IsLessThan function = new IsLessThan(5);
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - As JSON:
function.filter.IsLessThanExample INFO  - 
```json
function.filter.IsLessThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : false,
  "value" : 5
}
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Input type:
function.filter.IsLessThanExample INFO  - 
```
function.filter.IsLessThanExample INFO  - java.lang.Comparable
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Example inputs:
function.filter.IsLessThanExample INFO  - <table>
function.filter.IsLessThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>10</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - </table>

function.filter.IsLessThanExample INFO  - -----------------------------------------------

function.filter.IsLessThanExample INFO  - #### Is less than or equal to 5

function.filter.IsLessThanExample INFO  - As Java:
function.filter.IsLessThanExample INFO  - 
```java
function.filter.IsLessThanExample INFO  - final IsLessThan function = new IsLessThan(5, true);
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - As JSON:
function.filter.IsLessThanExample INFO  - 
```json
function.filter.IsLessThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : true,
  "value" : 5
}
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Input type:
function.filter.IsLessThanExample INFO  - 
```
function.filter.IsLessThanExample INFO  - java.lang.Comparable
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Example inputs:
function.filter.IsLessThanExample INFO  - <table>
function.filter.IsLessThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>10</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - </table>

function.filter.IsLessThanExample INFO  - -----------------------------------------------

function.filter.IsLessThanExample INFO  - #### Is less than a long 5

function.filter.IsLessThanExample INFO  - As Java:
function.filter.IsLessThanExample INFO  - 
```java
function.filter.IsLessThanExample INFO  - final IsLessThan function = new IsLessThan(5L);
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - As JSON:
function.filter.IsLessThanExample INFO  - 
```json
function.filter.IsLessThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : false,
  "value" : {
    "java.lang.Long" : 5
  }
}
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Input type:
function.filter.IsLessThanExample INFO  - 
```
function.filter.IsLessThanExample INFO  - java.lang.Comparable
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Example inputs:
function.filter.IsLessThanExample INFO  - <table>
function.filter.IsLessThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>true</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Long</td><td>10</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - </table>

function.filter.IsLessThanExample INFO  - -----------------------------------------------

function.filter.IsLessThanExample INFO  - #### Is less than a string

function.filter.IsLessThanExample INFO  - As Java:
function.filter.IsLessThanExample INFO  - 
```java
function.filter.IsLessThanExample INFO  - final IsLessThan function = new IsLessThan("B");
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - As JSON:
function.filter.IsLessThanExample INFO  - 
```json
function.filter.IsLessThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : false,
  "value" : "B"
}
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Input type:
function.filter.IsLessThanExample INFO  - 
```
function.filter.IsLessThanExample INFO  - java.lang.Comparable
function.filter.IsLessThanExample INFO  - ```

function.filter.IsLessThanExample INFO  - Example inputs:
function.filter.IsLessThanExample INFO  - <table>
function.filter.IsLessThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.String</td><td>A</td><td>true</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.String</td><td>B</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - <tr><td>java.lang.String</td><td>C</td><td>false</td></tr>
function.filter.IsLessThanExample INFO  - </table>

function.filter.IsLessThanExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsMoreThanExample INFO  - IsMoreThan example
function.filter.IsMoreThanExample INFO  - -----------------------------------------------
function.filter.IsMoreThanExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsMoreThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsMoreThan.html).

function.filter.IsMoreThanExample INFO  - #### Is more than 5

function.filter.IsMoreThanExample INFO  - As Java:
function.filter.IsMoreThanExample INFO  - 
```java
function.filter.IsMoreThanExample INFO  - final IsMoreThan function = new IsMoreThan(5);
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - As JSON:
function.filter.IsMoreThanExample INFO  - 
```json
function.filter.IsMoreThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : false,
  "value" : 5
}
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Input type:
function.filter.IsMoreThanExample INFO  - 
```
function.filter.IsMoreThanExample INFO  - java.lang.Comparable
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Example inputs:
function.filter.IsMoreThanExample INFO  - <table>
function.filter.IsMoreThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>10</td><td>true</td></tr>
function.filter.IsMoreThanExample INFO  - </table>

function.filter.IsMoreThanExample INFO  - -----------------------------------------------

function.filter.IsMoreThanExample INFO  - #### Is more than or equal to 5

function.filter.IsMoreThanExample INFO  - As Java:
function.filter.IsMoreThanExample INFO  - 
```java
function.filter.IsMoreThanExample INFO  - final IsMoreThan function = new IsMoreThan(5, true);
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - As JSON:
function.filter.IsMoreThanExample INFO  - 
```json
function.filter.IsMoreThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : true,
  "value" : 5
}
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Input type:
function.filter.IsMoreThanExample INFO  - 
```
function.filter.IsMoreThanExample INFO  - java.lang.Comparable
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Example inputs:
function.filter.IsMoreThanExample INFO  - <table>
function.filter.IsMoreThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>10</td><td>true</td></tr>
function.filter.IsMoreThanExample INFO  - </table>

function.filter.IsMoreThanExample INFO  - -----------------------------------------------

function.filter.IsMoreThanExample INFO  - #### Is more than a long 5

function.filter.IsMoreThanExample INFO  - As Java:
function.filter.IsMoreThanExample INFO  - 
```java
function.filter.IsMoreThanExample INFO  - final IsMoreThan function = new IsMoreThan(5L);
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - As JSON:
function.filter.IsMoreThanExample INFO  - 
```json
function.filter.IsMoreThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : false,
  "value" : {
    "java.lang.Long" : 5
  }
}
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Input type:
function.filter.IsMoreThanExample INFO  - 
```
function.filter.IsMoreThanExample INFO  - java.lang.Comparable
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Example inputs:
function.filter.IsMoreThanExample INFO  - <table>
function.filter.IsMoreThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Long</td><td>10</td><td>true</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.String</td><td>abc</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - </table>

function.filter.IsMoreThanExample INFO  - -----------------------------------------------

function.filter.IsMoreThanExample INFO  - #### Is more than a string

function.filter.IsMoreThanExample INFO  - As Java:
function.filter.IsMoreThanExample INFO  - 
```java
function.filter.IsMoreThanExample INFO  - final IsMoreThan function = new IsMoreThan("B");
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - As JSON:
function.filter.IsMoreThanExample INFO  - 
```json
function.filter.IsMoreThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : false,
  "value" : "B"
}
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Input type:
function.filter.IsMoreThanExample INFO  - 
```
function.filter.IsMoreThanExample INFO  - java.lang.Comparable
function.filter.IsMoreThanExample INFO  - ```

function.filter.IsMoreThanExample INFO  - Example inputs:
function.filter.IsMoreThanExample INFO  - <table>
function.filter.IsMoreThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.String</td><td>A</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.String</td><td>B</td><td>false</td></tr>
function.filter.IsMoreThanExample INFO  - <tr><td>java.lang.String</td><td>C</td><td>true</td></tr>
function.filter.IsMoreThanExample INFO  - </table>

function.filter.IsMoreThanExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsShorterThanExample INFO  - IsShorterThan example
function.filter.IsShorterThanExample INFO  - -----------------------------------------------
function.filter.IsShorterThanExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsShorterThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsShorterThan.html).

function.filter.IsShorterThanExample INFO  - #### Is shorter than 4

function.filter.IsShorterThanExample INFO  - As Java:
function.filter.IsShorterThanExample INFO  - 
```java
function.filter.IsShorterThanExample INFO  - final IsShorterThan function = new IsShorterThan(4);
function.filter.IsShorterThanExample INFO  - ```

function.filter.IsShorterThanExample INFO  - As JSON:
function.filter.IsShorterThanExample INFO  - 
```json
function.filter.IsShorterThanExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsShorterThan",
  "maxLength" : 4,
  "orEqualTo" : false
}
function.filter.IsShorterThanExample INFO  - ```

function.filter.IsShorterThanExample INFO  - Input type:
function.filter.IsShorterThanExample INFO  - 
```
function.filter.IsShorterThanExample INFO  - java.lang.Object
function.filter.IsShorterThanExample INFO  - ```

function.filter.IsShorterThanExample INFO  - Example inputs:
function.filter.IsShorterThanExample INFO  - <table>
function.filter.IsShorterThanExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.lang.String</td><td>123</td><td>true</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.lang.String</td><td>1234</td><td>false</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>[Ljava.lang.Integer;</td><td>[Ljava.lang.Integer;@6baa8d57</td><td>true</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>[Ljava.lang.Integer;</td><td>[Ljava.lang.Integer;@678a57d9</td><td>false</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.util.ArrayList</td><td>[1, 2, 3]</td><td>true</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.util.ArrayList</td><td>[1, 2, 3, 4]</td><td>false</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.util.HashMap</td><td>{1=a, 2=b, 3=c}</td><td>true</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.util.HashMap</td><td>{4=d}</td><td>true</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.lang.Integer</td><td>10000</td><td>java.lang.IllegalArgumentException: Could not determine the size of the provided value</td></tr>
function.filter.IsShorterThanExample INFO  - <tr><td>java.lang.Long</td><td>10000</td><td>java.lang.IllegalArgumentException: Could not determine the size of the provided value</td></tr>
function.filter.IsShorterThanExample INFO  - </table>

function.filter.IsShorterThanExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsTrueExample INFO  - IsTrue example
function.filter.IsTrueExample INFO  - -----------------------------------------------
function.filter.IsTrueExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsTrue](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsTrue.html).

function.filter.IsTrueExample INFO  - #### Is true

function.filter.IsTrueExample INFO  - As Java:
function.filter.IsTrueExample INFO  - 
```java
function.filter.IsTrueExample INFO  - final IsTrue function = new IsTrue();
function.filter.IsTrueExample INFO  - ```

function.filter.IsTrueExample INFO  - As JSON:
function.filter.IsTrueExample INFO  - 
```json
function.filter.IsTrueExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsTrue"
}
function.filter.IsTrueExample INFO  - ```

function.filter.IsTrueExample INFO  - Input type:
function.filter.IsTrueExample INFO  - 
```
function.filter.IsTrueExample INFO  - java.lang.Boolean
function.filter.IsTrueExample INFO  - ```

function.filter.IsTrueExample INFO  - Example inputs:
function.filter.IsTrueExample INFO  - <table>
function.filter.IsTrueExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsTrueExample INFO  - <tr><td>java.lang.Boolean</td><td>true</td><td>true</td></tr>
function.filter.IsTrueExample INFO  - <tr><td>java.lang.Boolean</td><td>false</td><td>false</td></tr>
function.filter.IsTrueExample INFO  - <tr><td></td><td>null</td><td>false</td></tr>
function.filter.IsTrueExample INFO  - <tr><td>java.lang.String</td><td>true</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.IsTrueExample INFO  - </table>

function.filter.IsTrueExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsXLessThanYExample INFO  - IsXLessThanY example
function.filter.IsXLessThanYExample INFO  - -----------------------------------------------
function.filter.IsXLessThanYExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsXLessThanY](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsXLessThanY.html).

function.filter.IsXLessThanYExample INFO  - #### Is x less than y

function.filter.IsXLessThanYExample INFO  - As Java:
function.filter.IsXLessThanYExample INFO  - 
```java
function.filter.IsXLessThanYExample INFO  - final IsXLessThanY function = new IsXLessThanY();
function.filter.IsXLessThanYExample INFO  - ```

function.filter.IsXLessThanYExample INFO  - As JSON:
function.filter.IsXLessThanYExample INFO  - 
```json
function.filter.IsXLessThanYExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsXLessThanY"
}
function.filter.IsXLessThanYExample INFO  - ```

function.filter.IsXLessThanYExample INFO  - Input type:
function.filter.IsXLessThanYExample INFO  - 
```
function.filter.IsXLessThanYExample INFO  - java.lang.Comparable, java.lang.Comparable
function.filter.IsXLessThanYExample INFO  - ```

function.filter.IsXLessThanYExample INFO  - Example inputs:
function.filter.IsXLessThanYExample INFO  - <table>
function.filter.IsXLessThanYExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 5]</td><td>true</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[5, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[10, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Integer]</td><td>[1, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 5]</td><td>true</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[5, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[10, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Long]</td><td>[1, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, cde]</td><td>true</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, abc]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - <tr><td>[java.lang.String, java.lang.Integer]</td><td>[1, 5]</td><td>false</td></tr>
function.filter.IsXLessThanYExample INFO  - </table>

function.filter.IsXLessThanYExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.IsXMoreThanYExample INFO  - IsXMoreThanY example
function.filter.IsXMoreThanYExample INFO  - -----------------------------------------------
function.filter.IsXMoreThanYExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.IsXMoreThanY](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsXMoreThanY.html).

function.filter.IsXMoreThanYExample INFO  - #### Is x more than y

function.filter.IsXMoreThanYExample INFO  - As Java:
function.filter.IsXMoreThanYExample INFO  - 
```java
function.filter.IsXMoreThanYExample INFO  - final IsXMoreThanY function = new IsXMoreThanY();
function.filter.IsXMoreThanYExample INFO  - ```

function.filter.IsXMoreThanYExample INFO  - As JSON:
function.filter.IsXMoreThanYExample INFO  - 
```json
function.filter.IsXMoreThanYExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.IsXMoreThanY"
}
function.filter.IsXMoreThanYExample INFO  - ```

function.filter.IsXMoreThanYExample INFO  - Input type:
function.filter.IsXMoreThanYExample INFO  - 
```
function.filter.IsXMoreThanYExample INFO  - java.lang.Comparable, java.lang.Comparable
function.filter.IsXMoreThanYExample INFO  - ```

function.filter.IsXMoreThanYExample INFO  - Example inputs:
function.filter.IsXMoreThanYExample INFO  - <table>
function.filter.IsXMoreThanYExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[5, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[10, 5]</td><td>true</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Integer]</td><td>[10, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[5, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[10, 5]</td><td>true</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.Integer, java.lang.Long]</td><td>[10, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, cde]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, abc]</td><td>true</td></tr>
function.filter.IsXMoreThanYExample INFO  - <tr><td>[java.lang.String, java.lang.Integer]</td><td>[10, 5]</td><td>false</td></tr>
function.filter.IsXMoreThanYExample INFO  - </table>

function.filter.IsXMoreThanYExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.MapContainsExample INFO  - MapContains example
function.filter.MapContainsExample INFO  - -----------------------------------------------
function.filter.MapContainsExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.MapContains](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/MapContains.html).

function.filter.MapContainsExample INFO  - #### Map contains

function.filter.MapContainsExample INFO  - As Java:
function.filter.MapContainsExample INFO  - 
```java
function.filter.MapContainsExample INFO  - final MapContains function = new MapContains("a");
function.filter.MapContainsExample INFO  - ```

function.filter.MapContainsExample INFO  - As JSON:
function.filter.MapContainsExample INFO  - 
```json
function.filter.MapContainsExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.MapContains",
  "key" : "a"
}
function.filter.MapContainsExample INFO  - ```

function.filter.MapContainsExample INFO  - Input type:
function.filter.MapContainsExample INFO  - 
```
function.filter.MapContainsExample INFO  - java.util.Map
function.filter.MapContainsExample INFO  - ```

function.filter.MapContainsExample INFO  - Example inputs:
function.filter.MapContainsExample INFO  - <table>
function.filter.MapContainsExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.MapContainsExample INFO  - <tr><td>java.util.HashMap</td><td>{a=1, b=2, c=3}</td><td>true</td></tr>
function.filter.MapContainsExample INFO  - <tr><td>java.util.HashMap</td><td>{b=2, c=3}</td><td>false</td></tr>
function.filter.MapContainsExample INFO  - <tr><td>java.util.HashMap</td><td>{a=null, b=2, c=3}</td><td>true</td></tr>
function.filter.MapContainsExample INFO  - </table>

function.filter.MapContainsExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.MapFilterExample INFO  - MapFilter example
function.filter.MapFilterExample INFO  - -----------------------------------------------
function.filter.MapFilterExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.MapFilter](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/MapFilter.html).

function.filter.MapFilterExample INFO  - #### Freq map is more than 2

function.filter.MapFilterExample INFO  - As Java:
function.filter.MapFilterExample INFO  - 
```java
function.filter.MapFilterExample INFO  - final MapFilter function = new MapFilter("key1", new IsMoreThan(2L));
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - As JSON:
function.filter.MapFilterExample INFO  - 
```json
function.filter.MapFilterExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.MapFilter",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
    "orEqualTo" : false,
    "value" : {
      "java.lang.Long" : 2
    }
  },
  "key" : "key1"
}
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - Input type:
function.filter.MapFilterExample INFO  - 
```
function.filter.MapFilterExample INFO  - java.util.Map
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - Example inputs:
function.filter.MapFilterExample INFO  - <table>
function.filter.MapFilterExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=1}</td><td>false</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=2}</td><td>false</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3}</td><td>true</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3, key2=0}</td><td>true</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key2=3}</td><td>false</td></tr>
function.filter.MapFilterExample INFO  - </table>

function.filter.MapFilterExample INFO  - -----------------------------------------------

function.filter.MapFilterExample INFO  - #### Freq map is more than or equal to 2

function.filter.MapFilterExample INFO  - As Java:
function.filter.MapFilterExample INFO  - 
```java
function.filter.MapFilterExample INFO  - final MapFilter function = new MapFilter("key1", new IsMoreThan(2L, true));
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - As JSON:
function.filter.MapFilterExample INFO  - 
```json
function.filter.MapFilterExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.MapFilter",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
    "orEqualTo" : true,
    "value" : {
      "java.lang.Long" : 2
    }
  },
  "key" : "key1"
}
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - Input type:
function.filter.MapFilterExample INFO  - 
```
function.filter.MapFilterExample INFO  - java.util.Map
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - Example inputs:
function.filter.MapFilterExample INFO  - <table>
function.filter.MapFilterExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=1}</td><td>false</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=2}</td><td>true</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3}</td><td>true</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3, key2=0}</td><td>true</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key2=3}</td><td>false</td></tr>
function.filter.MapFilterExample INFO  - </table>

function.filter.MapFilterExample INFO  - -----------------------------------------------

function.filter.MapFilterExample INFO  - #### Map with date key has a value that exists

function.filter.MapFilterExample INFO  - As Java:
function.filter.MapFilterExample INFO  - 
```java
function.filter.MapFilterExample INFO  - final MapFilter function = new MapFilter(new Date(0L), new Exists());
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - As JSON:
function.filter.MapFilterExample INFO  - 
```json
function.filter.MapFilterExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.MapFilter",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.Exists"
  },
  "key" : {
    "java.util.Date" : 0
  }
}
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - Input type:
function.filter.MapFilterExample INFO  - 
```
function.filter.MapFilterExample INFO  - java.util.Map
function.filter.MapFilterExample INFO  - ```

function.filter.MapFilterExample INFO  - Example inputs:
function.filter.MapFilterExample INFO  - <table>
function.filter.MapFilterExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.MapFilterExample INFO  - <tr><td>java.util.HashMap</td><td>{Thu Jan 01 01:00:00 GMT 1970=1}</td><td>true</td></tr>
function.filter.MapFilterExample INFO  - <tr><td>java.util.HashMap</td><td>{Thu Jan 19 15:00:18 GMT 2017=2}</td><td>false</td></tr>
function.filter.MapFilterExample INFO  - </table>

function.filter.MapFilterExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.MultiRegexExample INFO  - MultiRegex example
function.filter.MultiRegexExample INFO  - -----------------------------------------------
function.filter.MultiRegexExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.MultiRegex](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/MultiRegex.html).

function.filter.MultiRegexExample INFO  - #### Multi regex with pattern

function.filter.MultiRegexExample INFO  - As Java:
function.filter.MultiRegexExample INFO  - 
```java
function.filter.MultiRegexExample INFO  - final MultiRegex function = new MultiRegex(new Pattern[]{Pattern.compile("[a-d]"), Pattern.compile("[0-4]")});
function.filter.MultiRegexExample INFO  - ```

function.filter.MultiRegexExample INFO  - As JSON:
function.filter.MultiRegexExample INFO  - 
```json
function.filter.MultiRegexExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.MultiRegex",
  "value" : [ {
    "java.util.regex.Pattern" : "[a-d]"
  }, {
    "java.util.regex.Pattern" : "[0-4]"
  } ]
}
function.filter.MultiRegexExample INFO  - ```

function.filter.MultiRegexExample INFO  - Input type:
function.filter.MultiRegexExample INFO  - 
```
function.filter.MultiRegexExample INFO  - java.lang.String
function.filter.MultiRegexExample INFO  - ```

function.filter.MultiRegexExample INFO  - Example inputs:
function.filter.MultiRegexExample INFO  - <table>
function.filter.MultiRegexExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.String</td><td>a</td><td>true</td></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.String</td><td>z</td><td>false</td></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.String</td><td>az</td><td>false</td></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.Character</td><td>a</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.String</td><td>2</td><td>true</td></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.Integer</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.MultiRegexExample INFO  - <tr><td>java.lang.Long</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.MultiRegexExample INFO  - </table>

function.filter.MultiRegexExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.NotExample INFO  - Not example
function.filter.NotExample INFO  - -----------------------------------------------
function.filter.NotExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.Not](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Not.html).

function.filter.NotExample INFO  - #### Does not exist

function.filter.NotExample INFO  - As Java:
function.filter.NotExample INFO  - 
```java
function.filter.NotExample INFO  - final Not function = new Not(new Exists());
function.filter.NotExample INFO  - ```

function.filter.NotExample INFO  - As JSON:
function.filter.NotExample INFO  - 
```json
function.filter.NotExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.Not",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.Exists"
  }
}
function.filter.NotExample INFO  - ```

function.filter.NotExample INFO  - Input type:
function.filter.NotExample INFO  - 
```
function.filter.NotExample INFO  - java.lang.Object
function.filter.NotExample INFO  - ```

function.filter.NotExample INFO  - Example inputs:
function.filter.NotExample INFO  - <table>
function.filter.NotExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.NotExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
function.filter.NotExample INFO  - <tr><td></td><td>null</td><td>true</td></tr>
function.filter.NotExample INFO  - <tr><td>java.lang.String</td><td></td><td>false</td></tr>
function.filter.NotExample INFO  - <tr><td>java.lang.String</td><td>abc</td><td>false</td></tr>
function.filter.NotExample INFO  - </table>

function.filter.NotExample INFO  - -----------------------------------------------

function.filter.NotExample INFO  - #### Are not equal

function.filter.NotExample INFO  - As Java:
function.filter.NotExample INFO  - 
```java
function.filter.NotExample INFO  - final Not function = new Not(new AreEqual());
function.filter.NotExample INFO  - ```

function.filter.NotExample INFO  - As JSON:
function.filter.NotExample INFO  - 
```json
function.filter.NotExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.Not",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.AreEqual"
  }
}
function.filter.NotExample INFO  - ```

function.filter.NotExample INFO  - Input type:
function.filter.NotExample INFO  - 
```
function.filter.NotExample INFO  - java.lang.Object, java.lang.Object
function.filter.NotExample INFO  - ```

function.filter.NotExample INFO  - Example inputs:
function.filter.NotExample INFO  - <table>
function.filter.NotExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.NotExample INFO  - <tr><td>[java.lang.Integer, java.lang.Double]</td><td>[1, 1.0]</td><td>true</td></tr>
function.filter.NotExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 2]</td><td>true</td></tr>
function.filter.NotExample INFO  - <tr><td>[java.lang.Double, java.lang.Double]</td><td>[2.5, 2.5]</td><td>false</td></tr>
function.filter.NotExample INFO  - <tr><td>[java.lang.String, ]</td><td>[, null]</td><td>true</td></tr>
function.filter.NotExample INFO  - <tr><td>[java.lang.String, java.lang.String]</td><td>[abc, abc]</td><td>false</td></tr>
function.filter.NotExample INFO  - </table>

function.filter.NotExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.OrExample INFO  - Or example
function.filter.OrExample INFO  - -----------------------------------------------
function.filter.OrExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.Or](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Or.html).

function.filter.OrExample INFO  - #### Is less than 2 or is more than 2

function.filter.OrExample INFO  - As Java:
function.filter.OrExample INFO  - 
```java
function.filter.OrExample INFO  - final Or function = new Or(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(2))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsMoreThan(2))
                .build()));
function.filter.OrExample INFO  - ```

function.filter.OrExample INFO  - As JSON:
function.filter.OrExample INFO  - 
```json
function.filter.OrExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.Or",
  "functions" : [ {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
      "orEqualTo" : false,
      "value" : 2
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
      "orEqualTo" : false,
      "value" : 2
    },
    "selection" : [ 0 ]
  } ]
}
function.filter.OrExample INFO  - ```

function.filter.OrExample INFO  - Input type:
function.filter.OrExample INFO  - 
```
function.filter.OrExample INFO  - java.lang.Comparable
function.filter.OrExample INFO  - ```

function.filter.OrExample INFO  - Example inputs:
function.filter.OrExample INFO  - <table>
function.filter.OrExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.OrExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.OrExample INFO  - <tr><td>java.lang.Integer</td><td>2</td><td>false</td></tr>
function.filter.OrExample INFO  - <tr><td>java.lang.Integer</td><td>3</td><td>true</td></tr>
function.filter.OrExample INFO  - <tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
function.filter.OrExample INFO  - <tr><td>java.lang.Long</td><td>3</td><td>false</td></tr>
function.filter.OrExample INFO  - </table>

function.filter.OrExample INFO  - -----------------------------------------------

function.filter.OrExample INFO  - #### Property 1 is less than 2 or property 2 is more than 2

function.filter.OrExample INFO  - As Java:
function.filter.OrExample INFO  - 
```java
function.filter.OrExample INFO  - final Or function = new Or(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(2))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(1) // select second property
                .execute(new IsMoreThan(2))
                .build()));
function.filter.OrExample INFO  - ```

function.filter.OrExample INFO  - As JSON:
function.filter.OrExample INFO  - 
```json
function.filter.OrExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.Or",
  "functions" : [ {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
      "orEqualTo" : false,
      "value" : 2
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
      "orEqualTo" : false,
      "value" : 2
    },
    "selection" : [ 1 ]
  } ]
}
function.filter.OrExample INFO  - ```

function.filter.OrExample INFO  - Input type:
function.filter.OrExample INFO  - 
```
function.filter.OrExample INFO  - java.lang.Comparable, java.lang.Comparable
function.filter.OrExample INFO  - ```

function.filter.OrExample INFO  - Example inputs:
function.filter.OrExample INFO  - <table>
function.filter.OrExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.OrExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 3]</td><td>true</td></tr>
function.filter.OrExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 1]</td><td>true</td></tr>
function.filter.OrExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 3]</td><td>true</td></tr>
function.filter.OrExample INFO  - <tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 1]</td><td>false</td></tr>
function.filter.OrExample INFO  - <tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 3]</td><td>false</td></tr>
function.filter.OrExample INFO  - <tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
function.filter.OrExample INFO  - </table>

function.filter.OrExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


function.filter.RegexExample INFO  - Regex example
function.filter.RegexExample INFO  - -----------------------------------------------
function.filter.RegexExample INFO  - See javadoc - [uk.gov.gchq.gaffer.function.filter.Regex](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Regex.html).

function.filter.RegexExample INFO  - #### Regex with pattern

function.filter.RegexExample INFO  - As Java:
function.filter.RegexExample INFO  - 
```java
function.filter.RegexExample INFO  - final Regex function = new Regex("[a-d0-4]");
function.filter.RegexExample INFO  - ```

function.filter.RegexExample INFO  - As JSON:
function.filter.RegexExample INFO  - 
```json
function.filter.RegexExample INFO  - {
  "class" : "uk.gov.gchq.gaffer.function.filter.Regex",
  "value" : {
    "java.util.regex.Pattern" : "[a-d0-4]"
  }
}
function.filter.RegexExample INFO  - ```

function.filter.RegexExample INFO  - Input type:
function.filter.RegexExample INFO  - 
```
function.filter.RegexExample INFO  - java.lang.String
function.filter.RegexExample INFO  - ```

function.filter.RegexExample INFO  - Example inputs:
function.filter.RegexExample INFO  - <table>
function.filter.RegexExample INFO  - <tr><th>Type</th><th>Input</th><th>Result</th></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.String</td><td>a</td><td>true</td></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.String</td><td>z</td><td>false</td></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.String</td><td>az</td><td>false</td></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.Character</td><td>a</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.String</td><td>2</td><td>true</td></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.Integer</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.RegexExample INFO  - <tr><td>java.lang.Long</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
function.filter.RegexExample INFO  - </table>

function.filter.RegexExample INFO  - -----------------------------------------------

example.util.ExamplesRunner INFO  - 


