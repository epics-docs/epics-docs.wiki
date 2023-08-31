Welcome to the epics-docs wiki!

The applications developers' guide sources are in latex in the repository 
https://github.com/epics-docs/appdev

I found that the conversion program pandoc can convert from the latex source to
rst using

pandoc -o gettingStarted.rst gettingStarted.tex

# Issue with nested `itemize`

The section from pages 16 and 17 removes the bullet points.

I noticed this in pull request 19
https://github.com/epics-docs/epics-docs/pull/19

# Test of converting using pandoc 

Using pandoc-2.0.6-6.el8_6.x86_64 the conversion of the nested latex itemize results in the first level itemization being dropped.

I tested this converting from latex to rst and also from latex to md

Pandoc has several flavours of markdown support

I have confirmed it so far using 
`pandoc -o gettingStarted.md -t markdown_strict gettingStarted.tex`

There are a few other flavours of markdown to trial:
markdown (pandoc's extended Markdown)
gfm (GitHub-Flavored Markdown), 
commonmark (CommonMark Markdown)
markdown_mmd (MultiMarkdown),

# More tests of pandoc conversion

    $ pandoc --version
    pandoc 2.0.6
    Compiled with pandoc-types 1.17.3, texmath 0.10.1, skylighting 0.5.0.1
    Default user data directory: /home/rjq35657/.pandoc
    Copyright (C) 2006-2017 John MacFarlane
    Web:  http://pandoc.org
    This is free software; see the source for copying conditions.
    There is no warranty, not even for merchantability or fitness
    for a particular purpose.


A simple document with a nested itemize list converted okay.
A section with more complex nesting of itemize fails when a second `itemize` is nested in 
`description`

# Testing pandoc version 3

Version 3 of pandoc seems to do a better job and uses a description tag in the resulting .
However testing the conversion of `gettingStarted.tex` results in sections disappearing.
