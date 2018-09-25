# HaikuPorts Policies

Independent of the usage of HaikuPorter itself and writing recipes for it, there are some general policies that HaikuPorts abides by which are outlined on this page.

### Release branching

The branching policy is as follows:

 * For *non-stable releases* (i.e. alpha, beta, RC, etc.):
   * Avoid branching HaikuPorts until master diverges far enough so that packages built against it will not work on the non-stable release.
   * Then, try to maintain the release branch for some reasonable amount of time (~1 year?) following the release, merging in minor feature upgrades to ports and the like while avoiding major breakage.
 * For *stable releases* (i.e. R1, R2, etc.):
   * Branch HaikuPorts along with the release, but continue to have it track `master` (without breaking ABI in library packages) for stability and security updates.
   * Point release updates (`1.1 -> 1.2`, etc.) of ports can be done either accompanying a point release of Haiku itself (e.g. `R1.1`), or along with normal stability and security updates, as needed.

### Banned applications

There is some software and classes of software we do not allow recipes for in HaikuPorts. These are:

 * **Applications which statically link web browsing engines.** (#3085) These are banned due to security and maintenance concerns. Web-based "desktop" applications which dynamically link to a web browsing engine contained in a separate package (e.g. HaikuWebKit, QtWebEngine, etc.) are permitted, though not encouraged.

Of course, there is nothing stopping anyone from creating their own ports tree and accompanying binary repositories with these included.