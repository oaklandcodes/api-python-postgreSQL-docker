RESPUESTAS AL PUNTO 3 DEL EXAMEN:

1. Cómo levantar los contenedores:
    - Desde el directorio que contiene el fichero de Compose:
       ```bash
       docker compose up -d
       ```
    - Si tu fichero tiene un nombre distinto (por ejemplo `docker.compose.yml`):
       ```bash
       docker compose -f docker.compose.yml up -d
       ```

2. Cómo ver logs:
    - Ver logs de todos los servicios en tiempo real:
       ```bash
       docker compose logs -f
       ```
    - Ver logs solo del servicio `web`:
       ```bash
       docker compose logs -f web
       ```

3. Cómo apagarlos:
    - Parar y eliminar contenedores y red creada por Compose:
       ```bash
       docker compose down
       ```
    - Parar, eliminar contenedores, red y volúmenes asociados (limpieza completa):
       ```bash
       docker compose down -v
       ```

Notas y comprobaciones rápidas:
- Asegúrate de ejecutar los comandos desde la carpeta que contiene el fichero de Compose, o usa `-f <archivo>`.
- Comprueba que Docker (el daemon / Docker Desktop) esté en ejecución antes de usar `docker compose`.
- Si ves errores de puertos ocupados, lista contenedores con `docker ps` y libera puertos deteniento/eliminando contenedores no deseados.