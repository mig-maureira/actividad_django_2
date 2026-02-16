# actividad_django_2
## 1. Instalación en entorno virtual

Para garantizar un desarrollo limpio y aislado, ejecutamos los siguientes comandos en la terminal:

### A. Creación del entorno
```bash
python -m venv venv
```
**Explicación:** Este comando utiliza el módulo `venv` de Python para crear una carpeta llamada `venv`. Esta carpeta contiene una copia aislada del intérprete de Python y su propia librería de scripts, separada del sistema operativo global.

---

### B. Activación (Windows)
```bash
.\venv\Scripts\activate
```
> Nota: En Mac/Linux sería:
```bash
source venv/bin/activate
```

---

### C. Instalación de Django
```bash
pip install django
```
**Explicación:** Utilizando el gestor de paquetes `pip`, descargamos e instalamos la última versión estable de Django dentro de nuestro entorno virtual activo.

---

### D. Verificación
```bash
django-admin --version
```
**Explicación:** Confirmamos que la instalación fue exitosa visualizando la versión instalada de Django.

---

### Comentarios Teóricos

#### ¿Qué es pip?
`pip` es el gestor de paquetes estándar de Python. Funciona como un instalador que se conecta al repositorio oficial (PyPI) para descargar e instalar librerías de software (como Django) y sus dependencias de manera automática.

#### ¿Qué ventajas ofrece instalar Django dentro de un entorno virtual?
Instalar Django en un entorno virtual (`venv`) es una buena práctica porque aísla las dependencias del proyecto.

- Evita conflictos de versiones.
- Permite tener diferentes proyectos con distintas versiones de Django.
- Mantiene el sistema limpio.
- Facilita crear un `requirements.txt` para portabilidad.

---

## 2. Crear el proyecto

Se creó el proyecto utilizando el comando:

```bash
django-admin startproject mi_sitio
```

### Estructura de archivos generada

- **manage.py** → Utilidad para interactuar con el proyecto Django.
- **mi_sitio/__init__.py** → Indica que el directorio es un paquete Python.
- **mi_sitio/settings.py** → Configuración global del proyecto.
- **mi_sitio/urls.py** → Definición de rutas URL.
- **mi_sitio/asgi.py** → Configuración para servidores ASGI.
- **mi_sitio/wsgi.py** → Configuración para servidores WSGI.

---

## 3. Ejecutar el servidor

Se inició el servidor de desarrollo con el comando:

```bash
python manage.py runserver
```

### Evidencia de funcionamiento
Visitar en el navegador:

```
http://127.0.0.1:8000/
```

---

## 4. Crear una aplicación

Se creó la aplicación principal con el comando:

```bash
python manage.py startapp principal
```

### Diferencias entre Proyecto y Aplicación

- **Proyecto:** Sitio web completo y su configuración global.
- **Aplicación:** Módulo web que hace algo específico (blog, chat, encuestas, etc.).

Un proyecto puede contener muchas aplicaciones.

---

### Estructura de la App `principal`

- **migrations/** → Historial de cambios de base de datos.
- **__init__.py** → Marca el directorio como paquete Python.
- **admin.py** → Configuración del panel admin.
- **apps.py** → Configuración de la app.
- **models.py** → Modelos de base de datos.
- **tests.py** → Pruebas unitarias.
- **views.py** → Lógica de vistas.

---

## 5. Configuración del proyecto

Pasos realizados para conectar la app `principal` al proyecto `mi_sitio`.

### A. Registrar la app en `settings.py`
```python
# mi_sitio/settings.py
INSTALLED_APPS = [
    # ... apps por defecto ...
    'principal',
]
```

---

### B. Crear la Vista
En `principal/views.py`:

```python
from django.shortcuts import render
from django.http import HttpResponse

def index(request):
    return HttpResponse("¡Bienvenido a mi sitio!")
```

---

### C. Configurar URLs de la App
En `principal/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

---

### D. Enrutamiento Principal
En `mi_sitio/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('principal.urls')),
]
```
