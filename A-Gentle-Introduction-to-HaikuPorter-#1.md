So you want to learn how to use Haikuporter and write recipes, eh?


**About this series.**

This is a series of tutorial articles on using Haikuporter. I'm aiming to post articles on a bi-weekly-to-monthly basis.

I hope that this series will aid others who don't consider themselves hardcore developers, but would like to get into Haikuporter. It's a great way to contribute, experiment with software, and doesn't require in-depth knowledge of coding in many cases.

haikuporter is a tool which enables you to build common packaged projects for Haiku. It uses the haikuports repository as a base for all packages.

Recipes are used by haikuporter to build packages. Packages have corresponding recipe files, which tells haikuporter where to fetch the sources, which patches to apply, how to configure, build and install the project. The recipe file can be distributed and used by others to build the same package.

In short, haikuporter will build and prepare a Haiku .hpkg package for distribution.


**Introduction.**

Firstly, thanks for taking a read of these tutorials. I hope that I can answer some of your questions, and some of the common problems and solutions you may run across while haikuport'ing the night away!

I'm aiming to cast my net as wide as possible to reach the largest audience. That said, there are a few small assumptions I make, throughout this series.

 * You will need some basic understanding of development and git.

 * You need to be comfortable working with Haiku.

 * You need to have patience.

Some background on the author: I am by no means a developer, nor am I someone very familiar with git, C/C++, and any of this other black magic. I'm just an average Joe Schmoe, who uses Haiku everyday.


**Credits.**

This series could not have been written without the help of PulkoMandy, who has always been patient and thorough when answering my hundreds--if not thousands--of questions... so thanks muchly PulkoMandy! :)

Also thanks to diver who has similarly, been a source of much information over the years, and has encouraged me to write this series.


... Enough waffle---let's get into the wonderful world of Haikuporter!


**Requirements.**

 * You will need to setup haikuporter and haikuports.

 * If you are on the nightly Haiku images, it is suggested that you upgrade to a recent revision where the package management branch has been merged into the master branch.

Note: this series should be read in conjunction to the wiki page above and does not serve as a replacement.


**References.**

We will refer to your haikuports source tree location as $TREE_PATH. Typically this is defined in your haikuports.conf file. $TREE_PATH is explained on the BuildRecipes wiki page.

We will refer to the Haikuporter PM [Build Recipes reference](HaikuPorter-BuildRecipes) wiki page as "BuildRecipes". The link to this page is:

... bookmark it--it will become your best friend as you learn the haikuporter ropes.


**Git it!**

To begin, you should install haikuporter and haikuports. You do this by grabbing their sources via git. The process is well documented, please see the [*Get Started* section](Home#setting-up-haikuports).


**The basics.**

Within $TREE_PATH, you will find packages, organised following Gentoo's packaging system. This allows for a tidy way to file projects into their appropriate category.

For example, the cherokee web server can be found under:

```bash
	$TREE_PATH
		www-servers/
			cherokee/
```

When adding a new port, follow the hierarchy here: http://packages.gentoo.org. If the package does not exist for gentoo, decide a reasonable, logical filing.


**About recipe files.**

Inspecting a recipe file, you can see definitions and blocks of shell code.

Sections of the recipe file pertain to the different stages of the build, such as PATCHES for patches, BUILD() for the compiling, and INSTALL() for installation.

In the next section, we'll show a sample bare recipe, which can be used to build out your own recipe file.


**A bare recipe.**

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


**Examining the recipe.**

Most of the variables/functions are self-explanatory, please refer to this page for detailed explanation and syntax on most of the variables/functions you will need:

  http://bb.haikuports.org/haikuports/wiki/HaikuPorter/BuildRecipes

Let's examine some of the definitions and blocks within the recipe:

SUMMARY, DESCRIPTION, HOMEPAGE:
 * Generic project-related information.
 * The summary should be less than 70 characters.
 * The description can flow across multiple lines.
 * The old system did not use SUMMARY. All recipes need a SUMMARY of 70 characters or less. Haikuporter will warn you if you exceed 70 characters, but it will fail building if you have no SUMMARY defined.

LICENSE:
 * The LICENSE *must* be specified in the proper format. Any other strings will cause an error.
 * If you run haikuporter with the -S argument, it will output a list of valid licenses when erroring.

SOURCE_URI:
 * A link to download the file.
 * This can be common URIs such as http, https, git, gits. Git URIs should point to a specific commit hashtag within the git repo.
 * Here is an example for cherokee, which uses a specific commit rather than the latest in the git repo:

```bash
	SOURCE_URI="git://github.com/cherokee/webserver.git#4119ec4e1b6ad29f0115c462d11ac20e36975f53"
	# 24 Oct 2013 commit.
```

CHECKSUM_SHA256:
 * Haikuporter uses this to validate the downloaded sources.
 * It's generally used for source archives, such as where the SOURCE_URI is a .tgz.
 * It's not used for source control repositories, such as where the SOURCE_URI is a git repository.

ARCHITECTURES and SECONDARY_ARCHITECTURES:
 * Used to define which platforms are supported. You can use these for example to set:
 * gcc2h/gcc4h compatible, but not PPC:
```bash
ARCHITECTURES="x86_gcc2 x86 !ppc"
```

 * gcc4 only.
```bash
ARCHITECTURES="x86"
```

 * gcc2 only.
```bash
ARCHITECTURES="x86_gcc2"
```

 * gcc2h or gcc4 or gcc4h, building with gcc4.
```bash
ARCHITECTURES="x86_gcc2 x86"
SECONDARY_ARCHITECTURES="x86"
```

 * ... or any other architectural mix you fancy.

REQUIRES:
 * The old BEP system used DEPEND, which is now akin to REQUIRES.

General notes on the recipe file format:

 * # denotes a comment, which can be used in most places. Note how the PATCHES block is currently commented out in the bare recipe.

 * Recipe names: they should follow the format:
```bash
projectX-1.2.3.recipe
```

 * Currently there are bugs that need to be reported and squashed. If something's not working as you think it should, please file a ticket:

http://bb.haikuports.org/haikuporter/issues?status=new&status=open


**Making the recipe work for Project X.**

Many projects deviate from the standard configure; make; make install; routine, and as such, you will need to account for specific configuration options, paths, and other joys, when porting to Haiku.

The sections in the bare recipe you will generally require. Missing some of these such will cause the build to fail, sometimes horribly without meaningful error.

Modify the recipe for your project: going through each section, replace the values and code as needed.

For a reference on variables, functions and syntax, refer to:
  http://bb.haikuports.org/haikuports/wiki/HaikuPorter/BuildRecipes

While you are learning the ins and outs of Haikuporter, it is suggested that you stick to easily portable software. Figuring out what's wrong in a recipe or project source, what's missing, and how to resolve, are sometimes difficult tasks which are best avoided until you familiarize yourself with the system.


**Requires, provides, and all that mumbo-jumbo.**

Let's focus for a moment on PROVIDES, REQUIRES and BUILD_REQUIRES.

PROVIDES lets Haikuporter know which packages, commands, libraries, etc, your recipe will be providing.

For example, packageA might provide:
 * package: packageA
 * binaries: packageA-fluffer, packageA-defluffer.
 * libraries: libpackageA.

This translates into a PROVIDES block of:

```bash
PROVIDES="
	packageA = $portVersion
	cmd:packageA-fluffer = $portVersion
	cmd:packageA-defluffer = $portVersion
	lib:libpackageA = $portVersion
	"
```

REQUIRES lets Haikuporter know what the package's requirements are. For example, packageA might require:
 * package: ncurses, python.
 * binaries: python, fortune.
 * libraries: libncurses.

This translates into a REQUIRES block of:

```bash
REQUIRES="
	haiku >= $haikuVersion
	ncurses
	python
	cmd:python
	cmd:fortune
	lib:libncurses
	"
```

Note that normally, you'll require the 'haiku' package.

BUILD_REQUIRES is similar to REQUIRES, but defines what the recipe needs to build itself. For example, packageA might require to build:
 * package: gettext, python.
 * binaries: autoconf, gcc, g++, make, python, sed.
 * development libraries: libssl.

This translates into a BUILD_REQUIRES block of:

```bash
BUILD_REQUIRES="
	haiku_devel >= $haikuVersion
	gettext
	python
	cmd:autoconf
	cmd:gcc
	cmd:g++
	cmd:make
	cmd:python
	cmd:sed
	devel:libssl
	"
```

Note that normally, you'll require the 'haiku_devel' package to build.


**The BUILD() block.**

This part of the recipe is akin to the "./configure; make" parts of a standard vanilla build. This is where you tell the recipe how to configure the build, and then run the build itself.

For the purposes of this initial article, let's presume the simplest case. Let's say that ProjectX uses the following simplistic commands:

```
./configure --XFACTOR=datadirectory
make
```

It takes an argument of XFACTOR, along with the standard configure arguments. Normally, we would need to pick apart the configure arguments and script, to point to the correct Haiku paths. Commonly, you might find additional configure options such as (example taken from cherokee's configure script):

```
	--bindir=DIR
	--sbindir=DIR
	--libexecdir=DIR
	--sysconfdir=DIR
	--sharedstatedir=DIR
	--localstatedir=DIR
	--libdir=DIR
	--includedir=DIR
	--oldincludedir=DIR
	--datarootdir=DIR
	--datadir=DIR
	--infodir=DIR
	--localedir=DIR
	--mandir=DIR
	--docdir=DIR
	--htmldir=DIR
	--dvidir=DIR
	--pdfdir=DIR
	--psdir=DIR
```

Enter, haikuporter! It makes it much easier for us, by doing a lot of the work in the background and passing the Haiku-friendly paths automatically to the configure script.

Instead of running `./configure --bindir=blah2 --sbindir=blah2` etc..., we can simply use the runConfigure() function of recipes to plug a lot of this in for us automatically.

To put it all together, we would then have a BUILD() block resembling:

```bash
BUILD()
{
	echo "Running configure ..."
	runConfigure ./configure --XFACTOR=${dataDir}

	echo "Running make ${jobArgs} ..."
	make $jobArgs
}
```

Note that we can use variables to help us, such as $dataDir. Refer to BuildRecipes for more information on each variable. It is always preferred to use these variables, rather than hardcoded paths. This will ensure changes to the directory structures for Haiku will not break your package.

We pass XFACTOR through runConfigure() to the ./configure script.

Using "make $jobArgs" will enable you to pass -j<num> arguments to haikuporter such as "-j4".

Note that we can use curly braces to aid the parser. This can be needed to distinguish shell from recipe variables. You can use them interchangeably: here we have used ${jobArgs} and $jobArgs. At times you will *need* curly braces to ensure the correct variable gets parsed.


**The INSTALL() block.**

This part of the recipe is akin to the "make install" parts of a standard vanilla build. This is where you tell the recipe how to install the built files: binaries, libraries, configuration files, data, etc..

It is extremely important to install into the proper locations, and we'll look further into this topic in a later article.

Let's say that ProjectX uses the following simplistic commands to install:

```
make install
```

The INSTALL() block would then resemble:

```bash
INSTALL()
{
	echo "Running make install ..."
	make install
}
```


**Building the recipe.**

Now that we have created the recipe, we can try to build it.

Run:
```
haikuporter -S projectX-1.2.3
```

Always run in strict mode, with the "-S" option. If you hit errors, it can provide details about what went wrong and how to fix it.

On errors, go through the output carefully, and see what's wrong. In future articles I will cover some common errors, what they mean, and how they might be resolved. For now, please seek support either on the mailing lists or on IRC. See the simple troubleshooting section below for some basic tips.

With luck, your package will build successfully and you will be left with two .hpkg files: one for the package and the other package-source.

Great! We're now ready to install the package.


**Installing the package.**

Once the package is built, Haikuporter puts it in $TREE_PATH/packages/.

Copy it into your system (or user) packages directory to deploy it, for example:

```
cp $TREE_PATH/packages/projectX-1.2.3-1_gcc2.hpkg /boot/system/packages
```

Haiku will automatically deploy the package as defined in the recipe. If the package installer runs into an error such as missing dependencies, the user will be notified via popup on screen.

To remove the package, make sure it's not running/any of its files in use, then delete the package from /boot/system/packages.

Note that you can also simply drag and drop the package into and out of /boot/system/packages to install and uninstall.


**Basic troubleshooting.**

When haikuporter fails (and it will), keep calm, and avoid the temptation to ragequit... trust me, I've been there. First, try to understand the issue yourself and resolve. Failing that, please seek support on IRC or the mailing list.

Haiku has many community members that are always extremely helpful, no matter what the question is. Community is one of Haiku's strengths, so use it to your advantage here, and reach out to them.

Some basic things you can try:

 * Try to build the source 'vanilla': that is, take the official sources, and try to build them the normal way outside of haikuporter. This will let you understand if there are any problems in the sources, what might need to be modified, and what might be broken.

 * Having built the source, try to translate those steps into the BUILD() and INSTALL() blocks within your recipe.

 * Always run haikuporter with the -S option. This provides strict policy checking and includes more verbose errors to help you troubleshoot the issue.


**Conclusion.**

Well, that's it for this article. Hopefully by now, you are more familiar with how recipes work, and how it all fits together from haikuporter to haikuports to writing recipes.

If you have managed to build your first recipe, congratulations and well done! And if not, don't fear--upcoming articles will focus on more troubleshooting with common issues and resolutions.
