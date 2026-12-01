# 🎄 Calendario de Adviento

Un regalo por día (del 1 al 24 de diciembre). Solo se puede abrir el regalo del día de hoy.

## Estructura

```
index.html              ← la web completa (los mensajes están dentro)
manifest.webmanifest    ← para instalarla en la pantalla principal
icons/                  ← íconos (bulldog navideño)
.nojekyll
```

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `calendario-adviento`).
2. Sube **todo el contenido de esta carpeta** (incluida la carpeta `icons`).
3. Ve a **Settings → Pages**.
4. En *Build and deployment*: Source = **Deploy from a branch**, Branch = **main** y carpeta **/ (root)**. Guarda.
5. En 1–2 minutos tendrás la web en `https://TU-USUARIO.github.io/calendario-adviento/`.

## Añadirla a la pantalla principal del celular

- **Android (Chrome):** abre la dirección → menú ⋮ → *Añadir a la pantalla principal* / *Instalar app*.
- **iPhone (Safari):** abre la dirección → botón Compartir → *Añadir a pantalla de inicio*.

Si cambias el ícono más adelante, quita el acceso directo y vuelve a añadirlo.

## Editar los mensajes

El editor está oculto para que no lo vea quien recibe el regalo:

- Toca **5 veces seguidas el título** "Calendario de adviento", o
- Añade `?editar` al final de la dirección.

PIN por defecto: `1234` (cámbialo en la línea `EDIT_PIN` de `index.html`).

Para que **Guardar cambios** reescriba el código solo:

1. Abre **`index.html` desde tu computador** (doble clic) con **Chrome o Edge**.
2. Entra al editor, escribe frases, textos o enlaces y pulsa **💾 Guardar cambios**.
3. Elige ese mismo `index.html`. Se actualiza solo y la página se recarga.
4. Sube el `index.html` actualizado al repositorio (en GitHub: *Add file → Upload files*, o `git add . && git commit && git push`).

> En la web publicada (GitHub Pages) el editor sirve para escribir y ver la vista previa, pero el guardado automático solo funciona sobre el archivo local.

## Probar sin esperar a diciembre

En el editor hay un selector **"Probar fecha"** para simular cualquier día. Acuérdate de volver a **"Fecha real"** antes de dársela.

## Ajustes rápidos (inicio del script en `index.html`)

- `YEAR` — año del calendario.
- `EDIT_PIN` — PIN del editor (`""` para quitarlo).
- `ALLOW_PAST` — `true` permite abrir días anteriores que no se abrieron.
