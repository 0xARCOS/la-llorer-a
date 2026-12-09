# La LlorerA

Scraper de eventos tecnológicos en Madrid que los clasifica con OpenAI y les escribe una descripción en tono de humor.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## Descripción

Este proyecto extrae eventos tecnológicos de varias fuentes (Eventbrite, Meetup, GDG Madrid, OpenExpo, Codemotion y Hackathon.com), los clasifica con OpenAI y genera descripciones humorísticas.

Al ejecutarlo se guardan los resultados en `eventos.csv`.

## Características

- Seis fuentes de eventos en `fuentes.py`, cada una como una clase con `obtener_eventos()` que hace scraping con
  `requests` y BeautifulSoup: Eventbrite, Meetup, GDG Madrid, OpenExpo, Codemotion y Hackathon.com.
- Clasificación de cada evento en IA, Ciberseguridad, Web, Absurdos u Otro.
- Descripción sarcástica de cada evento generada con OpenAI.
- Resultados en `eventos.csv` (titulo, fecha, enlace, categoria, humor) y errores en `errores.log`.
- Clave de administrador para ejecutar el script en local.
- Ejecución semanal con GitHub Actions y exportación de *copys* para redes sociales.

## Estructura del proyecto

```
.
├── scraper.py          # Flujo principal: fuentes -> clasificación -> humor -> eventos.csv
├── fuentes.py          # Clases de scraping por fuente y lista `todas`
├── exportar_redes.py   # Genera redes.txt con copys para TikTok/Instagram
├── requirements.txt
├── .env.example        # Plantilla de variables OPENAI_API_KEY y ADMIN_KEY
└── .github/workflows/weekly.yml
```

## Puesta en marcha

1. Crea un entorno virtual y activa:
   ```bash
   python3 -m venv lloreria_env
   source lloreria_env/bin/activate
   ```
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
   Si utilizas Debian/Ubuntu con Python 3.12, [PEP 668](https://peps.python.org/pep-0668/)
   puede impedir la instalación con un error "externally-managed-environment". Ejecuta en
   su lugar:
   ```bash
   pip install --break-system-packages -r requirements.txt
   ```
3. Copia el archivo `.env.example` a `.env` e indica tus claves `OPENAI_API_KEY` y `ADMIN_KEY`.

Con todo listo ejecuta:
```bash
python scraper.py
```
Si ejecutas el script de forma local se pedirá la clave de administrador.
Cuando la variable `ADMIN_KEY` esté definida en el entorno (por ejemplo al
usar GitHub Actions) la petición interactiva se omitirá y el resultado se
guardará directamente en `eventos.csv`.

## Automatización semanal

Puedes programar la ejecución automática del scraper cada semana de varias maneras.

### Cron
Si ejecutas el proyecto en un servidor Linux puedes añadir la siguiente entrada de cron para lanzarlo los lunes a las 10:00:
```bash
0 10 * * MON /home/usuario/lloreria_env/bin/python /ruta/scraper.py
```

### GitHub Actions
Otra opción es usar GitHub Actions. Configura los secretos `OPENAI_API_KEY` y `ADMIN_KEY` y utiliza el flujo de trabajo incluido en `.github/workflows/weekly.yml`. Ejecutará el scraper todos los lunes a las 10:00.

## Exportación para redes

Tras ejecutar el scraper y generar `eventos.csv` puedes crear un resumen corto para TikTok o Instagram:
```bash
python exportar_redes.py
```
Se generará un archivo `redes.txt` con tres eventos y su *copy* listo para compartir en tus redes.

## Pendiente por implementar

- Añadir más fuentes de eventos.
- Guardar los resultados en una base de datos en lugar de CSV.
- Incluir pruebas automáticas para garantizar el correcto funcionamiento.
- Mejorar la exportación de contenido para redes sociales.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
