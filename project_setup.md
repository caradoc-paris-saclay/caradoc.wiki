# Getting Started

## Table of contents

1. [To the Reader](#intro)
2. [Jekyll](#jekyll)
3. [Git](#git)
4. [Autentification: Connecting to GitHub with SSH](#github_ssh)
	- [Linux & Mac OSX](#linux_max)
	- [Windows](#windows)
	- [Adding the public ssh key to Github](#add_ssh_key_github)
5. [SmartGit](#smartgit)
6. [First contribution](#first_contrib)
	- [Cloning the repository](#cloning_repo)
	- [Launching the website](#serving_website)
	- [Commit and Push](#commit_and_push)
7. [Going Further](#going_further)

<a name="intro"></a>
## To the Reader

This guide is for those who want to:

1. Launch the website locally on their machine (step **a**)
2. Edit the source code (steps **b**,**c** and **d**)

In this guide, we will show you how you to:

<ol type="a">
  <li>Install Jekyll</li>
  <li>Autentified yourself on Github using SSH</li>
  <li>Set up git to use this SSH configuration</li>
  <li>Install Smartgit to work with git</li>
</ol>

> For those not familiar with the above names here are some shot definitions:
> 
> - Jekyll: the static website generator used by Github Pages. It builds our website using our code.
> 
> - Git: a distributed version-control system. It allows to track all the modifications done to our source code and to undo them if they are bad. 
> 
> - Smartgit: a graphic interface with addons to simplify the Git workflow.
> 
> - GitHub: an online platform for sharing code and for working with Git.
> 
> - GitHub Pages: an extension of GitHub initially meant for publishing wikis and blogs. We use it to host our website source code.
> > The website domain name is provided by OVH (that we pay). We had to tell GitHub Pages through the project settings what domain name to use and we also configure OVH to redirect to the GitHub servers.
>  
> - SSH: an autentification software. It allows the exchange of crytographic keys between two machines in order to securely exchange data and to prevent identity theft. We use it to exchange data with the GitHub servers


<a name="jekyll"></a>
## Jekyll

*Jekyll* is the software used by *GitHub Pages* to build and publish our website. It is based on *Ruby on Rails*, the libraries are called *Gems*.

### Installation

Follow the steps proposed by the official Jekyll website. You will be asked to install **ruby** as well.

[Official Jekyll Installation Guides](https://jekyllrb.com/docs/installation/)

<a name="git"></a>
## Git

Git is used to track the modifications done to the project and to ecommunicate with the GitHub server hosting our code.

### Preliminary check

First **check if git is not already installed**. On Mac OSX and Linux machines, you can open a terminal and execute this code:

```bash
git version
```

If you read an answer like:

```
git version 2.26.2
```
Then Git is installed and you can move to the next section.

### Installation

We recommend you to follow this guide in order to install Git if it is missing on your machine:

[GitHub's official installation guide for Git](https://github.com/git-guides/install-git)

<a name="github_ssh"></a>
## Autentification: Connecting to GitHub with SSH

Working with SSH for a github project will make your life easier on the long run. 

Every time you exchange data with the server, you will need to enter your Github credentials unless you use SSH (like with `git pull` or `git push` for those who know git already). 

SSH is an autentification tool used to connect a local machine (your computer) to a remote machine (Github servers) without requiring you to enter you password.

<a name="linux_max"></a>
### Linux & Mac OSX

If you already have added an ssh key to you github.com account, then you can proceed directly to the sub-section [3) Clone repository](#clone_repo_linux_mac).

Steps :

1. [Check is `~/.ssh` exist](#check_ssh_linux_mac)
2. [Generate ssh key](#setup_ssh_linux_mac)
3. [Seting up an ssh config](#config_ssh_linux_mac)
4. [Link ssh keys with your Github account](#add_ssh_key_github)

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
The `chmod 700` command is to make sure that you are the owner of the folder and can access its content later using `git` or `ssh` commands.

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
You will be asked to enter a **passphrase**. This **passphrase** can be whaterver you want. To not forget it, we would recommend using your github password or you computer password. It is meant only to unlock the access to the ssh private key.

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
pbcopy < ~/.ssh/github_rsa_username.pub
```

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
ssh-add -K ~/.ssh/github_rsa_username

```

---
**SSH config file**

Then let's create a **config** file to make your life easier. This is particularly usefull if you have several ssh accounts (or will have other ssh accounts). Therefore, we will create a config specific for Github. Since we gave a special name to our ssh key pair, **this will also provide git with the knowledge of which key to use for the connection**. From experience, such config files are especially useful under Mac OSX.

First, let's make sure that a config file exists so that we write in it.

```
cd ~/.ssh
touch config # doesn't erase the file if it exsits
opent config # open a text editor
```


Now copy-paste the following lines and replace `your_user_name` with your actual github username, the same as the one used when you log in github.com. Also, replace `github_rsa_username` with the name of the file containing your private key. Then save and close the file.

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

```
Host *
 AddKeysToAgent yes
 UseKeychain yes
Host github.com
 HostName github.com
 User your_user_name
 IdentityFile ~/.ssh/github_rsa_username
```
> Technical notes
>
> 1) The `AddKeysToAgent`and `UseKeychain`are required to permanently add the the private keys to the ssh keychain manager between reboots.


> 2) `IgnoreUnknown UseKeychain` could be added to the **config** file to make a common config file between linux and Mac OSX.

**Now, go to the section [Add the public ssh key to Github](#add_ssh_key_github)**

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

Now, to add this public key to you Github account, go to the next section [Add the public ssh key to Github](#add_ssh_key_github).

<a name="add_ssh_key_github"></a>
### Adding the public ssh key to Github

Make sure you have followed the steps from the previous section (at least the end of step 2.)

1) In order to add the public key to your Github account follow this link :

[Github ssh user settings](https://github.com/settings/keys) 

The link should have taken you to the *SSH and GPG keys* menu of your github.com account.

2) Click on the link `New SSH Key`and paste the public key inside the **Key** box, add a **Title** (it can be the file name) and click on `Add SSH Key`.

 <img width="500px" src="./images/new_ssh_key_view.png">
 
Now, your machine and GitHub servers will be able to communicate via SSH.

**The setup is now over. Proceed to the next section, *Clone Repository*, if you have not cloned the repository yet.**

<a name="smartgit"></a>
## SmartGit

### Introduction

Working with Git from the command line is fun until you start dealing will all the merges and the going through the logs, in other word, in order to work with other people, we recommend you to use a graphic user interface (GUI). Here we recommend SmartGit.

### Installation

```diff
+ During the installation choose "non-commercial use" in order to use the software for free.
```

To download and install Smartgit follow this link:

[SmartGit Website](https://www.syntevo.com/smartgit/).


<a name="first_contrib"></a>
## First Contribution

In this section you will learn how to access the source code and how to share your modifications.

<a name="cloning_repo"></a>
### Cloning the repository

You can clone the repository directly from **SmartGit** or you can do it from the **terminal** using the following instructions.

#### With SmartGit

Open SmartGit, then from the menu **Repository** select **Clone**.

You will be asked the repository URL which is: `git@github.com:atacs-centralesupelec/caradoc.git`

Then follow the steps in the software.

#### Or with the Terminal 

First `cd` to the location where you want to import the repository. For instance we chose to clone the repository into the `Documents` folder:

```bash
cd ~/Documents
```

By default, the repository will be cloned in a folder called `caradoc`. If the name is ok for you, then just do:

```
git clone git@github.com:atacs-centralesupelec/caradoc.git
```

If you want to change the repository folder name, you can use:

```
git clone git@github.com:atacs-centralesupelec/caradoc.git folder_name
```

<a name="serving_website"></a>
### Launching the website

To launch a copy of the website locally on your machine (i.e. it is not the version published on GitHub but the one corresponding to the code on your machine) you will need only to run two commands:

```bash
bundle install
bundle exec jekyll serve
```

>`bundle install` is for downloading all the gems used by jekyll to build the website and do cool things.

>`bundle exec jekyll serve` is for building and the website and allowing you to see it locally on your machine.

> The modification are automatically incorporated in the local website while the the command `bundle exec jekyll serve` is running. 
> 
> To see the changes, first you have to save the modifications, then wait a few seconds, then refresh your browser. 

<a name="commit_and_push"></a>
### Commit and Push

To share your modifications, you will need to use the `git commit` and `git push` commands.

```diff
- Before we jump in using commit and push, read the whole text below to understand the consequences.
```

**TL;DR**

[Jump to Summary](#commit_push_summary)

#### Remark about the source code
The git project is split in paralell sub-projects called *branches* in git. Branches are folders containing alternative versions of the source code. The main branch is the `master` branch. It contains the code that is published on the internet. Other branches are for development of new features and can have any names except master. 

```diff
- Be careful when you modify the master branch!
```

#### Commit

```diff
+ Let's imagine that you have found something to change and that you have made sure
+ that this will not break the original website.
```

Committing your change will add to your local git logs the modifications that you have made. See commits like milestones or checkpoints. 

In order to execute `git` commands you must first `cd` into your project folder. For instance, if you have clonned the repository in the folder `caradoc` located in your `Documents`, use:

```bash
cd ~/Documents/caradoc
```

> Git command can be executed anywhere inside the project folder (i.e. `~/Documents/caradoc/sub_folder`). 

Then make sure that your have saved your changes in the files that you have modified.

To check fich files have been modified use:

```bash
git status
```

It will display the name of the branch and the files that have been modified.

To add files to the commit use:

```bash
git add file1 file2 ... fileN
```

Then to commit them


```bash
git commit -m "I have added a new feature for doing something"
```

> The `-m` option means `message` it is mandatory to add a message to your commit. This message is public and will show up in the logs.
> 
> If the files are already "tracked' by git, then you can use the option `-a` meaning `all` for adding all the modified files to the commit.
> 

#### Push

Now, the modifications only live on your machine. In order to share them, you have to send them to GitHub using:

```bash
git push
```

<a name="commit_push_summary"></a>
#### Summary

Workflow

```bash
git status
git add file1 file2
git commit -m "updated this feature"
git push
```

or, to **add all the modified tracked** files and commit:

```bash
git status
git commit -a -m "updated this feature"
git push
```

<a name="going_further"></a>
## Going Further

To go futher, explore the other sections on the wiki.

We strongly advise you to start with :

#### [Introduction](introduction)