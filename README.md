# Práctica de Inteligencia Artificial
Grupo PE102  
Enlace al Google Colab parte 1: [Enlace](https://colab.research.google.com/drive/1zmUiySZb4YghGo57zFiZUMSGJh3ToWHU?usp=sharing)  
Enlace al Google Colab parte 2(Texto a Texto con LLM): [Enlace](https://colab.research.google.com/drive/1b1YEkkbwiU8je0iRtqvON-gXLxC0h3eA?usp=sharing)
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
## 4. Generación de leyenda a partir de imagen
Para este apartado se utilizó el modelo preentrenado nlpconnect/vit-gpt2-image-captioning, que combina un codificador visual ViT con un decodificador GPT-2 para generar automáticamente una descripción textual de una imagen. Tal como exige el enunciado, se utilizó la misma imagen del perro empleada en el apartado de detección de objetos. La ejecución se realizó en CPU y la leyenda se generó mediante beam search con cuatro haces.

### Comentario de los resultados
El modelo generó la leyenda "a white dog standing in a grassy field", que puede traducirse como "un perro blanco de pie en un campo de hierba".

La descripción identifica correctamente al perro como elemento principal y lo sitúa en un entorno con hierba, por lo que el resultado es coherente con la imagen analizada. La leyenda es breve, gramaticalmente comprensible y no introduce elementos ajenos a la escena.

Este apartado también permite apreciar la diferencia entre la detección de objetos y la generación de leyendas. Mientras que DETR devuelve una categoría, una puntuación de confianza y una caja delimitadora que localiza al animal, el modelo de generación de leyendas produce una descripción global de la escena, sin indicar coordenadas ni puntuaciones asociadas a los objetos. En este caso, ambos modelos proporcionan resultados coherentes entre sí: DETR detecta un perro y el generador de leyendas lo describe dentro de su entorno.

### Extracto del log de ejecución
```text
========================================
4. GENERACIÓN DE LEYENDAS DE IMÁGENES
========================================
Modelo: nlpconnect/vit-gpt2-image-captioning
Imagen: https://raw.githubusercontent.com/pytorch/hub/master/images/dog.jpg
Resolución: 1546x1213
Dispositivo: CPU
Método de generación: beam search, num_beams=4
Leyenda generada: a white dog standing in a grassy field
Generación de leyenda terminada correctamente.
```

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

## 6. Texto a texto con LLM

Para este apartado se utilizó el modelo **Qwen/Qwen2.5-1.5B-Instruct**, un modelo de lenguaje ajustado para seguir instrucciones. Se eligió esta alternativa, permitida por el enunciado al indicar que puede utilizarse MPT-7B-Instruct u otro chatbot basado en LLM, debido a las incompatibilidades encontradas entre las dependencias del cuaderno original de MPT-7B y el entorno de ejecución.

La ejecución se realizó en Google Colab con una GPU **Tesla T4**, utilizando precisión `float16` y generación determinista. Se llevaron a cabo tres pruebas: responder a una pregunta sencilla sobre aprendizaje automático, resumir un artículo de práctica distinto del empleado en el cuaderno original y extraer los puntos clave de ese mismo artículo.

Las advertencias relacionadas con la autenticación en Hugging Face y con el uso de un parámetro obsoleto no impidieron cargar el modelo ni completar las generaciones.

### Comentario de los resultados

**Respuesta a una pregunta sencilla**

Se preguntó al modelo qué es el sobreajuste en aprendizaje automático y se le pidió que respondiera en tres frases, mencionando dos formas de reducirlo.

La respuesta comienza con una explicación correcta: indica que el sobreajuste se produce cuando el modelo aprende demasiado bien los datos de entrenamiento, incluidos su ruido y sus fluctuaciones aleatorias, lo que perjudica su rendimiento sobre datos nuevos. También menciona acertadamente la regularización como una técnica para reducir este problema.

Sin embargo, la respuesta contiene un error importante al afirmar que otra forma de reducir el sobreajuste consiste en aumentar la complejidad del modelo añadiendo más características o capas. En general, incrementar la complejidad puede aumentar la capacidad del modelo para ajustarse excesivamente a los datos de entrenamiento, por lo que no debe presentarse como una solución general. Entre las alternativas adecuadas habría sido preferible mencionar la obtención de más datos de entrenamiento, el aumento de datos, la simplificación del modelo o la detención temprana.

La referencia a la validación cruzada también necesita un matiz: esta técnica resulta útil para evaluar y seleccionar modelos y puede ayudar a detectar el sobreajuste, pero no garantiza por sí sola una buena generalización. Además, la salida contiene cuatro frases en lugar de las tres solicitadas. Por tanto, aunque la respuesta es fluida y comienza con una definición correcta, no es completamente fiable ni sigue exactamente todas las instrucciones.

**Resumen de un artículo**

En la segunda prueba se solicitó un resumen de un solo párrafo, con un máximo de 90 palabras y utilizando exclusivamente la información del artículo.

El resumen identifica correctamente los elementos principales del texto: el programa piloto de Riverton para reducir los residuos alimentarios, la separación de los residuos por parte de los establecimientos, su transformación en compost, la formación recibida, las 18 toneladas recogidas durante los tres primeros meses y la reducción media del 30 % de materia orgánica en los contenedores de basura general. También menciona las dificultades relacionadas con el espacio y los horarios de recogida y la revisión prevista antes de decidir una posible ampliación.

El contenido es coherente y no se aprecian incorporaciones relevantes de información externa o inventada. Las omisiones, como las aproximadamente 4.000 comidas donadas, son aceptables en un texto que pretende sintetizar el artículo.

No obstante, el modelo incumplió la restricción de extensión: el resumen tiene aproximadamente 110 palabras, por encima del máximo de 90 indicado en el prompt. En consecuencia, el resultado es adecuado desde el punto de vista del contenido, pero no respeta completamente las condiciones formales de la instrucción.

**Extracción de puntos clave**

En la última prueba se pidieron exactamente cinco viñetas concisas, sin añadir hechos ni explicaciones que no estuvieran presentes en el artículo.

La información extraída es, en general, fiel al texto. La respuesta recoge la participación de 40 establecimientos, la frecuencia de recogida, la producción de compost, las acciones formativas, los resultados obtenidos, las comidas donadas, las dificultades del programa y los aspectos que se evaluarán antes de su posible ampliación. No se observan errores factuales evidentes comparables al detectado en la primera prueba.

El principal problema vuelve a ser el seguimiento del formato solicitado: el modelo generó **nueve viñetas en lugar de cinco**. Por tanto, la extracción resulta informativa y bastante completa, pero no cumple una instrucción explícita y fácilmente comprobable.

En conjunto, las pruebas muestran que el modelo puede responder preguntas y procesar textos sin necesidad de un entrenamiento específico para cada tarea. Las tres generaciones se completaron en 4.76, 5.02 y 5.37 segundos, respectivamente. Sin embargo, los resultados también evidencian dos limitaciones: una respuesta gramaticalmente correcta puede contener errores conceptuales, y un contenido mayoritariamente fiel al original no garantiza que se respeten todas las instrucciones. Por ello, las salidas deben revisarse tanto en su exactitud como en su formato antes de utilizarlas.

### Extracto del log de ejecución

Se abrevian los prompts que contienen el artículo completo. Las respuestas y las métricas de ejecución se conservan íntegras.

```text
======================================================================
COMPROBACIÓN DEL ENTORNO
======================================================================
Transformers: 5.23.0
PyTorch: 2.14.1+cu130
GPU disponible: True
GPU: Tesla T4

Modelo: Qwen/Qwen2.5-1.5B-Instruct
Precisión: float16
Generación determinista: do_sample=False
Modelo cargado correctamente.

======================================================================
PRUEBA 1. PREGUNTA SIMPLE SOBRE APRENDIZAJE AUTOMÁTICO
======================================================================
PROMPT:
In machine learning, what is overfitting? Answer in three clear sentences and mention two ways to reduce it.

RESPUESTA:
Overfitting occurs when a model learns the training data too well, capturing noise and random fluctuations instead of the underlying pattern. This results in poor performance on new, unseen data. Two common methods to reduce overfitting are regularization and increasing the complexity of the model by adding more features or layers. Additionally, using cross-validation can help prevent overfitting by ensuring that the model generalizes well to new data.

Tiempo: 4.76 segundos
Tokens nuevos: 84

======================================================================
PRUEBA 2. RESUMEN DE UN ARTÍCULO
======================================================================
PROMPT:
Summarize the following article in one paragraph of no more than 90 words. Use only information explicitly stated in the article.

[Artículo de práctica sobre el programa piloto de Riverton para reducir los residuos alimentarios]

RESPUESTA:
In January, Riverton's city council launched a six-month pilot program to reduce food waste from local restaurants and cafes. Businesses agreed to separate unavoidable food waste and place it in special containers provided by the council. The containers are collected three times a week and taken to a nearby facility for conversion into compost. Participating businesses received training on purchasing, storing ingredients, and donating unsold food. After three months, the program collected 18 tonnes of food waste, reducing organic material in general rubbish bins by an average of 30%. However, the program faced challenges with space and collection times, and the council plans to review these issues before deciding on expansion.

Tiempo: 5.02 segundos
Tokens nuevos: 134

======================================================================
PRUEBA 3. EXTRACCIÓN DE PUNTOS CLAVE
======================================================================
PROMPT:
Extract the key information from the following article. Return exactly five concise bullet points. Do not add facts, opinions or explanations that are not present in the article.

[Se utiliza el mismo artículo de práctica]

RESPUESTA:
- City council launched a six-month pilot program in January to reduce food waste from local restaurants and cafes.
- Forty businesses agreed to separate unavoidable food waste and place it in special containers provided by the council.
- Containers are collected three times a week and taken to a nearby facility for conversion into compost.
- Participating businesses received training on purchasing, storing ingredients, and donating unsold food.
- After three months, the program collected 18 tonnes of food waste.
- Businesses reduced organic material in general rubbish bins by an average of 30%.
- Local charity coordinated donations of approximately 4,000 meals.
- Program faced challenges with space and timing issues for collection and training sessions.
- Council will review collection schedule, offer evening training, and evaluate costs, waste reduction, and affordability before deciding on expansion.

Tiempo: 5.37 segundos
Tokens nuevos: 168

======================================================================
EJECUCIÓN TERMINADA CORRECTAMENTE
======================================================================
Resultados guardados en: /content/resultados_llm.txt
```
