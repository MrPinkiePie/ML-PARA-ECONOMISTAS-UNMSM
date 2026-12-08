# Guía de Estudio Matemático para Machine Learning (Enfoque para Economistas)

Documento de referencia docente para afianzar la base matemática de los modelos del curso **Machine Learning para Economistas (FCE – UNMSM)**. Todos los recursos listados cuentan con **edición oficial gratuita en línea**.

---

## 1. Ruta Recomendada de Lectura (de menor a mayor rigor)

| Nivel | Libro / Recurso | Enfoque principal | Acceso oficial |
| :---: | :--- | :--- | :--- |
| **1** | **James, Witten, Hastie, Tibshirani & Taylor (2023)** — *An Introduction to Statistical Learning: with Applications in Python (ISLP)* | Intuición geométrica + matemática accesible para pregrado (7.º ciclo) + código Python. | [statlearning.com](https://www.statlearning.com/) |
| **2** | **Deisenroth, Faisal & Ong (2020)** — *Mathematics for Machine Learning (MML)* | Puente exacto entre álgebra lineal/cálculo/optimización y derivaciones paso a paso (Ridge, PCA, GMM, SVM). | [mml-book.github.io](https://mml-book.github.io/) |
| **3** | **Hastie, Tibshirani & Friedman (2009)** — *The Elements of Statistical Learning (ESL, 2.ª ed.)* | La referencia matemática completa de los modelos tabulares clásicos (Regularización, CART, Boosting, SVM, PCA). | [hastie.su.domains/ElemStatLearn](https://hastie.su.domains/ElemStatLearn/) |
| **4** | **Murphy (2022)** — *Probabilistic Machine Learning: An Introduction (PML1)* *(o Bishop, 2006, PRML)* | Enfoque probabilístico y Máxima Verosimilitud (conecta Ridge/LASSO con priors Gaussiano/Laplace y Logística con MLE). | [probml.github.io](https://probml.github.io/pml-book/book1.html) |
| **Atajo** | **Andrew Ng — Stanford CS229 Lecture Notes** | Apuntes cortos (10–15 págs. por tema) con derivaciones directas de GLM, SVM, Boosting, PCA y K-Means. | [cs229.stanford.edu](https://cs229.stanford.edu/) |

---

## 2. Mapa de Estudio por Semana del Curso (qué capítulos leer antes de dictar)

### Unidad II — Modelos Lineales, Selección y Optimización
* **Semana 5 (Ridge, LASSO, Elastic Net y Logística/Scorecard):**
  * *ISLP* Cap. 6.2 (intuición geométrica $L_1$ vs. $L_2$).
  * *ESL* Sec. 3.4 (solución cerrada de Ridge, sesgo/varianza, caso ortonormal y *soft-thresholding* de LASSO).
  * *MML* Cap. 9 (Regresión lineal y regularización MAP).
  * *Siddiqi (2017)* Cap. 6–8 (Scorecard logístico con WoE).
* **Semana 6 (Selección de Variables: IV, Mutual Information, RFE, Boruta):**
  * *Kuhn & Johnson (2019)* Cap. 10–12 (filtros, wrappers y selección embebida).
  * *Kursa & Rudnicki (2010)* — Paper original de **Boruta** (*Journal of Statistical Software*, 36(11)).
* **Semana 7 (Optimización de Hiperparámetros y Optuna):**
  * *Akiba et al. (2019)* — Paper de **Optuna** (KDD) + intuición de *Tree-structured Parzen Estimator (TPE)*.

### Unidad III — Modelos No Lineales, Ensambles e Interpretabilidad
* **Semana 9 (CART y SVM):**
  * *ESL* Sec. 9.2 (árboles CART: impureza de Gini, Entropía, pérdida cuadrática y poda *cost-complexity*).
  * *MML* Cap. 12 (**la mejor derivación paso a paso de SVM**: margen máximo, Lagrangiano, condiciones KKT y truco del kernel).
  * *ESL* Cap. 12 (complemento de *hinge loss* y SVM no separable).
* **Semana 10 (Bagging, Random Forest y panorama de Boosting):**
  * *ISLP* Cap. 8.2 (Bagging, Random Forest, error OOB y Boosting).
  * *ESL* Cap. 15 (Random Forest) y Sec. 10.9–10.10 (Gradient Boosting como descenso de gradiente en espacio de funciones).
* **Semana 11 (Interpretabilidad: Permutation Importance y SHAP):**
  * *Molnar (2024)* — *Interpretable Machine Learning* ([christophm.github.io/interpretable-ml-book](https://christophm.github.io/interpretable-ml-book/)), capítulos de *Permutation Feature Importance* y *Shapley Values / SHAP*.

### Unidad IV — No Supervisado y Data Drift
* **Semana 13 (PCA y Clustering):**
  * *MML* Cap. 10 (derivación de **PCA** por maximización de varianza y autovalores/autovectores).
  * *ISLP* Cap. 12 y *ESL* Cap. 14 (K-Means, Clustering Jerárquico y métricas de evaluación).
* **Semana 14 (Data Drift: KS, PSI y MMD):**
  * *Siddiqi (2017)* — **PSI** (*Population Stability Index*, fórmula y reglas de alerta en banca).
  * *Gretton et al. (2012)* — *"A Kernel Two-Sample Test"* (*JMLR*) — fundamento de **MMD** (*Maximum Mean Discrepancy*).

---

## 3. Consejo Práctico de Estudio
No intentes leer los capítulos completos de una sentada. Antes de cada semana:
1. Lee la intuición en **ISLP** (20 min).
2. Revisa la derivación central en **MML** o **ESL** (30–40 min) concentrándote en **la función de pérdida y sus condiciones de primer orden / KKT**.
3. Conecta esa matemática con un ejemplo numérico pequeño (3 a 5 datos) para llevarlo a pizarra.
