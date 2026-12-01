# Diseño del experimento V2 — triaje BI-RADS 0

Repetimos todo desde `features_DEFINITIVO.csv` (no se repite la extracción radiómica).
Cada decisión lleva su motivo y el fallo del experimento anterior que evita.

## 0. Pregunta del experimento
Dada una mama con resultado BI-RADS 0, ¿podemos ordenarla por riesgo de cáncer y repartirla en
3 zonas (verde / amarilla / roja) de forma que casi ningún cáncer caiga en verde y la zona roja
concentre muchos más cánceres que la media?
→ Lo que importa es **ordenar bien a las mamas** (AUC) y **dónde se cortan las zonas**.
F1 con umbral 0,5 no mide nada útil para esto, así que no se usa para elegir modelos.

## 1. Cohorte (comprobado en train.csv y features_DEFINITIVO.csv)
| Paso | Imágenes | Imágenes con cáncer |
|---|---|---|
| RSNA, sitio 1, BI-RADS 0 | 5.678 | 664 |
| − implantes | 5.392 | 651 |
| − fallos de extracción radiómica | 5.347 | 644 |
| − vistas no estándar (ML, AT) | **5.339** | **642** |

= 2.145 mamas (250 con cáncer, 11,7 %) de 1.999 pacientes.

- **Sitio 2 fuera (no se usa en ningún paso).** En RSNA el sitio 2 solo tiene BI-RADS 0 o vacío, y sus 494 cánceres están
  todos con BI-RADS vacío: sus "BI-RADS 0" (2.571 imágenes) tienen 0 cánceres. No es el mismo
  concepto de BI-RADS 0 que en el sitio 1, y además no tiene densidad. Meterlo creaba el atajo
  "sin densidad = sano" (fallo anterior: ImputeDensity0).
- **Sin deduplicar.** Las repeticiones son disparos distintos de la misma vista (cambia grosor
  y compresión). Quitarlas tiraba 142 imágenes con cáncer y de forma sesgada (las mamas con
  repetición tienen más cáncer: 13,7 % vs 10,4 %).
- **Limitación a documentar:** los 45 fallos de extracción incluyen 7 imágenes con cáncer (15,6 %).
- Densidad y edad faltan solo en 7 imágenes cada una → se rellenan con la mediana del train de
  cada fold (nunca con 0).

## 2. Unidad de análisis
- El modelo aprende **por imagen** (más ejemplos).
- La puntuación de cada **mama** = media de las probabilidades de todas sus imágenes
  (CC, MLO y repeticiones). Las zonas y todas las métricas finales son **por mama**.
- La etiqueta de cáncer es por mama (comprobado: todas las imágenes de una mama coinciden).
  Solo 146 pacientes tienen las dos mamas en la cohorte, así que mama ≈ paciente.

## 3. Partición
- Split **por paciente**, estratificado por cáncer: **80 % desarrollo / 20 % test** (seed 42).
  El test (~50 mamas con cáncer) **no se toca** hasta el final y se usa **una sola vez**.
- Dentro de desarrollo: **validación cruzada de 5 folds por paciente** (StratifiedGroupKFold).
- El split y los folds se guardan en un CSV para que todo sea reproducible.

## 4. Todo lo que "aprende" algo se ajusta solo con el train de cada fold
(fallo anterior: escalado y ranking con todos los datos; 287/480 pacientes del test estaban en el ranking)
- Escalado (StandardScaler).
- Relleno de NaN (mediana).
- Ranking de variables radiómicas (4 métodos).
- Ruido de aumentación.
Las copias con ruido solo existen dentro del train del fold (fallo anterior: cruzaban folds).

## 5. Variables
- **Siempre dentro:** edad, densidad (A–D → 1–4) y vista (CC/MLO). Son datos clínicos que
  existen en el cribado; no compiten en el ranking.
- **Radiómicas (474):** se ordenan con el consenso de 4 métodos, calculado en cada fold:
  mRMR, LASSO **logístico** (L1; antes era una regresión lineal sobre 0/1), Boruta y
  XGBoost+SHAP (contribuciones calculadas con XGBoost directamente, que evita el error
  `'[5E-1]'` de shap). Consenso = media de posiciones.
- Tamaños probados: top 15, 30, 59, 118, 237 y 474 radiómicas (≈ 3, 6, 12,5, 25, 50 y 100 %).

## 6. Desbalance
- **Un solo método:** pesos de clase `balanced` calculados en el train del fold.
  Sin undersampling (antes se tiraba el 85 % del train y además se ponían pesos → los cánceres
  pesaban ~12 veces de más).

## 7. Aumentación
- Ninguna / ruido gaussiano 1 % / 5 %. Ruido **aditivo** con σ = nivel × desviación de cada
  variable, solo en radiómicas (no en edad, densidad ni vista). Se queda solo si la CV dice
  que ayuda.
- Se elimina "SMOTE" (era RandomOverSampler y ya hay pesos de clase).

## 8. Modelos
- Regresión logística elastic net (de verdad: `penalty='elasticnet'`), SVM RBF, Random Forest,
  XGBoost, LightGBM, CatBoost y MLP, con rejillas pequeñas de hiperparámetros.
- **Voting:** media de las probabilidades de los 3 mejores (se evalúa directamente con sus
  predicciones fuera de fold).
- **Modelos de referencia** (para demostrar que la radiómica aporta algo):
  1) solo clínicas (edad + densidad), 2) solo radiómicas, 3) combinado.
- Cada combinación (modelo × hiperparámetros × nº de variables × aumentación) se evalúa con
  los mismos 5 folds.

## 9. Selección del modelo
- Criterio: **AUC por mama media de los 5 folds** (predicciones fuera de fold).
  Se miran también la especificidad con sensibilidad del 98 % (lo que importa para la zona
  verde) y la estabilidad entre folds.
- Nada del test interviene en la selección (fallo anterior: ganador y top-5 elegidos en test).

## 10. Umbrales del triaje y calibración
- Los umbrales verde/amarillo/rojo se eligen con las **predicciones fuera de fold de desarrollo**,
  con criterios fijados **antes** de mirar el test (ver punto 13).
- La calibración (Platt) se ajusta también con esas predicciones y **solo sirve para dar el
  riesgo en %**: como no cambia el orden, no cambia qué mama cae en cada zona.
  (Fallo anterior: el isotónico ajustado sobre el propio test creaba un escalón de probabilidad 0
  que daba VPN = 1 "por construcción".)
- Prevalencia calculada de los datos, no escrita a mano.

## 11. Modelo final y test
- Se reentrena la configuración ganadora con todo desarrollo (ranking incluido) y se guarda el
  **modelo entrenado completo** en el `.pkl` (scaler, variables, umbrales, calibrador).
- Se aplica **una vez** al test: AUC, sensibilidad/especificidad y las 3 zonas por mama.
- Intervalos de confianza al 95 % con bootstrap por paciente (2.000 repeticiones).
- Comparación con el modelo solo clínico (DeLong).
- Robustez: resultados por máquina (la 49 tiene el 86 % de las imágenes) y por densidad.

## 12. Notebooks
- `01_cohorte_split.ipynb`: cohorte, split desarrollo/test, folds → `datos/`
- `02_cv_modelos.ipynb`: ranking por fold + todas las combinaciones en CV → `resultados/cv/`
- `03_triaje_test.ipynb`: modelo final, umbrales, calibración, test, IC → `resultados/final/`, `modelos/`
- `04_explicabilidad.ipynb` (después, sobre el modelo final).

## 13. Criterios de las zonas (decididos el 21/10/2026, antes de ver el test)
- **Verde:** la zona más grande posible dejando como máximo el **2 % de los cánceres** de
  desarrollo en verde (sensibilidad ≥ 98 % con predicciones fuera de fold).
  Umbral = puntuación del cáncer en la posición floor(0,02 × nº cánceres) + 1 empezando por abajo.
- **Rojo:** puntuación por encima del percentil 90 de las mamas sanas de desarrollo
  (**especificidad 90 %**).
- **Amarillo:** todo lo que queda en medio.
- Ejecución completa en el portátil de Nagore (VS Code), con `requirements.txt` de versiones fijas.

## 14. Registro
- 21/10/2026: diseño y criterios de las zonas fijados (secciones 1–13) **antes** de cualquier ejecución.
- 21/10/2026: prueba técnica de los 3 notebooks (Claude, en una copia aparte) para comprobar que el código
  funciona: versión reducida (7 modelos, 2 tamaños, 2 niveles de ruido, Boruta con 5 iteraciones, menos árboles
  y **el ranking del fold 0 copiado en todos los folds**). Esa prueba pasó por el test una vez; sus números
  **no son resultados** y no se ha cambiado nada del diseño por ellos. Sus figuras están en `_prueba_tecnica/`.
- 21/10/2026: **sitio 2 descartado del TFG actual.** Regla comprobada: en el sitio 1, BI-RADS 0 = (cáncer o
  `difficult_negative_case`), imagen por imagen (5.678/5.678). Aplicada al sitio 2 reconstruiría una cohorte
  BI-RADS 0 de 3.185 imágenes (1.555 mamas, 238 con cáncer), pero 614 imágenes no tienen radiómicas ni máscara,
  y las máscaras deben hacerse con el mismo proceso que las del sitio 1. Queda como **línea futura: validación
  externa** (modelo sin densidad, porque el sitio 2 no la tiene). Las 2.571 imágenes del sitio 2 ya extraídas
  no se usan en ningún análisis (solo contienen negativos).
- Entorno: Python 3.13 del portátil de Nagore, `.venv` dentro de EXPERIMENTO_V2.

## 15. Prueba añadida: radiómica de la axila (fijada el 22/10/2026, antes de ver ningún resultado de axila)
Resultado de CV del notebook 02 (sin axila): clínicas solas AUC 0,705; ganador 0,712; solo radiómicas 0,608.
Antes de abrir el test se prueba **una única hipótesis**: la región axilar aporta información (lo que vio la radióloga en los FN).
- **Por qué no se usa `features_axila.csv` (FASE1B):** fuga entre train/val/test (aumentos antes del split, val_acc = 1,0),
  no tenía en cuenta el lado de la mama, negativos siempre del mismo sitio (aprendió posición/fondo), preprocesado distinto
  entre VinDr y RSNA, entrenamiento interrumpido y señal nunca comprobada. Queda descartado.
- **Por qué no se rehace el detector:** VinDr no está disponible aquí y solo tiene 57 ganglios sospechosos en MLO → línea futura.
- **Qué se hace (`00_axila_extraccion`):** en el DICOM original de cada MLO (en las homogeneizadas la zona está saturada en blanco),
  ROI = 30 % superior × 40 % del lado de la pared torácica del contorno del cuerpo, intensidad normalizada con el cuerpo de la imagen,
  PyRadiomics con la misma configuración que la mama a 0,5 mm (474 variables `axila_*`). Sin etiquetas.
  Las máscaras originales de mama (`RADIOMICS/Mascaras`) no están en el disco, por eso la ROI sale del contorno del cuerpo.
- **Cómo se evalúa (`02b_cv_axila`):** mejor configuración de cada familia del 02 + top-10 o top-30 variables de axila
  (ranking por mama con los 4 métodos, solo train de cada fold). Mismos folds. Una mama recibe la media de sus MLO.
- **Decisión fijada:** el ganador final es la mayor AUC media por mama entre todo (02 + 02b). Si la axila no mejora, se queda
  el modelo sin axila. No se probará nada más antes de abrir el test.
- Se ejecuta con un entorno aparte de Python 3.9 (`.venv_rad`, `requirements_rad.txt`).
- 22/10/2026: prueba técnica de 00, 02b y 03 (Claude, copia aparte, 400 MLO, Boruta 5 iteraciones, configuración de axila
  puesta a mano en 03 para probar el código). Igual que la anterior, sus números no son resultados ni cambian el diseño.

## 16. Decisión 22/10/2026: rehacer desde el DICOM (V3)
Se para la V2 antes de abrir el test. Motivos comprobados: la ventana del preprocesado satura ~10 % de los píxeles de la mama
(12 % en densidad C), cada imagen se estira con su propia ventana, resize con píxel falso de 1 mm, máscaras originales no
disponibles, máquina 93 sin procesar, PyRadiomics parado en Python 3.9. El test del sitio 1 **sigue sin usarse** (las dos
pruebas técnicas del registro usaron versiones de juguete). Plan completo: documento "Plan V3 — Triaje BI-RADS 0 desde cero".
Los notebooks 01–03 se reutilizan; el split del sitio 1 se mantiene.
