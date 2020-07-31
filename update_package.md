# Update packages - github dependabot

## Simplest approach

Accept the pull request proposed by github's dependabot.

For this got to `Pull Request` and accepte the pull requests.

## What needs to be updated ?

### Website

- css libraries
- javascript libraries

### Jekyll
- gems (used by jekyll)

### Firebase / Firestore
- javscript npm libraries used by firebase

## How to update them yourself

### Website

1) Check the content of the header.html footer.html files 

2) Make sure the new libraries won't break the old code by using `bundle exec jekyll serve` before committing to the repo.

### Jekyll

0) Make sure your version of ruby is up to date 

> on mac use `brew update ruby` and make sure that the homebrew version ruby is at the begining of your PATH)

1) Go to the root of the git folder and run:

`bundle update`

### Firebase / Firestore

```
npm install -g npm # update npm
cd firebase/functions
npm upgrade
cd ../../firestore
npm upgrade

```