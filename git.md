# Git

## Table of contents

1. [Downloading the *CARaDOC* repository](#downloading_repo)
2. [Working with ssh](#working_ssh)
 - [Linux & Mac OSX](#linux_max)
 - [Windows](#windows)
 - [Adding the public ssh key to Github](adding_ssh_github)
 - [Switching from HTML to SSH](#switching_html_ssh)
3. [Git: How to](#how_to)
 - [Status and commits](#status_commits)
 - [Branches](#branches)
 - [Merging Branches](#merging_branches)
 - [Revert commits](#revert_commit)


<a name="downloading_repo"></a>
## Downloading the *CARaDOC* repository
```
git clone git@github.com:atacs-centralesupelec/caradoc.git
```

<a name="working_ssh"></a>
## Working with ssh

<a name="linux_max"></a>
### Linux & Mac OSX

If you already have added an ssh key to you github.com account, then you can proceed directly to the sub-section [3) Clone repository](#clone_repo_linux_mac).

Steps :

1. [Check is `~/.ssh` exist](#check_ssh_linux_mac)
2. [Generate and link ssh keys with your Github account](#setup_ssh_linux_mac)
3. [Seting up an ssh config](#config_ssh_linux_mac)
4. [Clone repository](#clone_repo_linux_mac)

<a name="check_ssh_linux_mac"></a>
**1) Check is `~/.ssh` exist**

Check if you have an `~/.ssh` folder:

```
cd ~/.ssh
```

If it returns the message:

`cd: .ssh: No such file or directory`

Then proceed to create one using the following commands :

```
mkdir ~/.ssh
chmod 700 ~/.ssh
```

<a name="setup_ssh_linux_mac"></a>
**2) Generate and link ssh keys with your Github account**

First, got to your ssh folder:

```
cd ~/.ssh
```

Then let's create a private/public ssh key pair using the rsa encryption:

```
# replace username by your Github username
# this is just a naming convention for your machine
ssh-keygen -t rsa -b 4096 -f github_rsa_username
```
You will be asked to enter a *passphrase*. This *passphrase* is independent of your Gihub account and of you computer login password. It is meant only to unlock the access to the ssh private key.

Now you should have a couple of ssh keys:

```
ls | grep "github_rsa"
> github_rsa_username	
> github_rsa_username.pub
```

The `github_rsa_username.pub` is the public key that you will copy and add to your Github account. The other file is your private key and you should never copy it to your clipboard (like when you do `ctrl+c` or call the function `pbcopy`).

Now, let's copy the public key to your clipboard and let's add it to your github.com account.

To copy to the clipboard, you can either open the public key file in a graphic text editor, or use the following command if `pbcopy`is installed :

```
pbcopy < ~/.ssh/github_rsa_username
```

Now, go to the section [Add the public ssh key to Github](#adding_ssh_github) before proceeding to the next session.

<a name="config_ssh_linux_mac"></a>
**3) Setting up an ssh config for the project**

Here, we will try to make our life easier so that we don't have to specify all the time our git username nor have to enter our ssh passphrase when we push to Github.

--
**Passphrase**

Let's add a reference to our ssh private key to the `ssh-agent`.

First we need to start the `ssh-agent`.

```
# start the ssh-agent in the background
$ eval $(ssh-agent -s)
```

Then we add the key to the agent.

On **Linux**

```
ssh-add ~/.ssh/github_rsa_username
```

On **Max OSX**

```
ssh-add -K ssh-add ~/.ssh/github_rsa_username

```

---
**SSH config file**

Then let's create a **config** file to make your life easier. This is particularly usefull if you have several ssh account (or will have other ssh account). Therefore, we will create a config specific for Github. Since we gave a special name to our ssh key pair, this will also provide git with the knowledge of which key to use for the connection. From experience, such config files are especially useful under Mac OSX.

First, let's make sure that a config file exists.

```
cd ~/.ssh
touch config # doesn't erase the file if it exsits
opent config # open a text editor
```


Now copy-paste the following lines and replace `your_user_name` with your actual github username, the same as the one used when you log in github.com. Also, replace `github_rsa_username` with the name of the file containing your private key:

On **Linux**

```
Host *
 AddKeysToAgent yes
Host github.com
 HostName github.com
 User your_user_name
 IdentityFile ~/.ssh/github_rsa_username
```

On **Max OSX**

The `AddKeysToAgent`and `UseKeychain`are required to permanently add the the private keys to the ssh keychain manager between reboots.

```
Host *
 AddKeysToAgent yes
 UseKeychain yes
Host github.com
 HostName github.com
 User your_user_name
 IdentityFile ~/.ssh/github_rsa_username
```

Note: `IgnoreUnknown UseKeychain` could be added to the **config** file to make a common config file between linux and Mac OSX.

<a name="clone_repo_linux_mac"></a>
***4) Clone repository***

You can clone the repository directly from SmartGit or do it from the terminal using the following instructions.

First `cd` to the location where you want to import the repository.

Then, just do:

```
git clone git@github.com:atacs-centralesupelec/caradoc.git
```

If you want to change the repository folder name, you can use:

```
git clone git@github.com:atacs-centralesupelec/caradoc.git folder_name
```

<a name="windows"></a>
### Windows

Steps:

1. [Check if PuTTY is installed](#check_putty)
2. [Generate and link ssh keys with your Github account](#setup_ssh_windows)
3. [Clone repository](#clone_repo_windows)

<a name="check_putty"></a>
**1) Check if PuTTY is installed**

Go to Windows `Start menu → All Programs → PuTTY`.

It it is not installed, you can find it here:

[Download PuTTY](https://www.putty.org)

Choose the "MSI (‘Windows Installer’)" with the bit version that correspond to your computer (should be 64-bit for year > 2019).

<a name="setup_ssh_windows"></a>
**2) Generate and link ssh keys with your Github account**

Go to Windows `Start menu → All Programs → PuTTY→ PuTTYgen`

Then set the parameters to `rsa` and change the number of bits to `4096`. See on the following picture where you need to make the modifications.

![](./images/puttygen_settings.png)

Then click on `Generate`.

When you get to the following window, set you `passphrase`. This `passphrase` is independent of your Gihub account and of you computer login password. It is meant only to unlock the access to the ssh private key. Then you should save your `public key` and `private key` using the two buttons on the window. For your information, the public key, can be later regenerated by loading the private key (by clicking Load).

![](./images/puttygen_after_generate.png)

Then select with your mouse the content inside the main box called `Public key for pasting into OpenSSH authorized_keys file:`. Then `right-click` to open a drop down menu and select `copy`.

Now, to add this public key to you Github account, go to the next section [Add the public ssh key to Github](#adding_ssh_github).

<a name="clone_repo_windows"></a>
**3) Clone repository**

Directly clone the repository from [SmartGit](https://www.syntevo.com/smartgit/).

<a name="adding_ssh_github"></a>
### Adding the public ssh key to Github

Make sure you have followed the steps from the previous section (at least the end of step 2.)

1) In order to add the public key to your Github account follow this link :

[Github ssh user settings](Then go to https://github.com/settings/keys) 

The link should have taken you to the *SSH and GPG keys* menu of your github.com account.

2) Click on the link `New SSH Key`and paste the public key inside the **Key** box, add a **Title** (it can be the file name) and click on `Add SSH Key`.
 
And it is done.

Links to :

- [Linux and Mac OSX  - Step 3: "Seting up an ssh config"](#config_ssh_linux_mac)
- [Windows - Step 3: "Clone repository"](#clone_repo_windows)

<a name="switching_html_ssh"></a>
### Switching from HTML to SSH

We assume that you already have an ssh-key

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

## Useful Commands

## Useful Softwares

- [SmartGit](https://www.syntevo.com/smartgit/)