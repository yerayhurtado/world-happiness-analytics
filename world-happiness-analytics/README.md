Visualización de Datos con Python y Power BI – World Happiness Report (2015–2019)

Descripción del Proyecto
-----------------------
Este proyecto analiza los factores que influyen en la felicidad global utilizando el World Happiness Report (2015–2019). 
Se aplican técnicas de análisis exploratorio de datos en Python y se crean visualizaciones interactivas en Power BI para facilitar la comprensión de los patrones de felicidad entre países y su evolución temporal.

El objetivo es entender, analizar y comunicar información de manera efectiva mediante dashboards dinámicos y visualizaciones claras.

Estructura del Proyecto
-----------------------
.venv/                      # Entorno virtual de Python
data/                       # Datos del proyecto
notebooks/                  # Jupyter Notebooks con análisis y visualizaciones en Python
.python-version             # Versión de Python utilizada
main.py                     # Script principal de Python
pyproject.toml              # Archivo de configuración del proyecto Python
WorldHappiness.pbix          # Archivo de Power BI con el dashboard interactivo

Requisitos
----------
- Python >= 3.10
- pandas
- matplotlib
- seaborn
- plotly
- openpyxl (si se manejan archivos Excel)

Instalación
-----------
1. Clonar este repositorio:
   git clone <URL_DEL_REPOSITORIO>
2. Entrar en el directorio del proyecto:
   cd <NOMBRE_DEL_PROYECTO>
3. Crear y activar el entorno virtual:
   python -m venv .venv
   source .venv/bin/activate    # Linux/macOS
   .venv\Scripts\activate       # Windows
4. Instalar dependencias:
   pip install -r requirements.txt

Uso
---
- Analizar los datos y generar visualizaciones en Python ejecutando `main.py` o los notebooks en `notebooks/`.
- Abrir `WorldHappiness.pbix` en Power BI para explorar el dashboard interactivo con segmentadores, KPIs, mapas y gráficos de dispersión y barras.

Contribuciones
--------------
Se aceptan sugerencias para mejorar el análisis y las visualizaciones. Por favor, abrir un issue o un pull request para proponer cambios.

Licencia
--------
Este proyecto es solo con fines educativos y de práctica académica.
