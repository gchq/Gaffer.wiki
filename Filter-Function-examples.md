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

_This page has been generated from code. To make any changes please update the function examples in the [example](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/tree/master/example/src/main/java/gaffer/example) module, run it and replace the content of this page with the output._


1. [AgeOff](#ageoff-example)
2. [And](#and-example)
3. [AreEqual](#areequal-example)
4. [Exists](#exists-example)
5. [FreqMapIsMoreThan](#freqmapismorethan-example)
6. [HyperLogLogPlusIsLessThan](#hyperloglogplusislessthan-example)
7. [IsA](#isa-example)
8. [IsEqual](#isequal-example)
9. [IsFalse](#isfalse-example)
10. [IsIn](#isin-example)
11. [IsLessThan](#islessthan-example)
12. [IsMoreThan](#ismorethan-example)
13. [IsShorterThan](#isshorterthan-example)
14. [IsTrue](#istrue-example)
15. [IsXLessThanY](#isxlessthany-example)
16. [IsXMoreThanY](#isxmorethany-example)
17. [MapContains](#mapcontains-example)
18. [MultiRegex](#multiregex-example)
19. [Not](#not-example)
20. [Or](#or-example)
21. [Regex](#regex-example)


AgeOff example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.AgeOff](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/AgeOff.html).

#### Age off in milliseconds

As Java:

```java
new AgeOff(100000L)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.AgeOff",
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
<tr><td>java.lang.Long</td><td>1475157764837</td><td>true</td></tr>
<tr><td>java.lang.Long</td><td>1475157664837</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1475157864837</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>1475157764837</td><td>java.lang.IllegalArgumentException: Input does not match parametrised type</td></tr>
</table>

-----------------------------------------------




And example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.And](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/And.html).

#### Is less than 3 and is more than 0

As Java:

```java
new And(Arrays.asList(
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(0) // select first property
                                .execute(new IsLessThan(3))
                                .build(),
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(0) // select first property
                                .execute(new IsMoreThan(0))
                                .build()))
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.And",
  "functions" : [ {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsLessThan",
      "value" : 3
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsMoreThan",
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
new And(Arrays.asList(
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(0) // select first property
                                .execute(new IsLessThan(2))
                                .build(),
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(1) // select second property
                                .execute(new IsMoreThan(2))
                                .build()))
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.And",
  "functions" : [ {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsLessThan",
      "value" : 2
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsMoreThan",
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
See javadoc - [gaffer.function.simple.filter.AreEqual](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/AreEqual.html).

#### Are equal

As Java:

```java
new AreEqual()
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.AreEqual"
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




Exists example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.Exists](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/Exists.html).

#### Exists

As Java:

```java
new Exists()
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.Exists"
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




FreqMapIsMoreThan example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.FreqMapIsMoreThan](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/FreqMapIsMoreThan.html).

#### Freq map is more than 2

As Java:

```java
new FreqMapIsMoreThan("key1", 2)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.FreqMapIsMoreThan",
  "key" : "key1",
  "frequency" : 2
}
```

Input type:

```
gaffer.types.simple.FreqMap
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=1}</td><td>false</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=2}</td><td>false</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=3}</td><td>true</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=3, key2=0}</td><td>true</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key2=3}</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Freq map is more than or equal to 2

As Java:

```java
new FreqMapIsMoreThan("key1", 2)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.FreqMapIsMoreThan",
  "key" : "key1",
  "frequency" : 2,
  "orEqualTo" : true
}
```

Input type:

```
gaffer.types.simple.FreqMap
```

Example inputs:
<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=1}</td><td>false</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=2}</td><td>true</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=3}</td><td>true</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key1=3, key2=0}</td><td>true</td></tr>
<tr><td>gaffer.types.simple.FreqMap</td><td>{key2=3}</td><td>false</td></tr>
</table>

-----------------------------------------------




HyperLogLogPlusIsLessThan example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.HyperLogLogPlusIsLessThan](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/HyperLogLogPlusIsLessThan.html).

#### Hyper log log plus is less than 2

As Java:

```java
new HyperLogLogPlusIsLessThan(2)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.HyperLogLogPlusIsLessThan",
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
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@a849c95e</td><td>true</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@ac49c95e</td><td>false</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@3e39c95e</td><td>false</td></tr>
</table>

-----------------------------------------------

#### Hyper log log plus is less than or equal to 2

As Java:

```java
new HyperLogLogPlusIsLessThan(2, true)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.HyperLogLogPlusIsLessThan",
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
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@a849c95e</td><td>true</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@ac49c95e</td><td>true</td></tr>
<tr><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus</td><td>com.clearspring.analytics.stream.cardinality.HyperLogLogPlus@3e39c95e</td><td>false</td></tr>
</table>

-----------------------------------------------




IsA example
-----------------------------------------------
See javadoc - [gaffer.function.IsA](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/IsA.html).

#### Is a string

As Java:

```java
new IsA(String.class)
```

As JSON:

```json
{
  "class" : "gaffer.function.IsA",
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
new IsA(Number.class)
```

As JSON:

```json
{
  "class" : "gaffer.function.IsA",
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
See javadoc - [gaffer.function.simple.filter.IsEqual](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsEqual.html).

#### Is equal to 5

As Java:

```java
new IsEqual(5)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsEqual",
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
new IsEqual("5")
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsEqual",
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
new IsEqual(5L)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsEqual",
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
See javadoc - [gaffer.function.simple.filter.IsFalse](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsFalse.html).

#### Is false

As Java:

```java
new IsFalse()
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsFalse"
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
See javadoc - [gaffer.function.simple.filter.IsIn](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsIn.html).

#### Is in set

As Java:

```java
new IsIn(5, 5L, "5", '5')
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsIn",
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
See javadoc - [gaffer.function.simple.filter.IsLessThan](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsLessThan.html).

#### Is less than 5

As Java:

```java
new IsLessThan(5)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsLessThan",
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
new IsLessThan(5, true)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsLessThan",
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
new IsLessThan(5L)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsLessThan",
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
new IsLessThan(B)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsLessThan",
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
See javadoc - [gaffer.function.simple.filter.IsMoreThan](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsMoreThan.html).

#### Is more than 5

As Java:

```java
new IsMoreThan(5)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsMoreThan",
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
new IsMoreThan(5, true)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsMoreThan",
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
new IsMoreThan(5L)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsMoreThan",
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
new IsMoreThan(B)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsMoreThan",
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
See javadoc - [gaffer.function.simple.filter.IsShorterThan](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsShorterThan.html).

#### Is shorter than 4

As Java:

```java
new IsShorterThan(4)
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsShorterThan",
  "maxLength" : 4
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
<tr><td>[Ljava.lang.Integer;</td><td>[Ljava.lang.Integer;@2f177a4b</td><td>true</td></tr>
<tr><td>[Ljava.lang.Integer;</td><td>[Ljava.lang.Integer;@4278a03f</td><td>false</td></tr>
<tr><td>java.util.ArrayList</td><td>[1, 2, 3]</td><td>true</td></tr>
<tr><td>java.util.ArrayList</td><td>[1, 2, 3, 4]</td><td>false</td></tr>
<tr><td>java.util.HashMap</td><td>{1=a, 2=b, 3=c}</td><td>true</td></tr>
<tr><td>java.util.HashMap</td><td>{1=a, 2=b, 3=c, 4=d}</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10000</td><td>java.lang.IllegalArgumentException: Could not determine the size of the provided value</td></tr>
<tr><td>java.lang.Long</td><td>10000</td><td>java.lang.IllegalArgumentException: Could not determine the size of the provided value</td></tr>
</table>

-----------------------------------------------




IsTrue example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.IsTrue](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsTrue.html).

#### Is true

As Java:

```java
new IsTrue()
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsTrue"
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
See javadoc - [gaffer.function.simple.filter.IsXLessThanY](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsXLessThanY.html).

#### Is x less than y

As Java:

```java
new IsXLessThanY()
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsXLessThanY"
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
See javadoc - [gaffer.function.simple.filter.IsXMoreThanY](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsXMoreThanY.html).

#### Is x more than y

As Java:

```java
new IsXMoreThanY()
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.IsXMoreThanY"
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
See javadoc - [gaffer.function.simple.filter.MapContains](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/MapContains.html).

#### Map contains

As Java:

```java
new MapContains("a")
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.MapContains",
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




MultiRegex example
-----------------------------------------------
See javadoc - [gaffer.function.simple.filter.MultiRegex](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/MultiRegex.html).

#### Multi regex with pattern

As Java:

```java
new MultiRegex(new Pattern[]{Pattern.compile("[a-d]"), Pattern.compile("[0-4]")}
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.MultiRegex",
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
See javadoc - [gaffer.function.simple.filter.Not](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/Not.html).

#### Does not exist

As Java:

```java
new Not(new Exists())
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.Not",
  "function" : {
    "class" : "gaffer.function.simple.filter.Exists"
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
new Not(new AreEqual())
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.Not",
  "function" : {
    "class" : "gaffer.function.simple.filter.AreEqual"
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
See javadoc - [gaffer.function.simple.filter.Or](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/Or.html).

#### Is less than 2 or is more than 2

As Java:

```java
new Or(Arrays.asList(
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(0) // select first property
                                .execute(new IsLessThan(2))
                                .build(),
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(0) // select first property
                                .execute(new IsMoreThan(2))
                                .build()))
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.Or",
  "functions" : [ {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsLessThan",
      "value" : 2
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsMoreThan",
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
new Or(Arrays.asList(
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(0) // select first property
                                .execute(new IsLessThan(2))
                                .build(),
                        new ConsumerFunctionContext.Builder<Integer, FilterFunction>()
                                .select(1) // select second property
                                .execute(new IsMoreThan(2))
                                .build()))
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.Or",
  "functions" : [ {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsLessThan",
      "value" : 2
    },
    "selection" : [ 0 ]
  }, {
    "function" : {
      "class" : "gaffer.function.simple.filter.IsMoreThan",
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
See javadoc - [gaffer.function.simple.filter.Regex](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/Regex.html).

#### Regex with pattern

As Java:

```java
new Regex("[a-d0-4]")
```

As JSON:

```json
{
  "class" : "gaffer.function.simple.filter.Regex",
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


