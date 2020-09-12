# Introduction

## Table of contents

1. [General Guidelines For Developers](#general_guidelines)
 - [How this website came to be](#how_came_to_be)
 - [What is the website made of?](#what_made_of)
 - [What tools to use for dev?](#dev_tools)
 - [How to add code and deliver it online?](#add_and_deliver)
 - [On the file sizes and page speed](#size_and_speed)
 - [Search Engine Optimization (SEO)](#seo)

<a name="general_guidelines"></a>
## General Guidelines For Developers

First of all, thank you for joining us in this exciting journey that is web development.

<a name="how_came_to_be"></a>
### How this website came to be (can be skipped)

Originally this project had been created out of an accident with a website-builder online service that refuses to give us back our data after a premium free trial session. Disgusted by their bad business manners and pushed by our trust in our capabilities to do better ourselves, we started building this website.

We found a great solution using github pages (free) and an internet dns service (paying for internet domain name).

Since then, CARaDOCKers are in charge of developing and maintaining the website.

<a name="what_made_of"></a>
### What is the website made of?

First of all, the three main languages for Web Dev are most likely:

- HTML
- CSS
- Javascript (JS)

However, since we are on GitHub, we also use Jekyll a Ruby On Rails software. It was thought as a way for bloggers to quickly write some text in Markdown files to fill their blog and not care about the rest. Jekyll would then take the markdown and tralsate it in a nice looking website, using the three languages above to make it readable by web browsers.

However, since we want to add nice features to our website, like animations, menus logos, documents, etc. we have added our own HTML, CSS and JS files to our Jekyll project and Jekyll is able to process it.

Jekyll is powerwful but sometimes not very smart. It expect a certain data structure in order to work. This structure is described in another wiki page:

[Tree structure of the website](website_structure)

<a name="dev_tools"></a>
### What tools to use for dev?

Normally, you would expect some all included software, where you would write your code and see the output. Here everything will be at the end displayed in web browsers, on computers, tablets or smartphones, and each combination of display and web browser is unique. So, the all in one solution doesn't exist (to my knowledge at least).

The way it works:
- write code in any text editor
- look at the results in several web browsers
- use web browser **inspector** to tweak small features before adding them to the source code

Maybe you know what works the best for you. Here are a few suggestions that can get you started.

For CSS, HTML and JS:

- *Sublime* text editor

You can easily add your entire project to *Sublime* by dropping the project folder in a new window of the editor. Then it is easy to search through the entire project to see where some pieces of code are placed.

- several web browsers (Opera, Chrome, Firefox)

In order to see what you do, to inspect elements and find out how to best target certain pieces of HTML code with the right CSS tags (#specificity).

For Git:

- command line to quickly add, pull, push and commit
- *SmartGit* to solve conflicts, merge and everything else

See for more information:

[Git - *How to* and best practice](git_how_to)

*TODO: Section on Smartgit because it saves lives*

<a name="add_and_deliver"></a>
### How to add code and deliver it online?

We use Git and SSH, either from the command line, or through a graphic interface (such as *SmartGit* or *GitHub Desktop*) to do it.

The idea, as for any collaborative project, is to keep a **master** branch clean. This **master** branch is set as the branch used by *GitHub* to create the website ([for more see the the official documentation](https://help.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)).

It means that if you have a fantastic new, revolutionary idea, **create your own branch** and then, when it is mature, merge it with the **master** branch. **Otherwise, the entire world will see a broken website!**

To set-up your SSH connection with github, we recommend that you have a look at this tutorial:

[Git - Installation](git_init)

To learn how to use git in the most effective and collaborative way, then, visite this page:

[Git - *How to* and best practice](git_how_to)

<a name="size_and_speed"></a>
### On the file sizes and page speed

**All the code your write in HTML, CSS, JS will be downloaded on the users' device in order to be interpreted.**

So the **golden rule** is: **keep it short**.

The four strategies implemented here are :

1. **Outsourcing** most of the code as possible, so that the webrowsers make request to different severs in paralell instead of sequentially poking the same adress. For this reason we use the CSS library *boostrap* and we use font types that can be downloaded from *Google*
2. Use **inheritance** as much as possible (especially in CSS)
3. **Remove** all the **dead code**
4. Use a tool called **uglyfy** to **compress the CSS and JS** in to compact versions (no white space, no line skips). They are not meant to be used for development, but for execution. The compact versions bear a name including `min` like `mycode.min.css` or `myfunction.min.js`.

<a name="seo"></a>
### Search Engine Optimization (SEO)

The goal of SEO is for us to appear on the top of any search results (at least 1st page) made through an internet search engine (like searching "Caradoc" on Google).

**The operations for SEO have to been done from scratch everytime we change the domain name. Also, it takes weeks to be effective worlwide.** For instance we went from `jred.fr` to `caradoc-paris-saclay.fr` and we had to redo and double check everything.

SEO relies on algorithms that are search engine specific. However, the rule of the thumb says the following :

1. Get as many website as possible to refer to your own website using hyperlinks
2. Make a website map to speed up the work of the indexing bots.
3. Go to the search engine company to register your website
4. Always refresh your knowledge on how to improve it

SEO requires to have a web owner account on the main search engine services that exist:

- Google
- Bing
- Yahoo
- Yandex

The account information are on the team google drive (CARaDOC2020>Website>SEO). 

```diff
- Do not create sharable link, and do not publish it on this wiki 
- (which is public) in order to keep the data private.
```

Those companies will then ask you to add some code with a public key in the `<head></head>` section of the website to prove that you are the owner (See the `_include/head.html` file) or at the website root. 

Finally, have a look at the *Jekyll* documentation on SEO, they offer to place a `{% seo %}` tag in the `<head></head>` to do the work for us. Since *GitHub Pages* uses *Jekyll* natively, it is very strongly recommended to follow their instructions. The tag is located in `_layout/default.html` and `_layout/default_en.html` files for instance).