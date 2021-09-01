# Strings

## Formatter

```java
final String finalResult = StringFormatter.join(Arrays.asList("a", "b", "c"));
```
Result: "abc"

```java
final String finalResult = StringFormatter.join(Arrays.asList("a", "b", "c"), ", ");
```  
Result: "a, b, c,"

```java
final String finalResult = StringFormatter.join(Arrays.asList("a", "b", "c"), "a", " + ");  
```
Result: "aa + ab + ac +"

```java
final String finalResult = StringFormatter.join(Arrays.asList("a", "b", "c"), 1, ", ");  
```
Result: "ab, ac, "

```java
final String finalResult = StringFormatter.remove("123test", RegexPattern.LETTERS); 
``` 
Result: "123"

```java
final String finalResult = StringFormatter.remove("123 test", 1);  
```
Result: "123"

##