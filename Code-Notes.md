## TOC
* [Global Options](#global-options)
* [Serenity State](#serenity-state)
  * [Shiny Bookmarking](#shiny-bookmarking)

## Global Options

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

## Serenity State 

This conversation in [jcheng5/shiny-resume](https://github.com/jcheng5/shiny-resume) helps to explain the difference between Serenity state sharing and bookmarking in Shiny:  https://github.com/jcheng5/shiny-resume/pull/1

### Shiny Bookmarking
* [Introducing bookmarkable state for shiny – RStudio](https://www.rstudio.com/resources/webinars/introducing-bookmarkable-state-for-shiny/) [Video]
* [Shiny - Bookmarking state](https://shiny.rstudio.com/articles/bookmarking-state.html) [Article]
* [Shiny - Bookmarking and modules](https://shiny.rstudio.com/articles/bookmarking-modules.html) [Article]
* [Advanced bookmarking](https://shiny.rstudio.com/articles/advanced-bookmarking.html) [Article]

## File IO


| Client [fileInput()] | Server [shinyFilesExample()] |
| ----------- | ------------------- |
| inputId     | id |
| label       | label | 
| multiple    | multiple |