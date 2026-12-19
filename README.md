# ImpulsaComún — Luz del Pacífico (Micromecenazgo en HTML5)

Sitio web de micromecenazgo (*crowdfunding*) con estructura **HTML5 semántica** y una hoja de estilos ligera (`estilos.css`) orientada únicamente a mejorar la lectura (sin JavaScript). La campaña está dedicada a **Luz del Pacífico: Educación y Energía en el Chocó**, enfocada en llevar aulas solares, conectividad y formación técnica a comunidades rurales de Nuquí, Chocó (Pacífico colombiano).

**Demo publicada en Netlify:** https://crowdfundingsebas.netlify.app/

## Páginas incluidas

- `index.html` — Página de inicio con presentación de la campaña, progreso de recaudación (`<progress>`), los tres modelos de micromecenazgo (donaciones, recompensas y royalties), novedades y resumen lateral (`<aside>`).
- `proyecto.html` — Detalle del proyecto, metas parciales (`<meter>` y `<progress>`), tabla de recompensas (`<table>` con `<caption>`, `<thead>`, `<tbody>`, `<tfoot>` y `<th scope>`), hoja de ruta, equipo, galería de imágenes y mapa interactivo (`<iframe>` de OpenStreetMap centrado en Nuquí, Chocó).
- `aporta.html` — Formulario accesible de aportación (`<fieldset>`, `<legend>`, `<label>`, tipos `text`, `email`, `tel`, `number`, `radio`, `select`/`optgroup`, `checkbox`, `textarea` y validación nativa) más preguntas frecuentes (`<details>`/`<summary>`).
- `proponer.html` — Formulario para proponer nuevas iniciativas educativas, energéticas o comunitarias dentro de la plataforma.

## Recursos y documentación

- `estilos.css` — Hoja de estilos externa mínima para facilitar la lectura (tipografía, ancho máximo, contraste y espaciado), sin alterar la estructura semántica ni añadir clases al HTML. Si se requiere entregar únicamente HTML puro, basta con eliminar o comentar la etiqueta `<link rel="stylesheet" href="estilos.css">` de cada página.
- `imagenes/` — Fotografías ilustrativas del proyecto (`biblioteca-solar-hero.jpg`, `interior-lectura.jpg`, `pack-recompensas.jpg`, `taller-solar.jpg`) y emblema decorativo (`emblema-sol.svg`).
- `documento_resumen.md` — Objetivos de la web, mapa del sitio, justificación de las decisiones de marcado HTML5 y declaración de uso de IA.

## Validación y despliegue

- Las cuatro páginas están validadas sin errores ni advertencias frente al validador oficial del W3C (`https://validator.w3.org/nu/`).
- Todos los recursos (páginas HTML, `estilos.css` e imágenes) responden `200 OK` en https://crowdfundingsebas.netlify.app/.
