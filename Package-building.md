# Debian package building

## Command line
```
$> debut -B -h
Usage: ./debut [-B] [-d <dir>] [-u <user>] [-g <group>] [-v <verbose>]
               [-h]


  -B, --build      Build Debian package
  -d, --directory  Directory
  -u, --user       (uid:name) User to set on data
  -g, --group      (gid:name) Group to set on data
  -v, --verbose    Verbosity
  -h, --help       This help
```

## Overview

This option is mostly a wrapper of [debbie](https://github.com/crownedgrouse/debbie) API and let you generate a Debian package from an usual Debian package directory structure on disk.

This allow a nicer integration to your Makefile, erlang.mk or rebar post treatments, than ugly `erl -pa ... ` commands.

On contrary of `debbie` API, the final `debian.deb` package is renamed to the usual Debian package name format, from informations found in `control` file.

## Output
Path to final .deb package created is printed on stdout, on success.

## Options
UID/Name setting on data in package is using syntax `-u integer():string()` where left of ':' is UID, and right of ':' is user name.   
Using "xxx", ":xxx" or even "xxx:" will set only the user name. Uid in such case will be picked from (`-d`) root directory uid.   
Same for `-g` option.

## Limitation
Same than `debbie` ones : it's up to you or another process to generate a valid Debian structure on disk.

