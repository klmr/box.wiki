# Installation

## With *devtools* installed

*modules* is not hosted on CRAN at the moment<sup>1</sup>. If you have
*[devtools][]* installed, then installing *modules* is as easy as

```r
devtools::install_github('klmr/modules')
```

## Without *devtools* installed

1. Preliminaries:
    * Windows: Check the [devtools documentation][devtools]
    * Other systems:

        ```r
        install.packages('devtools')
        devtools::install_github('hadley/devtools')
        ```
2. Installation

    ```r
    devtools::install_github('klmr/modules')
    ```

[devtools]: https://github.com/hadley/devtools

---

<sup>1</sup> CRAN policies discourage certain things which are required to make
this package work (in particular, using `attach` is frowned upon but required by
this package). Furthermore, *devtools* is by now well-established enough that
the need for CRAN hosting seems to be greatly diminished. Feel free to drop me a
message if you have compelling reasons which prevent you from using *devtools*,
and I may reconsider the CRAN status.
