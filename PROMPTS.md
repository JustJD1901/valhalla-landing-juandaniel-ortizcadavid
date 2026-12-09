# Uso de IA en Valhalla

Al empezar el proyecto, le pedí a ChatGPT que asumiera el rol de maestro de frontend. Quería construir la página paso a paso y entender las decisiones de HTML y CSS que después tendría que explicar.

## 1. Definir el rol de la IA

**Objetivo.** Establecer qué tipo de ayuda necesitaba antes de compartir las referencias visuales.

**Prompt exacto**

> Preparate para que me ayudes a replicar una página con HTML semántico y CSS o Tailwind 3, actúa como un maestro del frontend y sigue mis instrucciones para lo que tenga que crear.

**Técnica.** Asigné un rol, definí las tecnologías y establecí una dinámica de trabajo.

**Respuesta.** La IA me pidió la referencia y propuso explicar la elección de cada etiqueta y cómo organizar los estilos.

**Decisión.** Compartí las capturas, la rúbrica y un proyecto similar que podíamos tomar como referencia para diseñar la página. Empecé por el HTML para entender la estructura antes de trabajar en el diseño.

## 2. Identificar una sección para lectores de pantalla

**Objetivo.** Entender el significado de ciertos atributos de accesibilidad en HTML.

**Prompt exacto**


> Puedes explicarme qué hace este atributo en HTML?: *aria-labelledby*


**Técnica.** Pregunta enfocada en un atributo del HTML que acabábamos de revisar.

**Respuesta.** La IA explicó que el valor de `aria-labelledby` apunta al identificador del elemento que aporta el nombre accesible.

## 3. Agrupar un testimonio y entender el foco

**Objetivo.** Entender la estructura de las tarjetas antes de diseñar el carrusel.

**Prompt exacto**

> Explícame qué son las etiquetas figure, figcaption y para qué se usan y qué es el atributo tabindex

**Técnica.** Pedí una explicación de tres conceptos que aparecían en un mismo bloque de código del carrusel.

**Respuesta corta.** Cada `figure` agrupa una cita con su autor. El `figcaption` identifica a la persona y `tabindex="-1"` permite que la tarjeta reciba el foco sin añadir una parada al recorrido normal con Tab.

## 4. Avatares y desplazamiento del carrusel

**Objetivo.** Completar los testimonios y ocultar la barra horizontal que aparecía al recorrer las tarjetas.

**Prompt exacto**

> Puedes ayudarme haciendo las 3 imágenes de los avatares? Y explícame cómo hago para quitar el scrollbar que aparece en el carrusel?

**Técnica.** Describí un problema visible y pedí las tres imágenes que faltaban en esa sección.

**Respuesta.** La IA generó tres retratos y propuso mantener `overflow-x: auto` y añadir `scrollbar-width: none` a la lista.

**Decisión.** Incorporé los avatares con el nombre de cada persona a su lado. Apliqué la regla a la lista del carrusel para ocultar la barra y conservar tanto el gesto de deslizar como los indicadores numerados.

## 5. Construir el Plus A

**Objetivo.** Incorporar los planes de precios de la rúbrica al sitio.

**Prompt exacto**

> Olvidé la sección plus, ayúdame a construirla con Tailwind v3, recuerda que debe instalarse por medio de CDN

**Técnica.** Indiqué el framework y la restricción de carga. Los precios, el número de planes y el destino de los botones ya estaban en la rúbrica compartida.

**Respuesta.** La IA propuso Tailwind CSS 3.4.17 por CDN, una cuadrícula adaptable y tres tarjetas con enlaces a `#faq`. También explicó cómo desactivar Preflight y usar los colores de `:root`.

**Decisión.** Usé las utilidades en Precios para pasar de una columna en móvil a tres en escritorio. Destaqué el plan Pro y conservé el CSS propio en las demás secciones.

## Reflexión final

Afortunadamente en ningún momento la IA me arrojó una respuesta incorrecta, no obstante, llegué a pensarlo en ocasiones, le pedía que corrigiera la respuesta o que me explicara; en ciertas respuestas arrojaba unidades de medidas poco convencionales que pueden llegar a complicar el desarrollo y maquetación de la página, por lo que le pedí que reformulara la estructura de diseño a algo más convencional siguiendo el flujo que llevabamos y que fuera fácil de entender sin afectar el resultado visual.