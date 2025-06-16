Guidelines
================================

This page contains some advice that should be followed when writing recipes.

Layout
--------------------------------

The layout of HaikuPorts mirrors the layout used by [Gentoo Portage](https://wiki.gentoo.org/wiki/Portage). When adding a new port to HaikuPorts, be sure to create a new directory for it under the matching parent directory that was used on Gentoo Portage (you can search for packages in Gentoo Portage and its overlays using [GPO](http://gpo.zugaina.org/)). If there isn't one on there then find the one that it fits the best under.

There are a few exceptions to this. One of them is Qt, which Gentoo labels as `qtcore`. Our Qt5 package contains all of the Qt modules, whereas Gentoo's really does only have the QtCore module, for Qt6 these have been split into multiple packages following the Gentoo labels.

General tips
--------------------------------

All recipes must follow the 100-character line rule (escape those `soft` line-breaks with a backslash `\`). The only exceptions are checksums and links, as these cannot be broken into lines.
Recipes name must be lower-case and the package name must not contain dashes (`-`), but use underscores (`_`) instead, It should have the format: `package_name-vmajor.vmiddle.vminor.recipe`, e.g. `cool_app-1.0.2.recipe`.


### Ordering
The correct ordering and spacing of the variables inside the recipe is as follows:
```
SUMMARY
DESCRIPTION
HOMEPAGE
COPYRIGHT
LICENSE
REVISION
srcGitRev
SOURCE_URI
CHECKSUM_SHA256
SOURCE_FILENAME
SOURCE_DIR
PATCHES
ADDITIONAL_FILES

ARCHITECTURES
SECONDARY_ARCHITECTURES
DISABLE_SOURCE_PACKAGE

commandSuffix
commandBinDir
relativeCommandBinDir

libVersion
libVersionCompat

GLOBAL_WRITABLE_FILES
USER_SETTINGS_FILES
POST_INSTALL_SCRIPTS
PRE_UNINSTALL_SCRIPTS
PACKAGE_USERS
PACKAGE_GROUPS

PROVIDES
REQUIRES
CONFLICTS
REPLACES
SUPPLEMENTS
FRESHENS

PROVIDES_devel
REQUIRES_devel

BUILD_REQUIRES
BUILD_PREREQUIRES

TEST_REQUIRES

defineDebugInfoPackage

PATCH()

BUILD()

INSTALL()

TEST()
```
Remarks:
* Some variables are optional: `SOURCE_FILENAME`, `SOURCE_DIR`, `PATCHES`, `ADDITIONAL_FILES` `SECONDARY_ARCHITECTURES`, `DISABLE_SOURCE_PACKAGE`, `GLOBAL_WRITABLE_FILES`, `USER_SETTINGS_FILES`, `POST_INSTALL_SCRIPTS`, `PRE_UNINSTALL_SCRIPTS`, `PACKAGE_USERS`, `PACKAGE_GROUPS`, `CONFLICTS`, `REPLACES`, `SUPPLEMENTS`, `FRESHENS`, `TEST_REQUIRES`.
* The `defineDebugInfoPackage` macro is optional.
* `PATCH()`, `BUILD()` and `TEST()` are optional.
* Some _user_ variables are optional, **not official** and ignored outside of the recipe: `srcGitRev`, `commandSuffix`, [`commandBinDir`](#using-the-commandbindir-user-variable), `relativeCommandBinDir` `libVersion`, [`libVersionCompat`](#using-the-libversioncompat-user-variable).
* `PROVIDES`, `REQUIRES`, `CONFLICTS`, `REPLACES`, `SUPPLEMENTS`, `FRESHENS`, `BUILD_REQUIRES`, `BUILD_PREREQUIRES` should be sorted alphabetically (keeping haiku or haiku_devel as first)

### Summary

The summary should be a single line, not exceeding 70 characters in length. It should not end with a full stop.
It shouldn't refer to the package's name, because that's clear when selecting a package in HaikuDepot.    
The framework or language used to develop the software has no place in the Summary, mentioning it runs on Haiku isn't either.

**Wrong:**
```bash
SUMMARY="Paladin is an open source integrated development environment (IDE) for Haiku, written in C++ and Qt."
```

**Right:**
```bash
SUMMARY="An open source integrated development environment (IDE)"
```

### Description

The description should explain what the library or application does in more detail. It should be at least 2-3 sentences long.

Lines of the description should not exceed 100 characters in length and have to end with a `\` character so that text displayed in the package manager does not have line breaks in the wrong places. The description text should not be indented, as that also breaks text layout.

**Wrong:**
```bash
DESCRIPTION="
    C++ computer vision library with emphasize on customizable
    algorithms and data structures.
"
```

**Right:**
```bash
DESCRIPTION="VIGRA stands for \"Vision with Generic Algorithms\". It's an \
image processing and analysis library that puts its main emphasis on \
customizable algorithms and data structures. VIGRA is especially strong for \
multi-dimensional images, because many algorithms (e.g. filters, feature \
computation, superpixels) are implemented for arbitrary high dimensions. \
By using template techniques similar to those in the C++ Standard Template \
Library, you can easily adapt any VIGRA component to the needs of your \
application, without thereby giving up execution speed."
```

It's OK to go to the software’s homepage and copy & paste some text. Be mindful of a few things though:

* List just a handful of the main features. Nobody appreciates a wall of text.
* Make sure the description is relevant. Remove features not available for Haiku. Don't recount the history of the development or license changes etc. If it's a game, describe the game play etc. but don't dwell on who bought what and published it when and how.
* Also, if a game needs data that has to be downloaded/purchase somewhere or is only available on the DVD the game originally came with, do mention that.
* **Most importantly**: HaikuDepot's full-text search can only find the words used in the summary/description. Take a minute and imagine what search terms users might use when they're interested in that kind of software and artfully insert them into the description.

### HOMEPAGE

`HOMEPAGE` should be a valid URL. Many browsers have default configurations that hide the trailing slash of URLs such as `http://example.org/`, so they display e.g. `http://example.org`, but this does not mean that all URLs displayed are valid. Examples of valid URLs are shown in the first column of this table:

Right | Wrong
--- | ---
`http://example.org/` | `http://example.org`
`https://www.libreoffice.org/` | `https://www.libreoffice.org`
`https://github.com/humdingerb/quicktour` | `https://github.com/humdingerb/quicktour/`
`https://github.com/HaikuArchives/DocumentViewer` | `https://github.com/HaikuArchives/DocumentViewer/`
`https://sourceforge.net/projects/launchpad/` | `https://sourceforge.net/projects/launchpad`
`https://www.gnu.org/software/hello/` | `https://www.gnu.org/software/hello`

Adding a trailing slash is right for some sites but wrong for others. The rules are:
* Any URL which has an empty path (that is, just a "/" like in `https://www.libreoffice.org/`) should end with a slash.
* In all other cases the URL should **not** end with a slash, **unless** you get redirected to an URL with a slash. Therefore, if `curl --head http://example.org/path` shows
  * a `HTTP/1.1 200 OK` then you should use `HOMEPAGE="http://example.org/path"`.
  * a `Location: http://example.org/path/` after a redirect status such as `HTTP/1.1 301 Moved Permanently` (or any other 3xx HTTP code) then you should use `HOMEPAGE="http://example.org/path/"`.

If a recipe needs more than one URL for its `HOMEPAGE` then this may done using this style, where a tab is inserted in the beginning of each line except the very first:
```bash
HOMEPAGE="http://miniupnp.free.fr/
	https://miniupnp.tuxfamily.org/"
```

### Source URI

Although the 100-character limit rule does not apply to the `SOURCE_URI` and `SOURCE_URI_n` links, it is recommended to use shorter URIs when this is possible.
For example, sourceforge.net links can get pretty long, so sourceforge offers alternative link format for file downloads:
```
https://downloads.sourceforge.net/<project-name>/<file-name>
```
Downloading archives with these URIs is recommended because SourceForge can select the nearest available mirror, automatically find the subdirectory and send the correct redirect.

To check that, on SourceForge, the _long_ URI `https://sourceforge.net/projects/<project-name>/files/<path-to-the-subdirectory>/<file-name>` can be replaced by the _short_ URI, it is recommended to check with e.g. `curl --head --location` (or `curl -IL`) that the _long_ and _short_ URIs lead to the same `Content-Length:` size and `Last-Modified:` timestamp.


### Archive name

Our policy specifies that all archives' names should be in \<port name\>-\<port version\> format. Again, most packages are named like that. For those that are not, use `SOURCE_FILENAME` attribute.


### Source directory

Most sources when unpacked are in directory named \<port name\>-\<port version\>. This is default setting for HaikuPorter and if that is the case with package you are porting, you do not need to specify source directory explicitly. However, in other cases you should use `SOURCE_DIR` attribute and specify directory there, instead of using `cd`.

**NOTE:** Sometimes using `cd` in your recipes is necessary. It is unallowed only when used to navigate to package's main directory.


### Patches

Patches should only be leveraged long-term when a project is unwilling or unable
to accept code contributions for Haiku. Try and upstream
changes at all costs. 

### $portName variable

Be careful when using `$portName` variable in attributes like `SOURCE_FILENAME`, `SOURCE_DIR` or `PATCHES`. `$portName` contains secondary architecture suffix, so when hybrid package is built it becomes <port name>_<architecture>. This is not a problem when package does not declare `SECONDARY_ARCHITECTURES`.

### Tools package

Some libraries like *tiff* or *glew* distribute additional tools. These programs should be built only for the main architecture (unless the whole package can only be built for a secondary architecture) and distributed in package which name has `_tools` suffix.

### Debuginfo package

All packages should define `debuginfo` package. This way when downloading a library user downloads only necessary data.
This can be done with `defineDebugInfoPackage` macro. Example:
```
defineDebugInfoPackage protobuf$secondaryArchSuffix \
	"$binDir"/protobuf \
	"$libDir"/libprotobuf.so.7.1.0
```

### Versions

Libraries' versions declared in a recipe should match their so file versions. For example, if package provides `libtiff.so`, `libtiff.so.5` and `libtiff.so.5.1.10` corresponding `PROVIDES` line should be as follows:
```
lib:libtiff = 5.1.10 compat >= 5
```
even if the package's main version is different.

### Revisions

Revisions are used to distinguish different software packages that have the same version. Therefore package revision should be bumped only if the package or it's contents have changed (e.g. changed `PROVIDES` section or binaries built with different flags). Revision should not be bumped if the recipe changed (e.g. added new download locations) but the resulting package is the same.

### Creating directories

When you are creating a directory, always use `mkdir -p`. This way build won't fail if the directory already exists.

### Using the commandBinDir user variable

If a recipe providing `cmd:` runtimes cannot be built on `x86_gcc2` primary architecture then it is recommended to define `commandSuffix` (in some cases), `commandBinDir` and `relativeCommandBinDir` (if needed) with:
```bash
commandSuffix=$secondaryArchSuffix
commandBinDir=$binDir
relativeCommandBinDir=$relativeBinDir
if [ "$targetArchitecture" = x86_gcc2 ]; then
	commandSuffix=
	commandBinDir=$prefix/bin
	relativeCommandBinDir=bin
fi
```
Then:
* in `PROVIDES`, for every line starting with `cmd:`, `$secondaryArchSuffix` should be replaced by `$commandSuffix`.
* in `defineDebugInfoPackage`, every occurrence of `$binDir` should be replaced by `$commandBinDir`.
* in `BUILD()`, `runConfigure ./configure` should be replaced by `runConfigure --omit-dirs binDir ./configure --bindir="$commandBinDir"`, and `$relativeBinDir` should be replaced by `$relativeCommandBinDir` where appropriate.

Remarks:
* `commandSuffix` and/or `commandBinDir` should only be used for recipes which are marked as broken on a primary architecture (e.g. `x86_gcc2`) but may be built on a secondary architecture (e.g. `x86`.)
* `commandSuffix` may also be required in `cmd:` entries of `REQUIRES`, `BUILD_PREREQUIRES` or `TEST_REQUIRES` to pull runtimes from recipes which do not build on a primary architecture.
* `commandBinDir` and/or `relativeCommandBinDir` can be omitted if they are not needed.
* If the recipe does not provide any library then `commandSuffix` should not be added. Instead, the `SECONDARY_ARCHITECTURES="x86"` line should be enclosed inside a test:
```bash
ARCHITECTURES="!x86_gcc2 ... "
if [ "$targetArchitecture" = x86_gcc2 ]; then
SECONDARY_ARCHITECTURES="x86"
fi
```
(Of course, the `...` in `ARCHITECTURES` is the list of primary architectures where the recipe builds fine.)

### Using the libVersionCompat user variable

If a recipe provides a shared library, it can be handy to define `libVersion` and `libVersionCompat` like in the following example:
```sh
libVersion="5.1.10"
libVersionCompat="$libVersion compat >= ${libVersion%%.*}"
```
This allows to replace:
* `= 5.1.10 compat >= 5` by `$libVersionCompat` in the recipe's `PROVIDES` and `PROVIDES_devel`;
* `"$libDir"/libtiff.so.5.1.10` by `"$libDir"/libtiff.so.$libVersion` in `defineDebugInfoPackage`.

Hybrid-aware recipes
----------------------------------------

### Build tools

When building hybrid package tools for right architecture must be used. To achieve that use `$secondaryArchSuffix` variable. Tools for different architectures cannot be mixed. You have to use it for compiler (e.g. `gcc`), linker (e.g. `ld`), config tools (e.g. `pkg_config`, `sdl_config`) and libraries. Forgetting to do that can result in *library missing* or *missing symbol* errors.