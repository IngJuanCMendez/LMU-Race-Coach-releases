# Historial de cambios — Kerbo Race Coach

La app se actualiza sola (*Ajustes → Buscar actualizaciones*) y conserva tus sesiones y tu configuración.

## v0.8.0 — 2026-12-27

- **Telemetry Coach**: tus pedales contra la vuelta de referencia en vivo (overlay «Entradas» y página Telemetría), con la próxima frenada: a cuántos metros está, la marcha y las velocidades de entrada y vértice de la referencia, y si la vuelta pasada frenaste antes o después.
- **Importar vueltas de iRacing (.ibt)**: Telemetría → «Importar vuelta de iRacing». Toma la vuelta completa más rápida del archivo (tuya, de un amigo o descargada de Garage 61) y queda elegida en *Comparar contra*.
- **Corner Coach**: tabla por curva con velocidad de entrada, vértice y salida, marcha, metros de frenada contra la referencia y pérdida. También como overlay con la última curva.
- **Live Battle**: tramo por tramo contra el auto de adelante y el de atrás de tu clase. Al cerrar la vuelta el coach dice dónde le ganas y dónde pierdes («Contra el Ferrari de Rossi: le ganas 2 décimas en La Source, pierdes 3 en Eau Rouge»), y en pelea cerrada avisa cuando un tramo fue muy distinto.
- **Overlays nuevos** (página Overlays): Relative, Posiciones de tu clase, Radar (en LMU dibuja cada auto; en iRacing, aviso izquierda/derecha), Barras LED (cambios, limitador, ABS/TC, spotter y banderas), Entradas, Corner Coach y Live Battle. Se arrastran, se bloquean para que los clics pasen al juego, y tienen opacidad y tamaño.
- **Palabra de activación «Kerbo»**: di «Kerbo», espera el pitido y habla, sin apretar el botón. Con el reconocimiento de Windows también de corrido: «Kerbo, sube el TC».
- Panel del celular: próxima frenada, última curva y Live Battle.

## v0.7.2 — 2026-11-28

- Voz masculina con Piper: la voz es_MX-claude-high estaba etiquetada como masculina pero es femenina. Ahora la masculina por defecto es es_MX-ald-medium (México); también está es_ES-davefx-medium (España). Si habías elegido la femenina por error, la app pasa sola a la masculina.
- «Probar voz» dice qué motor habló y, si tuvo que usar la voz de Windows, por qué.

## v0.7.1 — 2026-11-28

- Lee tus teclas de cada simulador: en Auto y pits ves qué tienes asignado en LMU e iRacing (teclado o volante). Si el juego ya tiene una tecla para TC, ABS, reparto o mapa, la app usa esa; si solo está en el volante, te dice qué tecla asignar y dónde.
- Página nueva «Voz y radio» con la voz del ingeniero (Windows, ElevenLabs, Azure, Piper) y el reconocimiento de voz.

## v0.7.0 — 2026-11-28

- **Cambia el auto por voz**: «sube el TC», «ABS a 4», «TC slip a 3», «reparto adelante», «mapa de motor a 2»,
  «deshaz». Y cuando el coach te sugiere un cambio, di **«aplícalo»** y lo hace él. La app pulsa las teclas que
  asignes en el simulador (página *Auto y pits*) y confirma con la telemetría que el valor cambió.
- **Parada por voz**: «parada energía para terminar» (calcula cuánto cargar), «energía al 60 por ciento», «llantas medias»,
  «sin llantas», «repara todo», «cambia frenos», «¿qué tengo en la parada?». En LMU usa el menú de pits del juego
  (su API local); en iRacing, los comandos oficiales de pits.
- **Voces neuronales**: ElevenLabs (la más natural), Azure (incluye voz colombiana, gratis hasta 0,5 M caracteres/mes) o
  Piper (gratis y sin internet). Caché de frases y respaldo automático a la voz de Windows.
- **Reconocimiento de voz mejor**: ElevenLabs Scribe (misma clave) o Whisper en tu PC, además del de Windows.
  Las frases libres («ponme lo justo para acabar y gomas nuevas») se traducen a órdenes con Claude.
- **Ahorro en vez de parar**: si te falta poca energía para terminar, te dice cuánto ahorrar por vuelta, dónde levantar,
  y vuelta a vuelta si lo estás logrando, en vez de mandarte a pits por un 1 %.
- **Arreglos con tus datos reales** (Spa, McLaren 720S):
  - Amarillas: solo en tu sector o el siguiente y una vez por bandera (antes se repetía 34 veces).
    Nuevo aviso de **auto detenido o lento adelante**, con la curva.
  - Rivales con **marca y apellido** («Ferrari de Rossi»); antes salía el equipo y el #397 se repetía en autos distintos.
  - Posición con el orden oficial del juego (se acabó el «P2 de 20» en la largada).
  - Sin parciales absurdos («menos 50 segundos») en la vuelta de salida o la largada; sin coaching en la vuelta de salida.
  - Una curva comentada 3 de las últimas 4 vueltas queda solo con el aviso anticipado.
  - El setup de cada sesión ahora se guarda aunque uses un preset o un .svm viejo (API del juego como respaldo).

## v0.6.0 — 2026-11-16

- **Nuevo nombre: Kerbo Race Coach**, con icono propio (ya no sale el de Python en la barra de tareas).
  Al abrir la app se crea el acceso directo *Kerbo Race Coach* en el Escritorio y se quita el viejo.
- **Compatibilidad con iRacing**: la app detecta sola si está abierto LMU o iRacing (o elige uno en
  *Ajustes → Simulador*). iRacing no necesita configurar nada.
  - Funciona igual: coaching por curva y avisos anticipados, delta, rivales y multiclase, combustible, estrategia,
    banderas, lluvia, consistencia, comparar con amigos, debrief e IA.
  - Limitaciones (datos que iRacing no publica en vivo): no hay deslizamiento por rueda, así que los bloqueos
    no se detectan directamente y el patinaje en salida se estima con la deriva trasera; no hay señal de "TC
    actuando" ni temperatura de frenos; llantas (temperatura, presión, desgaste) solo se actualizan en pits;
    TC 1 / TC 2 / ABS se leen pero iRacing no dice cuál es el máximo; los setups .sto no se guardan.

## v0.5.0 — 2026-11-16

- **Estrategia de carrera**: ventana de pits, cuánta energía/combustible cargar, aviso de entrar, undercut/overcut cuando paran los rivales, desgaste de llantas y degradación de ritmo. Di «estrategia» por radio.
- **Clima**: aviso de lluvia y humedad, cuándo pasar a llantas de lluvia o volver a slicks; con pista mojada se suspende la comparación contra tu vuelta en seco.
- **Modo consistencia**: 5 vueltas seguidas lo más parejas posible y en qué curva varías más (botón *Consistencia* o «modo consistencia»).
- **Comparar contra un amigo**: *Sesiones → Exportar mi vuelta* / *Importar vuelta de un amigo* y en *Coach → Comparar contra*.
- **Mi progreso**: mejor vuelta y consistencia por pista y auto a lo largo de las sesiones.
- **Biblioteca de setups**: cada sesión guarda el .svm usado y el debrief muestra qué cambió respecto a la anterior.
- **Ingeniero de setup (IA)**: marcas lo que sientes en el auto y Claude lo cruza con tus datos y tu setup.
- **Preguntas libres por radio**: con el botón presionado pregunta lo que quieras («¿por qué pierdo en Bus Stop?»); Claude responde con tus datos.
- **Overlay** siempre encima del juego (simulador en ventana o sin bordes) y **panel en el celular** (*Ajustes → Panel en el celular*).

## v0.4.0 — 2026-11-16

- Nombres reales de las curvas (Spa y Monza de fábrica; en otras pistas puedes ponerles nombre desde *En vivo*).
- Vuelta fantasma: delta en vivo contra tu mejor vuelta y parciales por sector.
- Gráfica de comparación de tu mejor vuelta contra la referencia en el debrief.

## v0.3.x — 2026-11-16

- Aplicación de escritorio con interfaz gráfica (En vivo, Coach, Sesiones, Ajustes) y actualizaciones automáticas.
- Coach con nivel de charla ajustable y avisos antes de las curvas donde puedes mejorar.
- Asesor de ayudas: recomendaciones de TC, TC Slip, TC Cut, ABS y reparto de frenada, con pruebas medidas.
- Hablarle al coach con un botón del volante (beta) y debrief después de cada sesión.

## v0.1 – v0.2 — 2026-11-13

- Primera versión: coach por voz en vivo para Le Mans Ultimate, referencia de vuelta, rivales y combustible.
