
npm version patch
npm version minor
npm version major

npm publish

Mantener actualizado npm:
npm install -g npm


Hice este paquete! https://www.npmjs.com/package/liltanie-time
Usando get-time podés saber el día, mes y hora. Además en ciertas situaciones aparece una frase especial. Es solo una mini práctica, pero me hacía ilusión.




You can use git stash.

E.g.

git stash 
npm version patch 
git stash pop
This will reset your working directory temporarily (remove uncommitted changes). Then you can run npm version {major|minor|patch}. Afterwards, using git stash pop will re-apply your uncommitted changes to your working directory.

Tutorial: https://www.atlassian.com/git/tutorials/saving-changes/git-stash#stashing-your-work












In addition, there are the complementary options --save-dev and --save-optional which save the package under devDependencies and optionalDependencies, respectively. This is useful when installing development-only packages, like grunt or your testing library.

It won't do anything if you don't have a package.json file. Start by running npm init to create one. Then calls to npm install --save or npm install --save-dev or npm install --save-optional will update the package.json to list your dependencies.




Leeer de esto
https://codehunter.cc/a/node.js/what-is-the-save-option-for-npm-install