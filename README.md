# Valhalla · Landing de auditoría de software

Valhalla presenta un servicio de auditoría de código para equipos de desarrollo. La página reúne la presentación del servicio, las preguntas frecuentes, dos formularios de suscripción, un carrusel de testimonios y los planes de precios. Construí la interfaz con HTML semántico y CSS propio, siguiendo la referencia visual y empezando por la vista móvil.

| Datos de la entrega | Detalle |
| --- | --- |
| Autor | Juan Daniel Ortiz Cadavid |
| Clan | Turing |
| Cohorte | 8+ |
| Repositorio público en GitHub | [Repositorio](https://github.com/justjd1901/valhalla-landing-juandaniel-ortizcadavid) |
| Sitio publicado en GitHub Pages | [GitHub Pages](https://justjd1901.github.io/valhalla-landing-juandaniel-ortizcadavid/). |

## Cómo ver el proyecto

Puedes ver la página publicada en [GitHub Pages](https://justjd1901.github.io/valhalla-landing-juandaniel-ortizcadavid/).

Abre `index.html` en el navegador. Los estilos están en `css/styles.css` y las imágenes se cargan desde `assets/img/`. La página usa la fuente Inter de Google Fonts y una fuente del sistema como respaldo. Los formularios utilizan la validación de correo del navegador. La suscripción real requeriría conectar un servicio de envío.

## Tres decisiones técnicas

1. **Menú y preguntas con HTML nativo.** Usé `<details>` y `<summary>` porque el navegador ya permite abrir y cerrar su contenido con el ratón o el teclado. En móvil, «Menú» despliega los enlaces. Desde `48rem`, una regla de CSS muestra la navegación en fila. Las preguntas frecuentes usan las mismas etiquetas y cada respuesta se puede abrir por separado.
2. **Grid para las secciones y Flexbox para sus elementos.** En Nosotros agrupé el texto y el enlace en un bloque y dejé la foto como segundo elemento. Con Grid puedo colocarlos uno debajo del otro en móvil y en dos columnas en escritorio, manteniendo el mismo orden en el HTML. En Servicios usé Flexbox dentro de cada elemento de la lista para alinear el icono al lado de su descripción.
3. **Carrusel con enlaces a las tarjetas.** Cada testimonio está en un `<figure>` con su cita en `<blockquote>` y los datos de la persona en `<figcaption>`. Los tres indicadores enlazan a los identificadores de las tarjetas. Con `overflow-x: auto` se puede deslizar la lista y con `scroll-snap-align` se alinea la tarjeta al terminar el desplazamiento. Así se puede recorrer el carrusel sin JavaScript.

## Retos y soluciones

- **Mantener el botón de suscripción dentro de la píldora en móvil.** Agrupé el campo y el botón con Flexbox. Apliqué `min-width: 0` al campo para que pueda encogerse cuando el espacio es limitado.
- **Ocultar la barra del carrusel y conservar el desplazamiento.** Usé `scrollbar-width: none` en la lista y mantuve `overflow-x: auto`. Los indicadores numerados ofrecen otra forma de llegar a cada testimonio.
- **Integrar el enlace «Saltar al contenido principal» en el diseño.** Lo situé fuera de la vista con CSS y lo hice visible al recibir el foco. Al pulsar Enter, lleva al elemento `<main>`, lo que permite saltar la navegación del encabezado.

## Plus y declaración de uso de IA

- **Plus A · Framework y precios.** Usé Tailwind CSS 3.4.17 por CDN para presentar los planes Básico, Pro y Empresa. Elegí sus utilidades para ajustar las columnas al ancho de pantalla y reutilizar los colores del proyecto. Desactivé Preflight para conservar los estilos base del sitio.
- **Plus B · Uso de IA.** Sí, utilicé ChatGPT como apoyo para construir la estructura por secciones, entender atributos como `aria-labelledby` y `tabindex`, revisar reglas de CSS y generar la imagen de Nosotros y los tres avatares. Documenté las consultas y mi reflexión sobre las respuestas en [PROMPTS.md](PROMPTS.md).

## Evidencias de la entrega

![Vista móvil de Valhalla a 375 px](./assets/img/mobile-375px.png)

![Vista de escritorio de Valhalla a 1440 px](./assets/img/desktop-1440px.png)

![Resultado de la validación del HTML de Valhalla en W3C](./assets/img/validador-w3c.png)