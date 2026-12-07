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

### Guardar sin descargar ni subir nada (recomendado)

Desde la web publicada, **💾 Guardar cambios** escribe directo en el repositorio con la API de GitHub (gratis).
Solo hace falta un token, una vez por navegador:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. *Repository access*: **Only select repositories** → `LoveCalendario`.
3. *Permissions → Repository permissions → Contents*: **Read and write**. Genera y copia el token.
4. En el editor pulsa **🔑 Token de GitHub** (o directamente Guardar) y pégalo. Queda guardado solo en ese navegador.

Al guardar se hace un commit y la web se actualiza en 1–2 minutos.

### Sin token

- Abierto desde el computador (Chrome/Edge): Guardar reescribe el propio `index.html`.
- En la web publicada sin token: ofrece descargar el `index.html` para subirlo a mano.

> Los borradores sin guardar quedan en el navegador, pero solo se usan si se hicieron sobre la versión publicada actual
> (antes un borrador viejo de otro navegador podía pisar los mensajes nuevos).

## Probar sin esperar a diciembre

En el editor hay un selector **"Probar fecha"** para simular cualquier día. Acuérdate de volver a **"Fecha real"** antes de dársela.

## Ajustes rápidos (inicio del script en `index.html`)

- `YEAR` — año del calendario.
- `EDIT_PIN` — PIN del editor (`""` para quitarlo).
- `ALLOW_PAST` — `true` permite abrir días anteriores que no se abrieron.
