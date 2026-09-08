# Propuesta de Juego — Katapum

**Materia:** Programación sobre Redes — 6to 1era
**Fecha:** 27/06/2026

---

## 1. Introducción

Katapum es un videojuego multijugador de tanques en 2D con vista top-down (cenital), pensado para ser jugado a través de una red local. Dos jugadores se enfrentarán controlando cada uno un tanque en un mapa de batalla, con el objetivo de eliminar al oponente disparando proyectiles y esquivando los ataques entrantes.

El mapa contará con obstáculos fijos e indestructibles que funcionarán como cobertura táctica, favoreciendo el movimiento y el posicionamiento estratégico. Cada tanque tendrá un número determinado de vidas; cuando un jugador las pierde todas, su oponente es declarado ganador.

La propuesta se centra en el funcionamiento en red y la sincronización en tiempo real de la partida entre dos computadoras, aplicando los conocimientos adquiridos en la materia Programación sobre Redes y en Programación Orientada a Objetos.

### 1.1 Objetivo

El objetivo académico del trabajo final es desarrollar un videojuego multijugador en tiempo real llamado "Katapum", aplicando los conocimientos de Programación sobre Redes y Programación Orientada a Objetos. El juego consistirá en un combate de tanques 2D visto desde arriba (top-down), donde dos jugadores conectados en red local se enfrentarán en un mapa, disparando proyectiles y destruyendo al oponente.

El juego será desarrollado en Java 8, integrando el framework **LibGDX 1.12.1** para el renderizado gráfico 2D. La comunicación en red se realizará mediante sockets Java: **UDP** para el envío de posiciones e inputs en tiempo real, y **TCP** para la conexión inicial, sincronización del lobby e inicio/fin de partida.

### 1.2 Alcance

#### 1.2.1 Alcance mínimo

Se compromete a entregar como mínimo:

- Pantalla de menú principal con ingreso de nombre del jugador e IP del servidor, y botón de conectar.
- Lobby de espera que muestre los jugadores conectados y un botón de inicio (solo visible para el jugador que administra la sesión).
- Mapa 2D simple con obstáculos indestructibles que funcionen como cobertura.
- Movimiento de tanques en las cuatro direcciones (WASD o flechas).
- Sistema de disparo: cada tanque puede disparar proyectiles con dirección y velocidad definidas.
- Sistema de vidas: cada tanque comienza con 3 vidas; al perder todas, el oponente gana.
- Detección de colisiones entre proyectiles, tanques y paredes.
- Comunicación en red local (LAN): el servidor coordina el estado del juego y lo redistribuye a los clientes.
- Pantalla de fin de partida que muestre al ganador y la opción de volver a jugar.
- Sincronización en tiempo real de posiciones, disparos, impactos y vidas restantes.

#### 1.2.2 Alcance deseable

Una vez asegurado el alcance mínimo, se podrá incorporar:

- Paredes destructibles: bloques del mapa que pueden ser eliminados por proyectiles, con sincronización de su estado entre clientes.
- Más de un mapa seleccionable desde el lobby.
- Ampliar la partida a 4 jugadores simultáneos (con cambios mínimos en el servidor).
- Funcionamiento por Internet mediante configuración de port forwarding.
- Estadísticas básicas al final de la partida (proyectiles disparados, precisión, tiempo de partida).
- Mejoras visuales: animaciones de movimiento, explosiones al recibir impacto, efectos de partícula.
- Efectos de sonido: disparo, impacto, destrucción de pared, fin de partida.
- Lobby más completo con chat de texto entre jugadores.

### 1.3 Modalidad en red

El juego implementará una arquitectura **cliente-servidor** con servidor explícito. Uno de los equipos ejecutará la aplicación servidor y luego los jugadores se conectarán como clientes desde sus respectivas instancias del juego. El servidor será el encargado de centralizar y coordinar toda la lógica de la partida, sin participar como jugador.

El mínimo establecido es el funcionamiento en red local (LAN). El funcionamiento por Internet mediante port forwarding queda como alcance deseable.

**Roles y responsabilidades:**

- **Servidor:** administra el estado del juego, procesa los inputs recibidos de los clientes, detecta colisiones relevantes, calcula el daño, gestiona las vidas y determina el ganador. Redistribuye el estado actualizado a todos los clientes.
- **Clientes:** envían las acciones del jugador (movimiento, disparo) al servidor y reciben el estado actualizado de la partida para mostrarlo en pantalla.

**Flujo de una partida en red:**

1. Se ejecuta la aplicación servidor en una de las computadoras; esta queda a la espera de conexiones entrantes.
2. Los dos jugadores ejecutan la aplicación cliente, ingresan la IP del servidor y se conectan.
3. El lobby muestra los dos jugadores conectados (nombre y estado listo).
4. El jugador que administra la sesión inicia la partida desde el lobby.
5. Ambos jugadores aparecen simultáneamente en el mapa; cada uno ve el mismo estado de la partida en tiempo real.
6. Los clientes envían sus inputs por UDP; el servidor los procesa y envía el estado actualizado a ambos.
7. Cuando un jugador pierde todas sus vidas, el servidor detecta la condición de victoria y notifica a ambos clientes.
8. Se muestra la pantalla de fin de partida con el nombre del ganador.
9. Si un jugador se desconecta durante la partida, el servidor detecta la desconexión y declara ganador al jugador restante.

**Información sincronizada en tiempo real (mínimo):**

- Posición y dirección de movimiento de cada tanque.
- Disparos realizados y posición de los proyectiles.
- Impactos y vidas restantes de cada tanque.
- Estado del mapa (si se implementan paredes destructibles en el alcance deseable).
- Estado de inicio y fin de partida, y resultado (ganador).

**Protocolos utilizados:**

- **UDP:** envío continuo de posiciones e inputs (baja latencia requerida para el estado del juego en tiempo real).
- **TCP:** eventos discretos como la conexión inicial, sincronización del lobby, inicio de partida y fin de partida.

### 1.4 Temas a investigar

**Framework y renderizado:**
- LibGDX: renderizado 2D, SpriteBatch, OrthographicCamera, gestión de input, gestión de pantallas.
- Tiled Map Editor: creación de mapas 2D y carga de archivos TMX desde LibGDX.
- Animaciones de sprites y gestión de assets gráficos.

**Lógica del juego:**
- Movimiento de tanques y restricción de movimiento por paredes.
- Sistema de disparo: generación, dirección y velocidad de proyectiles.
- Detección de colisiones entre proyectiles, tanques y paredes.
- Sistema de vidas y condición de victoria.

**Programación en red:**
- Sockets en Java: `DatagramSocket` (UDP) y `ServerSocket`/`Socket` (TCP).
- Arquitectura cliente-servidor: diseño y comunicación entre módulos.
- Sincronización del estado del juego en red local.
- Manejo de desconexiones.

**Assets y recursos:**
- Recursos gráficos libres de derechos (OpenGameArt.org): sprites de tanques, proyectiles y tiles de mapa.
- Licencias de uso de assets: identificar y respetar las condiciones de uso de cada recurso utilizado.

**Gestión del proyecto:**
- Control de versiones con Git y GitHub.
- Organización del repositorio en módulos: `core` (lógica compartida), `desktop` (cliente con interfaz), `server` (servidor headless).
- Seguimiento de tareas con Trello (tablero Kanban).

---

## 2. Descripción de la propuesta

Katapum es un shooter de tanques 2D con vista top-down. El desarrollo se divide en tres capas: cliente (interfaz gráfica y envío de inputs), servidor (lógica del juego y redistribución del estado) y lógica compartida (clases de estado del juego utilizadas por ambos módulos).

### 2.1 Concepto del juego

Al iniciar el juego, el jugador accede a la pantalla de menú principal, donde ingresa su nombre y la IP del servidor al que desea conectarse. La aplicación servidor debe ejecutarse previamente en una de las computadoras; los jugadores se conectan a ella como clientes.

Una vez conectados los dos jugadores, el jugador que administra la sesión puede iniciar la partida desde el lobby. Ambos jugadores aparecen simultáneamente en el mapa 2D, cada uno controlando su tanque. El mapa contiene paredes indestructibles que actúan como obstáculos y cobertura táctica; también habrá elementos decorativos (arbustos, barriles, cajas de madera) que no bloquean proyectiles pero sirven como referencia visual del escenario.

Durante la partida, cada jugador mueve su tanque libremente por el mapa y puede disparar proyectiles en la dirección hacia la que apunta su tanque. Si un proyectil impacta en el tanque del oponente, este parpadea brevemente y pierde una vida. Cada jugador comienza con 3 vidas, representadas como corazones en el HUD. La partida termina cuando uno de los jugadores pierde todas sus vidas; en ese momento el servidor detecta la condición de victoria, notifica a ambos clientes y se muestra la pantalla de fin de partida con el nombre del ganador y las opciones de volver a jugar o volver al menú.

### 2.2 Controles

Dado que Katapum es un juego en red donde cada jugador utiliza su propia computadora, ambos jugadores usan el mismo esquema de controles (teclado completo, sin mouse):

| Acción                        | Tecla     |
|--------------------------------|-----------|
| Mover arriba                   | W         |
| Mover abajo                    | S         |
| Mover izquierda                | A         |
| Mover derecha                  | D         |
| Disparar                       | Espacio   |
| Confirmar / Conectar (menú)    | Enter     |
| Pausa / Volver al menú         | Esc       |

El tanque rota automáticamente hacia la última dirección de movimiento, por lo que no se requieren teclas adicionales para apuntar: si el jugador se mueve hacia arriba, el cañón queda orientado hacia arriba, y al disparar con Espacio el proyectil sale en esa dirección, incluso si el tanque está detenido.

### 2.3 Tácticas de trabajo

El proyecto se organizará en etapas de desarrollo, priorizando el alcance mínimo antes de incorporar funcionalidades adicionales:

1. Crear el proyecto base en Java con LibGDX. Configurar el repositorio en GitHub con la estructura de módulos (core, desktop, server).
2. Implementar el mapa 2D cargado desde un archivo TMX (Tiled Map Editor) con paredes indestructibles.
3. Implementar el tanque local: movimiento en cuatro direcciones, renderizado y detección de colisión con paredes.
4. Implementar el sistema de disparo: generación de proyectiles, dirección, velocidad y colisión con paredes.
5. Implementar el servidor básico con TCP: conexión de clientes, lobby y sincronización de inicio de partida.
6. Implementar la comunicación UDP: envío de inputs del cliente y redistribución del estado por el servidor.
7. Sincronizar el movimiento de ambos tanques en red local. Probar con dos computadoras.
8. Sincronizar disparos, impactos y sistema de vidas desde el servidor.
9. Implementar la detección de ganador y la pantalla de fin de partida.
10. Integrar el HUD (vidas restantes) y pulir la experiencia de juego.
11. *(Deseable)* Agregar paredes destructibles, más mapas, estadísticas y mejoras visuales.
12. Pruebas finales en red local, corrección de errores y ajustes.

**Organización y herramientas:**

- **Control de versiones:** Git con repositorio en GitHub. Se utilizarán ramas para separar el desarrollo de cada etapa, siendo el historial de versiones el principal mecanismo de seguimiento dado que el proyecto es individual.
- **Seguimiento de tareas:** Trello con tablero Kanban (columnas: Por hacer / En progreso / Hecho).
- **Pruebas de red:** se realizarán desde el inicio con dos computadoras en la misma red local para detectar problemas de sincronización tempranamente.

### 2.4 Gráficos o bocetos ilustrativos

A continuación se describen los bocetos de cada pantalla del juego y los assets gráficos previstos, generados como referencia visual del diseño esperado. *(Insertar las imágenes correspondientes de la propuesta original al publicar esta página en la Wiki.)*

- **Figura 1 – Menú principal:** logo de Katapum, campos de ingreso de nombre e IP del servidor, y botones Conectar / Hostear.

<img width="1536" height="1024" alt="01-menu-principal" src="https://github.com/user-attachments/assets/3f9ff1ea-a194-44eb-b969-8b1e6d832966" />

- **Figura 2 – Lobby:** lista de jugadores conectados con nombre, equipo y estado, ajustes de sala y botón "Iniciar partida" visible solo para el jugador que administra la sesión.

<img width="1536" height="1024" alt="02-lobby" src="https://github.com/user-attachments/assets/5ac50b07-bd3f-4a4c-9d5e-a3fee864af8d" />

- **Figura 3 – Pantalla de juego (in-game):** vista top-down con ambos tanques en el mapa, proyectiles en vuelo, HUD de vidas en los extremos superiores y cronómetro central.

<img width="1536" height="1024" alt="03-pantalla-in-game" src="https://github.com/user-attachments/assets/11e0c942-7f95-46a2-9167-9ded10425b00" />

- **Figura 4 – Fin de partida:** ganador destacado sobre el mapa, con botones "Volver a jugar" y "Volver al menú".

<img width="1536" height="1024" alt="04-fin-de-partida" src="https://github.com/user-attachments/assets/9e3abc64-4c7e-4758-bb43-93a6de121ca5" />

- **Figura 5 – Mapa de juego:** vista desde arriba con paredes de piedra indestructibles (gris), paredes de ladrillo (rojo, previstas como destructibles en el alcance deseable), arbustos, barriles y cajas de madera como elementos decorativos.

<img width="1537" height="1023" alt="05-mapa-de-juego" src="https://github.com/user-attachments/assets/293d72da-f37a-4f1b-87ad-c0e1211d8406" />

- **Figura 6 – Sprite del tanque:** estilo pixel art, vista top-down. Tanque verde para el Jugador 1; el Jugador 2 utilizará un color diferente (azul). El asset final se obtendrá de OpenGameArt.org; la fuente y licencia concreta se documentarán en el repositorio al momento de selección.

<img width="1536" height="1024" alt="06-sprite-tanque" src="https://github.com/user-attachments/assets/82068efa-50fd-4ed0-a0dd-822091894516" />

- **Figura 7 – Sprite del proyectil:** estilo pixel art, bola de fuego con estela que indica dirección de movimiento. El asset final se obtendrá de OpenGameArt.org; la fuente y licencia concreta se documentarán en el repositorio al momento de selección.

<img width="1536" height="1024" alt="07-sprite-proyectil" src="https://github.com/user-attachments/assets/be1c5d76-be46-4327-b398-29a7bcd1df09" />

### 2.5 Otros aspectos a tener en cuenta

- El alcance mínimo contempla funcionamiento en red local (LAN). El funcionamiento por Internet mediante port forwarding es un alcance deseable.
- El servidor se ejecutará de forma headless (sin ventana gráfica) como una aplicación independiente en una de las computadoras.
- Todos los assets gráficos utilizados serán libres de derechos. La fuente y licencia concreta de cada recurso se documentarán en el repositorio del proyecto al momento de su selección.
- **Patrón MVC** aplicado al proyecto: el Modelo representa el estado del juego (tanques, proyectiles, vidas, mapa); la Vista se encarga del renderizado con LibGDX; el Controlador gestiona los inputs del jugador y la comunicación con el servidor. Esta separación facilita el mantenimiento y la extensión del proyecto.
- El mapa será cargado desde un archivo TMX (Tiled Map Editor), lo que permitirá modificar el diseño del escenario sin necesidad de recompilar el proyecto.

---

## 3. Aportes

Las contribuciones principales del proyecto son:

- **Implementación de un juego de combate de tanques en red en tiempo real:** se logrará que dos jugadores en distintas computadoras vean el mismo estado de la partida sincronizado, incluyendo posiciones, disparos, impactos y vidas.
- **Coordinación completa desde el servidor:** el servidor determinará colisiones relevantes, daño, vidas restantes y condición de victoria, garantizando la consistencia del estado del juego entre ambos clientes.
- **Protocolo de comunicación híbrido UDP/TCP:** uso de UDP para el estado continuo del juego (baja latencia) y TCP para eventos críticos como conexión, inicio y fin de partida.
- **Base escalable:** la arquitectura modular permitirá ampliar el juego a más jugadores o incorporar nuevas funcionalidades (más mapas, paredes destructibles, modos de juego) con cambios controlados en el servidor.

> **Nota:** el manejo avanzado de paquetes perdidos, la reconciliación de estado y la escalabilidad a 4 jugadores se consideran metas de alcance deseable y serán abordados únicamente una vez asegurado el funcionamiento del alcance mínimo.