# Página web interesveterinario.com — repositorio público en GitHub Pages

Dueño: MVZ José Manuel López Orozco. Habla en español, de forma sencilla y paso a paso (no es programador).
Regla de oro del dueño: **no cambiar ni perjudicar lo que ya funciona**. Ante la duda, preguntar antes.

## Cómo se trabaja
- Todo está en `index.html` (estilos, contenido y programa). Imágenes en `img/` (íconos de especies en `img/especies/*.webp`).
- El catálogo y los datos vienen del servidor de la app (acción `web`), sin precios.
- **El dueño prefiere ver una vista previa (imagen) antes de publicar cambios grandes.** Probar local con `python3 -m http.server` + Playwright y mandarle una captura.
- Publicar: commit con autor `interesvet` y push a `main` (GitHub Pages). Para revertir: `git checkout <commit> -- index.html` y un commit nuevo (no reescribir historial).
- El usuario ve los cambios con Cmd+Option+R en Safari o agregando `?v=N`.
- Partes del sistema: app (`interesvet/app`, pública), servidor (`interesvet/servidor-app`, PRIVADO). Nunca copiar código del servidor aquí.

## Contenido acordado
- Sección GRAMSEE: el botón «¿Qué es GRAMSEE?» solo junto al logotipo GRAMSEE. El plan completo GRAMSEE NO se publica: se envía por WhatsApp a quien pide su diagnóstico.
- Niveles de clientes aliados con medallas (incluye Bronce).
- Pendiente: «Quiénes somos» con foto (sin video).

## Publicar
- **Ramas:** Claude Code abre cada sesión en una rama `claude/…`. Lo publicado es `main`. Cuando el cambio esté probado, pregunta al dueño «¿Lo publico?» y, si dice que sí, intégralo a `main` (merge) y haz push. El dueño no revisa pull requests.

## Pendientes y contexto
El estado al día está en el proyecto de Claude: `claude/pendientes.md`.
