I created a scripting language for AoC called expressions.  They are called expressions because they are pure functions, they read data from the game and return a value.  This limitation is to prevent unordered changes to data and to manage the complex multi-node server architecture.

Here's an example expression in it's editor, inside a data record:
![](https://raw.githubusercontent.com/bluebuiy/portfolio/refs/heads/main/aoc/dde_edit_term.png)

This is a Formula record, which is a representation of a reusable equation.  
This example demonstrates a subset of the expression language's features:
* Record name references with `$Type:Name$`.  Name references are converted and stored as their numeric equivalent, so name changes do not break existing references.
* Constant variables
* Function evaluation
* Binary operators

Additionally, it demonstrates the syntax highlighting capability of the editor.

I also created debugging facilities for expressions.
![](https://raw.githubusercontent.com/bluebuiy/portfolio/refs/heads/main/aoc/expr_debug.png)
The numerical representation of a record reference is apparent.  
During expression evaluation, the result of each step is recorded and associated with a token from the expression text.  The UI pulls each token's value from the record and displays it.

For extra performance, expressions are transpiled to c++ in shipping builds and dynamically linked at startup.  This approximately doubled overall execution speed.  It skips the main switch statement required for evaluating the AST, removes cache misses associated with AST node traversal, and removes overhead of TFunction (UE's version of std::function).
