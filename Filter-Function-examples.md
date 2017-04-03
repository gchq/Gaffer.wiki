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


_This page has been generated from code. To make any changes please update the function examples in the [example](https://github.com/gchq/Gaffer/tree/master/example/example-graph/src/main/java/uk/gov/gchq/gaffer/example) module, run it and replace the content of this page with the output._


1. [AgeOff](#ageoff-example)
2. [And](#and-example)
3. [AreEqual](#areequal-example)
4. [AreIn](#arein-example)
5. [CollectionContains](#collectioncontains-example)
6. [Exists](#exists-example)
7. [HyperLogLogPlusIsLessThan](#hyperloglogplusislessthan-example)
8. [IsA](#isa-example)
9. [IsEqual](#isequal-example)
10. [IsFalse](#isfalse-example)
11. [IsIn](#isin-example)
12. [IsLessThan](#islessthan-example)
13. [IsMoreThan](#ismorethan-example)
14. [IsShorterThan](#isshorterthan-example)
15. [IsTrue](#istrue-example)
16. [IsXLessThanY](#isxlessthany-example)
17. [IsXMoreThanY](#isxmorethany-example)
18. [MapContains](#mapcontains-example)
19. [MapFilter](#mapfilter-example)
20. [MultiRegex](#multiregex-example)
21. [Not](#not-example)
22. [Or](#or-example)
23. [Regex](#regex-example)


AgeOff example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.AgeOff](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/AgeOff.html).

#### Age off in milliseconds

As Java:


```java
final AgeOff function = new AgeOff(100000L);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.AgeOff",
  "ageOffTime" : 100000
}
```

Input type:

```
java.lang.Long
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.String</td><td></td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
<tr><td>java.lang.Long</td><td>1491201771585</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>1491201671585</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1491201871585</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>1491201771585</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
</table>

-----------------------------------------------




And example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.And](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/And.html).

#### Is less than 3 and is more than 0

As Java:


```java
final And function = new And(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(3))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsMoreThan(0))
                .build()));
```

As JSON:


```json
{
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
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>0</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>2</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>3</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>2</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Property 1 is less than 2 and property 2 is more than 2

As Java:


```java
final And function = new And(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(2))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(1) // select second property
                .execute(new IsMoreThan(2))
                .build()));
```

As JSON:


```json
{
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
```

Input type:

```
java.lang.Comparable, java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 3]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 1]</td><td>false</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 3]</td><td>false</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 1]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 3]</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>java.lang.ArrayIndexOutOfBoundsException: 1</td></tr>
</table>

-----------------------------------------------




AreEqual example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.AreEqual](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/AreEqual.html).

#### Are equal

As Java:


```java
final AreEqual function = new AreEqual();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.AreEqual"
}
```

Input type:

```
java.lang.Object, java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Double]</td><td>[1, 1.0]</td><td>false</td></tr>
<tr><td>[java.lang.Double, java.lang.Double]</td><td>[2.5, 2.5]</td><td>true</td></tr>
<tr><td>[java.lang.String, ]</td><td>[, null]</td><td>false</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[abc, abc]</td><td>true</td></tr>
</table>

-----------------------------------------------




AreIn example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.AreIn](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/AreIn.html).

#### Are in set

As Java:


```java
final AreIn function = new AreIn(1, 2, 3);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.AreIn",
  "values" : [ 1, 2, 3 ]
}
```

Input type:

```
java.util.Collection
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.util.HashSet</td><td>[1, 2, 3]</td><td>true</td></tr>
<tr><td>java.util.HashSet</td><td>[1, 2, 3, 4]</td><td>false</td></tr>
<tr><td>java.util.HashSet</td><td>[4, 1]</td><td>false</td></tr>
<tr><td>java.util.HashSet</td><td>[1, 2]</td><td>true</td></tr>
<tr><td>java.util.HashSet</td><td>[]</td><td>true</td></tr>
</table>

-----------------------------------------------




CollectionContains example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.CollectionContains](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/CollectionContains.html).

#### Collection contains

As Java:


```java
final CollectionContains function = new CollectionContains(1);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.CollectionContains",
  "value" : 1
}
```

Input type:

```
java.util.Collection
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.util.HashSet</td><td>[1, 2, 3]</td><td>true</td></tr>
<tr><td>java.util.HashSet</td><td>[1]</td><td>true</td></tr>
<tr><td>java.util.HashSet</td><td>[2]</td><td>false</td></tr>
<tr><td>java.util.HashSet</td><td>[]</td><td>false</td></tr>
</table>

-----------------------------------------------




Exists example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.Exists](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Exists.html).

#### Exists

As Java:


```java
final Exists function = new Exists();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.Exists"
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td></td><td>null</td><td>false</td></tr>
<tr><td>java.lang.String</td><td></td><td>true</td></tr>
<tr><td>java.lang.String</td><td>abc</td><td>true</td></tr>
</table>

-----------------------------------------------




HyperLogLogPlusIsLessThan example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.sketches.function.filter.HyperLogLogPlusIsLessThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/sketches/function/filter/HyperLogLogPlusIsLessThan.html).

#### Hyper log log plus is less than 2

As Java:


```java
final HyperLogLogPlusIsLessThan function = new HyperLogLogPlusIsLessThan(2);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.sketches.function.filter.HyperLogLogPlusIsLessThan",
  "orEqualTo" : false,
  "value" : 2
}
```

Input type:

```
com.clearspring.analytics.stream.cardinality.HyperLogLogPlus
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@40404e20</td><td>true</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@284c9eae</td><td>false</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@3e767fa3</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Hyper log log plus is less than or equal to 2

As Java:


```java
final HyperLogLogPlusIsLessThan function = new HyperLogLogPlusIsLessThan(2, true);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.sketches.function.filter.HyperLogLogPlusIsLessThan",
  "orEqualTo" : true,
  "value" : 2
}
```

Input type:

```
com.clearspring.analytics.stream.cardinality.HyperLogLogPlus
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@40404e20</td><td>true</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@284c9eae</td><td>true</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@3e767fa3</td><td>false</td></tr>
</table>

-----------------------------------------------




IsA example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.IsA](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/IsA.html).

#### Is a string

As Java:


```java
final IsA function = new IsA(String.class);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.IsA",
  "type" : "java.lang.String"
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Double</td><td>2.5</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>abc</td><td>true</td></tr>
</table>

-----------------------------------------------

#### Is a number

As Java:


```java
final IsA function = new IsA(Number.class);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.IsA",
  "type" : "java.lang.Number"
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Double</td><td>2.5</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>abc</td><td>false</td></tr>
</table>

-----------------------------------------------




IsEqual example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsEqual](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsEqual.html).

#### Is equal to 5

As Java:


```java
final IsEqual function = new IsEqual(5);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsEqual",
  "value" : 5
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Is equal to string 5

As Java:


```java
final IsEqual function = new IsEqual("5");
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsEqual",
  "value" : "5"
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Is equal long 5

As Java:


```java
final IsEqual function = new IsEqual(5L);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsEqual",
  "value" : {
    "java.lang.Long" : 5
  }
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
</table>

-----------------------------------------------




IsFalse example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsFalse](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsFalse.html).

#### Is false

As Java:


```java
final IsFalse function = new IsFalse();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsFalse"
}
```

Input type:

```
java.lang.Boolean
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Boolean</td><td>true</td><td>false</td></tr>
<tr><td>java.lang.Boolean</td><td>false</td><td>true</td></tr>
<tr><td></td><td>null</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>true</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
</table>

-----------------------------------------------




IsIn example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsIn](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsIn.html).

#### Is in set

As Java:


```java
final IsIn function = new IsIn(5, 5L, "5", '5');
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsIn",
  "values" : [ 5, {
    "java.lang.Long" : 5
  }, "5", {
    "java.lang.Character" : "5"
  } ]
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Character</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Character</td><td>1</td><td>false</td></tr>
</table>

-----------------------------------------------




IsLessThan example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsLessThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsLessThan.html).

#### Is less than 5

As Java:


```java
final IsLessThan function = new IsLessThan(5);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : false,
  "value" : 5
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Is less than or equal to 5

As Java:


```java
final IsLessThan function = new IsLessThan(5, true);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : true,
  "value" : 5
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Is less than a long 5

As Java:


```java
final IsLessThan function = new IsLessThan(5L);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : false,
  "value" : {
    "java.lang.Long" : 5
  }
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>1</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Is less than a string

As Java:


```java
final IsLessThan function = new IsLessThan("B");
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsLessThan",
  "orEqualTo" : false,
  "value" : "B"
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>A</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>B</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>C</td><td>false</td></tr>
</table>

-----------------------------------------------




IsMoreThan example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsMoreThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsMoreThan.html).

#### Is more than 5

As Java:


```java
final IsMoreThan function = new IsMoreThan(5);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : false,
  "value" : 5
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>true</td></tr>
</table>

-----------------------------------------------

#### Is more than or equal to 5

As Java:


```java
final IsMoreThan function = new IsMoreThan(5, true);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : true,
  "value" : 5
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>true</td></tr>
</table>

-----------------------------------------------

#### Is more than a long 5

As Java:


```java
final IsMoreThan function = new IsMoreThan(5L);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : false,
  "value" : {
    "java.lang.Long" : 5
  }
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>10</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>abc</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Is more than a string

As Java:


```java
final IsMoreThan function = new IsMoreThan("B");
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsMoreThan",
  "orEqualTo" : false,
  "value" : "B"
}
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>A</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>B</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>C</td><td>true</td></tr>
</table>

-----------------------------------------------




IsShorterThan example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsShorterThan](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsShorterThan.html).

#### Is shorter than 4

As Java:


```java
final IsShorterThan function = new IsShorterThan(4);
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsShorterThan",
  "maxLength" : 4,
  "orEqualTo" : false
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.String</td><td>123</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>1234</td><td>false</td></tr>
<tr><td>[Ljava.lang.Integer;</td><td>[Ljava.lang.Integer;@6d5017f9</td><td>true</td></tr>
<tr><td>[Ljava.lang.Integer;</td><td>[Ljava.lang.Integer;@29e086e3</td><td>false</td></tr>
<tr><td>java.util.ArrayList</td><td>[1, 2, 3]</td><td>true</td></tr>
<tr><td>java.util.ArrayList</td><td>[1, 2, 3, 4]</td><td>false</td></tr>
<tr><td>java.util.HashMap</td><td>{1=a, 2=b, 3=c}</td><td>true</td></tr>
<tr><td>java.util.HashMap</td><td>{4=d}</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>10000</td><td>java.lang.IllegalArgumentException: Could not determine the size of the provided value</td></tr>
<tr><td>java.lang.Long</td><td>10000</td><td>java.lang.IllegalArgumentException: Could not determine the size of the provided value</td></tr>
</table>

-----------------------------------------------




IsTrue example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsTrue](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsTrue.html).

#### Is true

As Java:


```java
final IsTrue function = new IsTrue();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsTrue"
}
```

Input type:

```
java.lang.Boolean
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Boolean</td><td>true</td><td>true</td></tr>
<tr><td>java.lang.Boolean</td><td>false</td><td>false</td></tr>
<tr><td></td><td>null</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>true</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
</table>

-----------------------------------------------




IsXLessThanY example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsXLessThanY](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsXLessThanY.html).

#### Is x less than y

As Java:


```java
final IsXLessThanY function = new IsXLessThanY();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsXLessThanY"
}
```

Input type:

```
java.lang.Comparable, java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 5]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[5, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[10, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Integer]</td><td>[1, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 5]</td><td>true</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[5, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[10, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Integer, java.lang.Long]</td><td>[1, 5]</td><td>false</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, cde]</td><td>true</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, abc]</td><td>false</td></tr>
<tr><td>[java.lang.String, java.lang.Integer]</td><td>[1, 5]</td><td>false</td></tr>
</table>

-----------------------------------------------




IsXMoreThanY example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.IsXMoreThanY](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/IsXMoreThanY.html).

#### Is x more than y

As Java:


```java
final IsXMoreThanY function = new IsXMoreThanY();
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.IsXMoreThanY"
}
```

Input type:

```
java.lang.Comparable, java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[5, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[10, 5]</td><td>true</td></tr>
<tr><td>[java.lang.Long, java.lang.Integer]</td><td>[10, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[5, 5]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[10, 5]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Long]</td><td>[10, 5]</td><td>false</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, cde]</td><td>false</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[bcd, abc]</td><td>true</td></tr>
<tr><td>[java.lang.String, java.lang.Integer]</td><td>[10, 5]</td><td>false</td></tr>
</table>

-----------------------------------------------




MapContains example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.MapContains](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/MapContains.html).

#### Map contains

As Java:


```java
final MapContains function = new MapContains("a");
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.MapContains",
  "key" : "a"
}
```

Input type:

```
java.util.Map
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.util.HashMap</td><td>{a=1, b=2, c=3}</td><td>true</td></tr>
<tr><td>java.util.HashMap</td><td>{b=2, c=3}</td><td>false</td></tr>
<tr><td>java.util.HashMap</td><td>{a=null, b=2, c=3}</td><td>true</td></tr>
</table>

-----------------------------------------------




MapFilter example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.MapFilter](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/MapFilter.html).

#### Freq map is more than 2

As Java:


```java
final MapFilter function = new MapFilter("key1", new IsMoreThan(2L));
```

As JSON:


```json
{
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
```

Input type:

```
java.util.Map
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=1}</td><td>false</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=2}</td><td>false</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3}</td><td>true</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3, key2=0}</td><td>true</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key2=3}</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Freq map is more than or equal to 2

As Java:


```java
final MapFilter function = new MapFilter("key1", new IsMoreThan(2L, true));
```

As JSON:


```json
{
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
```

Input type:

```
java.util.Map
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=1}</td><td>false</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=2}</td><td>true</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3}</td><td>true</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key1=3, key2=0}</td><td>true</td></tr>
<tr><td>uk.gov.gchq.gaffer.types.FreqMap</td><td>{key2=3}</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Map with date key has a value that exists

As Java:


```java
final MapFilter function = new MapFilter(new Date(0L), new Exists());
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.MapFilter",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.Exists"
  },
  "key" : {
    "java.util.Date" : 0
  }
}
```

Input type:

```
java.util.Map
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.util.HashMap</td><td>{Thu Jan 01 01:00:00 GMT 1970=1}</td><td>true</td></tr>
<tr><td>java.util.HashMap</td><td>{Mon Apr 03 07:42:51 BST 2017=2}</td><td>false</td></tr>
</table>

-----------------------------------------------




MultiRegex example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.MultiRegex](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/MultiRegex.html).

#### Multi regex with pattern

As Java:


```java
final MultiRegex function = new MultiRegex(new Pattern[]{Pattern.compile("[a-d]"), Pattern.compile("[0-4]")});
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.MultiRegex",
  "value" : [ {
    "java.util.regex.Pattern" : "[a-d]"
  }, {
    "java.util.regex.Pattern" : "[0-4]"
  } ]
}
```

Input type:

```
java.lang.String
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.String</td><td>a</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>z</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>az</td><td>false</td></tr>
<tr><td>java.lang.Character</td><td>a</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
<tr><td>java.lang.String</td><td>2</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
<tr><td>java.lang.Long</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
</table>

-----------------------------------------------




Not example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.Not](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Not.html).

#### Does not exist

As Java:


```java
final Not function = new Not(new Exists());
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.Not",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.Exists"
  }
}
```

Input type:

```
java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td></td><td>null</td><td>true</td></tr>
<tr><td>java.lang.String</td><td></td><td>false</td></tr>
<tr><td>java.lang.String</td><td>abc</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Are not equal

As Java:


```java
final Not function = new Not(new AreEqual());
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.Not",
  "function" : {
    "class" : "uk.gov.gchq.gaffer.function.filter.AreEqual"
  }
}
```

Input type:

```
java.lang.Object, java.lang.Object
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Double]</td><td>[1, 1.0]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 2]</td><td>true</td></tr>
<tr><td>[java.lang.Double, java.lang.Double]</td><td>[2.5, 2.5]</td><td>false</td></tr>
<tr><td>[java.lang.String, ]</td><td>[, null]</td><td>true</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[abc, abc]</td><td>false</td></tr>
</table>

-----------------------------------------------




Or example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.Or](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Or.html).

#### Is less than 2 or is more than 2

As Java:


```java
final Or function = new Or(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(2))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsMoreThan(2))
                .build()));
```

As JSON:


```json
{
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
```

Input type:

```
java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>2</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>3</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>3</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Property 1 is less than 2 or property 2 is more than 2

As Java:


```java
final Or function = new Or(Arrays.asList(
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(0) // select first property
                .execute(new IsLessThan(2))
                .build(),
        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                .select(1) // select second property
                .execute(new IsMoreThan(2))
                .build()));
```

As JSON:


```json
{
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
```

Input type:

```
java.lang.Comparable, java.lang.Comparable
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 3]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[1, 1]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 3]</td><td>true</td></tr>
<tr><td>[java.lang.Integer, java.lang.Integer]</td><td>[3, 1]</td><td>false</td></tr>
<tr><td>[java.lang.Long, java.lang.Long]</td><td>[1, 3]</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
</table>

-----------------------------------------------




Regex example
-----------------------------------------------
See javadoc - [uk.gov.gchq.gaffer.function.filter.Regex](http://gchq.github.io/Gaffer/uk/gov/gchq/gaffer/function/filter/Regex.html).

#### Regex with pattern

As Java:


```java
final Regex function = new Regex("[a-d0-4]");
```

As JSON:


```json
{
  "class" : "uk.gov.gchq.gaffer.function.filter.Regex",
  "value" : {
    "java.util.regex.Pattern" : "[a-d0-4]"
  }
}
```

Input type:

```
java.lang.String
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.String</td><td>a</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>z</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>az</td><td>false</td></tr>
<tr><td>java.lang.Character</td><td>a</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
<tr><td>java.lang.String</td><td>2</td><td>true</td></tr>
<tr><td>java.lang.Integer</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
<tr><td>java.lang.Long</td><td>2</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
</table>

-----------------------------------------------




