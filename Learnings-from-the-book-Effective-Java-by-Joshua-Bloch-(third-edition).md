# Learnings so far
## Java Features
#####  Annotations
1. Introduced in Java 9 (need to check)
2. But goes in tandem with JUnit 4+
3. Before Junit 4 only way to identify test classes was 'test' as the keyword, or the identification of it
4. Now from Junit 4 onwards you can annotate any class as @test
5. And then you can extend this functionality to functions as well, again by annotating it with @test
6. Similarly, you can build other such annotations, like say @myTestAnnotation etc.
7. Now next I need to check how this feature actually works or the mechanism behind it in Java.


***

```
Now lets look at some of the features in detail for annotations
-----------------------------
> 1. No need for naming conventions like TestSomeMethodThatTests.. or SomeMethodThatTestsTest
> 2. No need to worry if you apply it to the correct program element, for example in JUnit 3 you could not apply it at Class level
> 3. No need to worry if you need to apply it only when a particular 'parameter' is sent, so now with annotations you can also specify 'parameters'
------------------------------
```


***
```
1. For next time --> Actual feature usage and working mechanism
```