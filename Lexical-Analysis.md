- aka _scanning_: read characters and group them into meaningful sequences called ___lexemes___.
- For each _lexeme_, the lexical analyzer outputs a token of the form
> <token-name, attribute-value>
- _Token-name_ is an _abstract symbol_ used during syntax analysis.
- _attribute-value_ points to an entry in the _symbol table_

## An example
position = initial +   rate   *   60  
<id,1>   = <id,2> <+> <id,3> <*> <60>

entry | identifier | info
--- | --- | --- 
 1 | position | ... 
 2 | initial  | ... 
 3 | rate     | ... 

Next chapter, syntax analyzer will use the above tokenized representation to build a tree.