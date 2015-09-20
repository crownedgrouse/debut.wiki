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
Either the complete `control` file when no extra `field` argument(s) given, or only particular field(s) of control file when given.    
Filename is brought from stdin when `-f -` is used.   

## Examples
### Show control file of a package
```
debut -I -f /var/cache/apt/archives/sudo_1.8.9p5-1ubuntu1.2_i386.deb
```
### Show package name, blank, version of all .deb file in a directory
```
find /var/cache/apt/archives/ | xargs -n1 -I{} debut -I -f {} Package Version | xargs -n2 echo
```
### Search all .deb package with "erlang" string in description
```
find /var/cache/apt/archives/ | xargs -n1 -I{} ./debut -I -f {} Package Description | xargs -L2 echo | grep -i erlang | cut -d ' ' -f 1
```
