# Artículo Medical Image Analysis — diseño y registro de decisiones

Carpeta separada del TFG. Parte del experimento V2 (`D:\TFG\EXPERIMENTO_V2`), que ya corrige los fallos
de la auditoría del borrador anterior (ver `EXPERIMENTO_V2/DISENO.md`, secciones 0–14).
Lo que no está aquí sigue igual que en ese documento.

## Qué entra y qué no
- Entra: sitio 1 de RSNA, BI-RADS 0, sin implantes, CC/MLO, radiómica ya extraída (`features_DEFINITIVO.csv`),
  edad y densidad. Mismo split desarrollo/test y mismos 5 folds del V2.
- No entra: axila (sección 15 del V2), nada del V3 del TFG, sitio 2.
- El test **no se ha abierto** (comprobado el 24/11/2026: `EXPERIMENTO_V2` no tiene resultados de test
  y `03_triaje_test.ipynb` no tiene salidas). Se abrirá **una sola vez**, al final.

## Origen de las variables radiómicas (comprobado en disco, 24/11/2026 noche)
- `features_DEFINITIVO.csv` (Extraccion_Abril) = valores idénticos a `features_completo_checkpoint.csv`
  del 14/04/2026, generado por `ML/CODIGOS DEFINITIVOS/CODIGO_0.ipynb`.
- CODIGO_0 usó las máscaras **originales** del SAM2-UNet (`RADIOMICS/Mascaras/*_mask.dcm`, valor 65535),
  7.963/7.963 encontradas, 0 fallback, 68 fallos. **No** usó `Mascaras_Limpias` (FASE1A se ejecutó
  después, 27–30/04/2026, en modo morfológico, y no alimenta este artículo).
- Imágenes: `RADIOMICS/Imagenes` = idénticas píxel a píxel a `Homogeneas16bitsV3` (1.024 × 1.979).
  SimpleITK lee espaciado 1,0 en todas → `resampledPixelSpacing [1,1]` no remuestrea; σ del LoG en píxeles.
- Parámetros: Original + Wavelet + LoG (1,2,3), firstorder/GLCM/GLRLM/GLSZM/NGTDM, binCount 32, force2D.
- Máscaras originales recuperadas del Drive (25/11/2026) y guardadas en `RSNA/RADIOMICS/Mascaras_originales/pred_masks_dcm.zip`
  (7.963 máscaras). Comprobado: cubren las 5.339 imágenes de la cohorte, y en 300 imágenes al azar la media de
  intensidad dentro de la máscara coincide con `original_firstorder_Mean` (diferencia máxima 7e-12).

## Registro
- **24/11/2026 — Comprobación.** La CV del V2 se reproduce: solo clínico AUC por mama 0,706; ganador
  (voting LogReg + SVM + LGBM) 0,711–0,712; solo radiómica 0,604–0,608.
- **24/11/2026 — Pruebas exploratorias (solo desarrollo, descartadas).** Normalizar la radiómica por máquina
  (0,704), densidad en one-hot (0,709), agregar la mama con el máximo en vez de la media (0,710).
  Ninguna mejora → no se usan. Se declaran en el artículo como análisis exploratorios.
- **24/11/2026 — Búsqueda ampliada de hiperparámetros (desviación declarada respecto a V2 §15,
  que decía "no se probará nada más").** Motivo: la rejilla del V2 era pequeña. Búsqueda aleatoria de
  30 combinaciones por familia (7 familias: LogReg elastic net con y sin splines de edad, SVM RBF, MLP,
  LightGBM, XGBoost, Random Forest, CatBoost), nº de radiómicas {15, 30, 59, 118, 237, 474} y ruido
  {0, 1 %, 5 %}, semilla 42, mismos folds, mismo preprocesado por fold. Selección: AUC media por mama en CV,
  junto con las 416 combinaciones del V2. Ensembles evaluados: media de los 3 mejores de familias distintas.
  - Ejecución: la primera tanda se paró por lentitud de la logística (saga, max_iter 5000); se relanzó desde cero
    con `max_iter=2000, tol=1e-3` para todas las combinaciones.
  - **Resultado (24/11/2026):** mejor por familia (AUC media por mama): LogReg 0,710, LGBM 0,707, SVM 0,703,
    CatBoost 0,703, XGB 0,701, RF 0,693, MLP 0,681. Ensembles: 3 familias 0,710; top-5 0,711.
    Ninguna supera al voting del V2 (0,712). **El ganador se mantiene: VOTING del V2**
    (LogReg_C0.1_l1r0.8|k15|n0.01 + SVM_C0.1|k15|n0 + LGBM_l15|k30|n0).
  - Conclusión: el techo con estas variables es ~0,71; el modelo no es el cuello de botella.
- **24/11/2026 (noche) — Exploración 2 (solo desarrollo, descartada).** LogReg / SVM / LGBM / voting con
  k = 15, 30, 59. Mejor LogReg de cada variante: base 0,711; Yeo-Johnson 0,712; cuantiles a normal 0,714;
  ranking univariante por AUC 0,710; modelo por mama con CC y MLO concatenadas 0,707; media de variables por
  mama 0,709; concatenado + Yeo-Johnson 0,703. Todas las diferencias (≤ 0,003) quedan muy por debajo de la
  variación entre folds (DE ≈ 0,04) → nada se adopta. Se declaran como análisis exploratorios.
- **24/11/2026 (noche) — DISEÑO FINAL DEL TRIAJE (sustituye a lo de abajo; decidido antes de abrir el test).**
  Motivo: con AUC ≈ 0,71 ningún subgrupo llega a un riesgo < 2 % (umbral BI-RADS 3), así que el triaje es de
  **orden, no de exclusión**: a todas las mujeres se les hacen las pruebas; verde = final de la cola.
  - **Modelo que puntúa el test:** media de los 5 modelos de fold (cada uno, el voting del V2 entrenado en sus
    4 folds). Así las puntuaciones del test salen de los mismos modelos que generaron las predicciones fuera de
    fold con las que se calibran los umbrales (enfoque *cross-conformal*). Puntuación de mama = media de sus imágenes.
  - **Verde (conformal risk control, PAC):** umbral t_g = el mayor valor tal que la cota superior de
    Clopper-Pearson al 95 % de la fracción de cánceres de desarrollo con puntuación < t_g es ≤ **10 %**.
    Después, **filtro de desacuerdo**: desacuerdo = desviación típica entre los 3 miembros del voting de su
    percentil (percentil respecto a las predicciones fuera de fold de desarrollo de cada miembro); se queda en
    verde solo si el desacuerdo ≤ la mediana del desacuerdo de las mamas de desarrollo que caen bajo t_g;
    si no, va a amarillo.
    En desarrollo: verde 8,2 % de mamas, 5/200 cánceres (2,5 %), riesgo 3,6 %.
  - **Rojo:** puntuación > percentil 80 de todas las mamas de desarrollo (20 % de mamas). En desarrollo:
    46 % de los cánceres, riesgo 26,8 % (×2,3).
  - **Amarillo:** el resto.
  - **Secundarios (se reportan todos en el test, no se elige entre ellos):** garantía 5 / 15 %; verde sin filtro
    de desacuerdo; rojo 10 / 30 %; verde por tamaño 10 / 20 / 30 %.
  - **Curva de decisión** (beneficio neto) del modelo frente al modelo clínico y a "pruebas a todas", con riesgo
    calibrado por Platt en las predicciones fuera de fold.
  - Pruebas previas en desarrollo: `ideas.py` (salida guardada en `exploraciones/ideas_salida.txt`).
- **25/11/2026 12:20 (Adelaida) — APERTURA DEL TEST (una sola vez, con confirmación de Nagore).** Se ejecutó
  `03_triaje_final` completo, sin cambiar nada. El desarrollo se reproduce exactamente (diferencia máxima con
  V2 de 1,8e-15; umbrales iguales). Resultados en `resultados/` y `figuras/`.
  - AUC: modelo 0,730 (IC 95 %: 0,661–0,796); clínico 0,700. Ganancia 0,030 (IC: −0,001 a 0,061).
  - Verde: 6,7 % de mamas, 1/50 cánceres (2,0 %).
  - Rojo: 21,9 % de mamas, 48 % de los cánceres, riesgo 25,5 % (×2,2).
  - **A partir de aquí no se cambia ningún umbral ni decisión.**
- **25/11/2026 — Reproducción en el portátil de Nagore** (scikit-learn 1.7.2, LightGBM 4.6.0; salida en
  `ejecucion_nagore/`). Todos los CSV de resultados son idénticos. Las puntuaciones por mama difieren como
  máximo en 2e-15, las zonas son iguales en las 430 mamas y T_RED difiere en el decimal 16.
- **24/11/2026 — Zonas del triaje (versión anterior, sustituida por la de arriba) (cambio respecto a V2 §13, decidido antes de abrir el test).**
  Motivo clínico: con el criterio anterior (verde ≤ 2 % de cánceres) la zona verde era el 4 % de las mamas,
  sin utilidad práctica. La zona verde pasa a ser **"prioridad baja"** (no "alta sin pruebas").
  - Verde: como máximo el **5 %** de los cánceres de desarrollo (predicciones fuera de fold).
  - Rojo: por encima del percentil 85 de las mamas sanas de desarrollo (**especificidad 85 %**).
  - Amarillo: el resto.
  - Análisis de sensibilidad (se reportan también): verde 2 / 10 % y rojo 80 / 90 %.
