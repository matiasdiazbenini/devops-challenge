# DevOps Interview Challenge

## Contexto

El equipo desarrolló una API mínima en Python con Flask. Tu tarea es preparar una pipeline de integración continua que valide el proyecto y su imagen Docker.

Disponés de **2 horas**, aunque este ejercicio debería poder resolverse en bastante menos.

## Objetivos

La pipeline debe ejecutarse automáticamente cuando:

- se haga `push` a la rama `main`;
- se abra o actualice un pull request hacia `main`.

La pipeline debe:

1. Descargar el código del repositorio.
2. Configurar Python 3.12.
3. Instalar las dependencias.
4. Ejecutar las pruebas automatizadas.
5. Construir una imagen Docker.
6. Iniciar un contenedor con esa imagen.
7. Comprobar que `GET /health` responda correctamente.
8. Mostrar los logs del contenedor si la comprobación falla.
9. Eliminar el contenedor al finalizar, incluso si algún paso falla.

## Restricciones

- Usar GitHub Actions.
- El workflow debe ubicarse en `.github/workflows/ci.yml`.
- No guardar credenciales dentro del repositorio.
- La imagen debe etiquetarse usando el SHA del commit.
- No modificar los tests para hacerlos pasar.
- Evitar `chmod 777`.

## Aplicación

La API escucha en el puerto `5000`.

Endpoints:

- `GET /`
- `GET /health`

## Ejecución local

Crear un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

Ejecutar pruebas:

```bash
pytest -v
```

Ejecutar la aplicación:

```bash
python -m app.main
```

Probarla desde otra terminal:

```bash
curl --fail http://localhost:5000/health
```

## Docker

Construir la imagen:

```bash
docker build -t devops-challenge:local .
```

Ejecutar el contenedor:

```bash
docker run -d --name devops-challenge -p 8080:5000 devops-challenge:local
```

Comprobarlo:

```bash
curl --fail http://localhost:8080/health
```

Limpiar:

```bash
docker rm -f devops-challenge
```

## Entregables

- `Dockerfile` funcional.
- `.dockerignore`.
- `.github/workflows/ci.yml`.
- Historial de Git con commits claros.
- Pipeline exitosa en GitHub Actions.

## Preguntas para explicar al finalizar

1. ¿Qué diferencia hay entre una imagen y un contenedor?
2. ¿Por qué se ejecutan los tests antes del build?
3. ¿Qué hace `curl --fail`?
4. ¿Por qué conviene usar el SHA del commit como etiqueta?
5. ¿Por qué el paso de limpieza debe usar `if: always()`?
6. ¿Dónde guardarías las credenciales para publicar una imagen?

