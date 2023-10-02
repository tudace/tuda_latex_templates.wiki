The table of contents is created by the default mechanism of [KOMA-Script](https://texdoc.org/serve/scrguide/1).

# Page Numbers lap into the margin
[(requested by #431)](https://github.com/tudace/tuda_latex_templates/issues/431)

There might be issues with extreme high page numbers since the space for those is limited. To avoid this in general one could use the class option `toc=flat` to switch to a flat toc layout. 
Alternatively one can extend the reserved space:

```
\DeclareTOCStyleEntries[pagenumberwidth=<length>]{tocline}{<levels>}
```
for example:


```
\DeclareTOCStyleEntries[pagenumberwidth=3em]{tocline}{part,chapter,section,subsection}
```