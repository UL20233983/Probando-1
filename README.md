Prueba para EE1 de prog web

Crear repositorio en github:Inicia sesion -->Tus repositorios --> Nuevo --> Repositorio privado
Copiar enlace del repositorio
Descargar el Git extraer en carpeta

Ejecutar cmd de Git

cd #Ubicar Carpeta del proyecto en tu pc# 
dir

git config --global user.name "#colocar nombre#" 
git config --global user.email #coloccar correo#

Iniciar sesion --> Aceptar --> Si o Aceptar


git init
git status
git add .
git commit -m "#nombre commit#"
git remote add origin #enlace del repositorio#

Este de abajo es para subirlo:
git push -u origin master
manager--> selected   manager--> selected

#ARCHIVO SUBIDO#

Y si quieren enviar un nuevo avance (sin haber cerrado el cmd, sino repetir todo desde cd pero sin usar lo de git config):
git status
git add .
git commit -m "#nombre commit#"
git push -u origin master
...