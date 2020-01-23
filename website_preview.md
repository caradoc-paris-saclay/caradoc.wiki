## Website preview in social media

### Goal

When the website in social media, often a picture and a text from the website is shared. In order to make it loog good, we have to set it up properly.

### Note

All main social media use [The Open Graph protocol](https://ogp.me).

It consists in incerting certain meta tags in the head of our html pages. 

### Files concerned

- `_include/head.html`

### `_include/head.html`

```
<meta prefix="og: http://ogp.me/ns#" property="og:type" content="website" />
<meta name="title" prefix="og: http://ogp.me/ns#" property="og:title" content="CARaDOC"/>
<meta name="image" prefix="og: http://ogp.me/ns#" property="og:image" content="https://www.caradoc-paris-saclay.fr{{ site.baseurl }}{% link assets/favicons/website_preview.png %}"/>
<meta name="description" prefix="og: http://ogp.me/ns#" property="og:description" content="CARaDOC is a job fair for PhD Students and youg researchers of Paris-Saclay built by ATACS, the association of CentraleSupelec’s PhD Students and Friends"/>
<meta name="url" prefix="og: http://ogp.me/ns#" property="og:url" content="http://caradoc-paris-saclay.fr" />

```

### Tools for debugging

- Facebook: [https://developers.facebook.com/tools/debug/?locale=fr_FR](https://developers.facebook.com/tools/debug/?locale=fr_FR)

- LinkedIn: [https://www.linkedin.com/post-inspector/inspect/](https://www.linkedin.com/post-inspector/inspect/)

- Twitter: [https://cards-dev.twitter.com/validator](https://cards-dev.twitter.com/validator) (account required)