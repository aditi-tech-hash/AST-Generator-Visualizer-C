ABSTRACT SYNTAX TREE (AST) GENERATOR & VISUALIZER
=================================================

Subject: Compiler Design
Language: C

WHAT THIS PROJECT DOES
----------------------
1. Takes an arithmetic expression from the user.
2. Parses the expression using recursive-descent parsing.
3. Gives * and / higher priority than + and -.
4. Creates an Abstract Syntax Tree (AST).
5. Prints the AST in the terminal.
6. Creates an ast.dot file.
7. Graphviz can convert ast.dot into a visual PNG tree.

EXAMPLE
-------
Input:
a+b*c

AST:
      +
     / \
    a   *
       / \
      b   c

HOW TO RUN
----------
1. Install GCC.
2. Open this folder in VS Code.
3. Open Terminal.
4. Compile:
   gcc main.c -o ast

5. Run:
   Windows:
   .\ast.exe

   Linux/macOS:
   ./ast

6. Enter:
   a+b*c

A file named ast.dot will be created.

GRAPHVIZ VISUALIZATION
----------------------
If Graphviz is installed, run:

dot -Tpng ast.dot -o ast.png

Then open ast.png.

PROJECT MODULES
---------------
1. Input Module
   Takes the expression from the user.

2. Parser Module
   Uses recursive-descent parsing.

3. AST Node Module
   Creates nodes containing operators or operands.

4. AST Generator
   Connects nodes according to operator precedence.

5. Terminal Visualizer
   Prints the tree sideways in the terminal.

6. Graphviz Visualizer
   Generates ast.dot, which can be converted to ast.png.

SUPPORTED OPERATORS
-------------------
+
-
*
/

Operands can be letters, digits, or alphanumeric names.

Example:
a+b*c
x*(y+z)
a-b/c
num1+num2*5

PROJECT EXPLANATION FOR VIVA
----------------------------
An Abstract Syntax Tree is a tree representation of the important
structure of a source expression.

For example:

a+b*c

The multiplication must happen before addition, so the AST is:

       +
      / \
     a   *
        / \
       b   c

The operator '+' becomes the root because it is the last operation
performed. The '*' becomes its right child.

This project demonstrates an important compiler concept: parsing and
intermediate representation.

FUTURE IMPROVEMENTS
-------------------
- Add unary operators such as -a.
- Add relational operators such as <, > and ==.
- Add assignment statements.
- Add if/else statements.
- Add a GUI using GTK or another C GUI library.
- Add syntax error messages.
- Add AST export to SVG/PDF.
