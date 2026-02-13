# Cuatro Miradas Semióticas sobre UPS 📦🔍

Este proyecto es una herramienta interactiva y dinámica diseñada para realizar análisis semióticos profundos aplicados a la marca **UPS**. El sistema guía al usuario a través de cuatro de los marcos teóricos más importantes de la semiótica: **Ferdinand de Saussure, Charles Sanders Peirce, Roland Barthes y Umberto Eco**.

## 🚀 Características Principales

* **Interfaz Temática:** Diseño visualmente coherente con la identidad corporativa de UPS (marrón y dorado) y secciones codificadas por colores para cada teórico.
* **Dictado por Voz:** Integración con la **Web Speech API** que permite a los usuarios dictar sus análisis, ideal para capturar ideas rápidamente.
* **Guardado Automático:** Implementación de `localStorage` para evitar la pérdida de datos; el progreso se guarda automáticamente cada 30 segundos y se restaura al recargar la página.
* **Barra de Progreso y Contador:** Visualización en tiempo real del avance general del formulario y contadores de palabras individuales para cada sección.
* **Sistema de Pestañas:** Organización fluida del contenido para facilitar la navegación entre los diferentes autores sin recargar la página.
* **Envío Seguro:** Integración con **Formspree** para la recepción de los resultados del análisis directamente en el correo electrónico configurado.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica avanzada y uso de SVG para el logotipo de UPS.
* **CSS3:** Diseño responsivo mediante Flexbox y CSS Grid, con variables para una gestión eficiente de la paleta de colores.
* **JavaScript (Vanilla):** Lógica personalizada para:
    * Gestión de pestañas.
    * Persistencia de datos en el navegador.
    * Reconocimiento de voz.
    * Cálculo de progreso y conteo de palabras.

## 📚 Estructura del Análisis

El formulario está dividido en secciones teóricas específicas:

1.  **Ferdinand de Saussure (Azul):** Análisis del signo, significado y significante.
2.  **Charles Sanders Peirce (Púrpura):** Enfoque en la tríada (índice, icono y símbolo) y el objeto.
3.  **Roland Barthes (Naranja):** Estudio de la denotación, connotación y la construcción de mitos.
4.  **Umberto Eco (Verde):** Análisis de la estructura, códigos y la "obra abierta".
5.  **Integración Final:** Espacio para una conclusión holística que una las cuatro perspectivas.

## ⚙️ Configuración y Uso

### Ejecución Local
1.  Descarga el archivo `index.html`.
2.  Ábrelo en cualquier navegador moderno (se recomienda **Google Chrome** o **Microsoft Edge** para asegurar la compatibilidad total con la función de voz).

### Configuración del Envío (Formspree)
Para que el botón de envío funcione con tu propio correo, debes modificar la siguiente línea en el `index.html`:

```html
<form id="semioticaForm" action="[https://formspree.io/f/TU_ID_AQUI](https://formspree.io/f/TU_ID_AQUI)" method="POST">