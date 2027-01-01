# Spotify distribuido: frontend

Interfaz web de un reproductor de música distribuido, inspirado en Spotify. Una API en FastAPI encuentra sola el gateway del sistema, le pide las canciones y las envía al navegador por partes.

Necesita el backend en marcha: [Spotify](https://github.com/Chonyyy/Spotify). Es un proyecto académico de sistemas distribuidos.

## Qué hace

- **Descubre el gateway** por multicast, sin configurar direcciones.
- **Lista y reproduce canciones** en *streaming*, en partes de hasta 50 KB recibidas por UDP.
- **Sigue si falla un gateway:** busca el nuevo líder y continúa la transferencia.
- **Sube canciones** y lee el título, el artista, el álbum y el género del propio archivo.
- **Busca** por título y filtra por género.

## Cómo encajan las piezas

```text
Navegador → API (FastAPI, puerto 8000) → Gateway líder → Servicios de música y almacenamiento
```

## Tecnologías

- **Interfaz:** HTML, CSS, JavaScript, jQuery, Axios y jsmediatags
- **API:** Python, FastAPI, Uvicorn y Requests

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html`, `scripts/script.js`, `styles/` | Reproductor |
| `upload.html` | Formulario para subir canciones |
| `app.py` | API que conecta la interfaz con el gateway |
| `discovery.py` | Descubrimiento del gateway por multicast |
| `extract_metadatas.py` | Extrae metadatos y portadas de la carpeta `music/` |
| `extra/` | Pruebas anteriores |

## Cómo ejecutarlo

Necesitas Docker, Python 3 y el [backend](https://github.com/Chonyyy/Spotify) en marcha.

1. Crea la imagen e inicia la API en la misma red que el backend:

   ```bash
   docker build -t spotify-front .
   docker run -d --name front --network distribunet -p 8000:8000 spotify-front
   ```

2. Sirve la interfaz:

   ```bash
   python -m http.server 8080
   ```

3. Abre `http://localhost:8080`. Para subir canciones, abre `http://localhost:8080/upload.html`.

La documentación interactiva de la API está en `http://localhost:8000/docs`.

## API

| Método | Ruta | Uso |
|---|---|---|
| `GET` | `/get-songs` | Lista las canciones |
| `GET` | `/get-song-file/{título}` | Reproduce una canción |
| `POST` | `/save-song` | Sube una canción con sus datos |
| `GET` | `/get-songs-by-title/{título}` | Busca por título |
| `GET` | `/get-songs-by-genre/{género}` | Filtra por género |

## Estado y limitaciones

Es un prototipo con fines educativos.

- La canción se guarda bien al subirla, pero la página puede quedarse esperando la respuesta.
- La búsqueda por título y el filtro por género fallan si el backend tiene más de un nodo de música.
- La lista muestra todas las canciones, todavía sin páginas ni portadas.
- Los botones de anterior, siguiente, aleatorio y letra todavía no hacen nada.

## Autores

- María de Lourdes Choy Fernández ([Chonyyy](https://github.com/Chonyyy))
- Alejandro Yero Valdes ([IronBeardX](https://github.com/IronBeardX))
