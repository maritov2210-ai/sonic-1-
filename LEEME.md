# Sonic 1 · Green Hill (nivel propio) — versión web

Sitio listo para **GitHub Pages**: se juega y se edita desde el navegador de cualquier
dispositivo (compu, celular, tablet), sin instalar nada.

## Qué hay acá

```
index.html    portada con los dos botones (jugar / editar)
jugar.html    emulador (Genesis Plus GX en WebAssembly) con selector de ROM y pad táctil
ghz.html      constructor de niveles con las piezas y objetos del ROM
data/         motor del emulador (5 MB)
```

## Publicarlo

1. Subí esta carpeta a un repositorio de GitHub (puede llamarse `sonic-web`).
2. *Settings → Pages → Branch: main · carpeta `/ (root)`*.
3. En ~1 minuto queda en `https://TU-USUARIO.github.io/TU-REPO/`.
4. Abrí esa dirección en el celular y tocá **Jugar**.

## El ROM no va incluido

El juego original es de SEGA: **no se publica el `.bin`** en el repo.

- El botón **Jugar** pide el archivo `.bin` desde el dispositivo; se carga en memoria y
  no se sube a ningún lado.
- Si querés que arranque solo, poné tu copia en la raíz con el nombre `s1built.bin`
  (solo para uso local: si el repo es público, eso es distribuir el juego y te lo
  pueden bajar por DMCA).

## Jugarlo sin GitHub (más simple)

1. Guardá el `.bin` en el teléfono.
2. Instalá **RetroArch** (Android/iOS, gratis) o **MD.emu** (Android).
3. Abrí el `.bin` desde la app y listo. Funciona con el ROM compilado tal cual.
