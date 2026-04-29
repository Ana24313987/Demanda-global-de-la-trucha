Descripción

Este proyecto es un "Brief para infografía" desarrollado como un archivo HTML único y autocontenido. Presenta un dashboard compuesto por tarjetas interactivas que, al ser interpeladas (hover o clic), revelan cifras profundas y mini-gráficos estadísticos construidos puramente con CSS y SVG (sin dependencias externas de librerías de gráficos).

✨ Características Principales

Diseño Mobile-First: Grid responsivo que se adapta de 1 columna en móviles a 4 columnas en pantallas de escritorio.
Interactividad Nativa: Despliegue de información mediante transiciones CSS suaves (max-height, opacity, transform) y un pequeño script en Vanilla JS para el manejo del estado activo.
Gráficos Sin Dependencias: Incluye 7 tipos de visualizaciones diferentes creadas exclusivamente con CSS (Conic Gradients, Flexbox) y SVG inline:
Gráfico de líneas (SVG)
Gráfico circular / Pie chart (CSS conic-gradient)
Gráfico de anillo / Donut chart (CSS)
Gráfico de barras (CSS Flexbox)
Histograma (CSS Flexbox)
Boxplot simulado (CSS)
Diagrama de dispersión / Scatter plot (CSS posicional)
Efectos Visuales Avanzados:
Sombra interior (inset box-shadow) al hacer hover para dar profundidad.
Estiramiento automático de las tarjetas en la misma fila usando flex-grow para mantener la uniformidad visual.
Accesibilidad: Uso de etiquetas semánticas (<article>, <header>, <main>) y atributos ARIA (aria-expanded, tabindex="0").
🛠️ Tecnologías Utilizadas

HTML5: Estructura semántica.
CSS3: Variables custom (:root), Flexbox, CSS Grid, conic-gradient, transiciones y media queries.
JavaScript (ES6+): Manipulación básica del DOM para alternar clases CSS.
SVG: Iconos vectoriales embebidos directamente en el HTML.
🚀 Cómo ejecutarlo

Dado que es un proyecto estático sin dependencias ni procesos de compilación, es muy sencillo de visualizar:

Clona o descarga este repositorio.
Navega a la carpeta del proyecto.
Haz doble clic en el archivo index.html para abrirlo en tu navegador web preferido (Chrome, Firefox, Edge, Safari).
Opcionalmente, puedes usar una extensión como "Live Server" en VS Code para una experiencia de desarrollo más cómoda.

📊 Estructura de los Datos

El dashboard contiene 8 módulos de información:

Valor del Mercado Global: Proyección a $5,300 millones.
Producción Global Anual: 950,000 Toneladas Métricas.
Producción Nacional (Perú): Recuperación sectorial con 38,726 TM.
Tasa de Crecimiento: CAGR del 5.42% proyectado.
Certificaciones ASC: Adhesión a estándares de sostenibilidad.
Prima por Valor Agregado: Incremento de precio por certificaciones (20-30%).
Déficit Comercial (EE. UU.): Impacto en las importaciones (-$37,600 M).
Proyección Regional (VRAEM): Desarrollo alternativo proyectado a 700 TM.
📝 Créditos y Fuentes

Autores del Brief / Datos:

Suasnabar Centeno, S. Y., Cuadros Valeriano, A. M. L., Jimenez Villavicencio, N. B. K., & Goicochea Aroni, L. A.. (2026). Producción de trucha: gestión técnica y control de calidad [Brief para infografía]. Universidad Tecnológica del Perú.

Diseño y Desarrollo de la Infografía Web:

Ana María Luana Cuadros Valeriano
📜 Licencia

Este proyecto fue creado con fines educativos y académicos. El código fuente es de libre uso para fines de estudio, citando siempre a los autores originales de los datos y al diseñador de la infografía.
