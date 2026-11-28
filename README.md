# Kerbo Race Coach

Ingeniero de pista por voz para **Le Mans Ultimate** e **iRacing**: te dice en qué curva pierdes tiempo y qué hacer distinto, ajusta contigo reparto de freno, ABS y TC, sigue a tus rivales y genera un debrief después de cada sesión.

## Descargar

**Última versión: [Kerbo-Race-Coach-v0.7.0.zip](versiones/Kerbo-Race-Coach-v0.7.0.zip)** (botón *Download raw file* en la página del archivo).

1. Descomprime el zip en `Documentos`.
2. Ejecuta `instalar.bat` (instala Python si hace falta y crea el acceso directo **Kerbo Race Coach** en el Escritorio).
3. En LMU: *Settings → Gameplay → Enable Plugins = ON*. En iRacing no hay que configurar nada.
4. Voz en español: ejecuta `instalar_voz_espanol.bat`.

La app se actualiza sola desde aquí (*Ajustes → Buscar actualizaciones*), conservando tus sesiones y tu configuración.

**Historial completo de cambios: [CHANGELOG.md](CHANGELOG.md)**

## Novedades v0.7.0

- Cambia el auto por voz: «sube el TC», «ABS a 4», «reparto adelante», «mapa de motor a 2», «deshaz», y «aplícalo» para que el coach haga el cambio que te sugirió (página Auto y pits).
- Parada por voz: «parada energía para terminar», «energía al 60 por ciento», «llantas medias», «sin llantas», «repara todo», «¿qué tengo en la parada?».
- Voces neuronales: ElevenLabs, Azure (incluye voz colombiana) o Piper (gratis, sin internet). Reconocimiento con ElevenLabs Scribe o Whisper.
- Si te falta poca energía, te dice cuánto ahorrar y dónde levantar en vez de mandarte a pits.
- Arreglos con tus datos: amarillas una vez por bandera y aviso de auto detenido adelante; rivales con marca y apellido; sin parciales absurdos en la vuelta de salida; el setup de cada sesión se guarda siempre.

---
Proyecto independiente, sin relación con Le Mans Ultimate, iRacing ni sus desarrolladores. Beta.
