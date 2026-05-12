# Predicción de Costos de Importación ·  Perú

Modelo predictivo de costos logísticos por despacho de importación, antes de
recibir las facturas reales de los proveedores logísticos.

El sistema entrega una pre-liquidación con desglose por concepto (Ad Valorem,
IGV, handling, descarga, agenciamiento, transporte, sobrestadía, seguro, etc.)
e intervalos de confianza, lista para cargar como provisión contable en SAP.

## Stack

- Python 3.11
- pandas, numpy
- scikit-learn, xgboost / lightgbm, shap
- matplotlib, seaborn, plotly
- ydata-profiling (auto-EDA)
- jupyter (notebooks de exploración)

## Estructura

```
prediccion_costos_importacion/
├── data/
│   ├── raw/                  # Excels originales (gitignored)
│   ├── processed/            # tablas limpias y listas para modelar
│   └── external/lookups/     # tablas de aliases y catálogos externos
├── notebooks/                # exploración (.ipynb)
├── src/                      # código reutilizable
│   ├── config.py             # paths, constantes
│   ├── io_loader.py          # carga las 7 fuentes Excel
│   ├── normalize.py          # mapeo de columnas y limpieza de llaves
│   ├── concept_mapping.py    # concepto de gasto → bucket de target
│   └── joins.py              # cruce Status ↔ Expense
├── reports/figures/          # gráficos exportados
├── tests/                    # pruebas de unit
├── requirements.txt
└── README.md
```

## Setup (Windows / PowerShell)

```powershell
# 1. Clonar / abrir el proyecto en VS Code
cd prediccion_costos_importacion

# 2. Crear entorno virtual con Python 3.11
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Instalar dependencias
pip install --upgrade pip
pip install -r requirements.txt

# 4. Registrar el kernel para Jupyter
python -m ipykernel install --user --name prediccion --display-name "Python (prediccion)"

# 5. Copiar los 7 Excels a data/raw/ (mantener nombres originales)
#    - IMPORTACIONES_BD EXPENSES REPORT 2020-202X.xlsx
#    - IMPORTACIONES_STATUS REPORT 2019-2020.xlsx
#    - IMPORTACIONES_STATUS REPORT 2021.xlsx
#    - IMPORTACIONES_STATUS REPORT 2022.xlsx
#    - IMPORTACIONES_STATUS REPORT 2023.xlsx
#    - IMPORTACIONES_STATUS REPORT 2024.xlsx
#    - IMPORTACIONES_STATUS REPORT 2025.xlsx

# 6. Abrir el primer notebook
code notebooks/01_EDA_carga_y_diagnostico.ipynb
```

## Convenciones

- Nombres de columna canónicos = esquema **BD 2025** del Status Report
  (ver `src/normalize.py` para el mapeo desde años anteriores).
- Llave principal de cruce: `op_ref` (= `OP REFERENCE` ya normalizada).
- Target principal: `monto_total_usd` agregado por `op_ref` × `concept_bucket`.
- Target secundario: `gap_ata_to_registro_dias`.
- Ningún archivo de `data/raw/` ni de `data/processed/` debe entrar al
  repositorio git (información comercial confidencial).

## Roadmap de notebooks

1. `01_EDA_carga_y_diagnostico.ipynb` — carga, diagnóstico de calidad,
   distribución del target.
2. `02_feature_engineering.ipynb` — construcción de variables derivadas.
3. `03_baseline_y_reglas.ipynb` — Ad Valorem, IGV, IGV Percepción y Seguro
   por reglas; benchmark contra la provisión manual histórica.
4. `04_modelos_ml_por_bucket.ipynb` — XGBoost multi-output para los 8
   buckets restantes con intervalos de confianza.
5. `05_evaluacion_y_explicabilidad.ipynb` — métricas, SHAP, error por
   proveedor, drift temporal.
6. `06_serializacion_y_api.ipynb` — empaquetar modelos para servir.