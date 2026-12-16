<img src="icon.svg" width="72" alt="Icono de Procesador URN">

# Procesador URN

**Versión 1.9.8**

Herramienta web (un único `index.html`, sin instalación) para procesar medidas de **ruido radiado al agua (URN)** en pruebas de mar y obtener el **nivel de fuente a 1 m** por tercios de octava.

Todo el cálculo se hace en el navegador: los ficheros no salen del equipo.

## Flujo por pasada

1. **GPS**: NMEA del barco y de la boya del hidrófono (`$GxGGA` / `$GxRMC`). Calcula la distancia horizontal en el CPA, la hora del CPA, la velocidad sobre el fondo (SOG), el rumbo y la deriva de la boya. Muestra el mapa de tránsito y la distancia frente al tiempo.
2. **Señal de presión**: `.mat` v5/v7 (p. ej. `recorded_data(k).data` con `names`, `units` y `sampling`), UNV dataset 58/58b o WAV. Para cada hidrófono se indica la profundidad y el factor de calibración.
3. **Sincronización con el GPS**: hora de inicio leída de la cabecera UNV (p. ej. `30-abr.-26 10:26:48`) o de un campo de fecha del `.mat`, hora manual, o ajuste automático de la tendencia acústica con −20·log r(t). La hora del fichero se pasa a UTC (por defecto, hora de España CET/CEST). Con la señal sincronizada:
   - la ventana DWL se centra en el **CPA geométrico del GPS**;
   - cada segmento de Welch se corrige con su **distancia real r(t)** antes de promediar;
   - en la tendencia RMS se dibuja la curva esperada 1/r del GPS, y en la gráfica de distancia, el tramo grabado y la ventana;
   - con hora del fichero o manual, el ajuste automático sirve de comprobación del desfase.
4. **Ruido de fondo**: un tramo del propio registro o un **fichero aparte** (completo o un tramo), con la asignación de canales que elijas.
5. **Procesado**:
   - paso alto Butterworth de 4º orden, RMS por bloques y media móvil → CPA acústico (o CPA manual con un clic);
   - ventana DWL de longitud fija o ±θ respecto al CPA, con COMEX y FINEX;
   - espectro de Welch con ventana Hann y 50 % de solape;
   - corrección a 1 m con `N(f)·log10(r)`, donde `r = √(d_CPA² + (z_h − z_s)²)` y N varía linealmente entre N₁ y N₂ (por defecto 11 → 20 entre 10 y 100 Hz).
6. **Resultados**: tendencia, nivel de fuente en banda estrecha y en tercios de octava, ruido de fondo, S/N y margen frente a la curva límite elegida.

## Curvas límite

La curva se elige en el **Resumen**, en los resultados de cada pasada o en **Ajustes → Curva límite**; es una sola elección para todo el proyecto. Criterios disponibles (DNV-GL RU-SHIP Pt.6 Ch.7 Sec.6, tabla 2; dB re 1 µPa @ 1 m en tercios de octava):

| Notación | Condición | Criterio |
|---|---|---|
| Silent(R) | Buque de investigación (ICES CRR 209 modificado < 25 Hz) | 171,8 − 22,5·log f (10–25 Hz) · 128,7 + 8,3·log f (25 Hz–1 kHz) · 153,6 − 12·log f(kHz) (1–100 kHz) |
| Silent(E) | Tránsito | 183 − 5·log f (10 Hz–1 kHz) · 168 − 12·log f(kHz) (1–100 kHz) |
| Silent(E) | Crucero silencioso | 171 − 3·log f (10 Hz–1 kHz) · 162 − 12·log f(kHz) (1–100 kHz) |
| Silent(F) | Búsqueda ligera | 162 − 6·log f (10–100 Hz) · 138 + 6·log f (100 Hz–1 kHz) · 156 − 13,2·log f(kHz) (1–100 kHz) |
| Silent(F) | Arrastre pesado | 178 − 8·log f (10–100 Hz) · 162 (100 Hz–1 kHz) · 162 − 15·log f(kHz) (1–100 kHz) |
| Silent(A) | Prospección ligera | 156 − 12·log f(kHz) (1–100 kHz) |
| Silent(A) | Con hélices de maniobra | 165 − 12·log f(kHz) (1–100 kHz) |

La curva elegida se dibuja en las gráficas y se usa para el margen mínimo y para las tablas.

## Propagación: estimación de N

La pestaña **Propagación (N)** estima, para la geometría de la medida, el N de `N·log10(r)` por tercio de octava:

- **Entradas:** d_CPA, ventana DWL, calado (fuente a 0,7 × calado o la profundidad que indiques), profundidades de los hidrófonos (o «Tomar de la pasada»), fondo (sin fondo, o arcilla, limo, arena, grava, morrena, creta, caliza, basalto o personalizado, con su profundidad), altura de ola y paredes verticales (paralelas o perpendiculares a la derrota, con material o R).
- **Modelo:** fuentes imagen en 3D. Superficie con coeficiente −1 atenuado por el oleaje, reflexiones superficie–fondo con el coeficiente de Rayleigh de un fondo fluido con pérdidas y paredes con R fijo. Suma coherente a 16 frecuencias por tercio y promedio de energía; TL referida al campo libre a 1 m.
- **Qué corrige N:** por defecto, **solo el fondo y las paredes**, que es el nivel radiado comparable con DNV/ICES: N = 20 + (TL − TL de aguas profundas)/log r, y vale 20 en mar abierto profundo. Como opción, **también la superficie** (nivel de fuente monopolar, ISO 17208-2): N = TL/log r, que supera 20 a baja frecuencia por el efecto dipolo.
- **Resultados:**
  - N en el CPA y **N efectivo en la DWL**, calculado con 15 posiciones del barco y la misma corrección r(t) que el procesado;
  - aviso de la frecuencia por debajo de la cual domina el dipolo de superficie;
  - mapa de TL o de N en la sección del CPA;
  - planta y tabla.
- **«Usar este N en el procesado»:** cada hidrófono usa la curva de su profundidad (también en la corrección r(t)), y se toma la profundidad de la fuente para r. En Ajustes se puede volver al N lineal.

## Uso sin conexión

- **Copia en el navegador:** al abrirla una vez con internet (o al instalarla desde Chrome/Edge), la herramienta queda guardada y se abre sin red. El indicador de la cabecera dice si esa copia existe.
- **Archivo en el ordenador** (lo más seguro si Chrome borra los datos de los sitios al cerrarse, algo habitual en equipos de empresa): pulsa el indicador de la cabecera → «Guardar la herramienta en un archivo (.html)» y ábrelo con doble clic en Chrome o Edge. Funciona todo sin internet, incluido guardar y abrir proyectos. Para actualizar, vuelve a guardarlo desde la versión publicada.

## Proyectos

La herramienta se abre **en blanco**. Desde la cabecera:

- **Nuevo** empieza un proyecto vacío.
- **Abrir…** (Ctrl+O) carga un proyecto guardado.
- **Guardar** (Ctrl+S) y **Guardar como…** (Ctrl+Mayús+S) escriben el proyecto en un fichero `.json`. En Chrome/Edge se elige carpeta y nombre, y luego «Guardar» sobrescribe el mismo fichero; en otros navegadores se descarga.

El proyecto guarda los ajustes, las posiciones GPS, la configuración de cada pasada (canales, profundidades, sincronización, ventanas) y los **resultados** (tendencia y espectros). Al abrirlo se ven las gráficas, las tablas y el resumen sin volver a procesar. Las señales no se guardan, porque son ficheros muy grandes: para reprocesar una pasada se vuelve a cargar su UNV/.mat, y se conserva la configuración de canales.

La cabecera avisa de los cambios sin guardar, y el navegador pide confirmación al cerrar. Además, la última sesión se guarda automáticamente en el navegador y se puede recuperar con «Restaurar última sesión».

## Varias pasadas

- Carga por lotes de señales, GPS y ruido de fondo, con emparejamiento automático por hora, velocidad y costado.
- «Procesar todas» y pestaña **Resumen** con la gráfica comparativa y las tablas de todas las pasadas.
- «Copiar imagen» da un PNG con fondo blanco para Word; «Copiar tabla» da texto separado por tabuladores para Excel.

## Uso

Abre `index.html` en un navegador actual (Chrome, Edge o Firefox) o usa la versión publicada en https://oscarvib.github.io/procesador-urn/. Desde Chrome o Edge se puede instalar como aplicación (icono de instalar en la barra de direcciones); una vez abierta con conexión, funciona también sin ella. Se abre en blanco; el botón «Ver un ejemplo» carga una pasada **sintética** (trayectoria GPS inventada y señal simulada de dos hidrófonos).

Los ficheros `.mat` en formato v7.3 (HDF5) no se pueden leer: guárdalos con `save("fichero.mat","recorded_data","-v7")`.

## Historial de versiones

- **1.9.8**: aviso claro cuando no hay plantilla Word cargada en esa copia del programa (GitHub Pages y el archivo .html guardan la plantilla por separado).
- **1.9.7**: la tabla de pasadas del informe (5.1) incluye el SOG medio en la DWL de cada pasada.
- **1.9.6**: el informe sigue las casillas del Resumen: «Mostrar fondo» (fondo de cada pasada en la figura de todas las pasadas) y «Mostrar fondo medio» (figura por velocidad). El formulario muestra las mismas dos casillas.
- **1.9.5**: el fondo medio de la figura por velocidad usa una sola casilla, compartida entre el Resumen («Mostrar fondo medio») y el formulario del informe, para que el informe salga igual que la pantalla.
- **1.9.4**: el fondo medio ya no puede quedar fuera de la gráfica (el eje vertical baja lo necesario); el formulario del informe indica qué pasadas no tienen ruido de fondo procesado y avisa si ninguna lo tiene.
- **1.9.3**: control independiente del fondo medio en la figura por velocidad (informe y Resumen).
- **1.9.2**: opción del informe para dibujar el ruido de fondo medio a 1 m (media energética de todas las pasadas) en las figuras de todas las pasadas y por velocidad; en el Resumen, la gráfica por velocidad lo muestra con «Mostrar fondo».
- **1.9.1**: informe: el pie de la figura de cada prueba solo lleva nombre, velocidad y costado; los títulos de las tablas van debajo de cada tabla.
- **1.9.0**: informe sobre tu propia plantilla Word: carga tu .docx estándar en el formulario del informe (se guarda en el navegador) y el programa conserva portada, cabecera, pie, índice, estilos, numeración y textos; regenera la tabla de condiciones de medida («Trial at …»), rellena el capítulo «Results obtained» (resumen, por velocidad y una página por prueba, con los estilos de la plantilla), añade el capítulo de conclusiones y, si se marca, el anexo por tercios. El índice se actualiza al abrir en Word.
- **1.8.7**: en el informe completo, el capítulo 5 «Results obtained» incluye primero el resumen (5.1: tabla de pasadas, todas las pasadas, media por velocidad y sus tablas) y después cada prueba (5.2, 5.3…); el capítulo 6 queda para las conclusiones.
- **1.8.6**: «SOG DWL»: velocidad media del barco en la ventana de promediado (distancia en línea recta entre el primer y el último fijo de la ventana / tiempo), tanto con DWL por distancia como por ángulo. Aparece en los datos GPS de la pasada, en la tabla de cada prueba, en la tabla de resultados por pasada, en la tabla 9 de BV y, como media de las pasadas de cada grupo, en la tabla por velocidad.
- **1.8.5**: las pasadas se pueden ordenar en la lista (arrastrar, botones ▲▼, Alt+↑/↓, u ordenar por velocidad o por nombre). Ese orden es el del Resumen y el del informe (Test Nº1, Nº2…) y se guarda con el proyecto.
- **1.8.4**: el logo de la cabecera ya no se solapa con el título (la celda se ajusta al ancho real del logo).
- **1.8.3**: logo de la empresa en el informe (cabecera de todas las páginas, portada y primera página del informe de resultados); se carga una vez en el formulario y se guarda en el navegador.
- **1.8.2**: informe: los epígrafes de cada prueba llevan el nombre de la pasada; recuadro DWL/COMEX/FINEX más pequeño; la tabla de cada prueba muestra SOG en CPA y ángulo DWL (en lugar de SL total y promedios Welch); el mapa se ajusta al área de la media; mapa y distancia con la misma zona de gráfica. Eje de velocidad con escala robusta y divisiones de 0,5 kn.
- **1.8.1**: informe «Solo resultados» (parámetros, resumen de todas las pasadas, media por velocidad con conclusiones y una página por pasada); la figura de todas las pasadas del informe usa el mismo formato que la de velocidades (color por velocidad, símbolo por pasada, sin fondo); el Resumen añade la gráfica por velocidad (media de babor y estribor).
- **1.8.0**: informe Word (.docx) con el formato de Bureau Veritas desde el Resumen (botón «Informe Word…»): portada, índice, metodología redactada a partir de los ajustes, tablas 1–9 de BV, una página por prueba (mapa, distancia, tendencia y nivel de fuente), análisis por velocidad con conclusiones, certificados y anexo por tercios. Las figuras se dibujan a tamaño de página con letra grande; los datos e imágenes se guardan con el proyecto. Funciona sin conexión.
- **1.7.5**: el resumen comparativo agrupa las pasadas por velocidad (mismo color para la misma velocidad, redondeada a 0,5 kn) y distingue cada pasada con un símbolo; casilla «Color por velocidad» para volver a un color por pasada.
- **1.7.4**: con r(t) activada, cambiar la profundidad de un hidrófono marca la pasada como desfasada (la corrección r(t) se calcula al procesar).
- **1.7.3**: el resumen comparativo muestra el ruido de fondo de cada pasada (llevado a 1 m como la señal) en línea discontinua del mismo color, con una casilla para ocultarlo.
- **1.7.2**: con GPS sincronizado, el área de la media en el mapa une cada posición del barco con la de la boya en el mismo segundo (cuadrilátero, no triángulo), con rayos intermedios y el tramo de la boya resaltado.
- **1.7.1**: el mapa de tránsito dibuja un abanico desde el hidrófono hasta el tramo de la derrota que entra en la media (DWL), resalta ese tramo en verde e indica en la leyenda las distancias mínima y máxima y las horas. Antes de procesar se usa la ventana de Ajustes; después, la ventana real del procesado.
- **1.7.0**: zoom en el mapa de tránsito (rueda del ratón sobre el punto, arrastrar para mover, botón Auto o doble clic para ver todo); los fijos de la boya se unen con una línea para ver su deriva; en modo sincronizado el hidrófono se marca en su posición en el CPA, y se indica la velocidad y dirección media de deriva de la boya.
- **1.6.9**: el lector NMEA descarta frases cortadas (sin hemisferio N/S/E/W, p. ej. la última línea de una captura interrumpida) y posiciones imposibles (saltos de más de 50 m/s), e indica cuántas ha descartado.
- **1.6.8**: nombre editable para cada canal de hidrófono; se usa en las leyendas, tablas, selectores y copias a Excel, y se recuerda en la plantilla de canales y en el proyecto.
- **1.6.7**: junto a cada fichero se muestra su hora (GPS del barco y de la boya: inicio y fin en UTC, duración, fijos y fecha; señal: hora de la cabecera en local y en UTC, fin y duración) y una barra de tiempos que indica si los tres ficheros coinciden en hora.
- **1.6.6**: el UNV se lee por trozos (ficheros de más de 1 GB sin cargarlos enteros en memoria); nombre de canal tomado del registro 6 (p. ej. CH2_HIDROP); aviso al cargar con los canales encontrados, los desmarcados y los incompletos; la plantilla solo desmarca un canal si es el mismo.
- **1.6.5**: el mapa de la pestaña Propagación puede mostrar la presión recibida (SPL = SL − TL, en dB re 1 µPa y en Pa en los hidrófonos) para un nivel de fuente escrito o tomado de la pasada procesada.
- **1.6.4**: la herramienta se puede guardar como archivo .html para usarla sin internet sin depender de la caché del navegador; el indicador de la cabecera muestra si existe la copia para uso sin conexión.
- **1.6.3**: zoom vertical con la rueda (y desplazamiento con Mayús + rueda) en la gráfica de N/TL por frecuencia, con botón Auto.
- **1.6.2**: en la pestaña Propagación, la ventana DWL puede seguir a Ajustes o definirse por longitud fija, por ángulo ± desde el CPA o por duración a la velocidad del barco; se muestra la longitud, el ángulo y la duración resultantes.
- **1.6.1**: la gráfica de la pestaña Propagación muestra N o TL (TL en el CPA, TL medio en la DWL, 20·log r y la pérdida que aplica el N en uso).
- **1.6.0**: tercios de octava normalizados IEC 61260-1 (base 10, fc = 1000·10^(n/10), rotulados 10, 12,5, 16 … 31,5 … Hz) en todo el procesado y en la propagación; deslizador de frecuencia en la pestaña Propagación con lectura de N y TL de la banda y marca en la gráfica de N.
- **1.5.4**: promediado espacial en la estimación de N: profundidad del hidrófono ±Δz (5 puntos, por defecto ±2 m), distancia ±Δd y profundidad de la fuente ±Δz (3 puntos cada uno).
- **1.5.3**: mapa de propagación con escala de color jet (o viridis), zoom de la escala de niveles con la rueda del ratón, desplazamiento con Mayús + rueda, límites editables y escala automática con doble clic.
- **1.5.2**: uso sin conexión más robusto: con red lenta se abre la copia guardada a los 3,5 s, las fuentes se guardan al instalar e indicador «Disponible sin conexión» / «Sin conexión».
- **1.5.1**: opción «Qué corrige N» en la pestaña Propagación: nivel radiado (solo fondo y paredes, por defecto, comparable con DNV/ICES) o nivel de fuente monopolar (también la superficie).
- **1.5.0**: pestaña Propagación (N): modelo de fuentes imagen con superficie rugosa, fondo fluido (Rayleigh), paredes, N efectivo en la DWL, mapa de TL/N y aplicación del N por banda e hidrófono al procesado.
- **1.4.2**: selector de curva límite también en el resumen y en los resultados de cada pasada (sincronizado con Ajustes).
- **1.4.1**: las versiones nuevas se ven al recargar (sin esperar a la caché de GitHub Pages) y aviso cuando hay una versión nueva.
- **1.4.0**: arranque en blanco; proyectos Nuevo/Abrir/Guardar/Guardar como (.json con ajustes, GPS, pasadas y resultados), aviso de cambios sin guardar y restauración de la última sesión.
- **1.3.2**: velocidad sobre el fondo (SOG, media en ±5 s a partir de las posiciones) en eje secundario de la gráfica de distancia.
- **1.3.1**: el lector UNV acepta canales separados por un solo `-1` (antes solo leía el primer canal) y redondea la frecuencia de muestreo.
- **1.3.0**: sincronización señal–GPS (hora de cabecera UNV/.mat, manual o ajuste automático), ventana centrada en el CPA del GPS, corrección r(t) por segmento, lectura UNV ASCII más rápida.
- **1.2.1**: se quita la curva Silent(S) (sísmica).
- **1.2.0**: curvas límite DNV Silent R, E (tránsito y crucero silencioso), F (búsqueda ligera y arrastre pesado), A (prospección ligera y hélices de maniobra) y S (por tercio y global), seleccionables en Ajustes.
- **1.1.2**: iconos en más tamaños (48–512 px) y favicon.ico para el acceso directo del escritorio en Windows.
- **1.1.1**: instalable como aplicación en Chrome/Edge con su icono (manifiesto e iconos PNG) y uso sin conexión (service worker).
- **1.1.0**: ruido de fondo desde un fichero aparte (completo o un tramo), con asignación de canales y carga por lotes; ejemplo GPS sintético; número de versión e icono.
- **1.0.0**: primera versión: GPS y CPA, señal .mat/UNV/WAV, tendencia RMS, ventana DWL, nivel de fuente a 1 m con N·log10(r), resumen frente a SILENT(R)/ICES 209.
