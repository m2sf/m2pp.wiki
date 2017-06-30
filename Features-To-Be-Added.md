## Macros ##

### Definition ###

A macro shall be defined by a left-most opening tag which includes a comma delimited argument list enclosed by parentheses. The first argument shall be an identifier denoting the macro's name. It shall be mandatory. Further arguments shall be optional identifiers denoting the macro's parameters. The opening tag shall be followed by the body of the macro. The body shall contain its definition. The body shall be followed by a right-most closing tag.

```
macroDefinition :=
  openingTag body closingTag
  ;

openingTag :=
  '(*?MACRO(' macroIdent ( ',' macroParam )* ')*)'
  ;

alias macroIdent, macroParam = StdIdent ;

body :=
  printableCharacter*
  ;

closingTag :=
  '(*?ORCAM*)'
  ;
```

### Invocation ###

An invocation of a macro shall be denoted by the macro's identifier, followed by a comma separated argument list in parentheses, if and only if the macro's definition specifies any parameters.

```
macroInvocation :=
  macroIdent ( '(' argList ')' )?
  ;

argList :=
  arg ( ',' arg )*
  ;

alias arg = <Modula-2 expression> ;
```

### Example ###

#### Definition ####

```modula-2
(*?MACRO(TwosComplement, T, v)*)
MAX(T) - v + 1
(*?ORCAM*)
```

#### Invocation ####

```modula-2
subtrahend := TwosComplement(CARDINAL, value);
```

#### Expanded Result ####

```modula-2
subtrahend := MAX(CARDINAL) - value + 1
```