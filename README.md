# Práctica de Inteligencia Artificial
Grupo PE102
Enlace al Google Colab parte 1: [Enlace](https://colab.research.google.com/drive/1zmUiySZb4YghGo57zFiZUMSGJh3ToWHU?usp=sharing)
Enlace al Google Colab parte 2: [Enlace]()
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

El modelo reconoció correctamente todas las palabras de la frase manuscrita. Por tanto, el reconocimiento fue adecuado para la imagen utilizada.

### Log de ejecución

```text
========================================
3. RECONOCIMIENTO DE TEXTO MANUSCRITO
========================================
Modelo: microsoft/trocr-base-handwritten
Imagen proporcionada: 2026-12-01_Captura_18-24-26.png
Resolución: 1227x284
Texto esperado: Artificial Intelligence
Texto reconocido: Artificial Intelligence
Reconocimiento de texto manuscrito terminado correctamente.
```
![manuscrito](./manuscrito.png)
---
---

## 4. Generación de leyendas a partir de imágenes

Para este apartado se utilizó el modelo preentrenado **nlpconnect/vit-gpt2-image-captioning**, que combina un codificador visual ViT con un decodificador GPT-2 para generar automáticamente una descripción textual de una imagen. Se utilizó una nueva fotografía de un delfín saliendo del agua y la ejecución se realizó en CPU.

### Comentario de los resultados

El modelo generó la leyenda "a man is flying through the air while holding onto a yellow parasol", que puede traducirse como "un hombre vuela por el aire mientras se sujeta a un parasol amarillo". Aunque la ejecución finalizó correctamente, la descripción no se corresponde con el contenido de la fotografía: no identifica al delfín ni al agua e introduce una persona y un parasol que no forman parte de la escena.

Este resultado muestra que una leyenda gramaticalmente comprensible no garantiza una interpretación visual correcta. Los modelos preentrenados pueden generar descripciones erróneas para determinadas imágenes, por lo que es necesario contrastar siempre sus salidas con el contenido real.

### Extracto del log de ejecución

```text
Device set to use cpu

========================================
4. GENERACIÓN DE LEYENDAS DE IMÁGENES
========================================
Modelo: nlpconnect/vit-gpt2-image-captioning
Imagen proporcionada: delfin saliendo del agua.jpg
Resolución: 1920x1200
Leyenda generada: a man is flying through the air while holding onto a yellow parasol
Generación de leyenda terminada correctamente.
```
![delfinsaliendodelagua](./delfin_agua.png)

## 5. Generación de imágenes a partir de texto

Para este apartado se utilizó el modelo preentrenado **Stable Diffusion**, mediante su implementación en **KerasCV**, para generar una imagen a partir de una descripción textual. Se empleó el prompt "a red fox walking through a snowy forest, photorealistic", que puede traducirse como "un zorro rojo caminando por un bosque nevado, fotorrealista". Se generó una única imagen con una resolución de 512 x 512 píxeles, utilizando 25 pasos de generación y una semilla fija de 42.

### Comentario de los resultados

El modelo generó una imagen coherente con el contenido del prompt. En primer plano aparece un zorro rojo desplazándose sobre la nieve, mientras que en el fondo se distinguen troncos de árboles desenfocados y partículas que sugieren la presencia de una nevada. La iluminación, los colores y la profundidad de campo contribuyen a obtener una apariencia próxima al estilo fotorrealista solicitado.

Por tanto, la salida representa correctamente los elementos principales de la descripción: el zorro rojo, el bosque y el entorno nevado. A diferencia de lo ocurrido en el apartado de generación de leyendas, en este caso no se observa una discrepancia significativa entre la entrada proporcionada y el resultado obtenido.

El proceso de generación duró 1275.06 segundos, aproximadamente 21 minutos y 15 segundos. Aunque el tiempo de ejecución fue elevado, el proceso finalizó correctamente y permitió guardar la imagen generada. Este resultado pone de manifiesto el coste computacional de los modelos de difusión, cuyo tiempo de inferencia puede variar según el hardware disponible, el número de pasos y la configuración utilizada. Además, el uso de una semilla fija facilita la repetición del experimento bajo las mismas condiciones.

### Extracto del log de ejecución

```text
========================================
GENERACIÓN DE IMÁGENES A PARTIR DE TEXTO
========================================
Modelo: Stable Diffusion mediante KerasCV
Prompt: a red fox walking through a snowy forest, photorealistic
Imágenes generadas: 1
Resolución: 512x512
Pasos de generación: 25
Semilla: 42
Tiempo de generación: 1275.06 segundos
Archivo guardado: /content/imagen_generada_zorro.png
Generación de imagen terminada correctamente.
```
![zorro](./zorro_en_la_nieve.png)
