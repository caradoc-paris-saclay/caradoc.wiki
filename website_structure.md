# Website Structure

<a name="top"></a>
## Table of contents (TOC)

1.[Content of the root folder:](#root_folder)

- [.gitignore](#gitignore)
- [_config.yml](#config_yml)
- [_includes](#includes)
- [_layout](#layout)
- [_site](#site)
- [assets](#assets)
- [CNAM](#cnam)
- [Gemfile](#gemfile)
- [robots.txt](#robots)
- [scrips](#scripts)

2.[Website Content](#website_content)

- [Desktop vs Small Screens](#desktop_small_screens)
- [Registration](#registration)
- [Useful information](#useful_information)
- [Contact](#contact)


<a name="root_folder"></a>
## Content of the root folder ([Go to TOC](#top))
The root folder contains the following backbone structure that complies with *Jekyll* requirements:

```
.gitignore
_config.yml
_includes
_layouts
_site
assets
CNAM
Gemfile
robots.txt
scripts
```

All the folders with an uderscore are special folders parsed and interpreted by Jekyll.

<a name="gitignore"></a>
### .gitignore

The file contains all the exclusion rules to commit only what we want and leave the rest locally.

<a name="config_yml"></a>
### _config.yml

It is the configuration file for *Jekyll* we write in it all the plugins we need like `jekyll-seo-tag` for instance to enable Search engine Optimization. 

It is important to make sure that the parameters and plugins we use are compatible with *GitHub Pages*.

<a name="includes"></a>
### _includes

This folder contains all the files that will be used for the building of the layouts in the `_layout` folder.

All the CSS and JS imports are managed through the files of this folder.

So far, the files exists in two flavors, one for French and one for English.

This is also where we define the website navigation bar.

The core of the website in stored in the `assets` folder.

<a name="layout"></a>
### _layout

Jekyll uses templates to build the website. This folder contains skeletons of each pages.

When we build an html page in the `assets` folder, we specify at the top which layout to use. Then *Jekyll* will add the right `head`, `header`, `foot` and `footer`.

Again, the files exists in two flavors, one for French and one for English.

<a name="site"></a>
### _site

This is where Jekyll build the website. When we use the command `bundle exec jekyll serve` this is what we see on the web borwser.

This folder is only used locally. *GitHub Pages* builds its own version of *_site* on their servers.

<a name="assets"></a>
### assets

Sub structure:

```
companies
css
doc
en
favicons
fonts
fr
img
js
```

This where we store the core of the website.

- The HTML pages are distributed between the `fr` and `en` subdirectories.

- The images are in `img`.

- Dowloadable content is placed in `doc`.

- CSS files are in `css` and JavaScript files in `js`

**\*\*WARNING\*\* : Some CSS and JS files are imported from online servers and are not present in the `assets` folder.**

For instance we use the CSS/JS `Boostrap` library. To learn how to use it see:

[Bootstrap Library](https://getbootstrap.com)

<a name="cnam"></a>
### CNAM
This file is used for DNS purposes. It helps search engines to reference the website by exposing its URL.

<a name="gemfile"></a>
### Gemfile

A *Ruby* configuration files. It is used to install *Jekyll* libraries called *Gems* because they are written in *Ruby*.

<a name="robots"></a>
### robots.txt

A standard files for website. It tells the search engine web crawlers what to index and what to not index.

<a name="scripts"></a>
### scrips

A folder for helper scrips meant to be run locally. It can be used to programitacally update the `assets` folder for instance. But then, each execution will need to be committed and pushed.

Try to see if you can solve you automated tasks using CSS or JS instead.

<a name="website_content"></a>
## Website Content ([Go to TOC](#top))


The section on the project content tells you where to apply your modifications.

Now we can talk about what we want to see on the website.

<a name="desktop_small_screens"></a>
### Desktop vs Small Screens (Smarphones, Tablets)

Whenever developping the website, always thing about how it will look like on a smartphone. A classic exemplane is the navigation bar. On a Desktop, we want it to be expanded and large. On a smartphone, we want it compact and collapsable.

<a name="registration"></a>
### Registration

We use a tier website for processing registration. Doing it ourselves would require to store sensitive informations on GitHub about the regisrees. It is technically feasible to save data using JS on GitHub but is it bad option privacy-wise.

The registration portal can be embeded in our website directly.

It is important to make the registration process sequential and to only have one way to start it and to finish it. Avoid at all cost forking. For instance we need our participants to register on both our platform and ADUM, then propose the ADUM link at the end of the registration process (better, make it appear condionnaly on the data provided by the applicant).

<a name="useful_information"></a>
### Useful information

We can embed a google map view of the venue as well a map. Make sure the directions are clear and thorough (bus/metro/car/pedestrian).

<a name="contact"></a>
### Contact

A simple way to receive customers. A form that is sent to us thanks to *GitHub* servers or a link to a `mailto:contact@caradoc-paris-saclay.fr`.