# Curso Completo de Desarrollo Web para Santino

¡Bienvenido a tu Curso Completo de Desarrollo Web! Este curso te llevará desde los fundamentos básicos de HTML y CSS hasta el uso avanzado de SASS, JavaScript, y control de versiones con Git y GitHub. ¡Prepárate para convertirte en un desarrollador web competente!

## Contenidos del Curso

1. [Introducción](#introducción)
2. [HTML Básico](#html-básico)
3. [CSS Básico](#css-básico)
4. [CSS Avanzado](#css-avanzado)
5. [SASS](#sass)
6. [JavaScript](#javascript)
7. [Git y GitHub](#git-y-github)
8. [Recursos Adicionales](#recursos-adicionales)

## Introducción

En este curso, aprenderás a crear y diseñar sitios web desde cero. Cubriremos una amplia gama de temas, comenzando con la estructura básica de HTML, estilizando con CSS, y mejorando con SASS y JavaScript para hacer tus sitios web interactivos y dinámicos. También aprenderás sobre el control de versiones con Git y la colaboración en proyectos utilizando GitHub.

## HTML Básico

### 1.1. ¿Qué es HTML?
HTML (HyperText Markup Language) es el lenguaje estándar para crear páginas web. Utiliza una estructura de etiquetas para definir el contenido y la estructura de una página web.

### 1.2. Estructura de un Documento HTML
```html
<!DOCTYPE html>
<html>
<head>
    <title>Mi Primera Página Web</title>
</head>
<body>
    <h1>Bienvenido a mi sitio web</h1>
    <p>Este es un párrafo de ejemplo.</p>
</body>
</html>
```
### 1.3. Principales Etiquetas HTML
- `<!DOCTYPE html>`: Define el tipo de documento.
- `<html>`: Contenedor principal del documento.
- `<head>`: Contiene meta información sobre el documento.
- `<title>`: Título de la página.
- `<body>`: Contiene el contenido visible de la página.
- `<h1>` a `<h6>`: Encabezados.
- `<p>`: Párrafos.
- `<a>`: Enlaces.
- `<img>`: Imágenes.

## CSS Básico

### 2.1. ¿Qué es CSS?
CSS (Cascading Style Sheets) se utiliza para estilizar elementos HTML. Permite agregar colores, fuentes, espacios, y diseño a tus páginas web.

### 2.2. Sintaxis de CSS
```css
body {
    background-color: #f0f0f0;
    font-family: Arial, sans-serif;
}

h1 {
    color: #333;
}
```
### 2.3. Selectores y Propiedades
- Selectores: Identifican qué elementos HTML serán estilizados (`body`, `h1`, `.clase`, `#id`).
- Propiedades: Definen el estilo de los elementos seleccionados (`color`, `font-size`, `margin`).

## CSS Avanzado

### 3.1. Modelos de Caja (Box Model)
El modelo de caja CSS es esencial para entender cómo se colocan y dimensionan los elementos en una página web.

### 3.2. Flexbox y Grid
- Flexbox: Para diseñar layouts de una dimensión.
- Grid: Para diseños de dos dimensiones.

## SASS

### 4.1. ¿Qué es SASS?
SASS (Syntactically Awesome Style Sheets) es un preprocesador de CSS que añade funcionalidades avanzadas como variables, anidación, y mixins.

### 4.2. Sintaxis y Variables
```scss
$primary-color: #333;

body {
    background-color: $primary-color;
}
```

## JavaScript

### 5.1. ¿Qué es JavaScript?
JavaScript es un lenguaje de programación que permite crear contenido dinámico e interactivo en las páginas web.

### 5.2. Sintaxis Básica
```javascript
document.getElementById("miBoton").onclick = function() {
    alert("¡Hola, Santino!");
};
```
### 5.3. Manipulación del DOM
JavaScript permite seleccionar y manipular elementos del DOM (Document Object Model) para cambiar el contenido y el estilo de la página de manera dinámica.

## Git y GitHub

### 6.1. ¿Qué es Git?
Git es un sistema de control de versiones que permite rastrear los cambios en los archivos y coordinar el trabajo entre varios desarrolladores.

### 6.2. Instalación de Git
- [Guía de instalación de Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### 6.3. Comandos Básicos de Git
- `git init`: Inicializa un nuevo repositorio Git.
- `git clone <url>`: Clona un repositorio existente.
- `git add <archivo>`: Añade archivos al área de preparación.
- `git commit -m "mensaje"`: Realiza un commit de los cambios.
- `git push`: Envía los cambios al repositorio remoto.
- `git pull`: Trae los cambios del repositorio remoto.

### 6.4. ¿Qué es GitHub?
GitHub es una plataforma de alojamiento de código que permite la colaboración en proyectos de desarrollo de software utilizando Git.

### 6.5. Creación de un Repositorio en GitHub
1. Ve a [GitHub](https://github.com/) y crea una cuenta.
2. Crea un nuevo repositorio haciendo clic en el botón `New repository`.
3. Sigue las instrucciones para nombrar tu repositorio y añade una descripción.

### 6.6. Comandos para Trabajar con GitHub
- `git remote add origin <url>`: Vincula tu repositorio local con el repositorio remoto en GitHub.
- `git push -u origin main`: Envía los cambios al repositorio remoto y establece la rama principal.

## Recursos Adicionales

- [MDN Web Docs](https://developer.mozilla.org/es/)
- [W3Schools](https://www.w3schools.com/)
- [Codecademy](https://www.codecademy.com/)
- [freeCodeCamp](https://www.freecodecamp.org/)
- [Guía de Git y GitHub](https://guides.github.com/)

