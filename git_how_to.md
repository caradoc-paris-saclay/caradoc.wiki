# Git - How to

## Table of contents

1. [Git: How to](#how_to)
 - [Status and commits](#status_commits)
 - [Branches](#branches)
 - [Merging Branches](#merging_branches)
 - [Revert commits](#revert_commit)
 - [Undo almost anything](#undo_anythin)
 - [Remove a file from all repo history](#remove_file_hist)

<a name="how_to"></a>
## How to use Git

Now, you should have a working git repository but you may not know how to use git. All the following functions will be executed from within the directory of the git repository cloned on your machine.

One important remark: `git` is a file versioning software. It works 100% locally without the need of internet. To it was added the `git push/pull` commands that connect the local repository with the internet. But all other git commands are local to your machine. They can also perfom online operations but if an option is provided to them (not by default).

<a name="status_commits"></a>
### Status and commits

The simplest and first command to run with git is to get the current working status:

```
git status
```

Normally the output of this command should look like this :

```
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	scripts/

nothing added to commit but untracked files present (use "git add" to track)
```

Here we learn on the first line that we are working on the branch called `master`.

Then we learn that we haven't modified anything since our last commit or added new commits with respec to the `HEAD` commit.(local `HEAD` commit = most recent commit). It doesn't mean that, online, nothing has happened since we last synchronized our local repository with the online repository.

Also, we noticed that we have a folder called `scripts` that is *untracked* meaning that modifications applied to this folder are not automatically included in commits. It also means that it is not part of the online repository. In order to commit modifications (to later add it to the online repo), we have to include it to the file indexing system by using the `git add` command:

```
git add scripts
```

Sometimes, `git status` will also display a message like this :

```
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   git.md
```

Git add, freezes the state of the files for the next commit. So extra modifications made after calling 'git add' will not be part of the next commit unless 'git add' is called again before `git commit`.

In this case, the file `git.md` is tracked by the file indexing system. However, we recently made modificaitons to it and we haven't added it to the list of futre commited modifications. Same thing as before, to add it to the list of commited modifications, we just need to run `git add`.

```
git add git.md
```

This will include `git.md` in the next commit. Another way of doing this it to include all **tracked** files by using the `-a` (= all modified tracked files) option of the command `git commit` as in:

```
git commit -a
```

After having added files, run `git status` and it should read as follow:

```
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   git.md
```

Finally, with git we commit modificaitons, to create a local checkpoint in the working history (like a file version). This is what we call a commit. If necessary, we can come back to the state of the repos in which it was at a given commit. So this allow developers to know what are the most recent modificaitons done on all the files of the repository and their content. It also allow them to revert bad updates. So it is important to commit as often as possible. 

Each commit must be accompanied by a message that tell other users what has changed or what you wanted to do. So, it you can, avoid just saying "update" in that commit message. If you lack imagination, just name the part of the files you modified.

For shor messages, use the `git commit` command according to the following example:

```
git commit -m "I have explained hot to commit in git.md"
```

or, if you want to add all modified tracked files without using `git add`:

```
git commit -a -m "I have explained hot to commit in git.md"
```

<a name="branches"></a>
### Branches

Whenever several people work on the same projects, they are tempted to make their own changes or to develop the main projects without wanting to break it. Thus, branches exist to answer these needs.

A branch is a for of the main repository that contains modifications that are completely independant of the main repository and that don't interfere with it.

We saw, in the previous section that `git status` would tell us on which branch we are, we can also use `git branch. `git branch` will list all the branches that we have locally downloaded.

For instance we get :

```
* master
  tiago-branch
```

The star *\** symbol tells us that we are currently on the `master` branch.

To list all the branches that are linked to the online repository, we have to use the remote `-r` option:

```
git branch -r
```

It will return, for instance:

```
  origin/HEAD -> origin/master
  origin/dev_caradoc
  origin/master
  origin/tiago-branch
```

Here we see the apparition of the `dev_caradoc` branch that we didn't have before on our machine.

If you want to change of branch, use the `git checkout` command. For instance, to work on the `dev_caradoc` branch:

```
git checkout dev_caradoc
```

If you run `git branch` again, the star will be placed in front of `dev_caradoc`.

It is also possible to add a branch that exists online but not locally if you already know its name, by directly calling the `git checkout` function (so exactly like in the last example).

To create a new branch, the command is:

```
git checkout -b [name_of_your_new_branch]
```

Delete a branch on your local filesystem

```
git branch -d [name_of_your_branch]
```

<a name="merging_branches"></a>
### Meging branches and files


#### Adding specific files from a branch to the master branch

The main repository is `master` and we worked on a new feature on the `develop` branch. The question is: "How do I add the modifications to the master branch without having to solve all the merging conflicts on files that I don't care about?"

This can be easily done using the `git checkout` command.

1. Checkout the `develop` branch and save the local path from the repository root folder in a text editor (*path1 path2 path3*).
2. Checkout the `master` branch and then call the `git checkout`command as follows:

```
git checkout develop path1 path2 path3
```
Then if you do `git status`, you sell that the file are in the `master` branch commit list. And it is done.

3. Finally, run `git commit -m` for merging the modifications to the specific files or to add the new files to the `master` branch.


<a name="revert_commit"></a>
### Revert or checkout a commit

*TODO*

### Undo almost anything

**Undo modifications to a single file**

```
git checkout -- <bad filename>
```

It restores the state of the file from the top of the HEAD.

**Reset "local" changes**

`git reset <last good SHA>` or `git reset --hard <last good SHA>`

**Fix last commit message**

`git commit --amend`

**Detailed explanation of the above commands**

[See this awesome tutotrial](https://github.blog/2015-06-08-how-to-undo-almost-anything-with-git/)

<a name="remove_file_hist"></a>
### Remove a file from all repo history

See tutorial here:

[https://oscaraperez.com/2014/10/17/purging-files-from-git-history.html](https://oscaraperez.com/2014/10/17/purging-files-from-git-history.html)

Commands are:

```
git filter-branch --force --index-filter 'git rm -r --cached --ignore-unmatch path/to/target/from/repo/root' --prune-empty --tag-name-filter cat -- --all
rm -Rf .git/refs/original
rm -Rf .git/logs
git gc --aggressive --prune=all
git push origin --force --all
git push origin --force --tags
```

## Useful Commands

## Useful Softwares

- [SmartGit](https://www.syntevo.com/smartgit/) (when installing SmartGit, choose "Non commercial use" to use the software for free.)
