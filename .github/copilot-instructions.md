# Copilot project instructions

## Resumen del proyecto

- Este es un sitio web estático e interactivo, sin framework, gestor de paquetes ni proceso de build.
- Ejecutar desde el directorio raiz con un servidor HTTP local, por ejemplo:
  `python3 -m http.server 4173`
- El proyecto principal es `/home/dani/Documentos/mi-pagina`.
- El directorio vecino `/home/dani/Documentos/nuevo` no pertenece al repositorio `mi-pagina` y contiene una pagina separada e independiente.

## Tecnologias y estructura

- `index.html`: estructura completa de la interfaz, SVG decorativo, pantallas, teclado, modales, enlaces y cargas de estilos/scripts.
- `assets/css/styles.css`: variables de paleta/tipografia, estilos responsive, componentes, modales, teclado, efectos y animaciones.
- `assets/js/script.js`: estado global, sintesis Web Audio, canvas de particulas, navegacion entre pantallas, modales, controles de audio y efectos.
- `assets/audio/`: archivos MPEG locales utilizados por los modales de audio.
- `README.md`: descripcion breve; no contiene instrucciones de instalacion ni build.
- Google Fonts es la unica dependencia externa de presentacion; YouTube se usa solo como enlace directo.

No existe `package.json`, TypeScript, bundler, compilador, framework frontend ni backend/API.

## Archivos editables

- Mantener `index.html` como punto de entrada en la raiz.
- Mantener las rutas relativas a `assets/...` para conservar compatibilidad con despliegue estatico.
- Mantener estilos en `assets/css/styles.css`; no crear CSS inline en nuevas vistas salvo una necesidad claramente justificada.
- Mantener logica en `assets/js/script.js`; no introducir build-time modules sin una decision explicitamente solicitada.
- Los archivos de audio son binarios: no reemplazar ni convertir sin verificar el formato reproducible en navegadores.

## Convenciones visuales

- Idioma principal: espanol.
- Estetica: rosa pastel, magenta elegante, dorado suave y blanco calido.
- Usar las variables CSS existentes para colores, sombras, fuentes y transiciones.
- Tipografias:
  - Serif principal: `--fuente-serif`
  - Serif acentuada: `--fuente-acento`
  - Sans: `--fuente-sans`
- Diseno mobile-first con breakpoints principales en 360px, 600px, 768px y 1200px.
- La experiencia principal usa una columna central en movil y dos columnas de experiencias en escritorio.
- Conservar `safe-area-inset-*`, `100dvh` y `touch-action` al modificar pantallas o controles tactiles.
- Respetar `prefers-reduced-motion: reduce`.

## Convenciones HTML

- Mantener semantica basica: `header`, `main`, `section`, botones y modal con `role="dialog"`.
- Usar IDs existentes y evitar IDs duplicados.
- Los modales son elementos `.modal-overlay` controlados por `STATE.activeModal`.
- Cada boton de experiencia debe conservar `data-modal` con el ID del modal correspondiente.
- Los botones interactivos deben incluir `type="button"` y el estado/etiqueta accesible debe actualizarse desde JavaScript cuando cambie.
- Los enlaces externos deben conservar `target="_blank"` y `rel="noopener noreferrer"`.

## Convenciones JavaScript

- El estado compartido vive en `STATE`.
- Mantener la separacion funcional actual:
  - `RomanticSoundEngine`: Web Audio API y sintetizador ambiental/interactivo.
  - `ParticleScene`: canvas y particulas.
  - `showMainScreen` / `showWelcomeScreen`: navegacion entre las dos vistas principales.
  - `openModal` / `closeCurrentModal`: gestion central del modal activo.
  - funciones `update*UI`: sincronizacion visual de reproductores y controles.
- Inicializar el DOM en el callback `DOMContentLoaded`.
- Preferir `document.querySelector`/`getElementById` consistentes con el archivo actual.
- No asumir que Web Audio esta disponible: conservar el fallback de `RomanticSoundEngine.initContext`.
- Las acciones Web Audio y reproduccion de `<audio>` deben desencadenarse desde gestos del usuario.
- Al cerrar modales con audio, pausar, reiniciar y restaurar la melodia ambiental que haya sido pausada por el contenido.
- Limpiar temporizadores, particulas DOM y estados visibles al extender efectos o destruir vistas.

## Flujo funcional

1. `btn-discover` inicia el sintetizador y cambia de la bienvenida a la tarjeta principal.
2. La barra fija ofrece volver a inicio y activar/desactivar la melodia ambiental.
3. Las teclas blancas/negras producen notas Web Audio y notas visuales flotantes.
4. Los botones `.exp-card-btn` abren el modal cuyo ID aparece en `data-modal`.
5. Los modales implementan carta, razones flip, reproduccion local, enlaces de YouTube y sorpresa final.
6. Cerrar con boton, fondo, Escape o volver a inicio debe liberar el modal activo y el bloqueo de scroll.

## Puntos a cuidar antes de modificar

- No cambiar nombres de IDs consumidos por JavaScript sin actualizar selectores y HTML juntos.
- No convertir texto personal ni fechas sin una solicitud explicita del usuario.
- Evitar cambios masivos de contenido mientras se corrigen bugs tecnicos.
- Revisar compatibilidad de `<audio>`: los archivos tienen extension `.mpeg` y estan en MP3 ADTS real.
- Revisar estados de audio: control ambiental, audio local, `STATE.songPlaying`, `STATE.quotePlaying` y su cierre deben permanecer sincronizados.
- Agregar listeners `ended/error` si se modifica la reproduccion de los dos `<audio>`.
- Los modales no implementan focus trap ni restauracion de foco; cualquier mejora de accesibilidad debe hacerlo de forma coherente en todos ellos.
- Varias reglas usan `outline: none` sin reemplazo `:focus-visible`; no eliminar el enfoque existente sin agregar alternativas visibles.
- El teclado CSS y el soporte tactil son compartidos por varias reglas `pointer-events`; probar blanco/negras y glissando.
- Las tarjetas 3D usan hover y click; mejorar la interaccion sin hacer que un doble mecanismo pierda consistencia.
- La app no tiene tests, lint ni CI. Verificar manualmente y con un servidor HTTP local.

## Validacion minima

Antes de entregar cambios:

1. Ejecutar `python3 -m http.server 4173`.
2. Abrir `http://127.0.0.1:4173/`.
3. Probar bienvenida, vuelta al inicio y audio ambiental.
4. Probar todas las teclas con raton/tactil y todas las teclas fisicas ASDFGHJK/WETYU.
5. Abrir y cerrar los cinco modales con boton, fondo y Escape.
6. Probar reproduccion y cierre de ambos audios locales.
7. Probar carta, tres tarjetas flip y caja de regalo.
8. Verificar mobile estrecho, tablet y desktop, incluyendo modo sin movimiento.
