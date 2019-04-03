## Kotlin is better !!!
Is it really true that kotlin in better than Java !!!. 
No its not 100% true. but its not false also.

Lets go..... Dig down...

 ### 1.1: Packaging 

***

Similar to java. goes to top of the class. The first statement should be package declaration.

```kotlin
package com.jolpai.kotlin

import java.util.*;
import kotlin.ULong;
```

### 1.2 Class declaration 
***
A class with body
```kotlin
class HelloKotlin{
//...
}
```
A class without body
```kotlin
class HelloKotlin
```
### Constructor
A constructor is a concise way to initialize class properties.

It is a special member function that is called when an object is instantiated (created). However, how they work in Kotlin is slightly different.
* Primary constructor - concise way to initialize a class
* Secondary constructor - allows you to put additional initialization logic
A class with primary constructor

```kotlin
class HelloKotlin constructor (String printMessage){
//...
}
```
but we can omit constructor key word if constructor does not have any modifiers. 
```kotlin 
class HelloKotlin (val printMessage: String, var numberOfProgram: Int){
//...
}
```
### Initializer Block

 