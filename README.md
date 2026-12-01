# Práctica de Inteligencia Artificial
Grupo PE102
## 1. Análisis de sentimientos

Para este apartado se utilizaron los modelos **SaBERT-Spanish-Sentiment-Analysis**, para clasificar los textos como positivos o negativos; **bert-base-multilingual-uncased-sentiment**, para asignarles una puntuación de una a cinco estrellas; y **opus-mt-es-en**, para traducirlos del español al inglés.

### Modificación realizada

Se añadió la siguiente frase, que contiene una crítica inicial y una valoración final positiva:

> Aunque la película empezó siendo un poco lenta, el final fue emocionante y salí del cine encantado.

### Comentario de los resultados

La frase nueva fue clasificada como **Positive** (*score* = 0,999656) y obtuvo **4 estrellas** tanto en español como en inglés, resultado coherente con su valoración global positiva, a pesar de la crítica inicial. La frase negativa fue clasificada como **Negative** (*score* = 0,999477) y obtuvo 2 estrellas en español y 3 en inglés, mostrando una ligera variación tras la traducción. En cambio, «malo muy bueno» fue considerada positiva por SaBERT, pero recibió 1 estrella, lo que evidencia la dificultad de interpretar frases ambiguas. En general, los modelos distinguieron adecuadamente las opiniones claras, aunque sus resultados deben revisarse: el *score* indica confianza en la etiqueta, no el grado de positividad.

### Log de ejecución

```text
========================================
1. ANÁLISIS DE SENTIMIENTOS
========================================

Frase ambigua
Texto en español: malo muy bueno
Clasificación positiva/negativa: Positive | score=0.739704
Puntuación en español: 1 star | score=0.661009
Traducción al inglés: bad very good
Puntuación en inglés: 1 star | score=0.365374

Frase negativa
Texto en español: Sería una lástima que el tema no les resultara interesante.
Clasificación positiva/negativa: Negative | score=0.999477
Puntuación en español: 2 stars | score=0.445244
Traducción al inglés: It would be a shame if they didn't find the subject interesting.
Puntuación en inglés: 3 stars | score=0.376230

Frase nueva
Texto en español: Aunque la película empezó siendo un poco lenta, el final fue emocionante y salí del cine encantado.
Clasificación positiva/negativa: Positive | score=0.999656
Puntuación en español: 4 stars | score=0.602979
Traducción al inglés: Although the film began to be a little slow, the ending was exciting and I left the enchanted cinema.
Puntuación en inglés: 4 stars | score=0.500841

Análisis de sentimientos terminado correctamente.
```

---

## 2. Detección de objetos en imágenes

Para este apartado se utilizó el modelo preentrenado **DETR (facebook/detr-resnet-50)** con una nueva imagen obtenida del repositorio de PyTorch Hub. Se estableció un umbral de confianza de **0,7** y se dibujaron sobre la imagen las etiquetas y cajas delimitadoras obtenidas.

### Comentario de los resultados

El modelo detectó un único objeto, etiquetado como **dog** (perro), con una confianza de **0,898682**. Al revisar visualmente la imagen anotada, se comprobó que la caja delimitadora se ajusta correctamente al animal, por lo que la detección es adecuada. El valor *score* indica la confianza del modelo en la etiqueta asignada, no una garantía de que el resultado sea correcto.

### Log de ejecución

```text
========================================
2. DETECCIÓN DE OBJETOS EN IMÁGENES
========================================
Modelo: facebook/detr-resnet-50
Imagen: https://raw.githubusercontent.com/pytorch/hub/master/images/dog.jpg
Resolución: 1546x1213
Umbral de confianza: 0.7
Número de detecciones: 1
Detección 1: dog | score=0.898682 | caja=[xmin=159.00, ymin=36.00, xmax=1458.00, ymax=1153.00]
Imagen anotada: (./dog_output.png)
Detección de objetos terminada correctamente.
```
![Imagen de perro output](./dog_output.png)


---

## 3. Reconocimiento de texto manuscrito (OCR)

Para este apartado se utilizó el modelo preentrenado **TrOCR (microsoft/trocr-base-handwritten)** con una nueva imagen que contenía una frase manuscrita en inglés. El objetivo era extraer automáticamente el texto y compararlo con la frase original.

### Comentario de los resultados

El modelo reconoció correctamente todas las palabras de la frase manuscrita. La única diferencia respecto al texto esperado es que escribió **Intelligence** con mayúscula inicial, un cambio de formato que no altera el contenido ni el significado de la frase. Por tanto, el reconocimiento fue adecuado para la imagen utilizada.

### Log de ejecución

```text
========================================
3. RECONOCIMIENTO DE TEXTO MANUSCRITO
========================================
Modelo: microsoft/trocr-base-handwritten
Imagen proporcionada: 2026-12-01_Captura_18-24-26.png
Resolución: 1227x284
Texto esperado: Artificial intelligence helps people learn
Texto reconocido: Artificial Intelligence helps people learn
Reconocimiento de texto manuscrito terminado correctamente.
```
![manuscrito](./manuscrito.png)
