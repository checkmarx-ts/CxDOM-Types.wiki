### What does it mean
Cast expression

### Sample Code
See file [CastExpr.java]()
```java
public class CastExpr {
    public void main() {
        Object d = 5;
        int i = (int) d;
        System.out.println(i);
    }
}
```

### DOM Structure
```java
int i = (int) d;
```

![CastExpr.PNG](https://github.com/checkmarx-ts/CxDOM-Types/blob/main/Java/CastExpr.PNG)