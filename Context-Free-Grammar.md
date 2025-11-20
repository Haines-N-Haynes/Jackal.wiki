This CFG generates the language of the GCL.
```
<guarded command> ::= <guard> → <guarded list>
<guard> ::= <boolean expression>
<guarded list> ::= <statement> {; <statement>}
<guarded command set> ::= <guarded command> {▯ <guarded command>}
<alternative construct> ::= if <guarded command set> fi
<repetitive construct> ::= do <guarded command set>od
<statement> ::= <alternative construct> | <repetitive construct> | “other statements”




------



<program>		::= <do_program> | <if_program> | <sc_program> | <assignment>

<do_program>	::= "do " <guard> " -> \n" <program> "\nod"

<if_program>	::= "if " <guard> " -> " <program> "\n" <else_clause> " fi"
<else_clause>	::= "[] " <guard> " -> " <program> <else_clause> | E
<guard>			::= <expression>

<expression>	::= <literal> | <binary_equation> | <unary_equation> | <identifier>
<literal>		::= <int_const> | <boolean_const>

<boolean_const>	::= "true" | "false"
<binary_equation>	::= "(" <binary_equation> <binary_operator> <binary_equation> ")"
<binary_operator>	::= <boolean_binop> | <int_binop>
<boolean_binop>		::= " and " | " or " | " equivls "
<unary_equation>	::= "not (" <expression> ")"

<int_expr>		::= <int_const> | <int_bineq> | <identifier>
<int_const>		::= [0-9] [1-9]*
<int_bineq>		::= "(" <int_expr> <int_binop> <int_expr> ")"
<int_binop>		::= " + " | " - " | " * " | " div " | " up " | " down " | " mod " | " > " | " >= " | " < " | " <= " | " = "

<identifier>	::= ([a-z] | [A-Z])+

<sc_program>	::= <program> "\n; " <program>

<assignment>	::= <identifier> <inner_ass> <expression>
<inner_ass>		::= " , " <identifier> <inner_ass> <expression> " , " | " := "
```