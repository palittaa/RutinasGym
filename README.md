# Mis rutinas

Cuaderno de gimnasio personal para apuntar rutinas, ejercicios y pesos. Sin cuentas ni perfil. Pensado para el móvil y adaptado a ordenador.

## Funciones

- **Rutinas:** incluye 5 días ya preparados. Puedes crear y borrar rutinas, añadir o quitar ejercicios y apuntar pesos.
- **Ejercicios:** agrupados por músculo. Puedes añadir los tuyos y borrarlos.
- **Pesos:** historial de cada ejercicio, con peso, repeticiones y fecha.
- **Colores:** color principal, modo automático, claro u oscuro y copia de seguridad.

## Uso

Abre `mis-rutinas.html` en el navegador. No necesita instalación ni servidor.

### Publicarlo en GitHub Pages

1. Renombra `mis-rutinas.html` a `index.html`.
2. Súbelo a un repositorio junto a este README.
3. En GitHub, entra en **Settings → Pages**, elige la rama `main` y la carpeta raíz, y guarda.

### Añadirlo al móvil

Abre la página y usa **Añadir a pantalla de inicio** desde el menú del navegador (en iPhone, desde el botón de compartir de Safari).

## Datos

Todo se guarda en el `localStorage` del navegador:

- El móvil y el ordenador **no se sincronizan**.
- Si borras los datos del navegador, **se pierden**.
- Cada dirección web guarda sus datos aparte. Si cambias de sitio, haz una copia antes.

Para hacer una copia, ve a **Colores → Generar** y guarda el texto. Para recuperarla, pégalo y pulsa **Restaurar** (sustituye los datos actuales).

## Tecnología

Un solo archivo con HTML, CSS y JavaScript, sin librerías. Las fuentes (Fredoka y Nunito) se cargan desde Google Fonts.
