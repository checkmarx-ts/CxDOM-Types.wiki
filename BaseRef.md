### What does it mean
Base reference. 

In Java, it's **super** class reference.

### Sample Code

Code snippet in Java:

File [Animal.java](https://github.com/checkmarx-ts/CxDOM-Types/blob/main/Java/BaseRef/Animal.java)

```java
package Java.BaseRef;

public class Animal {

    public void foo() {

    }

}
```

File [Lion.java](https://github.com/checkmarx-ts/CxDOM-Types/blob/main/Java/BaseRef/Lion.java)

```java
package Java.BaseRef;

public class Lion extends Animal {
    public void foo() {

        super.foo();

    }
}
```

So the DOM Type of **super** is BaseRef.
