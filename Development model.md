== Haikuports development model

This article is dedicated for users with little knowledge on how to use git. If you're an advanced git user, all you need to know is we prefer getting collaborations as pull requests and the best method to use is to develop in feature-branches. The following part of this article is explaining this concept.

For this article, we assume the user:

* has cloned and installed [[https://bitbucket.org/haikuports/haikuports/wiki/Home|haikuporter]]
* has an account at [[https://bitbucket.org|Bitbucket]]
* has forked [[https://bitbucket.org/haikuports/haikuports|haikuports repository]]
* has cloned their forked Bitbucket repo

=== What are feature-branches?
The default branch git creates for you is called {{{master}}}. Typically all your development happens there. However, this is not the best approach because e.g. if you're developing a new feature, you can't fix bugs in an already released version. That's where feature-branches come in. You create a branch called {{{new-feature}}} off of your {{{master}}}. Then if you want to fix bugs without pulling in code of the new, not ready feature, you can just switch the branch you're working on.

We can consider new recipes or updates to existing ones //features//.

The important part is that you never make changes to your {{{master}}} branch, you only update it. This way you can work on multiple features at the same time, without waiting for your pull request to get accepted. Even if there are any issues with it, you can fix them without messing with other features you're working on.

=== How do I use feature-branches?

# Make sure you are on {{{master}}} branch and it's up-to-date.
# Create a new branch with {{{git checkout -b new-feature}}}. Now you are on {{{new-feature}}} branch.
# Make your changes and commit them as you'd normally do.
# Push your changes with {{{git push origin new-feature}}}.
This assumes that {{{origin}}} is your fork, not original haikuports repo.

You can change branches with {{{git checkout branch-name}}}. Delete branches with {{{git branch -d branch-name}}}. Note {{{-d}}} will delete the branch only if it has been merged. If you want to scrap your work without merging it, use {{{-D}}} instead.

=== How do I create a pull request (PR)?

To contribute the changes you pushed to your fork to the official haikuports repo, you should file a pull request from the Bitbucket webpage of your fork.

On it's **Commits** page you see the pushed changes in their branches. Under **Actions** find the item **Create pull request**. Here you can select the branch that will be used to create the PR and add a title and description for it.

=== How do I sync my master branch with original repository?

**Note!** Do not use Bitbucket's **Sync** button.

# Add original haikuports repo with {{{git remote add upstream https://bitbucket.org/haikuports/haikuports.git}}}.
# On {{{master}}} branch: {{{git pull upstream master}}}.

**Note!** {{{upstream}}} is just an example. You can use any other name.

=== What to do if my feature-branch becomes outdated?

# Make sure your {{{master}}} branch is up-to-date.
# Change your working branch to the branch you want to update.
# {{{git rebase master}}}
# If there are conflicts, solve them, add your changes and type {{{git rebase --continue}}}.

Don't merge changes from master using {{{merge}}} command because it will create merge commit, and we don't like them ;). {{{rebase}}} also lets you to change commits in your history but that is beyond the scope of this tutorial.

=== Useful links
* [[http://git-scm.com/book/ch3-6.html|Rebasing]]
* [[http://git-scm.com/book/en/Git-Tools-Rewriting-History|Rewriting history]]
* [[http://git-scm.com/book/en/Git-Basics-Working-with-Remotes|Remotes]]