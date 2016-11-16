Abstract Syntax Tree (AST):

* Transformation of AST should be done inside AST (in method for each node), otherwise it would be a lot of dynamic_cast's.
* Unique integers could mapped into unsigned integers to minimise used bits per integer variables (mapping could be done in Integer AST-node as Monostate design pattern).

Flex/Bison:

* Binary operator could have delayed lineno (line numbers), it is good to put them into identifiers.

SAT transformation:

* We could minimise number of used Boolean variable per integer (see remark in AST section).