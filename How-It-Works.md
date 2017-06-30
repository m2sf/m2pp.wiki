## Overview ##

The M2PP preprocessor works by reading a template file which it expands into an output file.

It implements the following features:

* template comments
* placeholder expansion
* conditional expansion pragmas
* predefined placeholders with the uppercase, capitalised and lowercase names of the output version

These features will now be described in further detail below.

### Template Comments ###

Template comments are non-nestable block comments, denoted by a left-most opening delimiter `/*` and a right-most closing delimiter `*/`. Any characters may appear in between the delimiters. Template comments are ***not*** copied into the output file.

```
templateComment :=
  '/*' printableCharacter* '*/'
  ;
```

### Placeholder Expansion ###

Placeholders are denoted by leading and trailing `##` delimiters. An identifier must appear in between the delimiters. A placeholder whose identifier has been defined is replaced in the output with its definition.

```
placeholder :=
  '##' StdIdent '##'
  ;
```

Definitions for placeholders may be passed as command line arguments to M2PP.

```
m2pp infile=Stack.gen.def outfile=RealStack.def stackSize=100 entryType=REAL
```

Placeholders `infile` and `outfile` are always defined by M2PP with the names of the template file and the output file respectively. Any other placeholder definitions are optional.

### Conditional Expansion ###

A section of arbitrary source text within the template file may be copied into the output conditionally by enclosing the section within conditional expansion tags. A conditional section is delimited a left-most opening tag that includes a condition identifier and either another left-most opening tag with an alternative condition identifier or a right-most closing section tag. An opening conditional section tag is denoted by `(*?`, followed by its version identifier, followed by `*)`. A closing conditional section tag is denoted by `(*?;*)`. No spaces are permitted within these tags. If the version identifier matches the definition of special placeholder `ver`, the section is copied into the output, otherwise not.

```
conditionalSectionSequence :=
  sectionHeadAndBody+ closingTag
  ;

sectionHeadAndBody :=
  openingTag printableCharacter*
  ;

openingTag :=
  '(*?' versionIdent '*)'
  ;

closingTag :=
  '(*?;*)'
  ;
```

### Definition of the Output Version ###

Placeholders `VER`, `Ver` and `ver` have special meanings. If any one of them is defined, the all-uppercase representation of the definition string is assigned to placeholder `VER`, its capitalised representation is assigned to placeholder `Ver` and its all-lowercase representation is assigned to placeholder `ver`.

## Sample Expansion ##

The following example illustrates a template expansion.

Given a template file `String.gen.def` ...

```modula-2
(*!m2##ver##*)(* Copyright (C) 2017 Modula-2 Software Foundation *)

DEFINITION MODULE String; (* ##VER## version *)

(* Interned String Library *)

...

(*?iso*)FROM SYSTEM IMPORT CAST;(*?;*)


TYPE String; (* OPAQUE *)

TYPE StringT = String; (* for unqualified use *)


CONST Nil = (*?pim*)NIL(*?iso*)CAST(StringT, NIL)(*?;*);

...
```

invoking M2PP with the following arguments ...

```
m2pp infile=String.gen.def outfile=String.iso.def ver=iso
```

will generate the following output file `String.iso.def` ...

```modula-2
(*!m2iso*)(* Copyright (C) 2017 Modula-2 Software Foundation *)

DEFINITION MODULE String; (* ISO version *)

(* Interned String Library *)

...

FROM SYSTEM IMPORT CAST;


TYPE String; (* OPAQUE *)

TYPE StringT = String; (* for unqualified use *)


CONST Nil = CAST(StringT, NIL);

...
```