# 🏥 Proyecto Big Data – Análisis de Pacientes con Python, MongoDB, GitHub y Jenkins

## 📘 Descripción General

El Centro Médico Bienestar 2026 busca conocer mejor el comportamiento de sus pacientes y los servicios que más utilizan. Este proyecto simula ese caso con un flujo completo tipo Big Data: generación de datos, limpieza (ETL), almacenamiento en MongoDB y visualización, con control de versiones en GitHub e integración continua con Jenkins.

> Los datos son simulados y no corresponden a pacientes reales.

## 🛠️ Tecnologías

- Python (Pandas y Matplotlib)
- MongoDB
- Visual Studio Code
- Git y GitHub
- Jenkins

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   └── base.csv
│   └── pacientes.csv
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
│   └── job_jenkins1.png ... job_jenkins7.png
│
├── git/
│   └── 1er_commit.png ... 7mo_commit.png
│
├── scripts/
│   └── 1_Crear_Carpetas.ipynb
│   └── 2_Crear_Estructura.ipynb
│   └── 3_Generar_Data_Pacientes.ipynb
│   └── 4_Proceso_ETL.ipynb
│   └── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── .env.example
├── main.ipynb
├── README.md
```

## 🧱 Estructura de Datos

| Campo | Descripción | Ejemplo |
|---|---|---|
| id_paciente | Código del paciente | P001 |
| nombre | Nombre y apellido | Ana Torres |
| edad | Edad en años | 34 |
| sexo | F o M | F |
| distrito | Distrito de procedencia | Miraflores |
| servicio | Servicio médico | Odontología |
| fecha_atencion | Fecha (AAAA-MM-DD) | 2024-11-15 |
| monto | Monto pagado en soles | 150 |

## 🚀 Fases del Proyecto

### 🧩 Fase 1 – Creación de Archivos
Crea las carpetas `data`, `database`, `reports`, `ci`, `git` y `scripts` usando `os` y `pathlib`.

### 🧩 Fase 2 – Definición de Esquema
Genera `base.csv` con la cabecera de 8 columnas.

### 🧩 Fase 3 – Generación de Datos Aleatorios
Genera `pacientes.csv` con 100 000 registros. Incluye a propósito nulos, valores "NA", 2 000 duplicados, fechas en dos formatos y edades o montos no válidos.

### 🧩 Fase 4 – ETL (Limpieza de Datos)

| Paso | Resultado |
|---|---|
| Eliminar duplicados | 2 000 registros eliminados |
| Formatear fechas | 9 563 fechas convertidas a AAAA-MM-DD |
| Eliminar registros sin fecha | 1 899 registros eliminados |
| Validar edades y montos | 440 edades y 436 montos no válidos corregidos |
| Rellenar nulos | Texto: "No especificado". Edad y monto: mediana del servicio |

El resultado es `pacientes_clean.csv`, con **96 101 registros** sin nulos ni duplicados.

### 🧩 Fase 5 – Carga en MongoDB
Inserta los registros limpios en la base de datos `SaludDigital_2026`, colección `pacientes`. Antes vacía la colección, para no duplicar datos si se ejecuta de nuevo.

### 🧩 Fase 6 – Visualización de Datos
Lee los datos desde MongoDB y genera los reportes.

## 📊 Resultados

### Pacientes atendidos por servicio
![Pacientes por servicio](reports/pacientes_atendidos_por_servicio.png)

### Distribución por sexo
![Distribución por sexo](reports/distribución_por_sexo.png)

### Distribución de edades
![Distribución de edades](reports/distribución_de_edades.png)

### Promedio de montos por distrito
![Promedio de montos por distrito](reports/promedio_de_montos_por_distrito.png)

## 📝 Conclusiones

- **Servicios:** Medicina General (28.9%) y Pediatría (19.3%) suman casi la mitad de las atenciones, por lo que serían la prioridad al asignar personal y horarios.
- **Sexo:** el 53.6% son mujeres y el 42.4% hombres. La diferencia se explica por Ginecología, que solo atiende mujeres.
- **Edades:** la edad promedio es 42.9 años y el 23.5% son menores de 18.
- **Montos por distrito:** el promedio varía solo S/ 2.31 entre distritos, así que el distrito no influye en el monto.
- **Calidad de datos:** cerca del 4% de las atenciones no tiene registrado el servicio, el sexo o el distrito (cada campo por separado). Conviene hacer obligatorios esos campos.

Estos patrones provienen de las reglas de simulación de la Fase 3 y no representan a un centro médico real.

## 🧰 Instalación y Ejecución

Requisitos: Python 3.11 o superior y MongoDB activo en `mongodb://localhost:27017`.

```powershell
git clone https://github.com/FernandoBEAR/SaludDigital_2026.git
cd SaludDigital_2026
python -m venv myenv
.\myenv\Scripts\Activate.ps1
pip install ipykernel nbconvert pandas pymongo matplotlib python-dotenv
```

Abrir `main.ipynb` en VS Code con el kernel `myenv`, ejecutar la celda e ingresar una opción del menú: de 1 a 6 para una fase, o 7 para ejecutar todo el flujo.

También se puede abrir y ejecutar cada notebook de `scripts/` en orden.

### Conexión a MongoDB

Por defecto se usa MongoDB local y no hace falta configurar nada. Para usar MongoDB Atlas (nube), copiar `.env.example` como `.env` y completar la opción 2:

```powershell
Copy-Item .env.example .env
```

El archivo `.env` no se sube al repositorio porque puede contener claves.

## 🔄 Control de Versiones e Integración Continua

Cada fase se registró con un commit en GitHub y un build en Jenkins. Las capturas están en las carpetas `git/` y `ci/`.

## 👨‍🏫 Autor

Proyecto desarrollado aplicando conceptos de Big Data, VS Code, Python, MongoDB y Jenkins.

BECERRA AREVALO FERNANDO
Fecha: 14.12.2026
