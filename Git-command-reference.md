# Configure git

These commands are used to specify the author name and email address associated with your commit.

`git config --global user.name "{Your Name}"`

`git config --global user.email {your-email}` (see [Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address) if you want to keep your email address private)

# Setting up your local clone

Once you've cloned your fork locally, you need to add a remote pointing to the base repository.

`git remote add upstream https://github.com/justicecanada/foaea-aeoef-modernisation-prototype.git`

After that run `git remote -v`, which should give you the following output:
```
origin	https://github.com/{your-github-username}/foaea-aeoef-modernisation-prototype.git (fetch)
origin	https://github.com/{your-github-username}/foaea-aeoef-modernisation-prototype.git (push)
upstream	https://github.com/justicecanada/foaea-aeoef-modernisation-prototype.git (fetch)
upstream	https://github.com/justicecanada/foaea-aeoef-modernisation-prototype.git (push)
```

# Resynching your fork and clone with the base repository

Before you start any new work, you need to resynch your fork and clone with the base repository to make sure you're working from the latest code.

In your clone, run the following commands:

`git checkout main`

`git fetch upstream`

`git rebase upstream/main`

`git push origin main`

# Adding the Canada.ca theme as a submodule

This was done already. There should be no need to do it again. I add it as a reference in case you ever need to add a submodule to another project.

`git submodule add https://github.com/wet-boew/themes-dist.git`

# Update the Canada.ca theme submodule to the latest version

From you clone run:

`cd themes-dist`

`git fetch origin && git checkout $(git describe --tags $(git rev-list --tags=v*-gcweb --max-count=1))`

Then commit the change.

# Undoing the last commit

To undo the last commit, but keep the changes: `git reset --soft HEAD~1`

To undo the last commit and discard the changes: `git reset --hard HEAD~1`