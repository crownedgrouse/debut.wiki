![Debut' logo](https://raw.githubusercontent.com/crownedgrouse/debut/master/doc/debut_logo.png) Welcome to the debut wiki!

# What is `debut` ?
`debut` is a portable Erlang escript merging several utilities for Debian .deb packages.    
Its main original goal is to allow Debian package management with `debris` server(s).

# What `debut` provides ?
* Debian package building from usual Debian structure on disk
* Debian package info extraction
* [WIP] Debian package management with `debris` repositories

# General help
Giving only `-h` arguments give the list of all main options.    
Each main option have its own help.    
For example, help for repository management is ` -M -h `

```
$> debut -h
Usage: debut [-V] [-A] [-B] [-I] [-M] [-h]

  -V, --version  Version
  -A, --admin    Administration
  -B, --build    Build Debian package
  -I, --info     Get info from Debian package
  -M, --manage   Manage Debian repository
  -h, --help     Help on command

```

