Antes que nada, para el backend del proyecto vamos a usar Django y para el frontend usaremos Bootstrap. Ambas partes tendran su propio contenedor de Docker. En el caso del backend sera para Django y en el caso del frontend sera para Nginx.

Para crear la base del backend del proyecto, usamos este comando:

```
python3 -m django startproject pong_game
```

Se nos crea una carpeta de proyecto `pong_game` con un archivo `manage.py` y la carpeta de nuestra aplicacion principal, tambien llamada `pong_game`.

```
pong_game/           #proyecto
│
├── manage.py
├── pong_game/       #aplicacion
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
```

Ahora, dentro de la carpeta `backend`, creamos una nueva aplicacion para el manejo de usuarios, por ejemplo.

```
python3 -m django startapp users
```