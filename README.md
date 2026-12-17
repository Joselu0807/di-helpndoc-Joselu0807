# Manual de ayuda de GymFit Manager
En este repositorio he subido el manual de usuario que he hecho con **HelpNDoc** para **GymFit Manager** (versión 1.0) en la asignatura de Desarrollo de Interfaces (2.º DAM). Mi idea ha sido preparar una guía clara para que cualquiera que abra la aplicación por primera vez se aclare sin problemas, y dejarla exportada en varios formatos.

## Dónde puedes verlo

* **Online (GitHub Pages):** [Abrir mi manual de GymFit Manager](https://joselu0807.github.io/di-helpndoc-Joselu0807/)
* **En PDF:** [entrega/manual.pdf](entrega/manual.pdf)
* **En Markdown:** [markdown/](markdown/)
* **Proyecto original de HelpNDoc:** [ayuda/Ayuda_Joselu0807.hnd](ayuda/Ayuda_Joselu0807.hnd)

## Cómo lo he organizado

He dividido la ayuda en **8 temas** pensados para seguirse paso a paso: Introducción, Requisitos de instalación, Primeros pasos, Uso de la aplicación, Pantalla principal, Alta de socios, Preguntas frecuentes y Acerca de.

Para que me resulte más cómodo mantenerlo y sea fácil moverse por él, le he añadido:

* **Dos variables de biblioteca:** `NombreApp` (*GymFit Manager*) y `Version` (*1.0*), así si cambio algún dato no tengo que editarlo tema por tema.
* **5 enlaces internos** para saltar directamente entre apartados relacionados.
* **8 palabras clave** en el índice de búsqueda para localizar cada tema rápido.

## Qué he guardado en cada carpeta

* `ayuda/`: guardo el proyecto fuente de HelpNDoc (`Ayuda_Joselu0807.hnd`).
* `capturas/`: las capturas de pantalla propias que saqué de la aplicación para usarlas en la ayuda y aquí en el README.
* `docs/`: la versión HTML que tengo publicada en GitHub Pages (le añadí `index.html` y `.nojekyll` para que abra bien y cargue el menú lateral).
* `entrega/`: el manual que exporté en PDF (`manual.pdf`).
* `markdown/`: la exportación en Markdown que he ido actualizando conforme avanzaba con los temas.
* `README.md`: esta presentación.

## Capturas

Aquí dejo las capturas que he incluido en la documentación:

**Pantalla principal**
![Pantalla principal de GymFit Manager](capturas/principal.png)

**Alta de socios**
![Formulario de alta de socios](capturas/alta_socios.png)

**Confirmación y desplegable**
![Confirmación y desplegable de la aplicación](capturas/confirmacion_desplegable.png)