Usage
=====================================

Options
-------------------------------------

In order to see the available options, please invoke `haikuporter --help`.


Tips & Tricks
-------------------------------------

Put this into your `/boot/home/settings/profile` to search for a string in all recipes with `inrecipe {searchstring}`, or to find out if a recipe for a software already exists with `findrecipe {searchstring}`. You build a package with a simple `hp {packagename}` (adjust your /path/to/your/haikuports/):

```
function inrecipe { grep -rni  /path/to/your/haikuports/*/*/*.recipe; }
export -f inrecipe

function findrecipe { find /path/to/your/haikuports/* -maxdepth 2 -name *.recipe; }
export -f findrecipe

alias hp="haikuporter -S -j8 --get-dependencies --no-source-packages"
```