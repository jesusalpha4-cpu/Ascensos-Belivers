# ASCENSOS BELIVERS

Plataforma web estática para gestionar cupos de jornadas, categorías (`Mixto` y `Femenino`), reservas de equipos, resultados, fichajes y apelaciones.

## Estructura del repositorio

```text
ascensos-belivers/
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Publicar en GitHub Pages

1. Crea un nuevo repositorio en GitHub (por ejemplo, `ascensos-belivers`).
2. Sube `index.html`, `styles.css`, `app.js` y `README.md` a la rama `main`.
3. En GitHub, ve a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y guarda.
5. Tu sitio quedará disponible en `https://<tu-usuario>.github.io/ascensos-belivers/`.

## Notas

- Los datos de cupos publicados, reservas, apelaciones y preferencias se guardan en `localStorage` para pruebas locales inmediatas.
- Para producción multiusuario en tiempo real, conecta `app.js` a una base de datos como Firebase, Supabase o tu propia API.
