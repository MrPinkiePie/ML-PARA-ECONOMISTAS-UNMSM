# UNIVERSIDAD NACIONAL MAYOR DE SAN MARCOS
### FACULTAD DE CIENCIAS ECONÓMICAS
### ESCUELA PROFESIONAL DE ECONOMÍA

---

# SÍLABO: MACHINE LEARNING PARA ECONOMISTAS

## I. DATOS GENERALES

| Campo | Detalle |
| :--- | :--- |
| **Asignatura** | Machine Learning para Economistas |
| **Tipo de asignatura** | Teórico – Práctico (Electivo / Especialidad) |
| **Ciclo de estudios** | VII Ciclo (Pregrado) |
| **Duración** | 16 semanas (13 semanas lectivas + 1 semana de sustentación + 2 semanas de exámenes) |
| **Horas semanales** | 4 horas (2 horas de teoría + 2 horas de laboratorio en Python) |
| **Total de horas** | 64 horas académicas |
| **Prerrequisitos sugeridos** | Estadística II, Econometría I, Programación básica en Python |
| **Entorno tecnológico** | Python (`scikit-learn`, `optuna`, `boruta`, `shap`, `optbinning`), Git/GitHub, Jupyter / Quarto |

---

## II. SUMILLA

La asignatura pertenece al área de métodos cuantitativos aplicados y es de naturaleza teórico-práctica. Tiene como propósito brindar al estudiante de Economía los fundamentos estadísticos, matemáticos y computacionales del aprendizaje automático (*Machine Learning*) supervisado y no supervisado, con énfasis en problemas económicos, financieros y de banca.

El curso inicia contrastando el enfoque predictivo del *Machine Learning* frente a la econometría clásica, estableciendo buenas prácticas de reproducibilidad con Git y `Pipelines`. Posteriormente, aborda la limpieza y preparación de datos económicos (valores nulos, *outliers*, ingeniería de variables y transformaciones de riesgo crediticio como *Weight of Evidence* e *Information Value*), la validación sin fuga de datos, los modelos lineales regularizados, los algoritmos de selección de variables (*Mutual Information*, *Boruta*) y la optimización de hiperparámetros (*Optuna*). En la segunda mitad, desarrolla modelos no lineales y de ensamble (*CART*, *SVM*, *Random Forest* y fundamentos de *Boosting*), técnicas de interpretabilidad (*Permutation Importance* y valores *SHAP*), aprendizaje no supervisado (*PCA* y *Clustering*) y monitoreo de estabilidad en producción (*Data Drift* mediante pruebas *KS*, *PSI* y *MMD*). El curso excluye deliberadamente redes neuronales profundas (*Deep Learning*) y series de tiempo para profundizar en el rigor de los modelos tabulares de alta demanda en la industria.

---

## III. COMPETENCIAS Y LOGRO DE APRENDIZAJE

Al finalizar la asignatura, el estudiante será capaz de:
1. **Fundamentar teóricamente** la diferencia entre estimación de parámetros estructurales ($\hat{\beta}$) y predicción fuera de muestra ($\hat{y}$), aplicando la descomposición sesgo–varianza y la teoría de la decisión bajo costos asimétricos.
2. **Construir flujos reproducibles** de preprocesamiento, tratamiento de nulos y *outliers*, ingeniería de atributos financieros (*WoE*, *IV*) y validación cruzada en Python sin incurrir en *data leakage*.
3. **Seleccionar, optimizar e interpretar** modelos supervisados y no supervisados utilizando selección robusta de variables (*Mutual Information*, *Boruta*), optimización bayesiana (*Optuna*) e interpretabilidad (*Permutation Importance*, *SHAP*).
4. **Evaluar la estabilidad temporal de modelos** en entornos económicos cambiantes mediante diagnósticos de *Data Drift* (*KS*, *PSI*, *MMD*) y presentar soluciones reproducibles bajo control de versiones con Git y reportes técnicos en Quarto/Jupyter.

---

## IV. PROGRAMACIÓN DE CONTENIDOS

### UNIDAD I: FUNDAMENTOS DE MACHINE LEARNING, INGENIERÍA DE DATOS Y VALIDACIÓN (Semanas 1 – 4)

| Sem. | Contenidos Teóricos (2h) | Contenidos Prácticos / Laboratorio (2h) | Evaluaciones / Entregables |
| :---: | :--- | :--- | :--- |
| **1** | **Econometría vs. Machine Learning:** $\hat{\beta}$ vs. $\hat{y}$, descomposición Sesgo–Varianza, sobreajuste y subajuste. Flujo de trabajo reproducible en ciencia de datos. | Introducción a **Git/GitHub** y estructura modular de proyectos (`src/`, `data/`, `notebooks/`, `.gitignore`). Primeros pasos con `scikit-learn` y `Pipelines` en Jupyter. | — |
| **2** | **Limpieza de datos y tratamiento de nulos:** Mecanismos MCAR, MAR y MNAR. Imputación univariada (media/mediana/moda) vs. multivariada (KNN, MICE / `IterativeImputer`). Indicadores de ausencia (*missingness flags*) y *data leakage*. | Construcción de `ColumnTransformer` y `Pipelines` de imputación en bases económicas reales (ej. riesgo crediticio / encuestas de hogares). | — |
| **3** | **Outliers e ingeniería de atributos en finanzas y banca:** Detección estadística (IQR, Z-score robusto/MAD) vs. ML (*Isolation Forest*). Winsorización y escalamiento robusto. Codificación (*One-Hot*, *Target Encoding*). **Binning óptimo, Weight of Evidence (WoE) e Information Value (IV).** | Cálculo e interpretación de tablas WoE/IV para variables crediticias en Python (`optbinning` / implementación propia). Comparación de reglas de tratamiento de *outliers*. | — |
| **4** | **Validación cruzada y métricas económicas:** Train/Val/Test, *K-Fold* estratificado y *Group K-Fold*. Métricas de regresión (RMSE, MAE, $R^2$ *out-of-sample*) y clasificación (ROC-AUC, Gini $= 2\cdot\text{AUC}-1$, KS discriminante, PR-AUC). **Costos asimétricos y umbral óptimo $\tau^*$.** | Implementación de esquemas de validación sin *leakage*. Optimización del punto de corte $\tau^*$ maximizando utilidad / minimizando pérdida esperada en un portafolio de crédito. | **Lab 1 (Python):** Preprocesamiento, nulos, outliers, WoE/IV y `Pipelines`. |

---

### UNIDAD II: REGULARIZACIÓN, SELECCIÓN DE VARIABLES Y MODELOS NO LINEALES BASE (Semanas 5 – 8)

| Sem. | Contenidos Teóricos (2h) | Contenidos Prácticos / Laboratorio (2h) | Evaluaciones / Entregables |
| :---: | :--- | :--- | :--- |
| **5** | **Modelos lineales y generalizados regularizados:** Repaso de MCO, Ridge ($L_2$), LASSO ($L_1$) y Elastic Net. Solución cerrada de Ridge bajo diseño ortonormal, geometría $L_1$/$L_2$ y *soft-thresholding*. **Regresión Logística regularizada (*Log-Loss*, MLE y parámetro `C`).** | Comparación de MCO, Ridge, LASSO y Elastic Net en datos con multicolinealidad y ruido; dashboard interactivo de $\lambda$ y Regresión Logística penalizada. | **Control de Lectura 1:** Capítulos seleccionados de ISLP / Kuhn & Johnson / Mullainathan & Spiess (2017). |
| **6** | **Algoritmos de selección de variables (*Feature Selection*):** Métodos filtro (**IV**, **Mutual Information**, Spearman), *wrappers* (**RFE/RFECV**), embebidos (LASSO), MDI vs. *Permutation Importance* y **Boruta** (variables sombra y prueba binomial). | Experimento no lineal (Spearman vs. Mutual Information) y comparación de MI, LASSO, RFECV y **Boruta** en cartera con variables de ruido. | — |
| **7** | **Árboles de Decisión (CART) y Máquinas de Vectores de Soporte (SVM):** Partición recursiva (impureza de Gini, Entropía, MSE), optimalidad en hojas ($L_2$ vs. $L_1$), poda (*cost-complexity pruning*). SVM: margen máximo, kernels (RBF) e interpretación económica de condiciones KKT. | Entrenamiento, visualización y poda de árboles CART; comparación con SVM (lineal y RBF) sobre fronteras no lineales en clasificación financiera. | **Lab 2 (Python):** Regularización, Selección de variables (Boruta/MI) y CART/SVM. |
| **8** | **EXAMEN PARCIAL** (Resolución a mano: parte conceptual/V-F justificado, matemática aplicada y diagnóstico de salidas). | — | **Examen Parcial (EP)** |

---

### UNIDAD III: ENSAMBLES, OPTIMIZACIÓN DE HIPERPARÁMETROS, INTERPRETABILIDAD Y CASO BANCARIO (Semanas 9 – 12)

| Sem. | Contenidos Teóricos (2h) | Contenidos Prácticos / Laboratorio (2h) | Evaluaciones / Entregables |
| :---: | :--- | :--- | :--- |
| **9** | **Modelos de Ensamble (Bagging y panorama de Boosting):** *Bootstrap*, reducción de varianza, **Random Forest** y error *Out-of-Bag* (OOB). Fundamento conceptual de **Boosting** (ajuste secuencial sobre residuos) y panorama comparativo de *Gradient Boosting*, *XGBoost*, *LightGBM* y *CatBoost* (cuándo usar cada uno, sin profundizar en su implementación interna). | Comparación práctica en Python de Random Forest frente a un modelo de Boosting dentro de un `Pipeline`, evaluando Gini, KS y tiempo de cómputo. | — |
| **10** | **Optimización de hiperparámetros:** Espacio de búsqueda, *Grid Search*, *Random Search* y **Optimización Bayesiana (TPE / Optuna)**. *Nested Cross-Validation* para evitar sesgo optimista en la selección de modelos complejos. | Optimización de hiperparámetros de pipelines con ensambles (Random Forest / Boosting) usando **Optuna** (estudios, *pruning* y migración a scripts modulares en `src/`). | — |
| **11** | **Interpretabilidad (XAI) y calibración de probabilidades:** Limitaciones de la importancia por impureza. **Permutation Importance** y **valores SHAP** (conexión con el valor de Shapley en Teoría de Juegos). Calibración de probabilidades (Platt / Isotónica) para estimación de Probabilidad de Default (PD). | Análisis global y local de un modelo de riesgo con `permutation_importance` y `shap` (*summary plot*, *waterfall plot*). Curvas de calibración (*Brier Score*). | **Control de Lectura 2:** Capítulos seleccionados de ISLP / Géron / Molnar (XAI) y Siddiqi. |
| **12** | **Caso Aplicado Integral en Banca y Finanzas:** Arquitectura de un modelo end-to-end de riesgo crediticio / fuga de clientes (*churn*): reglas de negocio, trade-off interpretabilidad vs. desempeño, y decisión de corte por rentabilidad esperada. | Taller guiado integrando todo el flujo en una estructura de proyecto modular con Git y reporte técnico en **Quarto / Jupyter**. | Avance obligatorio del Proyecto Integrador (estructura en Git). |

---

### UNIDAD IV: APRENDIZAJE NO SUPERVISADO, DATA DRIFT Y PROYECTO INTEGRADOR (Semanas 13 – 16)

| Sem. | Contenidos Teóricos (2h) | Contenidos Prácticos / Laboratorio (2h) | Evaluaciones / Entregables |
| :---: | :--- | :--- | :--- |
| **13** | **Aprendizaje No Supervisado:** Reducción de dimensionalidad con **PCA** (autovalores, varianza explicada, construcción de índices socioeconómicos). **Clustering:** K-Means, Clustering Jerárquico y DBSCAN. Evaluación interna (método del codo, coeficiente de Silueta). | Construcción de un índice sintético con PCA y segmentación de cartera de clientes / hogares con K-Means y DBSCAN, interpretando perfiles económicos por clúster. | — |
| **14** | **Análisis de Data Drift, Concept Drift y Estabilidad:** Degradación de modelos ante choques macroeconómicos y cambios de política. Diagnósticos univariados y multivariados: **Test de Kolmogorov–Smirnov (KS)**, **Population Stability Index (PSI)** (umbrales $<0.1$, $0.1\text{--}0.25$, $>0.25$) y **Maximum Mean Discrepancy (MMD)** con kernels. Políticas de alerta y reentrenamiento. | Simulación de choques económicos sobre una cartera *out-of-time* en Python: cálculo programático de KS, PSI y MMD, reporte de estabilidad y criterio de recalibración. | **Lab 3 (Python):** Ensambles, SHAP, PCA/Clustering y monitoreo de Data Drift (KS, PSI, MMD). |
| **15** | **Sustentación de Proyectos Integradores:** Presentación ejecutiva y defensa técnica de los repositorios desarrollados por los equipos. | Revisión en vivo de estructura Git, reproducibilidad en Quarto/Jupyter (y dashboard opcional en Streamlit). | **Proyecto Integrador (PI)** |
| **16** | **EXAMEN FINAL** (Resolución a mano: parte conceptual/V-F justificado, matemática aplicada y diagnóstico de casos/salidas). | — | **Examen Final (EF)** |

---

## V. ESTRATEGIA METODOLÓGICA

* **Sesiones teóricas (2h/semana):** Exposición con derivaciones matemáticas esenciales (sin optimización numérica mecánica a mano), discusión de intuición económica y análisis de casos de banca y política pública.
* **Sesiones de laboratorio (2h/semana):** Programación guiada en Python. Las primeras semanas se trabajarán en **Jupyter Notebooks** para facilitar la curva de aprendizaje, migrando progresivamente hacia código modular con **Git** y reportes reproducibles en **Quarto**.
* **Proyecto Integrador:** Trabajo grupal de aplicación real en economía o finanzas que exige estructura profesional de proyecto en Git (evitando notebooks monolíticos), documentación reproducible en Quarto/Jupyter y, opcionalmente, despliegue de un prototipo interactivo en **Streamlit**.

---

## VI. SISTEMA DE EVALUACIÓN

La evaluación es continua e integral en escala vigesimal (0 a 20):

| Componente | Código | Peso | Descripción |
| :--- | :---: | :---: | :--- |
| **Examen Parcial** | EP | **25%** | Escrito a mano (Sem. 8). Mixto: conceptual/V-F justificado (30%), matemática aplicada (40%) y diagnóstico de salidas (30%). |
| **Examen Final** | EF | **25%** | Escrito a mano (Sem. 16). Misma estructura, enfocado en Unidades III y IV. |
| **Evaluación Continua** | EC | **25%** | **3 Laboratorios en Python** (15% total, 5% c/u, netamente código) + **2 Controles de Lectura** (10% total, 5% c/u, capítulos combinados de la bibliografía). |
| **Proyecto Integrador** | PI | **25%** | Repositorio estructurado en Git + reporte reproducible (Quarto/Jupyter) + sustentación en Sem. 15 (bono/opción de dashboard en Streamlit). |

$$\text{Promedio Final} = 0.25\,\text{EP} + 0.25\,\text{EF} + 0.25\,\text{EC} + 0.25\,\text{PI}$$

---

## VII. BIBLIOGRAFÍA

### Bibliografía Básica
1. **James, G., Witten, D., Hastie, T., Tibshirani, R., & Taylor, J. (2023).** *An Introduction to Statistical Learning: with Applications in Python (ISLP)*. Springer.
2. **Géron, A. (2022).** *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3.ª ed., Parte I). O'Reilly Media.
3. **Kuhn, M., & Johnson, K. (2019).** *Feature Engineering and Selection: A Practical Approach for Predictive Models*. CRC Press.
4. **Hastie, T., Tibshirani, R., & Friedman, J. (2009).** *The Elements of Statistical Learning: Data Mining, Inference, and Prediction* (2.ª ed.). Springer.

### Bibliografía Complementaria y Aplicada
5. **Mullainathan, S., & Spiess, J. (2017).** Machine Learning: An Applied Econometric Approach. *Journal of Economic Perspectives*, 31(2), 87–106.
6. **Siddiqi, N. (2017).** *Intelligent Credit Scoring: Building and Implementing Better Credit Risk Scorecards* (2.ª ed.). Wiley.
7. **Molnar, C. (2024).** *Interpretable Machine Learning: A Guide for Making Black Box Models Explainable* (2.ª ed.).
8. **Kursa, M. B., & Rudnicki, W. R. (2010).** Feature Selection with the Boruta Package. *Journal of Statistical Software*, 36(11), 1–13.
9. **Gretton, A., Borgwardt, K. M., Rasch, M. J., Schölkopf, B., & Smola, A. (2012).** A Kernel Two-Sample Test. *Journal of Machine Learning Research*, 13, 723–773.
