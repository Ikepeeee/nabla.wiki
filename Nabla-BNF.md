```
<Prog> ::= <TypeDefinition> | <FunctionDefinition>
<TypeDefinition> ::= "type" <Name> "=" <Type>
<Type> ::= <Name> | "{" <Name> "::" <Name> "|" <Expr> "}"
<Expr> ::= <Value> | <Expr>+ |  <BinOp> 
<Value> ::= 1 | 2 | 3 | 4 | 
<BinOp> ::= "+" | "-" | "*" | "/" | "&&" | "||" | ">" | "<" | ">=" | "<=" | "==" | "<>"
<UnionOp> ::= 
```

<n>: Nonterminal symbol
"t": Terminal symbol