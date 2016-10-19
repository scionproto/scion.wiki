## Setting up github auth
Interacting with github using git will require you to authenticate every time. In order to make your life easier, we strongly suggest setting up automated authentication using an ssh-key. Github has a nice [doc on how to set it up](https://help.github.com/articles/generating-ssh-keys/). If you are using Mac OS, `git config --global credential.helper osxkeychain` will use the OSX Keychain to remember your password.

## Forking the repository
The first step is to make your own person fork of the main repository. You can do this by going to https://github.com/netsec-ethz/scion/, and clicking the 'Fork' button on the top right, and then choosing your own personal repository.

This gives you a complete copy of the main scion repo, in which are you free to make changes without affecting anyone else. The only downside to this is that you have a little extra work to do to keep it up to date with the main repo. This is covered below.

## Cloning the repository
Now that you have your own fork, follow the steps in the [README](https://github.com/netsec-ethz/scion/blob/master/README.md) to set up your Go workspace. When you get to the point of cloning the repository, use the directory the README indicates, but clone your own fork into it instead:
```
cd "$GOPATH/src/github.com/netsec-ethz"
git clone --recursive git@github.com:<username>/scion
```

(If you have authentication setup correctly, you won't be prompted for a password.)

This will initialize a git repository on your local machine and pull everything from your forked personal repository in there. It's also highly recommended to configure the `git push` behaviour to the newer, more predictable setting:
```
git config --global push.default simple
```

## Keeping your personal fork up to date
In order to keep your personal fork in sync with the main repository, you need to do add the main repo as new remote repo in your local clone. Github's [guide for this](https://help.github.com/articles/configuring-a-remote-for-a-fork/) is pretty straightforward, but can be summarised as:
```
git remote add upstream git@github.com:netsec-ethz/scion.git
```
Now that you have this setup, the [procedure for doing the sync](https://help.github.com/articles/syncing-a-fork/) is pretty straight-forward:

1. Fetch the changes from the main repo: `git fetch upstream`
1. Switch to your master branch: `git checkout master`
1. Merge the upstream changes into your main branch: `git merge --ff-only upstream/master`
1. Push the changes to your github fork: `git push`

[Here is a simple script](https://gist.github.com/kormat/2bd88d965497bc54c988) to automate this.

## Basic Git/Github Workflow
Git has many powerful features, but the one you will probably use most are branches. You can think of branches as a different version of your project, however, they are much more lightweight than their SVN counterparts and therefore heavily used in your everyday workflow. 

The main (default) branch is usually called _master_ and that is also the one currently active when you first clone the repository. The master branch holds the current snapshot of the project and should never be directly used for development. For each new feature or bugfix you create a new branch based on the current master branch, implement your changes, review them, commit them and in the end merge them back to the master branch.

### Example
Lets go through a simple example to illustrate this.

First we create a new branch called 'bufferOverflowFix'.
```
git branch bufferOverflowFix
```
This will create a new branch with the given name based on the current master branch. The next step is to 'checkout' this branch, since we are still on the master branch
```
git checkout bufferOverflowFix
```
These two steps can also be combined with
```
git checkout -b bufferOverflowFix
```
Now we can edit any files we want without touching the code in the master branch. You can see the files changed with `git status` and `git diff <file name>` will show what exactly has changed since the last commit.

When we are done editing files, we have to commit the changes to the (local) repository.
```
git commit -am "Some meaningful comment about the changes."
```

Note, so far the new branch we created exists only in the local repository. The remote repository doesn't know anything about it yet. To push it to the remote repository we use
```
git push -u origin bufferOverflowFix
```
_origin_ is your fork of the main repository.


### Pull Requests
Pull Requests are a powerful tool provided by github mainly to review code before it is merged to the main branch.

In order to create a pull request you need to push your branch containing the new code to the github repository (as explained above). This new branch will now show up in the web interface (under 'branches' on the main repository page). From there you can click on 'New pull request' where you can add a description and check what's included in the pull request. 

You can then assign the pull request to one or more reviewers, which will get notified to do a code review.

### Code reviews
Github's code review interface is fairly basic, and is missing some key features. To compensate for this, we're using an external review system, [reviewable.io](reviewable.io). This integrates into the github PR, and keeps track of comments that have been addressed or not. When all issues pointed out by your reviewer are fixed, your code is probably ready to be merged.

At this stage, make sure that your PR only contains a single commit, and has a meaningful description. Assuming you've been following the [best practices](#best-practices) below, here's how to squash multiple commits into a single one:

1. On your dev branch, run `git rebase -i master`
1. Leave the first commit as `pick`, change all the rest to `s` (or `squash`)
1. Save and exit your editor
1. Resolve any merge conflicts, and continue the rebase (repeat until done).

To change a commit description, use `git commit --amend`.

**Note**: both of these actions rewrite history, so `git push` afterwards will require the `-f` flag.

Once your reviewer has merged your code, you should update your local master branch following the [above instructions](#keeping-your-personal-fork-up-to-date), and optionally delete your development branch.

## Best practices
1. Keep your local master branch synced with the main repo.
1. Keep your development branch(es) rebased on master.
1. Commit to your dev branch frequently (and push it to your fork), but squash it to a single commit before sending a PR.
1. Incremental updates to a PR should be separate commits, as this allows reviewers to see what has changed.
1. Each PR should be self-contained (as much as possible), have a description that covers all the changes in it, and always leave the tree in a working state.
1. If you have any git problems, ping someone on the slack channel for help. Don't suffer alone :)

## Final Comments
Git is a very powerful tool and this tutorial barely scratches the surface. It just presents the most common use case, but it should get you started. Please use the vast amount of really good git and github resources on the web (e.g http://git-scm.com/book). Also feel free to contact me (Sam) if you run into issues related to git/github.