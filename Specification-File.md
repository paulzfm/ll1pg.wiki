### Syntax

The syntax of specification file is similar to `yacc`. You should first declare several `<headers>` and then define `<rules>` which present the context-free grammar (CFG) of your language. The ENBF is shown as follows:

```
<spec>    ::= <headers> %% <rules>

<headers> ::= <header>*

<header>  ::= <package> | <imports> | <class> | <tokens> | <start> | <sem>

<package> ::= %package <pkg>

<imports> ::= %import <pkg>*

<class>   ::= %class <ident> extends <ident> [implements <ident>*,]

<tokens>  ::= %tokens <token>*

<token>   ::= '<char>' | <ident>

<start>   ::= %start <ident>

<sem>     ::= %sem <ident>

<rules>   ::= <rule>*

<rule>    ::= <ident> : <right>*| [;]

<right>   ::= <term>* [{ <code> }]

<term>    ::= '<char>' | <ident>

<pkg>     ::= [a-zA-Z0-9_.*]+ 

<ident>   ::= [_A-Za-z][_A-Za-z0-9]*

<char>    ::= .
```

Note that for terminals `<pkg>` presenting a valid Java package name, `<ident>` presenting a valid identifier, and `<char>` presenting a signal character, are defined with regular expressions. For non-terminals, special notations are
- `s1 | s2` means either `s1` or `s2`,
- `s*` means repeat `s` any times,
- `[s]` means `s` is optional, 
- `s*,` means repeat `s` any times with separator `,`, 
- and similarly `s*|` means repeat `s` any times with separator `|`.
Any other symbols are literals that should be seen in the specification file.

### Headers

You have to declare these six headers:

```
<header>  ::= <package> | <imports> | <class> | <tokens> | <start> | <sem>
```

- `<package>` declares which package the parser will be located in.
- `<imports>` declares all dependent packages that should be imported into the parser.
- `<class>` declares the name with inherited classes or interfaces of the parser class.
- `<tokens>` declares all terminals of the CFG.
- `<start>` declares the starting symbols of the CFG.
- `<sem>` declares the name of the semantic value class, will be discussed later ???.

Consider the following header declaration from demo `arith`:

```
%package arith
%import
arith.Expr
arith.Expr.*
arith.error.CompileError
java.util.*

%class Parser extends BaseParser
%sem SemValue
%start E

%tokens NUM '+' '*' '(' ')'
```

Our tool generates the parser class:

```java
package arith; // corresponding to `<package>`

// corresponding to `<imports>`
import arith.Expr;
import arith.Expr.*;
import arith.error.CompileError;
import java.util.*;

public class Parser extends BaseParser { // corresponding to `<class>`
    ...
    // corresponding to `<tokens>`
    public static final int NUM = 257;
    ...
}
```

The correlations between the specification declarations and the generated Java code are shown in comments. For `<tokens>`, since we present all signal-character tokens with its ASCII code (0~256 are reserved for these tokens), we only need to decode the identifier tokens into integers (start from 257). On this circumstance, `NUM` is the only identifier token. In this manner, we can map each token into an integer.

### Rules

