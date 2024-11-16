Funciona cargando el contenido HTML, CSS y JavaScript por completo al abrir la web. Al ir pasando de una sección a otra, solo necesita cargar el contenido nuevo de forma dinámica si este lo requiere, pero no hace falta cargar la página por completo. Esto mejora los tiempos de respuesta y agiliza mucho la navegación, favoreciendo así a la experiencia de usuario.

### Que es una SPA?
Una _Single-Page Application_ o SPA es una aplicacion web que carga el contenido por completo al abrir la web y, al navegar por ella, solamente carga el contenido nuevo, sin recargar la pagina entera. [Aqui se explica mas y mejor](https://digital55.com/blog/que-son-single-page-application-spa-desarrollo-elegido-por-gmail-linkedin/).

### Antes de empezar

Puede que necesites instalarte el módulo de Django:

```
python3 -m pip install django
```

### Como empezamos?

Primero, vamos a crear la base del backend. 

```
python3 -m django startproject <name>
```
Que hace este comando?

Esto crea la base para nuestro proyecto de Django. Crea una carpeta con el nombre especificado (en nuestro caso `pong_game`). Dentro de esta carpeta encontraremos un archivo `manage.py` y otra carpeta con distintos archivos y carpetas, llamada igual que la carpeta del proyecto.

El archivo `manage.py` nos permite interactuar con nuestro proyecto y **NO SE TOCA**.

La carpeta "interna" `<name>` (en nuestro caso `pong_game`) es el _package_ de Python para nuestro proyecto (por ahora, la diferencia entre _package_ y _app_ no es relevante, pero mantendremos la nomenclatura).

Esta deberia ser la estructura del proyecto:

```
├── manage.py
├── myapp
│   ├── admin.py
│   ├── apps.py
│   ├── __init__.py
│   ├── migrations
│   │   └── __init__.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
└── pong_game           #este nombre cambiara segun lo que hayas especificado al crear el proyecto
    ├── asgi.py
    ├── __init__.py
    ├── __pycache__
    │   ├── __init__.cpython-38.pyc
    │   ├── settings.cpython-38.pyc
    │   ├── urls.cpython-38.pyc
    │   └── wsgi.cpython-38.pyc
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

Para mas informacion sobre los archivos del proyecto [PULSA AQUI](https://dev.to/chrisachinga/django-files-explained-1e05).

### Como vamos a estructurar el proyecto?

Genial pregunta! Seguramente las palabras tecnicas no sean estas, pero vamos a hacerlo por modulos (si, como en el subject)!

En nuestro proyecto queremos/debemos gestionar el login, hacer un juego, poner unas estadisticas, etc. 
Para cada uno de estos modulos, crearemos una app, que sera llamada al recibir cierta peticion y hara la gestion que convenga. Por ejemplo, si nuestra url fuera `ping-pong.com`, al hacer `ping-pong.com/login` se recibiria una peticion para hacer un login y el _package_ del proyecto llamaria a la app que gestiona el login (nada extremadamente nuevo).

### A crear Apps!

Asi pues, vamos a crear nuestra primera app, que se llamara `users` y en un futuro se encargara de manejar cosas relacionadas con los usuarios como, por ejemplo, el login.

```
python3 -m django startapp users
```

Igual que antes, se nos crea una app basica de Django, con sus archivos y su estructura predeterminada.

Lo primero que haremos (porque sino se nos va a olvidar) es añadir la app `users` en el apartado de INSTALLED_APPS del archivo `backend/pong_game/pong_game/settings.py`.A medida que vayamos haciendo, añadiremos todas las apps que usemos, propias y externas.

Para hacerlo, entre los _brackets_ (mejor si es al final), escribiremos `'users',`. Con coma al final aunque sea la ultima app y con las comillas simples.

Despues, iremos al archivo `backend/pong_game/pong_game/urls.py` y le diremos que cuando se reciba una peticion tal que `<whatever>/users`, llamaremos a la app users (mas concretamente a su archivo urls.py).

Para hacerlo, escribiremos esto en el archivo `backend/pong_game/pong_game/urls.py`:

```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('users/', include('users.urls')),
]
```

Especial atencion al `import` de `include`! No funcionara si no esta.

Ahora solo queda hacer la gestion de los usuarios en la app users y ya estaria, _easy peasy_, animos!!