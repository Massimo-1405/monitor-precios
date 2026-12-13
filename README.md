# Monitor de precios

Scraper en Python que recorre un catálogo de libros online, extrae los datos de cada producto y los exporta a un reporte de Excel listo para compartir con un cliente.

El sitio usado es [books.toscrape.com](https://books.toscrape.com), una página pensada para practicar scraping.

## Qué hace

- Extrae de cada libro: **título, precio, rating, disponibilidad y link**.
- Genera un archivo Excel (`reporte_precios.xlsx`) con una hoja llamada "Precios actuales".
- Ajusta automáticamente el ancho de las columnas y parte los títulos largos en varias líneas para que todo se lea bien.
- Convierte cada URL en un link clickeable ("Ver libro").

## Resultado

![Reporte de Excel generado](imagenes/reporte-excel.png)

## Tecnologías

Python, `requests`, `BeautifulSoup` y `openpyxl`.

## Cómo usarlo

1. Cloná el repositorio:
   ```
   git clone https://github.com/Massimo-1405/monitor-precios.git
   cd monitor-precios
   ```
2. Creá y activá un entorno virtual:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```
3. Instalá las dependencias:
   ```
   pip install -r requirements.txt
   ```
4. Ejecutá el scraper:
   ```
   python scraper.py
   ```
5. Abrí el archivo `reporte_precios.xlsx` que se genera en la carpeta del proyecto.

## Autor

Massimo, estudiante de Ciencias de la Computación (UBA). Si necesitás un scraper o un reporte automatizado para tu negocio, escribime por GitHub.