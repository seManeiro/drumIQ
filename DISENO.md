# DrumAlign — diseño del prototipo

Edición automática de batería grabada sobre click: detectar cada golpe, cortar todos los
tracks en el mismo punto, mover cada fragmento a su lugar (grilla del click y/o groove de
otros instrumentos), rellenar huecos y hacer crossfades que suenen naturales.
Reemplaza el trabajo manual de cortar, acomodar y hacer crossfades en Pro Tools.

## Alcance del prototipo (v0)

- **Plataforma objetivo:** macOS (Python 3, se puede probar también en Windows y Linux).
- **Formato:** herramienta de línea de comandos que lee WAVs exportados de Pro Tools y
  escribe WAVs editados para reimportar. Más adelante: app nativa (JUCE) y plugin ARA2.
- **Batería:** grabada con **dos overheads** (un archivo estéreo o dos mono).
  Hay que dejarlo preparado para sumar más micrófonos (kick, snare, rooms) después.
- **Referencias de groove:** **hasta 2 tracks** (por ejemplo bajo y guitarra), opcionales.
- **Dependencias:** numpy, scipy, soundfile (matplotlib opcional para gráficos).

## Entrada / salida (CLI propuesta)

```
python drumalign.py --drums OH_L.wav OH_R.wav --bpm 120 [--start 0.0 | --click click.wav]
                    [--refs bajo.wav guitarra.wav] [--ref-weights 1 1]
                    [--groove-mode hybrid|local|template] [--groove-amount 1.0]
                    [--strength 1.0] [--subdiv 4] [--beats-per-bar 4]
                    [--window-ms N] [--threshold 0.07] [--ghost 0.15] [--min-gap-ms 50]
                    [--preroll-ms 5] [--xfade-ms 3]
                    [--out carpeta] [--preview] [--plot] [--dry-run]
```

Salidas:
- `<nombre>_edit.wav` por cada track de batería (mismo formato y resolución que la entrada).
- `report.csv`: un golpe por fila (tiempo original, posición compás.tiempo.sub, grilla,
  offset de groove, destino, desplazamiento en ms, tipo: corte / ghost / fuera de ventana / fusionado,
  relleno en ms).
- `--preview`: mezcla antes/después (batería + referencias) para escuchar rápido.
- `--plot`: PNG con formas de onda antes/después, grilla y ataques de las referencias.
- Verificación automática: vuelve a detectar los golpes en la salida y reporta el error
  promedio respecto al destino, antes y después.

## Algoritmo

### 1. Detección de golpes (sobre todos los tracks de batería juntos)
- Función de detección: flujo espectral (log-magnitud, solo incrementos positivos) sobre la
  mezcla mono de los overheads. n_fft 1024 (2048 a más de 50 kHz), hop = n_fft/8.
  Se procesa por bloques para no usar mucha memoria en tomas largas.
- Picos: máximo local en ±30 ms, por encima del promedio móvil más `--threshold`,
  separación mínima `--min-gap-ms` (si hay dos picos cerca, gana el más fuerte).
- Refinamiento al sample: envolvente = máximo |x| entre canales con retención hacia atrás
  de unos 8 ms (para que los cruces por cero de un bombo no corten el ataque). Se busca
  hacia atrás desde el pico el último punto por debajo de base + 20% de la subida.
- Ghost notes: golpes con fuerza menor a `--ghost` × (máximo local en ±1 s) no se cortan:
  viajan dentro del fragmento anterior.

### 2. Destino de cada golpe
- Grilla: período = 60 / bpm / subdiv. El inicio sale de `--start` o del primer golpe del
  `--click` (y se avisa si el BPM estimado del click no coincide).
- Cada golpe va a la subdivisión más cercana. Si se aleja más de `--window-ms`
  (por defecto 40% del período), no se mueve (por ejemplo tresillos en un fill).
  Si dos golpes caen en la misma subdivisión, se corta solo en el más cercano.
- Groove de referencia (hasta 2 tracks): se detectan los ataques de cada referencia con el
  mismo detector y, para cada subdivisión, se guarda el desvío respecto de la grilla.
  - `local`: usa el desvío de la referencia en esa misma subdivisión (promedio ponderado
    si las dos referencias tocan ahí).
  - `template`: mediana del desvío por posición dentro del compás (al menos 3 apariciones),
    combinando las referencias por peso.
  - `hybrid` (por defecto): local si hay ataque de referencia cerca, si no template, si no 0.
- destino = grilla + groove_amount × groove;
  desplazamiento = strength × (destino − original).
- Se fusionan los cortes cuyo desplazamiento casi no cambia respecto del anterior
  (< 0.5 ms), para tener menos crossfades. También se descartan los cortes que dejarían
  fragmentos de menos de 20 ms o desordenados.

### 3. Render (coherente en fase)
- Los mismos cortes y desplazamientos (en samples) se aplican a **todos** los canales de
  todos los tracks de batería.
- Punto de corte = ataque − preroll (5 ms). Cada fragmento i ocupa en la salida desde
  (J_i − xfade) hasta J_{i+1}, con J = corte + desplazamiento.
- Crossfades de potencia constante (sin/cos) de `--xfade-ms`, terminando en J_{i+1}, es decir
  antes del ataque del golpe siguiente: el transiente queda intacto.
- **Superposición** (el siguiente golpe se adelanta): se recorta la cola del fragmento anterior.
- **Hueco** (el siguiente golpe se atrasa): si el hueco es menor que preroll − 1 ms, se
  extiende el fragmento anterior en forma natural. Si es mayor, extenderlo dejaría sonar el
  ataque siguiente (doble golpe, el defecto clásico de Beat Detective), así que se rellena
  repitiendo la cola:
  - se busca por correlación cruzada una longitud de loop L (10–80 ms) que empalme sin
    saltos, sin volver a menos de 15 ms del ataque del propio fragmento;
  - se repite el tramo [límite − L, límite] con crossfade de unos 5 ms (lineal si la
    correlación es mayor a 0.8, de potencia constante si no);
  - se aplica una ganancia g^k por repetición, estimada con el RMS, para que la cola siga
    decayendo en forma natural;
  - si no hay espacio para un loop, se extiende igual y se marca en el reporte para revisar.

## Pruebas
- Generador de toma sintética (`make_test_take.py`): bombo, redoblante, hi-hat, crash y una
  sala simple, en dos overheads con distintos retardos por instrumento. Timing humanizado
  conocido, ghost notes, click y dos referencias (bajo "atrás" en 2 y 4, guitarra empujando
  los contratiempos), con su groove real guardado en CSV.
- Medir: error de los golpes de salida respecto del destino esperado, ausencia de dobles
  golpes en los rellenos y coherencia L/R (mismo desplazamiento en ambos canales).
- Después: probar con tomas reales del usuario (overheads exportados de Pro Tools en WAV,
  con su BPM).

## Próximos pasos (después del prototipo)
1. Más micrófonos (cortes detectados en kick/snare/toms y aplicados a todos los tracks).
2. Tempo variable (tempo map), swing en la grilla, compensación de latencia de las referencias.
3. Interfaz para revisar los cortes marcados.
4. App nativa para Mac (C++/JUCE) y luego plugin ARA2 para usar dentro de Pro Tools.
