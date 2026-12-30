# MedNER: etiquetado de entidades biomédicas en MedMentions

Trabajo de PLN (curso 2026-27). Reconocimiento de entidades (NER) biomédicas en
resúmenes de PubMed con el corpus MedMentions (versión *full*), ajustando
codificadores de tipo BERT para clasificación de tokens.

- **Z1:** modelo general (`bert-base-cased`) frente a biomédico
  (`microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext`), con la
  etiqueta única MED.
- **Z2:** efecto de la granularidad de las etiquetas con BiomedBERT:
  G1 = MED (1 clase), G2 = 15 grupos semánticos + UNK, G3 = 127 tipos + UnknownType.

## Cuadernos y orden de ejecución

Todos se ejecutaron en Kaggle con una GPU T4. Cada cuaderno descarga
MedMentions desde el repositorio oficial y lo convierte a BIO con el código del
enunciado. Los modelos guardados por un cuaderno se usan en los siguientes
añadiendo su salida como *Input* en Kaggle.

| Orden | Cuaderno | Qué hace |
|---|---|---|
| 1 | `medner-z1-bert-base-cased.ipynb` | Z1: entrena bert-base-cased con LR 2e-5, 3e-5 y 5e-5; elige por F1 en dev |
| 2 | `medner-z1-biomedbert.ipynb` | Z1: lo mismo con BiomedBERT. Su mejor modelo (LR 3e-5) es también **G1** de Z2 |
| 3 | `medner-z1-test.ipynb` | Z1: evalúa en test los dos modelos elegidos y guarda las predicciones |
| 4 | `z2-g2.ipynb` | Z2: entrena G2 (grupos semánticos; necesita `SemGroups_2018.txt` como *Input*) |
| 5 | `z2-g3.ipynb` | Z2: entrena G3 (tipos semánticos) |
| 6 | `medner-z2-test.ipynb` | Z2: evalúa G2 y G3 en test, evaluación colapsada a MED, cola larga y matriz de confusión |
| 7 | `z1-g1-semillas.ipynb` | G1 con las semillas 13 y 7 |
| 8 | `z2-g2-semillas.ipynb` | G2 con las semillas 13 y 7 |
| 9 | `analisis-errores-semillas.ipynb` | Tipología automática de errores (Tabla 6), muestra de 20 errores por configuración y media ± desviación de las semillas (Tablas 4 y 5). Solo lee `resultados/`, sin GPU |

## Configuración

- 3 épocas, batch 32, fp16, weight decay 0,01, scheduler lineal, `max_length` 256.
- Selección de la época con `load_best_model_at_end` y F1 en dev.
- Semilla 42 por defecto. G1 y G2 se repiten con las semillas 13 y 7, porque su
  diferencia en la evaluación colapsada es menor de un punto. G3 se entrena con
  una sola semilla.
- Evaluación con `seqeval` en modo estricto (IOB2). Todas las decisiones se
  toman con dev; test se usa una vez por sistema.

## Entorno

Kaggle Notebooks con una GPU T4 (imagen por defecto de diciembre de 2026).
Versiones de las librerías:

| Librería | Versión |
|---|---|
| Python | 3.13.18 |
| transformers | 5.20.2 |
| datasets | 4.8.5 |
| torch | 2.11.0 |
| evaluate | 0.4.6 |
| seqeval | 1.2.2 |
| numpy | 2.1.3 |

`transformers`, `datasets`, `torch` y `numpy` vienen preinstaladas en Kaggle;
`seqeval` y `evaluate` se instalan al principio de cada cuaderno con
`pip install -q seqeval evaluate`.

## Otros ficheros

- `resultados/`: predicciones en test guardadas por los cuadernos (`predicciones_test_*.json`, semilla 42, y `semilla_*.json`, semillas 13 y 7), con las que trabaja `analisis-errores-semillas.ipynb`.
- `figuras/`: figuras del informe (cola larga y matriz de confusión de G2),
  regeneradas a partir de los mismos datos y código que `medner-z2-test.ipynb`,
  con otro formato para que se lean en una columna: la de cola larga con G2 y
  G3 en vertical, y la matriz con letra más grande y la columna NADA al final.
- `SemGroups_2018.txt`: correspondencia entre tipos y grupos semánticos de UMLS
  (NLM), necesaria para G2. En Kaggle se añade como *Input*.

**Nota sobre los nombres:** en los cuadernos, el grupo propio de UnknownType se
llama `MEW`; en el informe y en este README se llama **UNK**. Son lo mismo.

## Uso de IA

En el desarrollo se ha usado Claude (Anthropic) como tutor y asistente. El
detalle está en la declaración de uso de IA del informe (Apéndice B).
