# **PIBL + TWS**

---

El proyecto está dividido en dos binarios independientes que trabajan juntos: PIBL (Proxy Inverso con Balanceador de Carga), que recibe las peticiones HTTP de los clientes, las balancea entre varios backends y cachea las respuestas exitosas; y TWS (Telematics Web Server), que actúa como backend sirviendo archivos estáticos a través de HTTP/1.1.

---

# **Módulos del PIBL**

---

## **main.c**

Punto de entrada del proceso PIBL. Se encarga de parsear los argumentos de línea de comandos (-c <archivo_config>), cargar la configuración, inicializar el logger y registrar los manejadores de señal (SIGINT, SIGTERM, SIGPIPE). Una vez todo inicializado, delega el arranque al servidor. Cuando el servidor termina, realiza la limpieza final y cierra el logger.

---

## **config.c**

Lee y parsea el archivo pibl.conf. Soporta pares clave = valor, múltiples entradas backend = host:port y comentarios con #. Aplica valores por defecto para todas las claves opcionales (puerto, tamaño del pool, nivel de log, TTL de caché, etc.) y valida que exista al menos un backend y que el puerto sea válido antes de continuar.

---

## **logger.c**

Logger thread-safe que escribe simultáneamente en stderr y en un archivo de log configurable. Todas las escrituras están protegidas por un mutex para evitar mezcla de mensajes entre threads. Expone cuatro niveles (DEBUG, INFO, WARN, ERROR) y una función especial log_request() para el access log con el siguiente formato:

```txt
[timestamp] [ACCESS] ip "METHOD /uri" status backend latency_ms
```

---

## **server.c**

Crea el socket TCP del servidor, hace bind y listen en el puerto configurado, e implementa un thread pool de tamaño fijo con una cola de tareas con backpressure (capacidad máxima de 512 conexiones pendientes). El accept loop corre en el thread principal; cada conexión aceptada se encola y un worker la recoge llamando a proxy_handle_connection(). El apagado es ordenado: cierra el socket para desbloquear accept(), señala el shutdown a la cola, espera a que todos los workers terminen con pthread_join y destruye la caché y el balanceador.

---

## **proxy.c**

Contiene la lógica de forwarding que ejecuta cada worker thread. El flujo completo por conexión es el siguiente:

- Leer y parsear los headers HTTP del cliente.
- Leer el body si existe (para POST).
- Consultar la caché — si hay HIT, responder directamente sin tocar el backend.
- Seleccionar un backend vía el balanceador Round Robin.
- Abrir una conexión TCP al backend con timeouts configurados.
- Serializar y reenviar el request (añadiendo X-Forwarded-For y Via).
- Leer la respuesta del backend.
- Almacenar en caché si es GET 200 y las directivas Cache-Control lo permiten.
- Reenviar la respuesta al cliente.
- Registrar la petición en el access log con la latencia total.

Si el backend falla al conectar, lo marca como caído en el balanceador y responde 502 Bad Gateway.

---

## **http.c**

Biblioteca de parseo HTTP/1.1. Provee funciones para leer headers byte a byte (http_read_headers), parsear la request-line y los headers (http_parse_request), leer el body con soporte de Content-Length y Transfer-Encoding: chunked (http_read_body), parsear respuestas del backend (http_read_response) y serializar requests para reenvío (http_serialize_request). También incluye http_get_header() para búsqueda case-insensitive de headers.

---

## **balancer.c**

Implementa Round Robin thread-safe sobre la lista de backends configurados. Usa un mutex global que protege el índice rotante y skippea automáticamente los backends marcados como healthy = 0. Expone balancer_mark_down() y balancer_mark_up() para que proxy.c pueda reportar fallos de conexión en tiempo real y recuperarlos cuando vuelvan a estar disponibles.

---

## **cache.c**

Caché en disco con TTL configurable. La clave de cada entrada es el hash FNV-1a de 64 bits del par "METHOD|/uri". Los archivos se guardan en el directorio configurado con extensión .cache en formato binario big-endian (portable entre arquitecturas). Las escrituras son atómicas usando rename() sobre un archivo temporal único por thread (pid + tid). Un janitor thread en segundo plano barre el directorio cada sweep_secs segundos y elimina entradas expiradas. Expone cache_lookup(), cache_store(), cache_evict() y cache_stats_snapshot().

---

# **Módulos del TWS**

---

## **tws_main.c**

Punto de entrada del TWS. Acepta exactamente tres argumentos posicionales:

```bash
./tws <HTTP_PORT> <LogFile> <DocumentRootFolder>
```

Crea el socket TCP, inicializa el logger, verifica que el DocumentRootFolder exista, lanza el thread pool interno y entra en el accept loop. El apagado se dispara con SIGINT o SIGTERM y es ordenado, igual que en el PIBL.

---

## **tws_handler.c**

Maneja cada petición HTTP entrante dentro de un worker thread. Parsea el método, URI y headers; decodifica el percent-encoding de la URI; resuelve la ruta del archivo de forma segura (previniendo path traversal con ..); y sirve archivos estáticos para GET y HEAD. Para POST acusa recibo con 200 OK. Genera páginas de error para los códigos 400, 404, 405, 500 y 501. Utiliza tws_mime.c para determinar el Content-Type correcto en cada respuesta.

---

## **tws_mime.c**

Tabla estática de extensión de archivo → MIME type con búsqueda case-insensitive. Cubre los tipos más comunes para servir aplicaciones web: HTML, CSS, JS, JSON, imágenes (PNG, JPEG, GIF, SVG, WebP), fuentes (WOFF, WOFF2, TTF), PDF, audio/video (MP3, MP4, WebM) y comprimidos (ZIP, GZ). Retorna application/octet-stream para extensiones desconocidas.

---

## **tws_logger.c**

Logger thread-safe propio del TWS, análogo al logger.c del PIBL pero completamente independiente para que los dos binarios puedan correr con sus propios archivos de log sin interferencias. Soporta los mismos cuatro niveles y una función tws_log_access() que registra cada petición con IP, método, URI, status HTTP, bytes enviados y latencia en milisegundos.

---

## **Diagrama Estructural**
<img width="593" height="852" alt="Captura de pantalla 2026-05-06 193439 (1)" src="https://github.com/user-attachments/assets/e2fb45cb-de71-4276-bbda-11319751c7f9" />
