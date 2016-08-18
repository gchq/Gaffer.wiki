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

_This page has been generated from code. To make any changes please updated the function examples in the [example](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/tree/master/example/src/main/java/gaffer/example) module, run it and replace the content of this page with the output._


1. [AreEqual](#areequal-example)
2. [Exists](#exists-example)
3. [IsA](#isa-example)
4. [IsEqual](#isequal-example)
5. [IsIn](#isin-example)
6. [IsLessThan](#islessthan-example)
7. [IsMoreThan](#ismorethan-example)


AreEqual example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/AreEqual.html).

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

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>[java.lang.Integer, java.lang.Double]</td><td>[1, 1.0]</td><td>false</td></tr>
<tr><td>[java.lang.Double, java.lang.Double]</td><td>[2.5, 2.5]</td><td>true</td></tr>
<tr><td>[java.lang.String, ]</td><td>[, null]</td><td>false</td></tr>
<tr><td>[java.lang.String, java.lang.String]</td><td>[a string, a string]</td><td>true</td></tr>
</table>

-----------------------------------------------




Exists example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/Exists.html).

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

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td></td><td>null</td><td>false</td></tr>
<tr><td>java.lang.String</td><td></td><td>true</td></tr>
<tr><td>java.lang.String</td><td>a string</td><td>true</td></tr>
</table>

-----------------------------------------------




IsA example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/IsA.html).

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

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Double</td><td>2.5</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>a string</td><td>true</td></tr>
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

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>true</td></tr>
<tr><td>java.lang.Double</td><td>2.5</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>a string</td><td>false</td></tr>
</table>

-----------------------------------------------




IsEqual example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsEqual.html).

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
  "value" : 5
}
```

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Character</td><td>5</td><td>false</td></tr>
</table>

-----------------------------------------------




IsIn example
-----------------------------------------------
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsIn.html).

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
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsLessThan.html).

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
See [javadoc](http://governmentcommunicationsheadquarters.github.io/Gaffer/gaffer/function/simple/filter/IsMoreThan.html).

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

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>5</td><td>false</td></tr>
<tr><td>java.lang.Integer</td><td>10</td><td>false</td></tr>
<tr><td>java.lang.Long</td><td>10</td><td>true</td></tr>
<tr><td>java.lang.String</td><td>a string</td><td>false</td></tr>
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

<table>
<tr><th>Type</th><th>Input</th><th>Result</th></tr>
<tr><td>java.lang.Integer</td><td>1</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>A</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>B</td><td>false</td></tr>
<tr><td>java.lang.String</td><td>C</td><td>true</td></tr>
</table>

-----------------------------------------------