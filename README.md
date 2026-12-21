# Shin Megami Tensei: Strange Journey Redux — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/nintendo-3ds/shin-megami-tensei-strange-journey-redux)**.

Traducción al **español de España** de *Shin Megami Tensei: Strange Journey Redux* (Nintendo 3DS, Atlus, 2017), que nunca salió en español. Se ha hecho sobre la **edición europea en inglés**; no es una traducción directa del japonés.

La primera opción es el parche **LayeredFS**; también hay un **XDELTA** alternativo. Necesitas tu propia copia del juego: ninguna descarga incluye una ROM.

## Estado

Versión **1.1** con guion completo, interfaz de texto, gráficos de interfaz y escenas de vídeo.

| Parte | Alcance |
|---|---|
| Guion e interfaz de texto | **21.652 mensajes** traducidos (17.590 textos únicos): historia, misiones, negociación con demonios, compendio, objetos, habilidades, menús y ayudas |
| Texto dentro de imágenes | **25 texturas** de interfaz: menú de título, barra de botones, combate, estado, menú Demonica, compendio, fusión, guardado, mapa y visor |
| Vídeos | **119 textos en 11 vídeos** (introducción, apertura animada, escenas de Alex y epílogo), sustituidos en la propia imagen |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** en los cinco tamaños de fuente del juego |

Se conservan los nombres de demonio y de hechizo de la saga (Jack Frost, Agi, Bufu…), los logotipos y rótulos de marca, y las voces originales. La terminología sigue la de nuestra traducción de *Shin Megami Tensei IV: Apocalypse* (PS/PM, Nivel, Macca…).

### Comprobaciones y límites

- Todo el texto se ha reinsertado con validación automática de etiquetas, codificación, ancho en píxeles con la fuente real del juego y líneas por cuadro; los límites se midieron en el emulador.
- Traducción por lotes con biblia y glosario comunes, revisión independiente de cada lote y pasadas de unificación.
- **Prueba jugable en Azahar 2126.0:** tres rondas desde partida nueva (unas 4 horas en total): introducción y vídeos, escena inicial, nombre del protagonista, sala de mando, Cubierta, llegada al Schwarzwelt y primera planta del Sector Antlia, con combates, análisis, negociación y reclutamiento de demonios, huida, subida de nivel, menú Demonica, Laboratorio (desarrollar y reciclar), Opciones y **guardado y carga reales**. Sin cuelgues ni glifos vacíos.
- El LayeredFS se ha comprobado en Azahar. El XDELTA se ha reaplicado sobre la ROM original con resultado idéntico a la ROM reconstruida, y esa ROM arranca en Azahar sin mods hasta la escena inicial.
- **Pendiente:** no se han jugado la fusión de demonios, los jefes ni los sectores posteriores a Antlia; falta una partida completa hasta los finales y la prueba en consola física. No se certifican todas las ventanas, rutas ni el contenido descargable.
- Siguen en inglés algunos gráficos menores: las insignias «NEW», «1ST/2ND/RESULT» del menú de fusión, el rótulo «mission failed» del vídeo de fin de partida y los rótulos de marca y de las noticias de la escena inicial. Dos cadenas del ejecutable también siguen en inglés: «NOT FOUND» en la pantalla de resultados y el aviso del menú de contenido descargable.
- Detalles de maquetación conocidos: en la cabecera de la ficha de análisis la tilde de la «í» puede verse recortada («Espíritu»), y en la lista de datos de demonios una raza larga puede quedar pegada al nombre.
- Los vídeos traducidos guardan el audio en PCM (idéntico al original una vez descodificado); la recompresión de la imagen puede suavizarla ligeramente.

La traducción y la revisión se han hecho con asistencia de modelos de IA; no se atribuye una revisión humana independiente.

## Descarga

En **[Releases](../../releases)**:

1. **LayeredFS — primera opción:** `sjr-es-v1.1.zip`, para Luma3DS o Azahar.
2. **XDELTA — alternativa:** `sjr-rom-es-v1.1.xdelta`, para crear una ROM `.3ds` ya traducida.
3. **LayeredFS de diagnóstico** (`sjr-es-v1.1-sin-videos.zip`). Deja los vídeos originales del juego con sus textos en inglés. Mantiene el resto de la traducción.

Elige una sola descarga. Los dos primeros archivos incluyen los vídeos traducidos.

- SHA-256 del ZIP de diagnóstico `47bf7b46218e93aefbc864eb40074877311cdce01eecedf03b56f0f095a89499`

- SHA-256 del ZIP: `9f0776362df64b163f0a805f4d3ff647bcb0b42f2f5eae4b1d8fbd2f3bb84e50`
- SHA-256 del XDELTA: `54f7befe7c467560d15a8c06331fb7c620de8eac6a1ffd6c29dd27cfb08ef0ca`

## Versión necesaria

| Dato | Valor |
|---|---|
| Edición | Europa, juego base sin otros parches |
| Código de producto | `CTR-P-AJ9P` |
| Title ID | `00040000001CE100` |
| ROM usada en las pruebas | `Shin Megami Tensei - Strange Journey Redux (Europe).3ds` |
| Tamaño | 2.147.483.648 bytes |
| MD5 | `31a9ebbcfec0b4c6e8843649f49883f1` |
| SHA-256 (ROM descifrada) | `de0e88270729cdc0272509cdbf03e808cbe62fa10c6c719a08070ec3f6ada4b3` |

El **XDELTA exige esta ROM exacta**. Para LayeredFS basta con la edición europea del juego base; la huella identifica el volcado de prueba. No es compatible con las ediciones americana ni japonesa y no se ha verificado con actualizaciones u otros mods.

## Cómo instalar

### Opción 1: LayeredFS en Nintendo 3DS con Luma3DS

1. Extrae el ZIP y copia la carpeta `luma` a la raíz de la tarjeta SD.
2. Comprueba que quede `luma/titles/00040000001CE100/romfs/`.
3. En la configuración de Luma3DS (mantén SELECT al encender), activa **Enable game patching** y guarda.
4. Inicia tu copia europea del juego.

**Si aparece un error ARM11 al arrancar**, prueba el juego sin modificaciones y después con el ZIP de diagnóstico. Antes de cambiar de variante, guarda fuera de la carpeta del título una copia de la carpeta romfs anterior y retírala de la ruta activa. Si mezclas las dos versiones, los vídeos traducidos seguirán instalados.

El fallo de consola sigue pendiente. Para identificarlo ayudan el modelo de consola, la versión de Luma3DS, la edición y actualización del juego, el momento exacto del error y la pantalla de excepción o el volcado de Luma.

### Opción 1: LayeredFS en Azahar

1. Haz clic derecho sobre el juego y abre su **carpeta de modificaciones** (*Open Mods Location*).
2. Copia allí la carpeta `romfs` que hay dentro de `luma/titles/00040000001CE100/` en el ZIP.
3. Cierra y vuelve a iniciar el juego. No cargues estados rápidos creados con otra versión del parche (las partidas guardadas del juego sí sirven).

Para desinstalarla, borra esa carpeta `romfs` de la carpeta de mods (o de `luma/titles/00040000001CE100/`).

### Opción 2: XDELTA para una ROM traducida

1. Comprueba que tu ROM europea tiene el tamaño y las huellas de arriba:

   ```bash
   md5sum "Shin Megami Tensei - Strange Journey Redux (Europe).3ds"      # Linux
   md5 "Shin Megami Tensei - Strange Journey Redux (Europe).3ds"         # macOS
   CertUtil -hashfile "Shin Megami Tensei - Strange Journey Redux (Europe).3ds" MD5   # Windows
   ```

2. Aplica el parche con [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases) o con:

   ```bash
   xdelta3 -d -s "Shin Megami Tensei - Strange Journey Redux (Europe).3ds" sjr-rom-es-v1.1.xdelta "Shin Megami Tensei - Strange Journey Redux (ES).3ds"
   ```

3. La ROM resultante ocupa **2.147.483.648 bytes**, MD5 `3c455e8c03a246bb0341376a2b765693` y SHA-256 `a1f467b9ad03bb7ba084f08f3df81c549a274fea29a9647aee0b961bd644f5c7`.
4. Ábrela sin LayeredFS: la traducción ya está integrada.

## Cambios

### v1.1 — 21 de diciembre de 2026

- En la selección de habilidades de fusión, la confirmación de Y pasa a «Listo» para dejar espacio junto al botón.
- Se han redibujado los rótulos «ACEPTAR» y «REINICIAR» de la barra de botones.
- Las texturas comprimidas de la interfaz vuelven a tener tamaños múltiplos de 16 bytes, como en la edición europea original. Es una medida preventiva. El fallo ARM11 comunicado en consola sigue sin confirmarse.
- Se ofrece un ZIP de diagnóstico con los vídeos originales. En Azahar se han comprobado el arranque de ambas variantes y de la ROM reconstruida, la carga de una partida con las tres variantes y los gráficos de botones en una prueba dirigida. Siguen pendientes la fusión en partida y la prueba en consola.

### v1.0 — 2026-10-07

- Primera versión pública: guion, interfaz, gráficos de interfaz y vídeos en castellano.

## Créditos y aviso

Proyecto de **johanderohan / Parches en Castellano**. Juego y materiales originales de **ATLUS** y **SEGA**. Traducción de aficionados sin relación oficial con ellos.

Herramientas: utilidades propias de extracción y reinserción, [Azahar](https://github.com/azahar-emu/azahar), [3dstool](https://github.com/dnasdw/3dstool), xdelta3, [FFmpeg](https://ffmpeg.org/) y [mobipeg](https://github.com/quatric/mobipeg) para los vídeos. Las letras castellanas reutilizan la fuente del juego; algunos rótulos gráficos usan además letras de fuentes libres con licencia SIL OFL (Liberation, Noto y Fira).

El repositorio contiene solo este README; el parche está en Releases. No se publican ROMs, partidas ni el guion extraído. Si encuentras un problema, abre una incidencia indicando versión del parche, emulador o consola y una captura.
