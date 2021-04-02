## Sample Code
Java file: [ArrayDemo.java](https://github.com/checkmarx-ts/CxDOM-Types/blob/main/Java/ArrayDemo.java)

```
class ArrayDemo {

    public static void main(String[] args) {

        // declares an array of integers
        int[] anArray;

        // allocates memory for 10 integers
        anArray = new int[10];

        // initialize first element
        anArray[0] = 100;

        System.out.println("Element at index 0: " + anArray[0]);
    }
}
```

## DOM Types line by line

### line 1

`class ArrayDemo {`

* ArrayDemo | **ClassDecl**

### line 2

`public static void main(String[] args) {`

* Type References | **TypeRefCollection**
* Members | **MemberDeclCollection**
* main | **MethodDecl**
* void | **TypeRef**
* Parameter Declarations | **ParamDeclCollection**
* args | **ParamDecl**
* String | **TypeRef**
* [] | **RankSpecifier**
* Statements | **StatementCollection**

### line 3

### line 4

### line 5


## DOM Structure

![ArrayDemo.png](https://github.com/checkmarx-ts/CxDOM-Types/blob/main/Java/ArrayDemo.png)

