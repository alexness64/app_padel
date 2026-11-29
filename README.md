# Marcador de pádel controlado desde el reloj

Una web de un solo archivo (`index.html`) que hace de **falso reproductor de música**. Así cualquier reloj con control de música, como el Redmi Watch 5 Active con Mi Fitness, lleva el marcador.

| Botón del reloj | Acción |
|---|---|
| ▶︎/⏸ Play/pausa | Punto para la pareja 1 |
| ⏭ Siguiente | Punto para la pareja 2 |
| ⏮ Anterior | Deshacer (sin límite) |

En el reloj, el título de la canción muestra `juegos · puntos` (por ejemplo `3-2 · 40-15`) y el artista muestra los sets y quién saca.

## Uso
1. Publica la web con HTTPS (GitHub Pages: Settings → Pages → rama `main`, carpeta `/`).
2. Ábrela en **Chrome para Android** y pulsa **Empezar**. Tiene que aparecer una notificación de música.
3. Usa los botones de música del reloj. La línea «Último botón», abajo a la derecha, confirma lo que llega.

## Instalarla como app (funciona sin internet)
1. Abre la URL en Chrome para Android.
2. Pulsa ⋮ → **Añadir a pantalla de inicio** → **Instalar**.
3. Ábrela desde el icono. Se abre a pantalla completa y ya no necesita conexión.

Para publicar cambios, sube `VERSION` en `sw.js`. Los móviles descargan la versión nueva la siguiente vez que abren la app con conexión.

## Reglas
- Punto de oro, punto estrella o ventaja clásica.
- Partido a 1, 3 o 5 sets.
- Tie-break a 7 cuando el set llega a 6-6.
- Súper tie-break a 10 en el set decisivo (opcional).
- Rotación automática del saque y aviso de cambio de lado.
- Canta el marcador por voz.
- El partido se guarda en el navegador.
