# NizzeKeps XatSpace

Versión lista para GitHub Pages: identidad visual masculina, galería de cuatro imágenes, perfil, contador de visitas únicas aproximadas y reproductor cíclico de tres canciones.

## Corrección importante: archivo autosuficiente

El archivo principal `index.html` ahora incluye copias internas optimizadas de las nueve imágenes y los tres MP3. Su orden de carga es:

1. Busca el archivo externo dentro de `assets/` para utilizar la mayor calidad disponible.
2. También reconoce los nombres originales enviados, incluso si contienen espacios.
3. Si no encuentra las carpetas o los archivos, utiliza automáticamente la copia integrada en `index.html`.

Por ello puedes subir **únicamente `index.html`** y el XatSpace mostrará imágenes y reproducirá las tres canciones. La carpeta `assets/` sigue incluida para conservar los originales y facilitar modificaciones posteriores.

`index-editable.html` es la versión ligera sin recursos internos. Se incluye como referencia para editar código, pero no debe sustituir al `index.html` final salvo que también publiques todas las carpetas.

## Contenido del paquete

```text
index.html
index-editable.html
README.md
.nojekyll
assets/
  audio/
    air-supply-making-love-out-of-nothing-at-all.mp3
    lady-gaga-bradley-cooper-shallow.mp3
    ed-sheeran-thinking-out-loud.mp3
  images/
    logo-nizzekeps.png
    perfil-nizzekeps.png
    escena-01.png
    escena-02.png
    escena-03.png
    escena-04.png
    portada-air-supply.jpg
    portada-shallow.webp
    portada-thinking-out-loud.jpg
```

Los textos de respaldo y las rutas de los archivos permanecen ocultos mientras las imágenes cargan correctamente.

## Canciones y portadas incluidas

| Orden | Canción | Artista | Portada |
|---|---|---|---|
| 1 | Making Love Out of Nothing at All | Air Supply | `portada-air-supply.jpg` |
| 2 | Shallow | Lady Gaga & Bradley Cooper | `portada-shallow.webp` |
| 3 | Thinking Out Loud | Ed Sheeran | `portada-thinking-out-loud.jpg` |

Al pulsar **Entrar al XatSpace**, el navegador intenta iniciar la primera canción. Los controles permiten retroceder, pausar/reproducir, adelantar, cambiar el progreso y regular el volumen. Al terminar la tercera pista, el ciclo vuelve a la primera.

## Editar el contenido

Abre `index.html` y busca:

```text
ZONA EDITABLE — CAMBIA SOLO ESTE BLOQUE
```

Allí puedes cambiar nombre, número de Xat, textos de bienvenida, logotipo, imagen de perfil, galería, enlaces, intereses, mensajes, canciones, portadas y colores.

Para reemplazar una canción, conserva la estructura:

```javascript
{
  title: "Nombre de la canción",
  artist: "Nombre del artista",
  src: "assets/audio/nombre-del-archivo.mp3",
  cover: "assets/images/nombre-de-la-portada.jpg"
}
```

Evita espacios, acentos y caracteres especiales en los nombres nuevos. Utiliza únicamente música e imágenes que tengas autorización para publicar.

## Contador corregido

El contador utiliza `localStorage` para recordar que un navegador ya fue contabilizado. Después de la primera visita, actualizar la página o abrirla nuevamente desde el mismo navegador solo consulta el total y no lo incrementa. Además envía un identificador anónimo estable con `unique=true` como segunda protección.

La versión usa una clave nueva para comenzar con un total limpio:

```javascript
counterKey: "pagina-principal-unicos-v2"
```

No cambies esa clave después de publicar si deseas conservar el acumulado. Una ventana privada, otro navegador, otro dispositivo o la eliminación manual de los datos del sitio puede representar un visitante nuevo; por eso el dato debe interpretarse como visitantes únicos aproximados.

## Publicar en GitHub Pages

1. Descomprime el ZIP en tu computadora.
2. Abre tu repositorio en GitHub y selecciona **Add file → Upload files**.
3. Para la instalación más sencilla, sube solamente el nuevo `index.html` y reemplaza el anterior.
4. Para conservar también los originales en máxima calidad, sube `index.html`, `README.md`, `.nojekyll` y la carpeta `assets` completa.
5. Comprueba que `index.html` esté en la raíz. No subas el ZIP como página.
6. Escribe un mensaje de confirmación y pulsa **Commit changes**.
7. Abre **Settings → Pages**.
8. En **Build and deployment**, selecciona **Deploy from a branch**.
9. Elige la rama `main`, la carpeta `/(root)` y pulsa **Save**.
10. Espera la publicación y abre la dirección `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

Si ya existe una versión anterior, puedes subir los archivos nuevos con los mismos nombres y confirmar **Commit changes** para reemplazarla.

## Autoplay

Los navegadores bloquean el audio automático sin interacción. Por eso el clic en **Entrar al XatSpace** funciona como autorización para iniciar el primer MP3. Si el visitante mantiene el audio bloqueado, podrá pulsar el botón de reproducción.
