### Syntax

```
<spec>    ::= <headers> %% <rules>

<headers> ::= <header>*

<header>  ::= <package> | <imports> | <class> | <tokens> | <start> | <sem>

<package> ::= %package <pkg>

<imports> ::= %import <pkg>*

<class>   ::= %class <ident> extends <ident> [implements <ident>,]

<tokens>  ::= %tokens <token>*

<token>   ::= '<char>' | <ident>

<start>   ::= %start <ident>

<sem>     ::= %sem <ident>

<rules>   ::= <rule>*

<rule>    ::= <ident> : <right>*| ;?

<right>   ::= <terms>* [{ <code> }]
```

