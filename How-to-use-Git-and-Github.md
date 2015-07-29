## Setting up github auth
Interacting with github using git will require you to authenticate every time. In order to make your life easier, we strongly suggest setting up automated authentication. One method is via ssh-keys; github has a nice [doc on how to set it up](https://help.github.com/articles/generating-ssh-keys/). If you are using Mac OS, `git config --global credential.helper osxkeychain` will use the OSX Keychain to remember your password.

## Forking the repository
The first step is to make your own person fork of the main repository. You can do this by going to https://github.com/netsec-ethz/scion/, and clicking the 'Fork' button on the top right, and then choosing your own personal repository.

This gives you a complete copy of the main scion repo, in which are you free to make changes without affecting anyone else. The only downside to this is that you have a little extra work to do to keep it up to date with the main repo. This is covered below.

## Cloning the repository
Now that you have your own fork, the next step is to clone it to your local machine (the equivalent of `svn checkout`):
```
git clone git@github.com:<username>/scion.git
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
1. Merge the upstream changes into your main branch: `git merge upstream/master`
1. Push the changes to your github fork: `git push`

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
_origin_ is the original remote repository. I will explain shortly how we can create a _pull request_ to initiate a code review, but lets finish this example first.

For small changes and bugfixes, where we think we don't need a code review (use common sense), we can skip the step with pushing the newly created branch to the remote repository. Instead we merge the new branch into the master branch and then push the changes to the remote repository (again this is not suggested for large changes).
```
git checkout master
git merge bufferOverflowFix
```
This will switch to the master branch and try to merge the changes made in bufferOverflowFix into the master branch. In case there are conflicts, that can't be automatically resolved by git (git is really powerful in that regard), you will have to manually resolve them. Please refer to http://githowto.com/resolving_conflicts to see how to do that.

Since we only work in our local clone of the remote repository, we now have to push the changes in the master branch to the remote repository. But before we do that we should first check whether someone else pushed any changes to the master branch. This can be done with 
```
git pull
```
In case there are any conflicts we need to resolve them now. Afterwards we push our local master branch to the remote repository
```
git push origin master
```
Note, we don't need the -u switch, since the master branch already exists in the remote repository. Only use -u if you push a newly created local branch to the remote repository.

We can now delete the `bufferOverflowFix` branch.
```
git branch -d bufferOverflowFix
```
### Pull Requests
Pull Requests are a powerful tool provided by github mainly to review code before it is merged to the main branch.

In order to create a pull request you need to push your branch containing the new code to the github repository (as explained above). This new branch will now show up in the web interface (under 'branches' on the main repository page). From there you can click on 'New pull request' where you can add a description and check what's included in the pull request. 

You can then assign the pull request to one or more reviewers, which will get notified to do a code review. After the review is done there is a button 'Merge pull request', which will merge the changes into the master branch (if possible) and you can then choose to delete the branch. You can only merge into the master branch if you have sufficient privileges (speak to Pawel if there are any issues).

You can then pull the updated master branch into your local master branch with `git pull` and optionally delete the other branch.

## Final Comments
Git is a very powerful tool and this tutorial barely scratches the surface. It just presents the most common use case, but it should get you started. Please use the vast amount of really good git and github resources on the web (e.g http://git-scm.com/book). Also feel free to contact me (Sam) if you run into issues related to git/github.