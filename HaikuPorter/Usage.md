Usage
=====================================

Options
-------------------------------------

In order to see the available options, please invoke `haikuporter --help`.


Tips & Tricks
-------------------------------------

Put this into your `/boot/home/.profile` to search for a string in all recipes with `inrecipe {searchstring}` and build a package with a simple `hp {packagename}` (adjust your /path/to/your/haikuports/):

```
function inrecipe { grep $1 /path/to/your/haikuports/*/*/*.recipe; }
export -f inrecipe

alias hp="haikuporter -S -j8 --no-dependencies --no-source-packages"
```