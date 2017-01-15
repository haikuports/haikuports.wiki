## Haikuports plans to apply for Google Summer of Code 2017 under Haiku Inc.

### Here's the list of project ideas from Haiku's website for 2016: https://www.haiku-os.org/community/gsoc/2016/ideas

#### Haikuports is a collection recipes written to build a wide variety of applications, libraries and other packages for Haiku.  It uses Haikuporter, a tool written in Python, to read and execute these recipes.
Below are a few possible project ideas.  We are also open to hearing project ideas from potential Google Summer of Code students to see what you feel you can create in a summer long project related to improving the Haikuports tools.


### Write a recipe generator tool
Write a tool to generate skeleton recipes by parsing a given source archive.  This tool would determine what type of build system is used, such as autotools, cmake, etc.  From this information it would assemble a skeleton recipe that will be a starting point for a full build recipe.  It would search through and suggest License, Copyright, and as many of the recipe steps as it could.
https://github.com/haikuports/haikuporter/issues/108

### Write a platform recipe checking tool
Write a platform checker tool which could take newly added recipes and use buildbots to test them on various platforms to determine if they will build on those platforms or not.  It would also optionally run the TEST() for the recipe and report the results.

### More ideas?


