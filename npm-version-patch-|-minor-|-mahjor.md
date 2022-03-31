
npm version patch
npm version minor
npm version major

npm publish

Mantener actualizado npm:
npm install -g npm


Hice este paquete! https://www.npmjs.com/package/liltanie-time
Usando get-time podés saber el día, mes y hora. Además en ciertas situaciones aparece una frase especial. Es solo una mini práctica, pero me hacía ilusión.


¿Para qué se usa el comando 'npm init -y'?
Para crear un archivo de configuracion vacio


LISTAR TODOS LOS PAQUETES:
npm list --all



Cuál es el comando que nos permite ver una auditoría en formato json?
npm audit --json

¿Cuál es el comando que nos permite publicar un paquete en npmjs.com?
npm publish
o
npm publish --access=public


INVESTIGAR DE NPM UNPUBLISH

¿Para qué nos sirve el flag --save?
Instala y agrega a las dependencias del archivo package.json








You can use git stash.

E.g.

git stash 
npm version patch 
git stash pop
This will reset your working directory temporarily (remove uncommitted changes). Then you can run npm version {major|minor|patch}. Afterwards, using git stash pop will re-apply your uncommitted changes to your working directory.

Tutorial: https://www.atlassian.com/git/tutorials/saving-changes/git-stash#stashing-your-work







VER TODO EL OUTPUT CUANDO USAMOS UN COMANDO NPM:  --d
npm run build --d


SETEAR USUARIO:
npm set init.author.name "example_user"

LISTAR DEPENDENCIAS GLOBALES INTALADAS:
 npm list -g --depth 0


Instalar ultima version de un paquete:
npm install json-server@latest


INSTALAR UNA DEPENDENCIA GLOBAL:
npm install -g nodemon



In addition, there are the complementary options --save-dev and --save-optional which save the package under devDependencies and optionalDependencies, respectively. This is useful when installing development-only packages, like grunt or your testing library.
 
It won't do anything if you don't have a package.json file. Start by running npm init to create one. Then calls to npm install --save or npm install --save-dev or npm install --save-optional will update the package.json to list your dependencies.




Leeer de esto
https://codehunter.cc/a/node.js/what-is-the-save-option-for-npm-install