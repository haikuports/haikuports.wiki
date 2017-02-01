Some notes on good use of the release branch.

At the moment, the haikuports binary repository is manually populated. The goal of this branch is to keep track of what's in there. So, it should have the same recipes used to build what's in the repositories. When the buildbots are in place, we can make them work from this branch, and gradually add new recipes until we have everything that's in trunk. This simplifies checking the state of everything and making sure each update does not break anything.

Moving things into the branch
==========================

First create the branch:

git checkout origin/release
git checkout -b release # create a local branch tracking origin/release

Then you have 2 ways to pick changes to include there:

1) cherry-pick
--------------------

If you want to import just one commit, you need the commit hash and use this command:

git cherry-pick 12345678

2) checkout
-----------------

If the changes you want to import are only part of a larger commit or cherry-pick is not applicable for other reasons, you can do this to update just one file:

git fetch # make sure origin is up to date
git checkout origin/master path/to/file.recipe
git commit path/to/file.recipe