### Meaning
Base reference. 

In Java, it's **super** class reference.

### Sample Code

Code snippet in Java:

File Animal.java

```java
package Java.BaseRef;

public class Animal {

    public void foo() {

    }

}
```

File Lion.java

```java
package Java.BaseRef;

public class Lion extends Animal {
    public void foo() {

        super.foo();

    }
}
```

