**Making an example recipe for GNU which.**

Welcome! In this second article to the series, we're going to look at a real-life example: GNU which. We're going to:

 * Take the official sources, and craft a recipe for it.
 * Build that into a package, which can be distributed, and the recipe can be used by other Haiku systems to re-build the same package.

Last article, we did a bit of a crash course into recipe files. I hope to take some time to expand on the topics we briefly covered to date, against a working recipe which you can follow along with.


**A brief tangent.**

First, before we dive in, I just want to thank everyone for the kind and positive feedback to date. When I wrote the first article, I was unsure of what the community's response would be. To date it has all been extremely positive, and I think the community would like to see more: excellent! :)

This is somewhat of a learning curve for me, so you will see me making mistakes. As you can see in the comments, some developers are very helpfully providing guidance and explanations, which I'm constantly updating into the articles. I apologise for any inaccuracies and if you spot any please let me know: I would be extremely grateful.


**A call to arms.**

Ok, one more note before we get going: I would like to open this series up to any interested parties, to start contributing some topics. I am happy to co-author, or for you to take the wheels completely: contact me to discuss. I think this series would be much more useful if we had some input from skilled developers, those working on the haikuporter and haikuports code, and the community in general. So, if you think you could write on any topics I previously mentioned, give me a shout!


**GNU which.**

GNU which is a tool that shows the path to a command. It's handy when you want to quickly locate a command, for example:

```
~> which lpe
/bin/lpe
~>
```

We see here that `lpe` can be found in the /bin/ directory.

What are the steps to write a recipe then? Ok, here goes:

 1. Know your source: is this a URL to a .tgz? A git repo perhaps?
 1. Create a base recipe.
 1. Update the recipe for GNU which.
 1. Build the recipe.
 1. Deploy/uninstall the package.


**Know your source.**

Haikuporter is flexible, and can take varied sources to download a package's source code. You could use URLs that are:

 * Archive files, like tar.gz or tar.bz2.

```bash
SOURCE_URI="http://ftp.gnu.org/gnu/which/which-2.20.tar.gz"
```

 * Git repositories, including specific commit hashtags.

```bash
SOURCE_URI="git://github.com/cherokee/webserver.git#4119ec4e1b6ad29f0115c462d11ac20e36975f53"
	# 24 Oct 2013 commit.
```

Check the BuildRecipes page for a full list of supported options, but they include support for URIs like `http://`, `https://`, `ftp://`, `bzr:`, `cvs:`, `fossil:`, `hg:` and `svn:`.

In our example, we'll be using the `SOURCE_URI` to `which` from the GNU archives above.

**Create a base recipe.**

We'll need to create a new recipe file, in the proper place within your $TREE_PATH. Recall from last article: refer to http://packages.gentoo.org for guidance on where which would be filed. If you run a search, you'll see it's in /sys-apps/.

Luckily for us, the 'which' package already exists on haikuports:

```bash
$TREE_PATH/sys-apps/which
```

```
~/ports/sys-apps/which> ls *.recipe
which-2.20.recipe
~/ports/sys-apps/which>
```

We'll rename this recipe for this exercise:

```
~/ports/sys-apps/which> mv which-2.20.recipe which-2.20.recipe.orig
~/ports/sys-apps/which> ls *recipe*
which-2.20.recipe.orig
~/ports/sys-apps/which>
```

Great, now, in any editor, edit the new file:

```
~/ports/sys-apps/which> lpe which-2.20.recipe
```

In this article, we are going to re-write the which 2.20 recipe file, going through each part in detail and explaining the sections are we go along.

Let's take our base recipe, from the previous article as the starting point:

```bash
SUMMARY="ProjectX."
DESCRIPTION="ProjectX description."
HOMEPAGE="http://projectX"
SOURCE_URI="git://projectX/projectX.git"
REVISION="1"
LICENSE="GNU GPL v2"
COPYRIGHT="<copyright notice>"

ARCHITECTURES="x86 x86_gcc2"

PROVIDES="
	projectX = $portVersion
	"

REQUIRES="
        haiku >= $haikuVersion
        "

BUILD_REQUIRES="
        haiku_devel
        "

#PATCHES="
#	"

BUILD()
{
	./autogen.sh
	runConfigure ./configure
	make $jobArgs
}

INSTALL()
{
	make install
}
```

That was easy. Onwards...


**Update the recipe for GNU which.**

We will now update the recipe with values specific to GNU which. Let's go through each section and it's values. Refer to article #1 for detailed explanations of the sections/blocks if needed.


```bash
SUMMARY="Prints out location of specified executables that are in your path."
DESCRIPTION="GNU which is an utility that is used to find which executable
        (or alias or shell function) is executed when entered on the shell prompt.
"
```

SUMMARY provides a short overview of the package. It has a 70-character maximum length.

DESCRIPTION provides a longer overview of the package.

```bash
HOMEPAGE="http://carlo17.home.xs4all.nl/which/"
```

HOMEPAGE is a URL to the official website for the package.

```bash
SOURCE_URI="http://ftp.gnu.org/gnu/which/which-2.20.tar.gz"
CHECKSUM_SHA256="f4a245b94124b377d8b49646bf421f9155d36aa7614b6ebf83705d3ffc76eaad"
```

SOURCE_URI defines where GNU which 2.20 can be downloaded from.

CHECKSUM_SHA256 contains an SHA256 hash, when you use archive SOURCE_URIs. HaikuPorter will generate a warning if this is missing from your .recipe.

```bash
REVISION="3"
```

If we look at REVISION in the **which-2.20.recipe.orig** file, we see it's set to 2. We'll increase it by one.

```bash
LICENSE="GNU GPL v2"
COPYRIGHT="Free Software Foundation"
```

LICENSE defines the particular licensing model used by the package. This must be a valid definition.

COPYRIGHT shows the ownership and copyright information associated with the package.

```bash
ARCHITECTURES="x86_gcc2 x86"
```

ARCHITECTURES for GNU which is defined for supporting both GCC2 and GCC4 environments.

```bash
PROVIDES="
        which = $portVersion
        cmd:which = $portVersion
"
```

PROVIDES here defines the following:

 * Provides the package 'which'.
 * Provides the command 'which'.

```bash
REQUIRES="
        haiku >= $haikuVersion
"
```

GNU which requires the 'haiku' base package installed.

```bash
BUILD_REQUIRES="
"
```

The BUILD_REQUIRES is left blank here: it does not require any dependencies to build.

```bash
BUILD_PREREQUIRES="
        haiku_devel >= $haikuVersion
        cmd:gcc
        cmd:make
"
```

BUILD_PREREQUIRES here defines that:

 * haiku_devel package required, greater or equal to the current Haiku version.
 * The 'gcc' command.
 * The 'make' command.


```bash
PATCHES="which-2.20.patch"
```

PATCHES defines which patch(es) to apply to the sources downloaded via SOURCE_URI.

Take a moment to peruse this patch file, located at **$TREE_PATH/sys-apps/which/patches/which-2.20.patch**. While writing patches in the context of haikuporter will be covered later in this series, for now just note that it's a standard set of diffs.

In this article we will not be writing a patch, but we will be applying one already provided for us.

Note that empty PATCHES definitions are not yet supported: if you don't have any patchsets to apply, comment out the entire definition block:

```bash
#PATCHES="
#	"
```

```bash
BUILD()
{
        runConfigure ./configure --disable-dependency-tracking
        make $jobArgs
}
```

BUILD() is generally a set of steps required to build the package.

Note that in the past, you would need to enter the source directories explicitly. This is no longer the case, so if you are converting older recipes or BEPs remember to remove the 'cd package' commands as required.

Here we run two commands: runConfigure, and make.

runConfigure calls **./configure** and passes to it the argument **--disable-dependency-tracking**. runConfigure does a lot of the grunt-work for us, so we don't need to specify the Haiku-specific locations for many common configure arguments.

make is then called, with **$jobArgs** being passed. If you ran haikuporter with **-j4**, this is passed to make via **$jobArgs**.

```bash
INSTALL()
{
	make install
}
```

INSTALL() is a set of steps required to install the package.

In this case, we simply run the standard 'make install'. Having configured the build using runConfigure, we don't need to provide install-specific steps for Haiku, for GNU which.


**which-2.20.recipe**

For reference, your .recipe should now contain:

```bash
SUMMARY="Prints out location of specified executables that are in your path."
DESCRIPTION="GNU which is an utility that is used to find which executable
        (or alias or shell function) is executed when entered on the shell prompt.
"

HOMEPAGE="http://carlo17.home.xs4all.nl/which/"
SOURCE_URI="http://ftp.gnu.org/gnu/which/which-2.20.tar.gz"
CHECKSUM_SHA256="f4a245b94124b377d8b49646bf421f9155d36aa7614b6ebf83705d3ffc76eaad"
REVISION="3"
LICENSE="GNU GPL v2"
COPYRIGHT="Free Software Foundation"

ARCHITECTURES="x86 x86_gcc2"

PROVIDES="
        which = $portVersion
        cmd:which = $portVersion
"

REQUIRES="
        haiku >= $haikuVersion
"

BUILD_REQUIRES="
"

BUILD_PREREQUIRES="
        haiku_devel >= $haikuVersion
        cmd:gcc
        cmd:make
"

PATCHES="which-2.20.patch"

BUILD()
{
        runConfigure ./configure --disable-dependency-tracking
        make $jobArgs
}

INSTALL()
{
	make install
}
```

Check that your .recipe file matches the above.


**Build the recipe.**

Great! Now that we've got a recipe, let's build it.

```
~/ports/sys-apps/which> haikuporter -S which-2.20
Checking if any package-infos need to be updated ...
        updating package infos of which-2.20
        which_x86-2.20 is still marked as unsupported on target architecture
Looking for stale package-infos ...
======================================================================
sys-apps::which-2.20
======================================================================
----------------------------------------------------------------------
sys-apps::which-2.20
----------------------------------------------------------------------
Skipping download of source for which-2.20.tar.gz
* No CHECKSUM_MD5 key found in recipe for which-2.20.tar.gz
Skipping unpack of which-2.20.tar.gz
Skipping patchset for which-2.20.tar.gz
unsetting build flag, as recipe is newer
Populating source package ...
chroot has these packages active:
        /boot/home/src/haikuports/packages/bzip2-1.0.6-4-x86_gcc2.hpkg
        /boot/home/src/haikuports/packages/bzip2_devel-1.0.6-4-x86_gcc2.hpkg
        /boot/home/src/haikuports/packages/curl-7.26.0-5-x86_gcc2.hpkg
        /boot/home/src/haikuports/packages/freetype-2.5.0.1-1-x86_gcc2.hpkg
        /boot/home/src/haikuports/packages/gettext_libintl-0.18.1.1-5-x86_gcc2.hpkg
        /boot/home/src/haikuports/packages/libiconv-1.13.1-6-x86_gcc2.hpkg
        /boot/system/packages/binutils-2.17_2013_04_21-2-x86_gcc2.hpkg
        /boot/system/packages/ca_root_certificates-2012_12_29-1-any.hpkg
        /boot/system/packages/expat-2.0.1-7-x86_gcc2.hpkg
        /boot/system/packages/gcc-2.95.3_2013_08_15-2-x86_gcc2.hpkg
        /boot/system/packages/grep-2.14-5-x86_gcc2.hpkg
        /boot/system/packages/haiku-r1~alpha4_pm_hrev46368-1-x86_gcc2.hpkg
        /boot/system/packages/haiku_devel-r1~alpha4_pm_hrev46368-1-x86_gcc2.hpkg
        /boot/system/packages/icu-4.8.1.1-4-x86_gcc2.hpkg
        /boot/system/packages/jpeg-9-3-x86_gcc2.hpkg
        /boot/system/packages/libpng-1.5.12-3-x86_gcc2.hpkg
        /boot/system/packages/libsolv-0.3.0_haiku_2013_10_01-1-x86_gcc2.hpkg
        /boot/system/packages/make-3.82-5-x86_gcc2.hpkg
        /boot/system/packages/openssl-1.0.0j-4-x86_gcc2.hpkg
        /boot/system/packages/sed-4.2.1-6-x86_gcc2.hpkg
        /boot/system/packages/zlib-1.2.8-4-x86_gcc2.hpkg
----- Package Info ----------------
header size:                     80
heap size:                      643
TOC size:                        41
package attributes size:        581
total size:                     723
-----------------------------------
----- Package Info ----------------
header size:                     80
heap size:                      543
TOC size:                        41
package attributes size:        500
total size:                     623
-----------------------------------
waiting for build package which-2.20-3 to be activated
waiting for build package which_source-2.20-3 to be activated
Building ...
checking for a BSD-compatible install... /bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether to enable maintainer-specific portions of Makefiles... no
checking for gcc... gcc
checking for C compiler default output file name... conftest
checking whether the C compiler works... yes
checking whether we are cross compiling... no
checking for suffix of executables...
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking for style of include used by make... GNU
checking dependency style of gcc... none
checking for a BSD-compatible install... /bin/install -c
checking how to run the C preprocessor... gcc -E
checking for grep that handles long lines and -e... /bin/grep
checking for egrep... /bin/grep -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking minix/config.h usability... no
checking minix/config.h presence... no
checking for minix/config.h... no
checking for xmalloc in libiberty.a... no
checking for ANSI C header files... (cached) yes
checking for unistd.h... (cached) yes
checking for string.h... (cached) yes
checking libiberty.h usability... no
checking libiberty.h presence... no
checking for libiberty.h... no
checking whether stat file-mode macros are broken... no
checking for an ANSI C-conforming const... yes
checking for size_t... yes
checking for uid_t in sys/types.h... yes
checking type of array argument to getgroups... gid_t
checking for strchr... yes
checking for memcpy... yes
checking for getopt_long... yes
checking for getcwd... yes
checking for getwd... no
checking for ar... ar
checking for ranlib... ranlib
checking for stdlib.h... (cached) yes
checking for memory.h... (cached) yes
checking pwd.h usability... yes
checking pwd.h presence... yes
checking for pwd.h... yes
checking for strings.h... (cached) yes
checking for getpwent... yes
checking for getpwnam... yes
checking for getpwuid... yes
checking whether programs are able to redeclare getpw functions... yes
configure: creating ./config.status
config.status: creating Makefile
config.status: creating maintMakefile
config.status: creating tilde/Makefile
config.status: creating config.h
config.status: config.h is unchanged
config.status: executing depfiles commands
make  all-recursive
make[1]: Entering directory `/sources/which-2.20'
Making all in tilde
make[2]: Entering directory `/sources/which-2.20/tilde'
make[2]: Nothing to be done for `all'.
make[2]: Leaving directory `/sources/which-2.20/tilde'
Making all in .
make[2]: Entering directory `/sources/which-2.20'
make[2]: Leaving directory `/sources/which-2.20'
make[1]: Leaving directory `/sources/which-2.20'
Collecting files to be packaged ...
make  install-recursive
make[1]: Entering directory `/sources/which-2.20'
Making install in tilde
make[2]: Entering directory `/sources/which-2.20/tilde'
make[3]: Entering directory `/sources/which-2.20/tilde'
make[3]: Nothing to be done for `install-exec-am'.
make[3]: Nothing to be done for `install-data-am'.
make[3]: Leaving directory `/sources/which-2.20/tilde'
make[2]: Leaving directory `/sources/which-2.20/tilde'
Making install in .
make[2]: Entering directory `/sources/which-2.20'
make[3]: Entering directory `/sources/which-2.20'
test -z "/packages/which-2.20-3/.self/bin" || /bin/mkdir -p "/packages/which-2.20-3/.self/bin"
  /bin/install -c 'which' '/packages/which-2.20-3/.self/bin/which'
test -z "/packages/which-2.20-3/.self/documentation/info" || /bin/mkdir -p "/packages/which-2.20-3/.self/documentation/info"
 /bin/install -c -m 644 './which.info' '/packages/which-2.20-3/.self/documentation/info/which.info'
test -z "/packages/which-2.20-3/.self/documentation/man/man1" || /bin/mkdir -p "/packages/which-2.20-3/.self/documentation/man/man1"
 /bin/install -c -m 644 './which.1' '/packages/which-2.20-3/.self/documentation/man/man1/which.1'
make[3]: Leaving directory `/sources/which-2.20'
make[2]: Leaving directory `/sources/which-2.20'
make[1]: Leaving directory `/sources/which-2.20'
name                    which
version                 2.20-3
architecture            x86_gcc2
summary                 "Prints out location of specified executables that are in your path."
description             "GNU which is an utility that is used to find which executable
(or alias or shell function) is executed when entered on the shell prompt."
packager                "Arfonzo J. Coward <art@poorcoding.com>"
vendor                  "Haiku Project"
licenses {
        "GNU GPL v2"
}
copyrights {
        "Free Software Foundation"
}
provides {
        which = 2.20
        cmd:which = 2.20
}
requires {
        haiku >= r1~alpha4_pm_hrev46368-1
}
urls {
        "http://carlo17.home.xs4all.nl/which/"
}
source-urls {
        "Download <http://ftp.gnu.org/gnu/which/which-2.20.tar.gz>"
}

mimesetting files for package which-2.20-3-x86_gcc2.hpkg ...
creating package which-2.20-3-x86_gcc2.hpkg ...
----- Package Info ----------------
header size:                     80
heap size:                    26099
TOC size:                       459
package attributes size:        511
total size:                   26179
-----------------------------------
name                    which_source
version                 2.20-3
architecture            source
summary                 "Prints out location of specified executables that are in your path. (source files)"
description             "GNU which is an utility that is used to find which executable
(or alias or shell function) is executed when entered on the shell prompt."
packager                "Arfonzo J. Coward <art@poorcoding.com>"
vendor                  "Haiku Project"
licenses {
        "GNU GPL v2"
}
copyrights {
        "Free Software Foundation"
}
provides {
        which = 2.20
}
urls {
        "http://carlo17.home.xs4all.nl/which/"
}
source-urls {
        "Download <http://ftp.gnu.org/gnu/which/which-2.20.tar.gz>"
}

mimesetting files for package which_source-2.20-3-source.hpkg ...
creating package which_source-2.20-3-source.hpkg ...
----- Package Info ----------------
header size:                     80
heap size:                   139170
TOC size:                      2727
package attributes size:        474
total size:                  139250
-----------------------------------
waiting for build package which-2.20-3 to be deactivated
waiting for build package which_source-2.20-3 to be deactivated
cleaning chroot folder
grabbing which-2.20-3-x86_gcc2.hpkg and putting it into /boot/home/src/haikuports/packages
grabbing which_source-2.20-3-source.hpkg and putting it into /boot/home/src/haikuports/packages
~/ports/sys-apps/which>
```

If all goes well, you should see a similar output to the above. At the end, you will see that two packages are generated: the package itself, and the source package. You can confirm they're in the right place:

```
~/ports/sys-apps/which> ls -l ~/ports/packages/which*
-rw-r--r-- 1 user root 139250 2013-11-22 16:57 /boot/home/ports/packages/which_source-2.20-3-source.hpkg
-rw-r--r-- 1 user root  26179 2013-11-22 16:57 /boot/home/ports/packages/which-2.20-3-x86_gcc2.hpkg
~/ports/sys-apps/which>
```

Note that within your haikuports directory, the **packages** directory contains the packages you've built.


**Deploy/uninstall the package.**

In order to install the package, we move to the package to your **/home/config/packages** directory:

```
/> cd /tmp
/tmp> cp ~/src/haikuports/packages/which-2.20-3-x86_gcc2.hpkg .
/tmp> mv which-2.20-3-x86_gcc2.hpkg ~/config/packages/
/tmp>
```

Why did we copy to /tmp before moving? Please note the following information from bonefish (thanks!), regarding how the Haiku packaging system detects and installs packages. This explains why it is better to move the packages from the system drive, rather than copy them.

"The package daemon monitors the packages directories and when it sees a new package file, it tries to activate it. When the daemon tries to process the package before it finished copying, it will be detected as invalid and will be ignored. A while ago I introduced a delay of half a second before the daemon takes any action so that, when multiple files are moved, they will be processed together. So, as long as it is finished within half a second copying will work. It is just not safe to assume that it will and thus not officially supported yet."

To uninstall the package, you can remove it from the ~/config/packages/ directory:

```
~> rm ~/config/packages/which-2.20-3-x86_gcc2.hpkg
~>
```


**Article conclusion.**

If you've got this far, congratulations! You've now created a .recipe file, mostly from scratch. You've taken a generic GNU which project source code, applied Haiku-specific patches via your recipe, and generated a package. You've deployed the package, and uninstalled the package.

What if you need to patch the program to build? [[Patching with HaikuPorter]] explains all you need to know about creating patchsets.