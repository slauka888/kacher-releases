# Kacher — descargador de vídeo, audio y directos para Windows

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [日本語](README.ja.md) · [中文](README.zh.md)

**Kacher** es una app para Windows 10/11 que permite guardar vídeo, audio y directos, recopilar enlaces de páginas y procesar archivos localmente. Una cola clara, ajustes de calidad visibles y un resultado verificado en lugar de sustituciones silenciosas.

[Descargar instalador](https://github.com/slauka888/kacher-releases/releases/latest) · [Extensión de Chrome](https://github.com/slauka888/kacher-releases/releases/latest/download/KacherExtension.zip) · [Sitio web](https://kacher.vercel.app) · [Sumas de verificación](https://github.com/slauka888/kacher-releases/releases/latest/download/SHA256SUMS.txt)

![Kacher — descargador de vídeo y audio para Windows](https://kacher.vercel.app/static/brand/kacher-app-icon.png)

## Novedades de la 2.7.1

- Nueva sección «Música»: catálogo abierto, radio por internet, biblioteca local y favoritos — solo escucha.
- Reproducción y búsqueda más suaves en «Cine» y «Música», incluso en transmisiones de duración desconocida.
- Chat P2P mejorado: enlaces de archivos más claros e historial que se conserva tras reiniciar.
- Lotes (Batch): errores más claros en flujos RAW y botón directo al SDK oficial del proveedor.


## De un vistazo

- Guarda vídeo, audio y directos en Windows.
- Sección «Música»: catálogo abierto, radio por internet, biblioteca local y favoritos — solo escucha.
- Descargas por lotes: muchos enlaces en una cola.
- Recopila enlaces de páginas con la extensión de Chrome.
- Transcodificación por lotes, extracción de audio y subtítulos.
- Procesamiento local: los archivos permanecen en tu equipo.
- Un plan gratuito y tres niveles de pago sin límite diario.

## Para quién es

Kacher está pensado para quienes guardan y procesan medios en PC con frecuencia: creadores, montadores, investigadores, archiveros y usuarios que quieren un resultado predecible en lugar de decenas de pestañas y archivos con nombres aleatorios.

Kacher no está diseñado para eludir DRM, acceso de pago o restricciones técnicas de los servicios. Guarda solo contenido que tengas derecho a usar y respeta las condiciones de los sitios que visites.

## Funciones principales

### Un enlace, un resultado predecible

Pega un enlace, revisa las variantes disponibles y elige calidad, formato y carpeta. Kacher muestra qué se guardará antes de empezar y verifica el archivo real después. Si una variante no está disponible, verás el motivo, sin sustitución silenciosa.

### Descargas por lotes y recopilación de enlaces

Añade muchos enlaces a la vez y controla cada tarea: pausar, reintentar, cancelar, reanudar. La extensión de Chrome recopila enlaces de medios de una página y envía los seleccionados a la app, útil cuando hay decenas de enlaces.

### Transcodificación por lotes

Kacher hace más que descargar. La transcodificación por lotes permite elegir contenedor, códec, resolución, bitrate y carpeta de salida antes de empezar, y verifica el archivo real tras la exportación. También permite extraer audio, trabajar con pistas, subtítulos y normalización de volumen.

### Formatos y calidad

MP4, MKV, MOV, WebM, MP3 y otros contenedores habituales; selección de resolución y códec; carpeta independiente por resultado. HDR y códecs profesionales están disponibles para flujos avanzados, y también formatos de cámara como RAW/BRAW. Son extras opcionales, no un requisito para descargas diarias.

### Directos

Kacher graba directos compatibles y muestra duración, progreso y límites del plan por adelantado, para no descubrir un límite después.

### Extensión del navegador

La extensión opcional de Chrome recopila enlaces de vídeo, audio y streams de una página y los pasa a Kacher. La extensión no descarga archivos: las decisiones y el procesamiento quedan en la app de escritorio.

### Procesamiento local y privacidad

Los enlaces y archivos se procesan en tu equipo. Kacher no sube el contenido de los archivos descargados al servidor de licencias. Los informes de fallos se guardan localmente y no se envían automáticamente. La cuenta y el plan solo necesitan datos mínimos.

## Cámaras y formatos profesionales

Esta parte está pensada para montaje, color y archivo. Es opcional y no afecta a las descargas normales.

**Blackmagic RAW (BRAW)** — decodificador nativo con modos CUDA, OpenCL y CPU y retroceso automático. Escala de resolución: completa, 1/2, 1/4, 1/8. Incluye LUTs Blackmagic Film-to-Rec.709 para Gen 5, Gen 4, Gen 4 6K, Gen 3 y Gen 2; selección automática, manual o por cámara. El audio se conserva.

**RED R3D** — decodificación mediante REDline (se instala con REDCINE-X PRO). La plataforma GPU se elige automáticamente o se fuerza a CUDA, OpenCL o CPU. Si REDline no está instalado, Kacher muestra un error claro en lugar de fallar en silencio.

**Fuentes MXF** — MXF se acepta como entrada y se decodifica localmente; también se admiten fuentes ProRes, DNxHD y DNxHR.

**Salida profesional** — Apple ProRes (Proxy, LT, 422, HQ), Avid DNxHD y DNxHR, y FFV1 sin pérdidas, normalmente en MOV o MKV. Remux / stream copy cambia el contenedor sin recodificar.

**HDR** — los metadatos HDR10 (PQ / SMPTE ST 2084) y HLG (ARIB STD-B67) se conservan con primarios BT.2020 cuando la fuente los incluye. Las fuentes SDR mantienen BT.709.

**LUTs** — se pueden importar `.cube` desde DaVinci Resolve o añadirlos manualmente. Perfiles de cámara: ARRI LogC3, Sony S-Log3, Canon C-Log2, RED Log3G10, Panasonic V-Log, DJI D-Log y Olympus OM-Log400.

**Codificación por hardware** — NVIDIA NVENC, AMD AMF, Intel Quick Sync y Media Foundation cuando están disponibles; codificación CPU con H.264, H.265 y AV1. La velocidad depende de la GPU, los controladores y el códec.

**Audio** — AAC, Opus, FLAC, PCM y MP3 según el contenedor; la conservación multicanal está disponible en los planes Pro y Max.

## También incluido

Estas funciones existen, pero no son necesarias para descargas normales:

- editor integrado: recorte, efectos, superposición de imagen, recorte de encuadre;
- corte de silencios con vista previa y exportación EDL;
- reconocimiento de voz y generación de subtítulos;
- chat P2P experimental con transferencia de archivos y voz;
- recopilación y comprobación de proxies para redes inestables.

## Cómo funciona

1. **Instala Kacher.** El instalador para Windows 10/11 (64 bits) está en Releases.
2. **Añade enlaces.** Pega uno o muchos. La extensión de Chrome ayuda a recopilarlos.
3. **Elige el resultado.** Calidad, formato, códec y carpeta se ven antes de empezar.
4. **Guarda el archivo.** Sigue la cola y abre el resultado verificado.

## Planes

| Plan | Descargas | Calidad | Directos | En paralelo |
|---|---|---|---|---|
| Free | 20 al día | hasta 480p | 10 min al día | 1 descarga |
| Starter | sin límite diario* | hasta 720p | 2 h al día | 2 descargas |
| Pro | sin límite diario* | hasta 1080p | 8 h al día | 3 descargas |
| Max | sin límite diario* | sin límite de calidad | 24 h al día | 5 descargas |

\* Fair use: los planes son para uso personal sin abuso.

Condiciones y pago actuales en la [web de Kacher](https://kacher.vercel.app/#pricing).

## Requisitos del sistema

- Windows 10 u Windows 11, 64 bits.
- Espacio libre para archivos y procesamiento temporal.
- Internet para descargas y el primer inicio.
- La aceleración por hardware depende de la GPU y los controladores.

## Instalación

1. Descarga `KacherSetup-<versión>.exe` desde la [última versión](https://github.com/slauka888/kacher-releases/releases/latest).
2. Ejecuta el instalador y sigue el asistente.
3. En el primer inicio Kacher comprueba y prepara los componentes necesarios.
4. Inicia sesión o empieza con el plan Free.

El instalador aún no está firmado, por lo que Windows puede mostrar SmartScreen. Es esperable; verifica el SHA256 si quieres confirmar la integridad.

<details>
<summary>Cómo verificar SHA256</summary>

1. Descarga `SHA256SUMS.txt` de la misma versión.
2. En PowerShell ejecuta:

```powershell
Get-FileHash .\KacherSetup-<versión>.exe -Algorithm SHA256
```

3. Compara el valor con la línea de ese archivo en `SHA256SUMS.txt`.

</details>

## Actualizaciones

Kacher avisa de una nueva versión y ofrece el instalador. Nunca instala una actualización en silencio. Las notas se publican con cada versión.

## Preguntas frecuentes

**¿Kacher es gratis?**
Sí, hay un plan Free con límite diario. Los planes de pago eliminan el límite y añaden más calidad, directos más largos y más tareas en paralelo.

**¿Qué sitios son compatibles?**
Páginas públicas y enlaces directos a medios, cuando tienes derecho a guardar ese contenido y no infringe las condiciones del sitio. Kacher no elude DRM, acceso de pago ni restricciones. La compatibilidad cambia, así que comprueba el enlace concreto en la app.

**¿Dónde se guardan los archivos?**
En la carpeta que elijas. Kacher muestra la ruta antes de empezar y verifica el archivo real después.

**¿Puedo añadir muchos enlaces a la vez?**
Sí. La cola está pensada para descargas por lotes y la extensión de Chrome ayuda a recopilar enlaces.

**¿Convierte vídeo?**
Sí, incluye transcodificación por lotes y extracción de audio. Los parámetros se eligen antes y se verifican después.

**¿Puede grabar directos?**
Sí, para directos compatibles. La duración y los límites del plan se muestran por adelantado.

**¿Por qué Windows muestra SmartScreen?**
El instalador aún no está firmado. Verifica el SHA256 y continúa si coincide.

**¿Cómo muevo la licencia a otro PC?**
Desde la página de cuenta: elige el dispositivo y solicita la transferencia.

## Derechos y condiciones

Guarda y procesa solo contenido que poseas o tengas autorización para usar. Respeta las condiciones de los sitios y la ley aplicable. Kacher no está pensado para eludir DRM, acceso de pago o restricciones de servicio. La responsabilidad de uso es del usuario.

El acuerdo de licencia se muestra antes de la instalación.

## Soporte

Dudas de instalación, pago, licencia y transferencia de dispositivo: [cuenta y soporte](https://kacher.vercel.app). Las reclamaciones de titulares de derechos también se atienden allí.
