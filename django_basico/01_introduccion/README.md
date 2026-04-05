# Lección 01: ¿Qué es Django?

## 🎯 Objetivos de Aprendizaje

- Comprender qué es Django y para qué sirve
- Conocer la filosofía de Django
- Instalar Django correctamente
- Crear tu primer proyecto Django

---

## 📖 ¿Qué es Django?

Django es un **framework web de alto nivel** escrito en Python que permite desarrollar aplicaciones web de forma rápida y con buenas prácticas.

```
┌─────────────────────────────────────────────────────────────┐
│                    ¿QUÉ ES DJANGO?                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Framework = Herramientas + Reglas + Convenciones         │
│                                                             │
│   🐍 Escrito en Python                                      │
│   🌐 Para desarrollo web                                    │
│   ⚡ Rápido y eficiente                                     │
│   🔒 Seguro por defecto                                    │
│   📈 Escalable                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### ¿Por qué usar Django?

```
┌─────────────────────────────────────────────────────────────┐
│                    VENTAJAS DE DJANGO                       │
├─────────────────────────────────────────────────────────────┤
│  ✅ Baterías incluidas - viene con todo lo necesario       │
│  ✅ ORM incorporado - trabaja con BD sin SQL               │
│  ✅ Admin automático - panel de gestión listo               │
│  ✅ URLs amigables - sistema de enrutamiento flexible      │
│  ✅ Plantillas - sistema de templates potente             │
│  ✅ Seguridad - protección contra ataques comunes          │
│  ✅ Documentación excelente                                │
│  ✅ Gran comunidad                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏛️ La Arquitectura MTV de Django

Django sigue el patrón **MTV (Model-Template-View)**, similar a MVC:

```
┌─────────────────────────────────────────────────────────────┐
│                    ARQUITECTURA MTV                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────┐                                           │
│   │   BROWSER   │ ← Petición del usuario                   │
│   └──────┬──────┘                                           │
│          │                                                 │
│          ▼                                                 │
│   ┌─────────────┐                                           │
│   │    URLs     │ ← Enrutador (urls.py)                    │
│   └──────┬──────┘                                           │
│          │                                                 │
│          ▼                                                 │
│   ┌─────────────┐                                           │
│   │   VIEW      │ ← Lógica de negocio (views.py)           │
│   └──────┬──────┘                                           │
│          │                                                 │
│          ▼                                                 │
│   ┌─────────────┐                                           │
│   │   MODEL     │ ← Acceso a datos (models.py)             │
│   └──────┬──────┘                                           │
│          │                                                 │
│          ▼                                                 │
│   ┌─────────────┐                                           │
│   │   TEMPLATE  │ ← Presentación (templates/*.html)        │
│   └──────┬──────┘                                           │
│          │                                                 │
│          ▼                                                 │
│   ┌─────────────┐                                           │
│   │   BROWSER   │ → Respuesta al usuario                  │
│   └─────────────┘                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Comparación MTV vs MVC

| MTV (Django) | MVC (Tradicional) | Función |
|--------------|------------------|---------|
| Model | Model | Gestión de datos |
| View | Controller | Lógica de negocio |
| Template | View | Presentación visual |

---

## 📦 El ORM de Django

Django incluye un **ORM (Object-Relational Mapper)** que permite trabajar con la base de datos usando Python, sin escribir SQL directamente.

```python
# SIN ORM - SQL puro
cursor.execute("SELECT * FROM usuarios WHERE edad > 18")
resultados = cursor.fetchall()

# CON ORM - Django
usuarios = Usuario.objects.filter(edad__gt=18)
```

### Modelos en Django

```python
# models.py
from django.db import models

class Usuario(models.Model):
    nombre = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    edad = models.IntegerField()
    fecha_registro = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.nombre
```

---

## 🛠️ Instalación de Django

### Paso 1: Crear y activar entorno virtual

```bash
# Crear carpeta del proyecto
mkdir mi_proyecto_django
cd mi_proyecto_django

# Crear entorno virtual
python3 -m venv entorno

# Activar entorno
source entorno/bin/activate

# Verás (entorno) al inicio
```

### Paso 2: Instalar Django

```bash
# Instalar Django
pip install django

# Verificar instalación
python -m django --version
# Debería mostrar: 4.2, 5.0, etc.
```

### Paso 3: Crear requirements.txt

```bash
pip freeze > requirements.txt
```

---

## 🚀 Tu Primer Proyecto Django

### Paso 1: Crear el proyecto

```bash
django-admin startproject mi_proyecto .
```

Esto crea:
```
mi_proyecto/
│
├── manage.py              # Script de gestión
│
└── mi_proyecto/           # Carpeta del proyecto
    ├── __init__.py
    ├── settings.py        # Configuración
    ├── urls.py            # URLs principales
    ├── wsgi.py            # Entrada WSGI
    └── asgi.py            # Entrada ASGI
```

### Paso 2: Crear una aplicación

```bash
python manage.py startapp miapp
```

Esto crea:
```
miapp/
│
├── __init__.py
├── admin.py              # Configuración del admin
├── apps.py               # Configuración de la app
├── models.py             # Modelos de datos
├── tests.py              # Pruebas
├── views.py              # Vistas
└── migrations/           # Migraciones de BD
```

### Paso 3: Configurar settings.py

Abre `mi_proyecto/settings.py` y busca `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',      # Admin automático
    'django.contrib.auth',       # Sistema de autenticación
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    
    # Tus aplicaciones
    'miapp',  # ← Añade esta línea
]
```

### Paso 4: Ejecutar el servidor

```bash
python manage.py runserver
```

### Paso 5: Ver en el navegador

Abre tu navegador y visita:
```
http://127.0.0.1:8000/
```

¡Deberías ver la página de bienvenida de Django!

### Paso 6: Crear el superusuario (opcional)

```bash
python manage.py createsuperuser
```

Luego visita:
```
http://127.0.0.1:8000/admin/
```

---

## 📂 Estructura de un Proyecto Django

```
mi_proyecto/
│
├── manage.py                  # CLI de Django
├── requirements.txt          # Dependencias
├── db.sqlite3                # Base de datos (auto-generado)
│
├── mi_proyecto/              # Paquete del proyecto
│   ├── __init__.py
│   ├── settings.py           # ⚙️ Configuración global
│   ├── urls.py               # 🔗 URLs principales
│   ├── wsgi.py               # Despliegue WSGI
│   └── asgi.py               # Despliegue ASGI
│
└── miapp/                    # Tu aplicación
    ├── __init__.py
    ├── admin.py               # 👨‍💼 Configuración del admin
    ├── apps.py                # Configuración de la app
    ├── models.py              # 🗄️ Modelos de datos
    ├── tests.py               # 🧪 Pruebas
    ├── views.py               # 👁️ Vistas
    ├── urls.py                # 🔗 URLs de la app (crear)
    └── migrations/            # Migraciones de BD
```

---

## 🌐 URLs y Vistas Básicas

### Crear una vista simple

Abre `miapp/views.py`:

```python
from django.http import HttpResponse

def hola_mundo(request):
    """Vista simple que devuelve un saludo."""
    return HttpResponse("¡Hola, Mundo! Esta es mi primera vista Django.")
```

### Crear las URLs de la app

Crea `miapp/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.hola_mundo, name='hola_mundo'),
]
```

### Conectar con las URLs del proyecto

Abre `mi_proyecto/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('miapp.urls')),  # ← Añade esta línea
]
```

### Ver el resultado

Visita:
```
http://127.0.0.1:8000/
```

Deberías ver: "¡Hola, Mundo! Esta es mi primera vista Django."

---

## 💻 Ejemplo Completo: Hola Mundo

```bash
# 1. Crear proyecto
django-admin startproject holamundo .

# 2. Crear app
python manage.py startapp inicio

# 3. Añadir app a settings.py
# (En INSTALLED_APPS, añade 'inicio')

# 4. Crear vista en inicio/views.py
```

```python
# inicio/views.py
from django.http import HttpResponse

def home(request):
    return HttpResponse("<h1>¡Bienvenido a mi Web!</h1>")
```

```python
# inicio/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

```python
# holamundo/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('inicio.urls')),
]
```

```bash
# 5. Ejecutar
python manage.py runserver
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Instalación Completa

1. Crea un nuevo proyecto Django
2. Ejecuta el servidor
3. Accede al admin
4. Crea un superusuario

### Ejercicio 2: Segunda Vista

1. Crea una vista llamada `acerca_de`
2. Que muestre información sobre ti
3. Mapea la URL `/acerca/`

### Ejercicio 3: Múltiples Páginas

1. Crea vistas para:
   - `/` - Página de inicio
   - `/acerca/` - Acerca de
   - `/contacto/` - Página de contacto

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Django = Framework web de Python                        │
│  • Arquitectura MTV (Model-Template-View)                  │
│  • ORM = Acceso a BD sin SQL                               │
│  • django-admin startproject → crear proyecto              │
│  • python manage.py startapp → crear app                  │
│  • python manage.py runserver → ejecutar                  │
│  • INSTALLED_APPS → registrar apps                        │
│  • urls.py → enrutamiento                                 │
│  • views.py → lógica de negocio                           │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Primera Aplicación](./02_primera_app/README.md)
