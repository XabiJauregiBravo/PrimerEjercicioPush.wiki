# Wiki GitHub Ejercicio 3

Explora cómo se utiliza el lenguaje Markdown. Para ello crea una página en la wiki donde utilices la sintaxis básica (encabezados, listas, tablas, código...)

# **Comandos Básicos**

En nuestro caso utilizaremos el editor de texto nano

para crear un **.txt** lo único que deberemos hacer es poner _nano "nombrearchivo.txt"_
y haríamos lo mismo con otros tipos de archivos.

* ## Git config --global user.name "nombre" y  Git config --global user.email "email"

Aquí configuramos nuestro nombre y nuestro email para tener constancia de quien hace los cambios.

* ##  Git init

Necesitamos _git init_ para inicializar y crear nuestro repositorio, debemos asegurarnos en que carpeta queremos hacerlo y después automáticamente estaremos en la rama Master.
* ###Git commit -m "mensaje"
Nos sirve para agregar cambios que hayamos hecho en nuestro repositorio y podremos ponerle el nombre que queramos

* ## Git add 

Con este comando podremos agregar los archivos al ultimo commit realizado.<br>
Podemos usar _add._ para añadir todo.

* ## Comandos ls y cd
 
Con **_ls_** veremos las diferentes carpetas y archivos que tenemos dentro de una carpeta que nosotros elijamos por ejemplo _ls MisDocumentos/Carpeta1_ veríamos los archivos y carpetas dentro de Carpeta1.

Con **_cd_** podemos movernos entre carpetas, un ejemplo de uso es cuando utilizamos _Git clone_ y tenemos que movernos dentro de la carpeta descargada.
Simplemente introducimos cd y el nombre de la carpeta que nosotros queramos. Ejemplo: _cd MisDocumentos/Carpeta2_ y con esto ya estaríamos dentro de Carpeta2

* ## Git status

_Git status_ nos sirve para saber que archivos no se han subido al staging area y como vamos respecto a la rama master, nos aparecerán en rojo los que no estén subidos.

* ## Git branch "nombrerama"

Con este comando podemos crear ramas  y darle un nombre, son muy útiles para trabajar sin modificar directamente el repositorio principal.

* ## Git checkout "nombrerama"

Con este comando podremos cambiar de rama en rama para trabajar en la que queramos.

* ## Git branch -d "nombrerama"

Con este comando podemos eliminar una rama que ya no vayamos a utilizar.

* ## Git merge "nombreramaafusionar"

Esto sirve para unir dos ramas cuando queramos fusionar un trabajo, 
Git nos avisara si hay algún problemas y solo tendremos que decirle como queremos los cambios.

* ## Git push "nombrerepositorio" "nombrerama"

Este comando sirve para llevar tu repositorio remoto a github.

* ## Git pull "url github"

Con este comando git combina las ramas local con la remotas.

* ## Git clone "url github"

Con git clone lo que haremos será descargar nuestro repositorio de Github, esto es muy útil para trabajar con más gente, para usarlo deberemos introducir _git clone y la url del proyecto de github_.

* ## Git fetch

_Git fetch_ sirve para descargar commits, documentos de tu repositorio remoto a tu repositorio local.

* ## Git log 

_Git log_ nos sirve para saber el estado de nuestro repositorio, si queremos un resumen más corto, deberemos usar _git log --oneline_.

* ## Git .gitignore
Con este comando le decimos a **github** que ignore los archivos que nosotros deseemos, los archivos que deseemos eliminar tendremos que añadirlos al _.gitignore_ después de crearlo.

* ## git reset soft, mixed y hard

...
