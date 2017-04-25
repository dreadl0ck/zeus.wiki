<!--
  Title: ZEUS
  Description: An Electrifying Build System
  Author: dreadl0ck
-->

# ZEUS

    ________ ____  __ __  ______  __  ___
    \___   // __ \|  |  \/  ___/  \\/^//^\
     /    /\  ___/|  |  /\___ \   //  \\ /
    /_____ \\___  >____//____  >  \\  /^\\
          \/    \/           \/   /\\/\ //\
                An Electrifying Build System

[![Go Report Card](https://goreportcard.com/badge/github.com/dreadl0ck/zeus)](https://goreportcard.com/report/github.com/dreadl0ck/zeus)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://raw.githubusercontent.com/dreadl0ck/zeus/master/docs/LICENSE)
[![Golang](https://img.shields.io/badge/Go-1.8-blue.svg)](https://golang.org)
![Linux](https://img.shields.io/badge/Supports-Linux-green.svg)
![macOS](https://img.shields.io/badge/Supports-macOS-green.svg)
![coverage](https://img.shields.io/badge/coverage-50%25-yellow.svg)
[![travisCI](https://travis-ci.org/dreadl0ck/zeus.svg?branch=master)](https://travis-ci.org/dreadl0ck/zeus)

ZEUS is a modern build system featuring an *interactive shell*
with *tab completion* and support for *keybindings*.

It looks for shellscripts inside the **zeus** directory in your project,
and transforms these into commands.

A command can have *typed parameters* and commands can be *chained*.
For each command a command chain is resolved prior to execution, similiar to GNU Make targets.
The scripts supply information by using ZEUS headers.

You can export global variables and functions visible to all scripts.
The *Event Engine* allows the user to register file system events,
and run commands when an event occurs.

It also features an auto formatter for shell scripts, a *bootstrapping* functionality,
*build report logging* and a rich set of customizations available by using a config file.

ZEUS can save and restore project specific data such as *events*,
*keybindings*, *aliases*, *milestones*, *author*, *build number* and a project *deadline*.

YAML is used for serialization of the ***zeus_config*** and ***zeus_data*** files.
This makes them easy to read, edit and transparent,
especially when working in a team and using version control.

It was designed to happily coexist with GNU Make,
and offers a builtin Makefile *command overview* and *migration assistance*.

The 1.0 Release will support *multiple scripting languages*,
an optional *webinterface*, *wiki support*, *markdown / HTML report generation* and an *encrypted storage* for sensitive information.

The name ZEUS refers to the ancient greek god of the *sky and thunder*.

When starting the interactive shell there is a good chance you will be struck by a *lighting* and bitten by a *cobra*,
which could lead to enourmous **super coding powers**!

[Github Page](https://dreadl0ck.github.io/zeus/)

> NOTE:
> ZEUS is still under active development and this is an early release dedicated to testers.
> There will be regular updates so make sure to update your build from time to time.
> Please read the BUGS section to see whats causing trouble
> as well as the COMING SOON section to get an impression of whats coming up for version 1.0

**CAUTION: Newer builds may break compatibilty with previous ones, and require to remove or add certain config fields, or delete your zeus_data.yml. Breaking changes will be announced here, so have a look after updating your build. Feel free to contact me by mail if something is not working.**

A sneak preview of the dark mode, running in the ZEUS project directory:

![alt text](https://github.com/dreadl0ck/zeus/blob/master/wiki/docs/zeus.gif "ZEUS Preview")

The Dark Mode does not work in terminals with a black background, because it contains black text colors.
I recommend using the solarized dark terminal theme, if you want to use the dark mode.