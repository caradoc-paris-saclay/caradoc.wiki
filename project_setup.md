# Getting Started

## Table of contents

1. [To the Reader](#intro)
2. [Jekyll](#jekyll)
3. [Git](#git)
4. [Setting up git environment](#git_env)
 - [Linux & Mac OSX](#linux_max)
 - [Windows](#windows)
 - [Adding the public ssh key to Github](#adding_ssh_github)
 - [Switching from HTML to SSH](#switching_html_ssh)

<a name="intro"></a>
## To the Reader

This guide is for those who want to:

1. Launch the website locally on their machine (step **a**)
2. Edit the source code (steps **b**,**c** and **d**)

In this guide, we will show you how you to:

<ol type="a">
  <li>Install Jekyll</li>
  <li>Install Git</li>
  <li>Autentified yourself on Github using SSH</li>
  <li>Install Smartgit</li>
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

### Usage

You will need only to run two commands:

```bash
bundle install
bundle exec jekyll serve
```

`bundle install` is for downloading all the gems used by jekyll to build the website and do cool things.

`bundle exec jekyll serve` is for building and the website and allowing you to see it locally on your machine.

> The modification are automatically incorporated in the local website while the the command `bundle exec jekyll serve` is running. 
> 
> To see the changes, first you have to save the modifications, then wait a few seconds, then refresh your browser. 

## Git

### Installation