# FORM-TL-03: diseño y documentación del API REST con OpenAPI

Taller formativo de Aplicaciones Distribuidas (ISR-701) · Universidad Técnica Estatal de Quevedo ·
Séptimo nivel, paralelo B · SPA 2026–2027 · Docente: Gleiston Cicerón Guerrero Ulloa, PhD

Contrato OpenAPI 3.0.3 del microservicio **Solicitudes y documentos**, el principal del C4 de nivel 3 que
diseñamos en [FORM-TL-02](https://github.com/reyshadow0/isr701-form-tl-02) para el **Sistema de gestión de
pre-sustentaciones** (PFC de Mario, entrega 1 en [reyshadow0/isr701-pfc](https://github.com/reyshadow0/isr701-pfc)).
Incluye la colección de Postman, la captura de la validación en Swagger Editor y un documento LaTeX de dos páginas.

## Equipo CLQR

| Integrante | GitHub |
|---|---|
| Castro Coello Mario Sebastián | [@reyshadow0](https://github.com/reyshadow0) |
| Loor Suárez Steffanny del Rocío | [@SteffannyLoorSuarez1](https://github.com/SteffannyLoorSuarez1) |
| Quintero Rico Luis David | [@Kinetro](https://github.com/Kinetro) |
| Rivas Piloso Dayver Yahir | [@drivasp](https://github.com/drivasp) |

## Qué hay en el repositorio

| Ruta | Contenido |
|---|---|
| `docs/api/openapi.yaml` | Contrato OpenAPI 3.0.3 (8 operaciones, JWT Bearer, un solo formato de error RFC 9457) |
| `docs/api/FORM-TL-03.postman_collection.json` | Colección de Postman (v2.1) con las 8 solicitudes y los ejemplos del contrato |
| `docs/api/FORM-TL-03-local.postman_environment.json` | Entorno de Postman con `baseUrl` y `token` (vacío) |
| `evidencias/validacion/swagger-editor-validacion.png` | Validación del contrato final en Swagger Editor, con la fecha y la hora del sistema (la PC muestra mes/día/año: 12/3/2026 es 3 de diciembre) |
| `evidencias/validacion/validacion-solicitudes-steffanny.png` | Validación de los endpoints de `/solicitudes`, del 2 de diciembre |
| `docs/main.tex` | Archivo principal del documento |
| `docs/secciones/` | Una sección del documento por archivo |
| `docs/referencias.bib` | Referencias (BibLaTeX, estilo IEEE) |
| `docs/main.pdf` | Documento compilado (2 páginas) |

## Cómo ver y probar el contrato

- **Swagger Editor:** abre <https://editor.swagger.io>, menú *File → Import file* y elige `docs/api/openapi.yaml`.
- **Postman:** *Import* → elige los dos JSON de `docs/api/`. Selecciona el entorno **FORM-TL-03 local** y pon
  un JWT en la variable `token`. Cada solicitud trae guardados los ejemplos de respuesta del contrato.

## Cómo compilar el documento

- **Compilador:** `pdflatex`, con `biber` para la bibliografía (`biblatex`, estilo `ieee`).
- **Archivo principal:** `docs/main.tex`.
- **Orden de los comandos**, desde la carpeta `docs`:

```
cd docs
pdflatex main
biber main
pdflatex main
pdflatex main
```

- **Distribución probada:** MiKTeX en Windows 11. Con TeX Live funciona igual.
- **Paquetes que usa:** `fontenc`, `inputenc`, `babel` (español), `lmodern`, `microtype`, `geometry`,
  `booktabs`, `array`, `tabularx`, `xltabular`, `xcolor`, `csquotes`, `enumitem`, `titlesec`,
  `biblatex` (con `biber`), `hyperref` y `xurl`. MiKTeX los instala solo la primera vez que compilas.
- El PDF sale en `docs/main.pdf`.
