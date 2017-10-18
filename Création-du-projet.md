# Création du projet
Ref [continuous-integration-angular-firebase-travisci](https://houssein.me/continuous-integration-angular-firebase-travisci)
```bash
npm install -g @angular/cli
ng new generic-viewer --style=sass --routing
cd generic-viewer
```
# Ajout de firebase
Ref: [stories include angularfire](https://github.com/angular/angular-cli/wiki/stories-include-angularfire)
```bash
npm install --save angularfire2 firebase
```
# Ajout du projet dans github
```bash
git remote add origin https://github.com/jpoyard/generic-viewer.git
```
# Ajout de firebase-tools

# Mise en place de Travis CI

## Mise en place des tests
[Running Travis CI Unit Tests Using Google Chrome](http://blog.500tech.com/setting-up-travis-ci-to-run-tests-on-latest-google-chrome-version/)

# Mise à jour de la version 
```bash
npm version patch -m "Upgrade to %s"
```
# Mise en place de la Progressive Web App (PWA)
Ref [progressive-angular-applications](https://houssein.me/progressive-angular-applications)
Ref [progressive-web-apps](https://developers.google.com/web/progressive-web-apps/)

## Add service worker pre-cache

## Pas de javascript au chargement - noscript tag --> angular universal

## Application mobile : manifest.json

## Génération automatique des icones

## faire une release 
```bash
npm install -g release, puis release
```
# Angular Material
## Mise en place des fonts awesome : https://github.com/angular/angular-cli/wiki/stories-include-font-awesome
## Mise en place de Angular Material : https://github.com/angular/angular-cli/wiki/stories-include-angular-material
 * https://alligator.io/angular/angular-material-2/
  - npm install --save hammerjs
  - in angular cli conf : "../node_modules/hammerjs/hammer.min.js"
 * les icones font-awesome : <md-icon fontSet="fa" fontIcon="fa-check"></md-icon>
## angular flex : https://github.com/angular/angular-cli/wiki/stories-include-angular-flex

## Ajout des badges contenant l'état de l'application : https://badge.fury.io et https://api.travis-ci.org

# Lazy loading
[lazy-loading-content-with-angular-cli](https://keathmilligan.net/lazy-loading-content-with-angular-cli/)

# Shared module
[shared-modules-di](https://angular-2-training-book.rangle.io/handout/modules/shared-modules-di.html)

# Use of firebase for authentification

https://github.com/angular/angularfire2
https://github.com/angular/angularfire2/blob/master/docs/Auth-with-Ionic3-Angular4.md

# Setup @NgModule

# Logger
https://www.npmjs.com/package/angular2-logger