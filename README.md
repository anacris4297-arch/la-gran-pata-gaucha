# La Gran Pata Gaucha

Sitio web desarrollado para La Gran Pata Gaucha, un emprendimiento gastronómico de Concepción del Uruguay, Entre Ríos, con 17 años de trayectoria.

## Descripción

La página presenta nuestros principales servicios y productos para eventos, como patas de ternera, bondiolas desmenuzadas, costillares, picadas, empanadas y salsas caseras.

## Tecnologías utilizadas

- HTML
- CSS
- Bootstrap 5
- Git y GitHub
- JavaScript
- JSON
## Estructura del proyecto

El proyecto se encuentra organizado en archivos
independientes para facilitar su mantenimiento,
actualización y escalabilidad.

### Archivos principales

- `index.html`: estructura y contenido principal del sitio.
- `style.css`: estilos, colores, tipografías y diseño responsive.
- `productos.js`: generación dinámica de las tarjetas de productos.
- `productos.json`: almacenamiento de los datos de los productos.
- `servicios.js`: generación dinámica de la sección de servicios.
- `servicios.json`: almacenamiento de la información de los servicios.
- `galeria.js`: carga dinámica de fotografías y funcionamiento del visor de imágenes.
- `galeria.json`: almacenamiento de las rutas de las fotografías.
- `formulario.js`: gestión del formulario de presupuestos, validaciones y envío de datos mediante WhatsApp.
- `README.md`: documentación técnica e historial de avances del proyecto.
- `.gitignore`: exclusión de archivos locales del repositorio de Git.

### Recursos multimedia

- `img/`: carpeta que contiene las imágenes y el video utilizados en el sitio web.
- `img/galeria/`: fotografías de productos y eventos del emprendimiento.

### Copias de seguridad

Se mantienen copias de seguridad locales excluidas
del repositorio mediante el archivo `.gitignore`.

## Secciones del sitio

- Inicio con video de presentación.
- Nosotros y nuestra historia.
- Catálogo dinámico de productos.
- Nuestros servicios.
- Galería fotográfica de eventos.
- Reseñas de clientes de Google.
- Formulario de solicitud de presupuestos.
- Contacto mediante WhatsApp.
- Pie de página con ubicación y redes sociales.

## Funcionalidades implementadas

- Menú de navegación adaptable a dispositivos móviles.
- Video de presentación del emprendimiento.
- Carruseles interactivos de imágenes.
- Catálogo de productos generado dinámicamente mediante JavaScript y JSON.
- Presentación dinámica de servicios con información desplegable.
- Galería fotográfica con ampliación y navegación entre imágenes.
- Integración de reseñas reales de Google mediante SociableKIT.
- Formulario de solicitud de presupuestos con validación de datos.
- Restricción de fechas anteriores al día actual.
- Envío de solicitudes de presupuesto mediante WhatsApp.
- Botones de consulta con mensajes personalizados.
- Botón flotante de WhatsApp.
- Enlaces a Instagram y Facebook.
- Diseño responsive para computadoras, tablets y celulares.
- Pie de página personalizado con información de contacto.

## Instrucciones para ejecutar el proyecto

1. Descargar o clonar el repositorio desde GitHub.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Instalar la extensión Live Server.
4. Abrir el archivo index.html.
5. Ejecutar el sitio mediante Live Server.
6. Visualizar la página en el navegador.

Se recomienda utilizar un servidor local para
permitir la carga de los archivos JSON mediante
la función fetch() de JavaScript.

Se requiere conexión a Internet para utilizar
los recursos externos de Bootstrap, las reseñas
de Google y los enlaces a WhatsApp y redes sociales.

## Autora

Ana Cristina Frocil  
Estudiante de Programación en TECLAB

## Objetivo del proyecto

Desarrollar un sitio web para La Gran Pata Gaucha que permita presentar el emprendimiento, sus productos y servicios gastronómicos, mejorar su presencia digital y facilitar el contacto con potenciales clientes.

## Estado del proyecto

El desarrollo funcional y visual del sitio web
se encuentra finalizado.

Actualmente, el proyecto está en la etapa de
revisión final, documentación técnica, pruebas
de funcionamiento y preparación de la entrega
de la Práctica Profesionalizante.

## Historial de avances

### 26/08/2026 - Inicio del proyecto

- Creación de la primera versión del sitio web de La Gran Pata Gaucha.
- Desarrollo de la estructura inicial con HTML.
- Incorporación de estilos CSS.
- Primeras mejoras en el diseño visual.

### 31/08/2026 - Incorporación de Bootstrap

- Incorporación de Bootstrap 5 al proyecto.
- Comienzo del uso de componentes y herramientas de Bootstrap para mejorar el diseño.

### 02/09/2026 - Carrusel de productos

- Incorporación de un carrusel de Bootstrap.
- Agregado de imágenes de productos al carrusel.
- Organización de la presentación visual de los productos.

### 03/09/2026 - Productos y tarjetas

- Incorporación de los principales productos de La Gran Pata Gaucha.
- Mejora del diseño de las tarjetas de productos.
- Organización del contenido y las imágenes.

### 08/09/2026 - Portada y diseño

- Incorporación del video de portada.
- Agregado de nuevos productos.
- Personalización del color de los botones.
- Mejoras generales en la presentación visual.

### 09/09/2026 - Presentación, logo y organización

- Incorporación del logo de La Gran Pata Gaucha.
- Mejora del encabezado y presentación de la marca.
- Mejoras en la sección "Nosotros".
- Ajuste del tamaño y alineación de las tarjetas de productos.
- Creación del archivo README.
- Registro y actualización de los cambios mediante Git y GitHub.

### 10/09/2026 - Documentación y organización del proyecto

- Ampliación y mejora del README.
- Incorporación del historial de avances del proyecto.
- Definición de próximos pasos.
- Planificación del uso de Trello para organizar las tareas del proyecto.

### 14/09/2026 - Desarrollo de la sección Servicios

- Se creó y diseñó la sección "Nuestros servicios".
- Se incorporó el servicio de catering para eventos sociales, empresariales y corporativos.
- Se incorporó el servicio de patas y perniles al horno de leña.
- Se incorporó el servicio de picadas y lunch.
- Se agregaron imágenes propias de eventos y productos.
- Se trabajó en títulos, descripciones y botones de consulta.
- Se utilizó una estructura alternada de imagen y texto para los servicios.

### 30/09/2026 - Incorporación de redes sociales
- Se incorporó la librería Bootstrap Icons para utilizar íconos de redes sociales.
- Se agregaron los íconos de Instagram y Facebook en el pie de página.
- Se configuraron los enlaces de las redes sociales para abrirse en una nueva pestaña.
- Se ajustaron el tamaño, la separación y el color de los íconos de redes sociales.
- Quedó pendiente revisar el acceso al enlace de Facebook.

### 14/10/2026 - Productos dinámicos con JSON y JavaScript

- Creación del archivo productos.json con 11 productos.
- Incorporación de JavaScript para generar las tarjetas de productos.
- Implementación de carruseles de imágenes en las tarjetas.
- Incorporación de botones de consulta por WhatsApp.
- Mejoras en la alineación y presentación de las tarjetas.
- Organización del proyecto y seguimiento de tareas mediante Trello.

### 20/10/2026 - Formulario de contacto
- Mejora estética del formulario de contacto, reutilizando estilos CSS existentes.
- Implementación del formulario de solicitud de presupuestos con envío de datos por WhatsApp.
- Ajustes de diseño responsive para mejorar la visualización en dispositivos móviles.
- Adaptación de imágenes, títulos y distribución de contenidos para pantallas pequeñas.

### 21/10/2026 - Menú de navegación responsive

- Implementación de un menú desplegable para dispositivos móviles utilizando Bootstrap 5.
- Incorporación del botón de navegación para mostrar y ocultar los enlaces.
- Ajuste de la alineación del menú mediante CSS, reutilizando estilos existentes.
- Pruebas de funcionamiento del menú abierto y cerrado en la vista móvil.

### 26/10/2026 - Mejoras en servicios y funcionalidades

- Corrección de errores en la estructura HTML, enlaces y rutas de imágenes.
- Incorporación del botón flotante de WhatsApp para facilitar las consultas.
- Incorporación del enlace "Servicios" al menú de navegación.
- Ajuste del botón principal de la portada para dirigir a la sección Productos.
- Incorporación del servicio de costillares de ternera y cerdo.
- Incorporación de menús especiales, incluyendo opciones vegetarianas y sin TACC mediante proveedor especializado.
- Incorporación del servicio de vajilla y mantelería con fotografía real de un evento.
- Reorganización de las imágenes y los textos de la sección Servicios.
- Incorporación del botón desplegable "+ Info" en Patas y perniles, utilizando Bootstrap 5.
- Pruebas de visualización y funcionamiento de la página en un celular real.
- Corrección de etiquetas HTML para mantener la estructura de la página.

### 03/11/2026 - Reorganización de la sección Servicios

- Creación de servicios.json con la información de los siete servicios.
- Creación de servicios.js para generar contenido dinámicamente.
- Implementación de fetch() para leer los datos del archivo JSON.
- Generación automática de imágenes, títulos y descripciones.
- Incorporación del botón "+ Info" con detalles desplegables mediante Bootstrap 5.
- Incorporación de botones de WhatsApp con mensajes personalizados.
- Conservación del diseño alternado de fotografías.
- Eliminación del código HTML repetido en index.html.
- Corrección de rutas de imágenes y etiquetas de cierre HTML.
- Pruebas visuales de los siete servicios en el navegador.

### 04/11/2026 - Desarrollo de la galería fotográfica

- Se creó la sección"Momentos que compartimos"para mostrar fotografías reales del emprendimiento.
- Se organizaron las imágenes en la carpeta img/galeria.
- Se crearon los archivos galeria.json y galeria.js.
- Se implementó la carga dinámica de fotografías utilizando JavaScript y fetch()
-Se utilizó PowerShell para obtener los nombres de las imágenes y generar automáticamente el archivo JSON.
- Se incorporó una cuadrícula con CSS Grid para organizar las fotografías.
- Se agregaron media queries la galería a computadoras, tablets y celulares.
- Se corrigió la orientación de una fotografía y se eliminó una imagen duplicada.
- Se mejoró la tipografía del título de la sección.
- Se implementó un lightbox que permite ampliar las fotografías, recorrerlas mediante flechas y cerrar el visor.

### Resultado

Se logró una galería fotográfica dinámica, responsive e interactiva, que permite mostrar los trabajos y eventos del emprendimiento.


## Avances del 22 de noviembre de 2026

### Reseñas de Google
- Se incorporó la sección "La opinión de nuestros clientes".
- Se unificaron los estilos CSS con "Nuestra historia", reutilizando tipografías y colores marrones.
- Se agregó un botón para dejar reseñas directamente en Google.
- Se creó y probó un código QR para utilizar en los eventos.
- Se configuró SociableKIT para mostrar reseñas de Google.
- Se insertó el componente de SociableKIT en index.html.
- Se ocultó temporalmente el componente porque todavía no muestra correctamente las reseñas.

### Comprobaciones
- Se verificó que el botón de reseñas dirige a Google Maps.
- Se confirmó que el QR permite acceder al formulario de reseñas.
- Se revisó el video de portada y su reproducción.

### Avances del 24/11/2026

- Integración de las reseñas reales de Google mediante SociableKIT.
- Personalización de colores, tipografías y tarjetas de reseñas.
- Configuración del carrusel de opiniones.
- Traducción de los textos del widget al español.
- Verificación de los enlaces a Google y WhatsApp.
- Ajuste de márgenes y espacios en dispositivos móviles.
- Optimización del botón flotante de WhatsApp.
- Validación de los campos obligatorios del formulario.
- Validación del formato del correo electrónico y teléfono.
- Validación de la cantidad mínima de invitados.
- Restricción automática de fechas anteriores al día actual mediante JavaScript.
- Verificación del funcionamiento del formulario de solicitud de presupuesto.
- Comprobación de los botones de consulta de productos y servicios.
- Pruebas de funcionamiento en escritorio y vista móvil.
- Rediseño completo del pie de página.
- Incorporación de un degradado superior para suavizar la transición entre secciones.
- Distribución de la información de contacto y redes sociales en dos columnas.
- Unificación de los colores de los iconos de Instagram y Facebook.
- Incorporación de un enlace de consultas y reservas con mensaje personalizado de WhatsApp.
- Adaptación del pie de página a dispositivos móviles.
- Comprobación del sitio desde un celular real mediante Live Server.
- Actualización de las tareas realizadas en Trello.
- Ampliación de la documentación técnica del proyecto.

## Pruebas de funcionamiento realizadas

- Navegación entre las diferentes secciones.
- Reproducción del video de portada.
- Carga dinámica de productos y servicios.
- Funcionamiento de los carruseles.
- Visualización y ampliación de fotografías.
- Visualización de las reseñas de Google.
- Funcionamiento de los enlaces a WhatsApp.
- Validación de campos obligatorios.
- Validación del correo electrónico y teléfono.
- Validación de la cantidad mínima de invitados.
- Restricción de fechas anteriores al día actual.
- Generación de mensajes de solicitud de presupuesto.
- Visualización en computadoras y dispositivos móviles.
- Comprobación del diseño del pie de página.
- Pruebas de navegación desde un celular real.

## Avances del 01/12/2026 - Finalización y publicación

- Corrección del eslogan del pie de página en dispositivos móviles.
- Revisión de la visualización de las reseñas de Google.
- Actualización del repositorio mediante Git y GitHub.
- Configuración de GitHub Pages.
- Publicación del sitio desde la rama main.
- Verificación del acceso mediante HTTPS.
- Pruebas integrales desde el enlace público.
- Finalización del desarrollo del sitio web.

## Posibles mejoras futuras

- Creación de una base de datos de clientes vinculada con la página web.
- Desarrollo de un software interno de gestión para La Gran Pata Gaucha.
- Implementación de Meta Pixel y estrategias de remarketing.
- Optimización del posicionamiento en buscadores (SEO).
- Incorporación de un dominio propio.

## Próximos pasos

- Finalizar el seguimiento de tareas en Trello.
- Preparar la presentación en PowerPoint.
- Elaborar el guion del video de defensa.
- Realizar la entrega final de la Práctica Profesionalizante.



