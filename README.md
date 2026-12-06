# Machine Learning para Economistas — FCE UNMSM (VII Ciclo)

Repositorio oficial de materiales docentes del curso **Machine Learning para Economistas** (16 semanas, 4 horas semanales: 2h teoría + 2h laboratorio en Python).

## Estructura del Repositorio

```text
ML-PARA-ECONOMISTAS-UNMSM/
├── 00_silabo/                  # Sílabo oficial del curso (Markdown, LaTeX y PDF)
├── 01_clases/                  # Material semanal organizado como semana_XX_tema/
│   ├── semana_01_fundamentos_y_git/
│   │   ├── teoria/             # Diapositivas y notas de clase
│   │   └── laboratorio/        # Notebooks Jupyter / Quarto y scripts Python
│   ├── ...
│   └── semana_14_data_drift_ks_psi_mmd/
├── 02_evaluaciones/
│   ├── laboratorios/           # Lab 1, Lab 2 y Lab 3 (evaluaciones de código)
│   ├── controles_lectura/      # CL 1 y CL 2 (capítulos combinados de bibliografía)
│   └── examenes/               # Examen Parcial (Sem. 8) y Final (Sem. 16) + solucionarios
├── 03_proyecto_integrador/     # Guía, rúbrica y plantilla Git/Quarto para estudiantes
└── 04_datos/                   # Datasets públicos y scripts de descarga (raw / processed)
```

## Requisitos Técnicos y Entorno Virtual (`env_unmsm`)

```powershell
# 1. Crear el entorno virtual del curso
python -m venv env_unmsm

# 2. Activarlo (Windows PowerShell)
.\env_unmsm\Scripts\Activate.ps1
# (En Mac/Linux: source env_unmsm/bin/activate)

# 3. Instalar las librerías del curso
pip install -r requirements.txt

# 4. Registrar el kernel en Jupyter / IDE
python -m ipykernel install --user --name=env_unmsm --display-name="Python (env_unmsm)"
```

## Sistema de Evaluación

- **25%** Examen Parcial (Semana 8)
- **25%** Examen Final (Semana 16)
- **25%** Evaluación Continua: 3 Laboratorios en Python (15%) + 2 Controles de Lectura (10%)
- **25%** Proyecto Integrador en Git + Reporte Quarto/Jupyter + Sustentación (Semana 15)
