# Documento resumen — ImpulsaComún: Luz del Pacífico

> **Nota para la entrega:** Este documento sirve como base técnica y transparente del trabajo realizado. Conviene revisarlo y añadir cualquier reflexión o experiencia personal antes de la entrega final.

**Sitio publicado en Netlify:** https://crowdfundingsebas.netlify.app/

## 1. Objetivos de la web

### Propósito comunicativo y social
El sitio presenta **Luz del Pacífico**, una campaña académica de micromecenazgo (*crowdfunding*) alojada en la plataforma ficticia **ImpulsaComún**. Su objetivo es visibilizar y financiar la instalación de aulas solares comunitarias con biblioteca escolar, conectividad satelital y formación técnica en energía fotovoltaica en **Nuquí, Chocó (Pacífico colombiano)**, beneficiando también a corregimientos vecinos como Coquí, Joví y Termales.

La web busca cumplir tres funciones clave de una plataforma real de micromecenazgo:

1. **Informar y generar confianza:** explicar el problema energético y educativo local, las metas parciales de financiación, el presupuesto, el calendario, el equipo y la ubicación piloto.
2. **Permitir aportar en distintos modelos:** ofrecer de forma clara las tres modalidades planteadas en el enunciado: *donaciones altruistas*, *aportaciones con recompensa* y *participación con royalties simbólicos*.
3. **Abrir la plataforma a nuevas iniciativas:** incluir una página adicional para que comunidades, asociaciones o escuelas puedan proponer sus propios proyectos.

### Público objetivo
- Personas solidarias interesadas en educación rural, energías renovables y desarrollo comunitario en América Latina.
- Mecenas que buscan recompensas culturales o educativas vinculadas a la biodiversidad y la memoria oral del Chocó.
- Organizaciones locales, docentes o consejos comunitarios interesados en postular una nueva campaña.

### Objetivo técnico de esta unidad
Construir una **arquitectura HTML5 semántica, accesible y válida sin JavaScript**, acompañada únicamente de una hoja de estilos externa ligera (`estilos.css`) para facilitar la lectura sin alterar el marcado ni añadir clases innecesarias. Esto deja una base limpia, sin etiquetas presentacionales ni atributos obsoletos, lista para ampliarse en la unidad de CSS.

---

## 2. Mapa del sitio

La navegación principal se repite de forma consistente en el `<header>` y en el `<footer>` de las cuatro páginas, utilizando rutas relativas simples y `aria-current="page"` para identificar la página activa.

```mermaid
flowchart TD
  A["index.html — Inicio"] --> B["proyecto.html — El proyecto"]
  A --> C["aporta.html — Aporta"]
  A --> D["proponer.html — Proponer proyecto"]
  B --> C
  B --> E["proyecto.html#recompensas (tabla)"]
  B --> F["proyecto.html#talleres (equipo y taller)"]
  C --> E
  C --> D
  D --> B
  A --> IMG["imagenes/ (5 recursos gráficos)"]
  B --> IMG
  C --> IMG
  D --> IMG
```

### Inventario de archivos

| Ruta | Tipo | Propósito principal |
|---|---|---|
| `index.html` | Página HTML | Portada de la campaña, estado de recaudación, tres modelos de micromecenazgo, novedades y resumen lateral. |
| `proyecto.html` | Página HTML | Historia y objetivos, metas parciales (`<meter>`), tabla de recompensas, hoja de ruta, equipo, galería y mapa interactivo (`<iframe>`). |
| `aporta.html` | Página HTML | Formulario accesible de aportación con validación nativa y preguntas frecuentes. |
| `proponer.html` | Página HTML | Formulario complementario para proponer nuevas campañas comunitarias. |
| `estilos.css` | Hoja de estilos | Estilos mínimos externos orientados a la lectura (tipografía, espaciado, contraste y ajuste básico en móvil). |
| `imagenes/biblioteca-solar-hero.jpg` | Imagen (`1344×756`) | Fotografía conceptual del aula solar elevada en el Chocó Pacífico. |
| `imagenes/interior-lectura.jpg` | Imagen (`1248×832`) | Espacio interior de lectura con iluminación LED alimentada por energía solar. |
| `imagenes/pack-recompensas.jpg` | Imagen (`1248×832`) | Lote editorial y artesanal de recompensas inspirado en el Chocó. |
| `imagenes/taller-solar.jpg` | Imagen (`1248×832`) | Taller práctico de energía solar en una comunidad costera del Pacífico. |
| `imagenes/emblema-sol.svg` | Imagen decorativa (`64×64`) | Emblema geométrico de la cabecera (sin CSS interno). |
| `documento_resumen.md` | Documentación | Objetivos, mapa del sitio, justificación técnica y declaración de uso de IA. |
| `README.md` | Documentación | Vista rápida de la estructura del repositorio. |

---

## 3. Justificación de las decisiones de marcado HTML5

### Estructura semántica y jerarquía de encabezados
- **Hitos globales (`header`, `nav`, `main`, `footer`):** están presentes en las cuatro páginas para facilitar la lectura tanto a navegadores como a lectores de pantalla. Al existir dos bloques `<nav>` por página (menú principal y pie de página), cada uno lleva `aria-label` descriptivo.
- **`section` frente a `article`:** se empleó `<section>` para dividir grandes bloques temáticos (presentación, indicadores, recompensas, formularios, novedades) y `<article>` específicamente en piezas autónomas que tienen sentido fuera de contexto (cada uno de los tres modelos de micromecenazgo y cada noticia de actualización en `index.html`).
- **`aside`:** agrupa información complementaria pero no esencial al flujo principal (resumen rápido y próximos eventos en `index.html`, distribución del presupuesto en `proyecto.html`, preguntas frecuentes en `aporta.html` y criterios de valoración en `proponer.html`).
- **Jerarquía estricta (`h1` → `h2` → `h3`):** cada página tiene un único `<h1>` que define su tema central y nunca se salta niveles. Todos los `<section>`, `<article>` y `<aside>` incluyen un encabezado propio para evitar advertencias del validador y mantener un esquema lógico.

### Cabecera (`head`), idioma y metadatos
- Todas las páginas declaran `<!DOCTYPE html>`, `<html lang="es">`, `<meta charset="UTF-8">` y `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- Cada archivo cuenta con un `<title>` y una `<meta name="description">` únicos y coherentes con su contenido, mejorando tanto la accesibilidad (pestañas del navegador) como el posicionamiento básico.

### Tabla de recompensas
- En `proyecto.html`, los niveles de aportación se estructuran con `<table>`, `<caption>` (título accesible de la tabla), `<thead>`, `<tbody>` y `<tfoot>` (fila resumen con el total recaudado).
- Los encabezados usan `<th>` con `scope="col"` en las columnas y `scope="row"` en cada nivel para que un lector de pantalla pueda relacionar cada celda con su fila y columna.
- Se evitaron atributos presentacionales obsoletos (`border`, `cellpadding`, `cellspacing`, `align`, `width`), ya que el estilo visual se abordará en la unidad de CSS.

### Indicadores de recaudación: `progress` frente a `meter`
- Se utilizó **`<progress>`** para el avance global de la campaña (`16750` de `25000`), porque representa una tarea o meta en curso que debe completarse hacia un máximo.
- Se utilizó **`<meter>`** para las metas parciales por partida (solar 92 %, biblioteca y kits 64 %, conectividad y talleres 35 %) con `min`, `max`, `low`, `high` y `optimum`, porque describe mediciones porcentuales escalares dentro de un rango conocido y permite valorar visualmente qué partidas están mejor o peor cubiertas.
- Ambos elementos incluyen texto alternativo interno (`67 %`, `92 %`, etc.) y un `<label for="...">` asociado para mayor accesibilidad.

### Formularios y validación nativa
- En `aporta.html` (y de forma coherente en `proponer.html`), **cada control posee un `<label for="...">` explícito** emparejado con su `id`.
- Se eligieron tipos de entrada específicos según el dato: `text`, `email`, `tel`, `number`, `radio`, `select` (organizado con `<optgroup>` por modalidad), `checkbox`, `textarea`, y además `url` y `date` en `proponer.html`.
- Los campos relacionados y los grupos de opciones (`radio`) se agrupan con `<fieldset>` y `<legend>`, mejorando la comprensión y navegación con teclado o lectores de pantalla.
- Se aplica **validación nativa HTML5** sin JavaScript: `required`, `min`, `max`, `step`, `minlength`, `maxlength`, `pattern` (con `title` explicativo para teléfono y código postal colombiano/español de 5 o 6 dígitos) e `inputmode="numeric"`.
- El formulario usa `action="#"` y `method="post"` al no existir backend en esta práctica; además, se incluye `<button type="submit">` y `<button type="reset">`.

### Imágenes, SVG decorativo y elemento multimedia (`iframe`)
- Todas las imágenes fotográficas cuentan con `alt` descriptivo basado fielmente en lo que muestra cada fotografía y con atributos `width` y `height` ajustados exactamente a su proporción real (`800×450` para `16:9` y `600×400` para `3:2`), evitando saltos de maquetación (*layout shift*).
- El logotipo geométrico `imagenes/emblema-sol.svg` tiene `alt=""` porque cumple una función estrictamente decorativa junto al nombre de la plataforma en texto.
- Como elemento multimedia se integró un **`<iframe>` de OpenStreetMap** con coordenadas reales de **Nuquí, Chocó** (`5.6915° N, 77.2718° O`). Se prefirió un mapa interactivo frente a un vídeo externo para ofrecer información geográfica útil del proyecto, evitar dependencias de reproductores que pueden desaparecer y añadir `<title>`, `loading="lazy"` y un enlace alternativo de acceso directo dentro de `<figcaption>`.

### Elementos semánticos adicionales y separación de estilos
- Se emplearon `<figure>` y `<figcaption>` para asociar descripciones visibles a imágenes y al mapa.
- Se usó `<time datetime="...">` para fechas de novedades, cierre e hitos de la hoja de ruta.
- Se utilizó `<details>` y `<summary>` en las preguntas frecuentes de `aporta.html` porque ofrece contenido desplegable nativo sin necesidad de JavaScript.
- Se incorporó `<dl>`/`<dt>`/`<dd>` en `index.html` para pares clave-valor del estado de recaudación y `<address>` en el pie de página para los datos de contacto.
- **Sin JavaScript y con separación estricta entre contenido y presentación:** no existen `<script>`, manejadores `on*`, etiquetas `<style>` ni atributos `style=""`. Toda la presentación visual básica reside en `estilos.css`, enlazado desde `<head>`, de modo que puede retirarse comentando una sola línea si se desea inspeccionar el HTML puro.

---

## 4. Declaración de uso de IA

En el desarrollo de esta práctica se utilizó un asistente de inteligencia artificial (**Antigravity**, con el modelo Gemini) como herramienta de apoyo. Su uso se detalla de forma transparente:

- **Qué se hizo con apoyo de IA:**
  - Redacción y adaptación de los textos de ejemplo al tema elegido: educación y energía solar en el Chocó Pacífico colombiano (Nuquí).
  - Generación de las cuatro fotografías ilustrativas almacenadas en `imagenes/` (`biblioteca-solar-hero.jpg`, `interior-lectura.jpg`, `pack-recompensas.jpg` y `taller-solar.jpg`).
  - Búsqueda de coordenadas geográficas y códigos postales de referencia de Nuquí, Chocó, para configurar el mapa de OpenStreetMap y el formulario.
- **Datos ficticios / académicos:** las cifras de recaudación, los niveles de recompensa, la fundación, la dirección postal exacta, el correo `@luzdelpacifico.example` y los nombres del equipo son ficticios y se crearon únicamente con fines educativos. Las imágenes son representaciones generadas por IA y no fotografías reales de un proyecto ejecutado.


