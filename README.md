# Spotify distribuido: frontend

Interfaz web de un reproductor de música inspirado en Spotify, con una API en FastAPI que envía las canciones por partes. Forma parte de un proyecto académico de sistemas distribuidos.

El prototipo de nodos distribuidos está en [Spotify](https://github.com/Chonyyy/Spotify). Por ahora los dos repositorios funcionan por separado.

## Qué hace

- Lista las canciones por páginas, las busca por título exacto y las filtra por género.
- Reproduce en *streaming*: la API envía el audio en partes de 50 KB.
- Muestra el progreso de la canción y permite pausar y repetir.
- Lee el título, el artista, el álbum, el género y la portada de un archivo de audio antes de subirlo.
- Divide las canciones en partes y guarda su índice en `chunks.json`.

## Tecnologías

- **Interfaz:** HTML, CSS, JavaScript, jQuery, Axios y jsmediatags
- **API:** Python, FastAPI, Uvicorn y Mutagen

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html`, `scripts/script.js`, `styles/` | Reproductor |
| `upload.html` | Formulario para subir canciones |
| `app.py` | API de canciones |
| `extract_metadatas.py` | Extrae los metadatos y las portadas de la carpeta `music/` |
| `metadata.json` | Metadatos extraídos |
| `chunks.json` | Partes de cada canción |
| `extra/` | Pruebas: un *gateway* y la división de audio |

## Cómo ejecutarlo

Necesitas Python 3.

1. Instala las dependencias:

   ```bash
   pip install -r requeriments.txt mutagen
   ```

2. Crea la carpeta `music/` en la raíz y pon ahí tus archivos MP3. No está incluida en el repositorio.

3. Inicia la API:

   ```bash
   uvicorn app:app --reload --host 0.0.0.0 --port 8000
   ```

4. En otra terminal, sirve la interfaz:

   ```bash
   python -m http.server 8080
   ```

5. Abre `http://localhost:8080`. Para subir canciones, abre `http://localhost:8080/upload.html`.

La documentación interactiva de la API está en `http://localhost:8000/docs`.

## API

| Método | Ruta | Uso |
|---|---|---|
| `GET` | `/songs?limit=4&offset=0` | Lista canciones por páginas |
| `GET` | `/songs/{título}` | Busca una canción por su título |
| `GET` | `/songs/genre/{género}` | Filtra por género |
| `GET` | `/songs/stream/{título}` | Reproduce una canción por partes |
| `GET` | `/songs/download/{id}` | Descarga una canción |
| `POST` | `/songs` | Añade una canción a la lista |
| `POST` | `/songs/upload_chunks` | Divide una canción y la registra |

## Estado y limitaciones

- La lista de canciones vive en memoria y trae una de ejemplo, así que se reinicia con la API.
- Para subir una canción, el archivo ya tiene que estar en `music/`.
- Los botones de anterior, siguiente, aleatorio y letra están en la interfaz, pero todavía no hacen nada.

## Autora

María de Lourdes Choy Fernández ([Chonyyy](https://github.com/Chonyyy))
