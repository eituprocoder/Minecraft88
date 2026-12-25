# Minecraft 88

**Minecraft 88** es una evolución del fan game **Minecraft 88 · Tele-Attack Battle**. Conserva la estructura central de la batalla —88 plazas, 10 corazones, minería de yunques durante 1,5 segundos, ataques teledirigidos y bots— y añade una arena voxel 3D en tercera persona mediante Three.js.

> Proyecto fan no oficial. No está afiliado, patrocinado ni aprobado por Mojang o Microsoft. Minecraft y sus elementos de marca pertenecen a sus respectivos titulares. Este proyecto debe distribuirse respetando las marcas, licencias y recursos originales que se utilicen.

## Características

- Batallas de hasta **88 jugadores**; los espacios libres se completan con bots.
- Minería de yunques durante **1,5 segundos** y ataques que caen desde una altura de 8 bloques.
- Habilidades defensivas: **Escudo** (bloquea un impacto mientras está activo) e **Impulso** (ráfaga corta de movimiento), ambas con recarga.
- Arena 3D voxel con cámara de tercera persona usando Three.js.
- Cámara orbitable independiente: arrastra el escenario para girar la vista; usa la rueda del ratón para acercar/alejar y doble clic para restablecer el ángulo. El movimiento WASD/joystick permanece relativo al mundo y no gira al rotar la cámara.
- Ojos voxel animados con parpadeo automático y pequeños movimientos de mirada.
- Ocho biomas seleccionables: bosque, desierto, Nether, nieve, jungla, Sakura, End y cueva de cristales.
- Personalización local del nombre, colores de camiseta, pantalón, piel y cabello.
- Ajustes de cámara, distancia, calidad gráfica, sombras y efectos ambientales.
- Mantiene el renderizador 2D original como respaldo si WebGL o Three.js no están disponibles.
- Multijugador MQTT por WebSocket TLS usando el broker público HiveMQ.
- PWA instalable, con caché del shell de la aplicación y modo de juego con bots disponible offline una vez cargados los recursos.

## Archivos

```text
/
├── index.html
├── manifest.webmanifest
├── sw.js
├── README.md
└── assets/
    ├── icon-192.png
    └── icon-512.png
```

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub, por ejemplo `minecraft-88`.
2. Sube **todo el contenido** de esta carpeta a la raíz del repositorio. No subas solamente `index.html`: el manifiesto, el service worker y los iconos también son necesarios para la PWA.
3. En el repositorio, abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio. Abre la URL HTTPS que GitHub muestre en esa pantalla.
7. En Android, abre la web en un navegador compatible y usa **Instalar aplicación** o **Añadir a pantalla de inicio** desde el menú del navegador.

El service worker usa rutas relativas, por lo que también funciona en una URL de proyecto de GitHub Pages (`https://usuario.github.io/nombre-del-repo/`).

## Ejecución local

Para una prueba rápida, abre `index.html` en un navegador moderno. Algunas funciones PWA, especialmente el service worker y la instalación, requieren un servidor HTTPS o `localhost`.

Para probar con un servidor local desde un ordenador que tenga Python:

```bash
python -m http.server 8000
```

Después abre `http://localhost:8000/`.

## Conectividad y funcionamiento offline

- **Modo con bots:** el núcleo de la partida puede ejecutarse localmente. La primera carga necesita descargar los recursos externos si no están en caché.
- **Modo en línea:** requiere internet, MQTT.js y acceso al broker público HiveMQ.
- **Gráficos 3D:** Three.js se carga desde jsDelivr. Si la CDN no está disponible o el dispositivo no puede crear un contexto WebGL, el juego usa el renderizador 2D original.
- **PWA:** el service worker almacena en caché el HTML, el manifiesto y los iconos. Los recursos externos de CDN no se almacenan mediante este service worker.

## Ajustes de personalización

Los ajustes se guardan en `localStorage` del navegador. Incluyen:

- Bioma de la arena.
- Cámara de seguimiento o cinematográfica y distancia.
- Calidad gráfica.
- Colores del avatar.
- Sombras y efectos ambientales.

El botón **Restablecer ajustes** recupera los valores predeterminados.

## Controles

- **PC:** WASD o flechas para moverse independientemente de la cámara; arrastra con el ratón sobre el escenario para orbitar la cámara, usa la rueda para zoom y doble clic para restablecer la vista; mantén Espacio o pulsa/mantén el yunque para minarlo; **Shift** activa Impulso y **Q** activa Escudo.
- **Android/tablet:** joystick táctil izquierdo para moverse; arrastra otra zona libre de la arena para girar la cámara; mantén el botón **MINAR** o mantén pulsado un yunque cercano; usa los botones **ESCUDO** e **IMPULSO** del HUD.
- **Objetivo:** selecciona un jugador desde las tarjetas laterales o usa el botón **OBJETIVO**.

## Notas técnicas importantes

- La versión mantiene la lógica original de la partida y el protocolo MQTT existente; el motor 3D es una capa visual nueva.
- El broker HiveMQ público no proporciona salas privadas. No compartas información personal en nombres de jugador ni en mensajes de juego.
- El sistema actual de partida en línea se basa en un cliente anfitrión; para producción competitiva haría falta un servidor dedicado que valide posiciones, impactos, salud y estado de partida.
- Los navegadores pueden limitar WebGL o el rendimiento por memoria, temperatura y capacidad del dispositivo. Usa **Rendimiento** o **Equilibrada** en dispositivos modestos.

## Créditos

- Idea, dirección del juego y proyecto base: EituProCoder.
- Three.js: biblioteca 3D de código abierto, distribuida bajo licencia MIT.
- MQTT.js: cliente MQTT de código abierto.
- HiveMQ: broker MQTT usado para el modo en línea.

## Cámara en tercera persona

La cámara tiene orientación fija: no gira al arrastrar la pantalla ni cambia con la dirección del personaje. Sigue al jugador con suavidad y permite ajustar la distancia mediante el control de zoom del personalizador o la rueda del ratón. El personaje se mueve y gira independientemente de la cámara.

## Controles de cámara y movimiento

- La cámara es estática en orientación y sigue al personaje suavemente.
- El joystick usa direcciones relativas a la pantalla: arriba avanza, abajo retrocede, izquierda y derecha se mantienen alineadas con la vista.
- El selector de cámara se eliminó; la distancia se configura desde el menú de personalización.
