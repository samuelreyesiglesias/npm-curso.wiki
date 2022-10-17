
![PNG](https://user-images.githubusercontent.com/51006648/196262035-eadf9efc-5bcc-4f7d-85aa-5ac17d7e6582.png)


**Welcome to the npm-curso wiki!**

Hola, quiero compartir contigo lo que he aprendido acerca de esta interesante herramienta
que estoy muy seguro te permitirá llevar un mejor control de tu codigo fuente de tus proyectos.

Pero antes de comenzar, te preguntarás ¿Qué significa NPM, y para que sirve?
Bueno, Npm Son las siglas de Node Package Manager, o Administrador de Paquetes Node.

Es una herramienta que como su nombre lo indica nos permite, crear proyectos, administrarlos y 
subirlos al sitio oficial de Npm.

El sitio oficial de npm es npmjs.com en este sitio podemos ver la documentacion oficial,
y asimismo podemos crear nuestra propia cuenta, en la cual nos registramos de forma gratuita.

Npm Node Package Manager nos provee la posibilidad de utilizar módulos de codigo fuente que han sido creados
por otros programadores o asimismo podemos ir definiendo nuestros propios modulos o paquetes de codigo
que podemos publicar en el sitio de npm.

Para instalar node se debe hacer desde su sitio oficial: nodejs.org

Existen 2 versiones de node que podemos instalar: 1.) LTS Long Term Support o Soporte a Largo Plazo 2.) CURRENT , es la version mas actual que incluye todos los modulos npm a la fecha de descarga

Descargamos la version que necesitemos y la intalamos , usualmente en disco c:// en la carpeta programs, si utilizamos windows.

El mismo programa agrega a PATH la ruta para poder usar npm en las lineas de comando.

Para verificar que se instalo correctamente utilizamos el siguiente comando nos sirve para ver la version que hemos instalado de node: npm -v

Si deseamos verificar si hay actualizaciones pendientes de version, podemos utilizar el siguiente comando: npm install -g npm@latest

Si tu utilizas sistema operativo mac se tiene que descargar npm desde el sitio oficial nodejs.org

El siguiente comando nos sirve para crear archivo package.json contiene toda la informacion de nuestro proyecto npm init

El siguiente hace lo mismo pero lo hace con valores vacios que posteriormente podemos modificar. npm init -y npm init -yes

Los 2 comandos anteriores ambos funcionan o tienen el mismo efecto

Los siguientes datos se deben asignar como lo hacemos en git, pero mencionar que son datos opciones, no obligatorios:

npm set init.author.email
npm set init.author.name npm set init.author.license

La importancia de iniciar un proyecto, cada vez que se crea app.

Configuracion con datos , importantes

Crear carpeta del proyecto, por ejemplo para crear un modulo.

Recapitulando, pasos para iniciar nuestro proyecto:

0.) Crear directorio mkdir jsnpm

1.) Lo primero git init, sin importar la plataforma para que viva en un repositorio de forma local

2.) segundo npm init

Te pide un nombre: (jsnpm) la version: descripcion: crear un pack para node entry point: (index.js) src/index.js punto de entrada de nuestro proyecto test command: pudeen quedar vacios al inicio, son para pruebas git repository: vacio al comienzo keywords: javascript,node,package author: samuel reyes samuel.reyes@grupolorena.com.sv lisence: mit

Puedes verificar diversas licencias de software en el siguiente enlace: https://es.wikipedia.org/wiki/Licencia_de_software

Para abrir un archivo en una carpeta, si tienes instalado el editor de codigo de visual studio code: code .

Pero sino tienes instalado code, puedes abrir el archivo con el editor de codigo que tu tengas instalado.

La segunda alternativa para iniciar nuestro proyecto es crear una configuracion de proyecto vacia: 1.) npm init -y o npm init -yes

Esto nos creara un archivo json con las configuraciones necesarias de nuestro proyecto, aunque en este caso dejará todos los campos en blanco, para que posteriormente podamos modificar estos datos.

Configuracion de datos necesarios para utilizar node., mencionar nuevamente que esto es opcional, no obligatorio:

npm set init.author.email "s@gmail.com" npm set init.author.name "samuel" npm set init.license "MIT"

Gracias por leer este documento, ATT. Samuel Reyes, -Software Developer-