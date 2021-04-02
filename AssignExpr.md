In a statement, if the left side of an assignment is a reference of a variable, CxSAST will parse this statement as an assignment expression.

For assignment expression, its CxQL DOM type is **AssignExpr**.

For example, here is the sample code:

`int a;`

`a = 3;` 

The second statement `a = 3;`  will be parsed as an assignment expression.

However `int b = 4;` will not be parsed as an assignment expression.

Here is the DOM structure:

![AssignExpr](https://github.com/HappyY19/CxDOM-Types/blob/main/DomTypes/AssignExpr.PNG)