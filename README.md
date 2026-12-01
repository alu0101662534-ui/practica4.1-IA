# Práctica de Inteligencia Artificial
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


