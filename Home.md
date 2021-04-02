Welcome to the CxDOM-Types wiki!

# Purpose:

The purpose of this project is to explain the DOM Types used in the CxQL Language.

Although we have 115 DOM types listed in the CxQL API guide, only 80 DOM types used in CxSAST 9.2.

We will use sample code and pictures to show you what each DOM type means.

# How to draw the DOM Tree for a snippet of sample code:
1. Scan the sample code in CxAudit
1. Run CxQL query `result = All;` to get to know all the source code element parsed, and all their DOM types.
1. Use queries to find out the parent-child relation between each DOM node.
1. Draw the diagram using an online tool "draw.io". 


# Tools: 

* CxAudit
* https://app.diagrams.net/

# Queries:

* FindByFathers
* GetFathers
* GetAncOfType
* GetByAncs



# An example of the DOM Node in the DOM tree:

For each DOM node in the picture, we have the sign "|" in middle, on the left, it is the source code element, on the right, it is the DOM Type of the source code element.

![DOM Node](https://github.com/checkmarx-ts/CxDOM-Types/blob/main/JavaSampleCodeAndItsCxDOMStructure/DomNode.PNG)