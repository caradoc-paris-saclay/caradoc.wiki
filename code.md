# Working with Jekyll / HTML / CSS / Javascript


## Workflow

1. Make sure you are working on the right *git branch*
2. Start Jekyll `bundle exec jekyll serve`
3. Open the address return by the command in a web browser, it probably looks something like `Server address: http://127.0.0.1:4000/`
4. Use *Sublime* or your write IDE to change the content of the website.
5. Refresh your web browser to see the modifications (it up to 5 sec to refresh sometimes, Jekyll need to capture the modificaiton and rebuild the website in the `_site` folder).
6. Commit when you have finish to develop a feature. Reapeat step 4 to 6. Then `git push` your work to share it.


## Jekyll

Jekyll is only usefull to add some very high level features to the website (like `seo tags` or `sitemap`) and to build it.

It can be a good investment to look at what sorts of add-on we can use for the website.

Most of the time, we will refer to the Jekyll doc to know where to place our files to build the website properly.

One very important feature tht we use from *Jekyll* is the `front matter`.

[Jekyll Front Matter Doc](https://jekyllrb.com/docs/front-matter/)

The `Front Matter` is the text placed at the top of our `.html` files.

```
---
layout: page_event_en
title: CARaDOC
permalink: /
description: CARaDOC is a job fair for PhD Students and youg researchers built by the ATACS, the association of CentraleSupelec's PhD Students and Friends.
image : "{{ site.baseurl }}/assets/img/caradoc_logo.png"

---
```

It tells *Jekyll* which layout to chose for this page. The code below the front matter will be inserted where the `{{ content }}` marker is written in the layout file, here called `pagen_event_en(.html)`.


## CSS

### FrameWork: Bootstrap and SASS

`Bootsrap` is a CSS/JS library that contains a lot of predefined tools and functions meant to simplify web-dev.

`SASS` is like `CSS` with a bit of javascript. For instance in `SASS` it is possible to declare variables in order to re-use them accross the stylesheet. In order to add a `.scss` (SASS) file to the project, you have to link it by changing the extension into `.css`(instead of `.scss`), Jekyll will compile the `SASS` into a regular CSS for you.


### Understanding Selectivity

Selectivity is the order of priority of applications of CSS rules. Rules can be found here:

[https://www.w3schools.com/cssref/css_selectors.asp](https://www.w3schools.com/cssref/css_selectors.asp)

### Flex box

In order to tile horizontally or vertically content, one way to to this is to use `Flex boxes`. To align content within `flex boxes` one can use `justify-content` and `align-content`. `flex`  boxes use two perpendicular axes (minor and major axes), `justify-content` aligns items along the major direction and `align-content` along the minor axis.

The axis direction can be changed by using `flex-direction`.

For more information have a look at :

[This very good tutorial by Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox)

Or this one under the format of a cheat sheet.

[https://css-tricks.com/snippets/css/a-guide-to-flexbox/](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
