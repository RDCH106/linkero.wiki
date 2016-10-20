# Editar Wiki

Para editar la wiki puede hacerlo directamente desde la sección wiki del proyecto [sección wiki del proyecto](https://github.com/RDCH106/linkero/wiki) usando markdown. También existe la posibilidad de descargar la wiki para editarla desde su equipo usando Git desde la siguiente dirección:

`https://github.com/RDCH106/linkero/linkero.wiki.git`

Los elementos markdown soportados por Gitlab son:

- [Gitlab Markdown Documentation](http://doc.gitlab.com/ce/markdown/markdown.html)

Tienes una guía básica para el uso de markdown en el siguiente enlace:

- [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

Si no quieres usar el editor markdown de Gitlab puede probar este editor online:

- [StackEdit](https://stackedit.io/)

Si prefieres trabajar desde tu PC puedes probar:

- [Windows](http://hipertextual.com/archivo/2014/01/editores-texto-markdown-windows/)
- [Linux](http://hipertextual.com/archivo/2013/12/editores-texto-markdown-linux/)

## ¿Por qué usar Markdown?

Se trata de un lenguaje fácil de aprender y ágil de usar, que permite generar documentos rápidamente. Adicionalmente existen multitud de herramientas para convertir ficheros Markdown a otros formatos como PDF, DOCX, HTML...

## Convertir fácilmente formatos con Pandoc

Pandoc es una navaja suiza que permite convertir de un formato markup a otro. Entra en la web principal para comprobar los formatos soportados:

- [http://pandoc.org](http://pandoc.org)

Existe una versión Online:

- [Pandoc Online](http://pandoc.org/try/)


Puedes descargar también he instalarlo para PC:

- [Descargar Pandoc (Windows-Linux-Mac)](https://github.com/jgm/pandoc/releases/latest)

También puedes usar CMake con pandoc:

- [CMake pandocology](https://github.com/vgonisanz/cmake-pandocology)
- [Ejemplo con submódulo](https://github.com/vgonisanz/cmake-pandocology-sample)

Tienes varios ejemplos de como usar pandoc en:

- [Ejemplos](http://pandoc.org/demos.html)


<!-- Dentro de este repositorio (http://ingran.es:8081/rdcelis/linkero.wiki.git) existe una carpeta **doc** que contiene archivos **docx** que pueden ser convertidos fácilmente con el siguiente comando:

`pandoc -s -f docx -t markdown [mi fichero.docx] -o [mi fichero.md]`

Adicionalmente si el documento tiene imágenes tendrás que obtener la carpeta **media** del documento docx siguiendo las instrucciones del siguiente enlace:

- [Obteniendo las imágenes originales de un documento Word .docx](http://rdch106.hol.es/tips/obteniendo-las-imagenes-originales-de-un-documento-word-docx/)

Este procedimiento es perfecto si se quiere añadir documentación escrita en Word a la Wiki del proyecto o incluso crear una documentación online -->
