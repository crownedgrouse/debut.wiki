# Package informations extraction

## Command line
```
$> debut -I -h
Usage: debut [-I] [-f <file>] [-v <verbose>] [-h] [<field>]

  -I, --info     Get info from Debian package
  -f, --file     Debian package file
  -v, --verbose  Verbosity
  -h, --help     This help
  <field>        Display particular field(s) only on output (otherwise any)

```

## Overview
This option allow to extract informations from a .deb package file.    
Either the complete `control` file when no extra `field` arguments given, or only particular field(s) of control file when given.    
Filename is brought from stdin when `-f -` is used.   

## Examples