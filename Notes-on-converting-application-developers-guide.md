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
