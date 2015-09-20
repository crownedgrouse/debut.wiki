# Debian package creation

## Command line
```
$> debut -B -h
Usage: debut [-B] [-d <dir>] [-v <verbose>] [-h]

  -B, --build      Build Debian package
  -d, --directory  Directory
  -v, --verbose    Verbosity
  -h, --help       This help
```

## Overview

This option is mostly a wrapper of debbie API and let you generate a Debian package from an usual Debian package directory structure on disk.

This allow a nicer integration to your Makefile, erlang.mk or rebar post treatments, than ugly `erl -pa ... ` commands.


