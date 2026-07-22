# Los Manantiales de Concá — Consulta previa a la asamblea

Página de consulta comunitaria sobre el manejo de los manantiales de Concá ("el Nacimiento"), en la Reserva de la Biosfera Sierra Gorda, Querétaro. Presenta lo ya acordado (reglamento y zonificación) y los cuatro puntos que votará la asamblea de ejidatarios, para que la comunidad los conozca con calma y deje su opinión antes de la sesión.

Un proceso de la comunidad de Concá, acompañado por el [Laboratorio de Desarrollo Rural (LabRural)](https://labrural.org) · UAQ Campus Concá.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página completa (portada, reglamento, zonificación y los 4 puntos con opinión y comentarios). Un solo archivo, sin dependencias. |
| `zonificacion.png` | Mapa de zonificación que la página muestra. **Debe estar en la misma carpeta que `index.html`.** |
| `apps-script.gs` | Código para Google Apps Script (no se sube al hosting — se pega en una hoja de Google). Recibe las preferencias y comentarios y los escribe en la hoja. |

## Publicar con GitHub Pages

1. Subir `index.html` y `zonificacion.png` a la raíz del repositorio.
2. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, carpeta `/ (root)` → **Save**.
3. Esperar 1–3 minutos. La página queda en `https://USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Conectar los comentarios (una sola vez)

1. Crear una hoja de Google nueva ("Comentarios manantiales").
2. **Extensiones → Apps Script** → pegar el contenido de `apps-script.gs` → guardar.
3. **Implementar → Nueva implementación** → tipo *Aplicación web* → ejecutar como *Yo* → acceso: **Cualquier persona** → autorizar → copiar la URL que termina en `/exec`.
4. En `index.html`, pegar esa URL en la línea:
   ```js
   const SCRIPT_URL = "PEGA_AQUI_LA_URL_DEL_SCRIPT";
   ```
5. Guardar, subir el archivo actualizado al repo y probar: enviar un comentario desde el teléfono y verificar que aparezca como fila en la pestaña **Registro** de la hoja.

La función opcional `resumenVotos` del script genera una pestaña **Resumen** con el conteo de preferencias por opción — solo para el equipo organizador; la página no muestra resultados a nadie.

## Nota

Las preferencias y comentarios recogidos aquí **no son la votación oficial**: sirven para preparar las propuestas. La decisión se toma en la asamblea ejidal, donde los ejidatarios votan cada punto.
