### Command Format ###
    m2pp information
or

    m2pp sourcefile [options]

### Information Options ###
    --help, -h
    --version, -V
    --license

#### Defaults ####
all diagnostics are off

### Processing Options ###

The following processing options are available.

    --outfile
    --dict
    --tabwidth
    --newline

#### Outfile Option ####

The `--outfile` option may be used to specify a custom target file name.

```
outfileOption :=
  '--outfile' filename
  ;
```

#### Dictionary Option ####

The `--dict` option may be used to pass key/value pairs to m2pp for placeholder expansion.

```
dictionaryOption :=
  '--dict' keyValuePair+
  ;

keyValuePair :=
  key '=' value
  ;

alias key, value = StdIdent;

StdIdent :=
  Letter ( Letter | Digit )*
  ;
```

#### Tabulator Option ####

The `--tabwidth` option may be used to set the tabulator width for ASCII TAB expansion.
A value of `0` leaves TABs in the output. For values greater than `0` m2pp will replace TABs with spaces. The default value is `0`.

```
tabWidthOption :=
  '--tabwidth' Digit
  ;
```

#### Newline Option ####

The `--newline` option may be used to set the newline mode. The default mode is `LF`.

```
newlineModeOption :=
  '--newline' ( 'cr' | 'lf' | 'crlf' )
  ;
```