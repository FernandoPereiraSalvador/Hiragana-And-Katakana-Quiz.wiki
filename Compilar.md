### Compilar

Si deseas compilar el proyecto por ti mismo, sigue estos pasos. Ten en cuenta que el proyecto ya está compilado y disponible como un archivo ejecutable (.exe) para su uso directo.

1. Abre una terminal o línea de comandos.

2. Navega hasta la carpeta raíz del proyecto donde se encuentra el archivo `main.py`.

3. Ejecuta el siguiente comando para compilar el proyecto:

```bash
pyinstaller --add-data "imagenes;imagenes" --add-data "datos;datos" main.py
```

Este comando utilizará [PyInstaller](https://www.pyinstaller.org/) para crear un archivo ejecutable a partir de main.py. Asegúrate de que todas las imágenes y datos necesarios se encuentren en las carpetas imagenes y datos dentro de la carpeta raíz del proyecto.

Una vez que se complete la compilación, encontrarás el archivo ejecutable en la carpeta dist dentro de la carpeta raíz del proyecto. Puedes ejecutar el programa desde allí.