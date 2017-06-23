## Global options

Global options for Serenity are stored in the global R `options()`.  These are not involved in determining the state of Serenity.  Those variables that are involved in determining state are stored in `r_state`.  To see all serenity options, use the following code:

    ops <- options()
    str(ops[grep("serenity", names(ops))])

To get the names only:

    cat(grep("serenity", names(ops), value = TRUE), sep="\n")

This gives

```
serenity.encoding
serenity.example.data
serenity.functions
serenity.help.cc
serenity.local
serenity.mathjax.path
serenity.nav_ui
serenity.path.data
serenity.shared_ui
serenity.url.list
serenity.url.patterns
serenity.versions
```


