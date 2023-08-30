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

