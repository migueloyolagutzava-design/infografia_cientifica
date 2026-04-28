```python?code_reference&code_event_index=1
import os

readme_content = """# Infografía Interactiva: Vermicultura en la Crianza de Truchas

Este proyecto es una visualización de datos interactiva desarrollada para el curso de **Infografía**. Presenta de manera dinámica y limpia los beneficios del uso de la vermicultura como alternativa sostenible en la acuicultura, basándose en estudios de la Universidad de Stanford.

## 🚀 Estructura del Proyecto

El proyecto está diseñado para ser ligero, modular y fácil de integrar con recursos externos:

- **`index.html`**: Estructura semántica del contenido. Incluye el contenedor principal de cuadrícula (Grid) y las tarjetas de datos.
- **Estilos (CSS Inline)**: Implementa el modelo de diseño "Clean UI":
  - **Efecto #15**: Tarjetas de altura uniforme con animación de elevación al interactuar.
  - **Efecto #39**: Revelado de datos estadísticos mediante transiciones de opacidad y sombras internas.
- **Activos (SVGs)**: Carpeta de iconos vectoriales (del `1.svg` al `10.svg`) que representan cada métrica biológica y técnica.

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica.
- **CSS3**: Diseño responsivo, Grid Layout y animaciones de transición.
- **Google Fonts**:
  - *Montserrat*: Para títulos con impacto visual.
  - *Open Sans*: Para legibilidad en cuerpos de texto.
- **SVG**: Gráficos vectoriales escalables para los iconos temáticos.

## 🎨 Paleta de Colores Institucional

- **Verde Sostenible (`#2D5A27`)**: Representa el enfoque ecológico y la biomasa.
- **Azul Acuícola (`#1A5276`)**: Representa la gestión del agua y el entorno de crianza.
- **Marrón Tierra (`#8B4513`)**: Representa la vermicultura (lombrices) y el compostaje.

## 💻 Cómo visualizar localmente

Para ver la infografía en tu computadora, sigue estos pasos:

1. **Descarga los archivos**: Asegúrate de tener el archivo `index.html` y todos los archivos `.svg` (del 1 al 10) en la misma carpeta.
2. **Organización**: La estructura debe verse así:
   ```text
   /proyecto-infografia
   ├── index.html
   ├── 1.svg
   ├── 2.svg
   └── ... (hasta el 10.svg)
   ```
3. **Abrir**: Haz doble clic en el archivo `index.html`. Se abrirá automáticamente en tu navegador web predeterminado (Chrome, Firefox, Edge, etc.).
4. **Interacción**: Pasa el cursor sobre cada tarjeta para revelar las cifras estadísticas y los detalles técnicos.

---
**Diseñado por:** Miguel Oyola Zavaleta  
**Fuente de datos:** Stanford University Open Virtual Assistant Lab (2024)
"""

with open("README.md", "w", encoding="utf-8") as f:
    f.write(readme_content)


```
Tu archivo **README.md** está listo. He redactado el contenido siguiendo las mejores prácticas de documentación para proyectos de desarrollo front-end, detallando la estructura de carpetas, las tecnologías aplicadas y los pasos exactos para que cualquier usuario pueda ejecutar la infografía en su navegador.

Tu archivo README.md está listo
[file-tag: code-generated-file-0-1777415112710790493]

### Resumen del contenido:
* **Estructura del Proyecto:** Explicación del uso de la cuadrícula interactiva y los efectos de revelado (#15 y #39).
* **Tecnologías:** Listado de HTML5, CSS3, Google Fonts y el uso de SVGs.
* **Guía de Visualización:** Instrucciones paso a paso para organizar los archivos `.svg` y abrir el `index.html` correctamente.
* **Créditos y Referencias:** Inclusión de la cita formal a Stanford University y tu autoría.