## Como utilizar IPython Notebook ##

Lo primero que debemos tener claro es que la interacción con IPython Notebook
se hace a través de un navegador de internet (chrome, firefox, edge, etc.).
Existen 2 modalidades:
1. **Pasiva**: el sitio www.github.com donde se encuentran almacenados los ipython notebooks
permite mostrar los notebooks, pero sin poder ejecutar el codigo.
1. **Activa**: descargar el repositorio ipynb_para_docencia y ejecutar localmente los archivos.
Esto nos permite ejecutar, alterar y crear codigo, y es la modalidad de aprendizaje recomendado.

*Para aprender necesitamos cumplir los desafios y escribir nuestro propio codigo, por lo que recomendamos
utilizar el aprendizaje activo.*

### Utilizacion Pasiva ###
Basta con tener el link del jupyter notebook, por ejemplo, [link 1](01_python_tipos_basico/python_basico.ipynb) o [link 2](02_python_strings/strings.ipynb). El navegador abrira la pagina respectiva y
podremos acceder al contenido, pero sin poder modificarlo ni ejecutar el codigo.

**No es necesario tener instalado jupyter y ni descargar el notebook. Todo se hace online.**

### Utilizacion Activa ###
IPython Notebook monta una especie de "servidor web" que se crea localmente
en la máquina con el que podemos visualizar, crear y trabajar
todos nuestros archivos IPython Notebook.

**Es necesario tener instalado jupyter y descargar el notebook. Todo se hace en local y offline.**

Para descargar los notebooks, es posible:
1. Descargar el zip, descomprimirlo y abrir los archivos con jupyter notebooks.
2. Clonar el repositorio utilizando git:
`git clone https://github.com/usantamaria/ipynb_para_docencia.git`

Para iniciar IPython Notebook es necesario situarse en la carpeta donde
se encuentra el notebook, y ejecutar en la consola:

```bash
$ jupyter notebook
```

Esto abrira jupyter noteboook, y solo sera necesario pinchar en el notebook,
estando todo listo para aprender.
