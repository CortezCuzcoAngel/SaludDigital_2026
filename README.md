# 🏦 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub
## 📘 Descripción General

El proyecto simula un caso real del sector Salud, desde la creación y depuración de datos, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.
# 🏥 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub

## 📘 Descripción general
Proyecto del Centro Médico Bienestar 2026. Simula un caso real del sector salud: desde la creación y depuración de datos hasta su almacenamiento en MongoDB (NoSQL) y su visualización, con control de versiones en GitHub e integración continua con Jenkins.

**Herramientas:** Python, Pandas, NumPy, Matplotlib, MongoDB (local y Atlas), Visual Studio Code, Git/GitHub y Jenkins.

## 🔍 Fases del proyecto

### Fase 1 – Creación de carpetas
Con `os` y `pathlib` se crean `data`, `database`, `reports`, `ci`, `git` y `scripts`.
Notebook: `scripts/1_Crear_Carpetas.ipynb`.

### Fase 2 – Definición de esquema
Se genera `data/base.csv` con las columnas: `id_paciente`, `nombre`, `edad`, `sexo`, `distrito`, `servicio`, `fecha_atencion`, `monto`.
Notebook: `scripts/2_Crear_Estructura.ipynb`.

### Fase 3 – Generación de datos aleatorios
Se simulan 100000 registros en `data/pacientes.csv`, con nulos, valores "NA", duplicados, edades y montos inválidos y fechas incorrectas.
Notebook: `scripts/3_Generar_Data.ipynb`.

### Fase 4 – ETL (limpieza)
- Se leen los datos y se reemplaza "NA" por nulo.
- Se eliminan duplicados.
- Se validan tipos y se descartan edades fuera de 0–110 y montos negativos.
- Se formatean las fechas (`YYYY-MM-DD`).
- Se rellenan nulos (mediana en edad y monto, "Desconocido" en texto).
- Resultado: `database/pacientes_clean.csv`.
Notebook: `scripts/4_Proceso_ETL.ipynb`.

### Fase 5 – Carga en MongoDB
Se crea la base `SaludDigital_2026` y la colección `pacientes`, y se insertan los registros limpios en MongoDB local y en MongoDB Atlas. Las credenciales van en `.env` (no se sube); ver `.env.example`.
Notebook: `scripts/5_Loading_MongoDB.ipynb`.

### Fase 6 – Visualización
Con pandas y matplotlib se generan en `reports/`:
- Barras: pacientes atendidos por servicio.
- Circular: distribución por sexo.
- Histograma: distribución de edades.
- Reporte tabular: promedio de montos por distrito.
Notebook: `scripts/6_Reportes.ipynb`.

## 🔁 Integración continua (Jenkins)
El job `SaludDigital_2026` descarga el repositorio desde GitHub (rama `main`) en cada cambio. Las capturas están en `ci/`.

## 📊 Resultados y conclusiones
- Los servicios con más pacientes indican dónde reforzar la atención.
- La distribución por sexo y edad ayuda a planificar los servicios.
- El monto promedio por distrito permite comparar el gasto entre zonas.
- La limpieza ETL (duplicados, nulos y fechas) fue necesaria antes del análisis.

## 👨‍💻 Autor
Proyecto desarrollado aplicando conceptos de Big Data, VS Code, Python, MongoDB y Jenkins.
Luis Angel Cortez · Fecha: 14.12.2026
## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   └── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   └── pacientes_atendidos_por_servicio.png
│   └── distribución_por_sexo.png
│   └── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   └── job_jenkins1.png
│   └── job_jenkins2.png
│   └── job_jenkins3.png
│   └── job_jenkins4.png
│   └── job_jenkins5.png
│
├── git/
│   └── 1er_commit.png
│   └── 2do_commit.png
│   └── 3er_commit.png
│   └── 4to_commit.png
│   └── 5to_commit.png
│   └── 6to_commit.png
│
├── scripts/
│   └── 1_Crear_Carpetas.ipynb
│   └── 2_Crear_Estructura.ipynb
│   └── 3_Generar_Data_Turismo.ipynb
│   └── 4_Proceso_ETL.ipynb
│   └── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── README.md
```
## 👨‍🏫 Autor

```bash
Proyecto desarrollado aplicando conceptos de Big Data, Vs Code, Python, MongoDB y Jenkins.
Luis Angel Cortez Cuzco
Fecha: 14.12.2026
