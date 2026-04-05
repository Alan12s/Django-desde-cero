# Lección 03: Vistas y URLs

## 🎯 Objetivos de Aprendizaje

- Crear vistas basadas en funciones
- Mapear URLs a vistas
- Usar el sistema de URLs de Django
- Pasar datos a plantillas
- Manejar peticiones HTTP (GET, POST)

---

## 📖 ¿Cómo Funcionan las Vistas?

Una **vista** es una función Python que recibe una petición web y devuelve una respuesta.

```
┌─────────────────────────────────────────────────────────────┐
│                    FLUJO DE UNA VISTA                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Navegador                                                │
│       │                                                     │
│       │ GET /articulos/                                     │
│       ▼                                                     │
│   urls.py ─────→ matched!                                  │
│       │                                                     │
│       ▼                                                     │
│   views.py ──→ vista_articulos(request)                   │
│       │                                                     │
│       │ (consulta la BD, procesa datos)                    │
│       ▼                                                     │
│   return HttpResponse / render()                           │
│       │                                                     │
│       ▼                                                     │
│   Navegador ◄── HTML                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Vistas Básicas

### HttpResponse Simple

```python
# blog/views.py
from django.http import HttpResponse

def hola(request):
    """Vista simple que devuelve texto."""
    return HttpResponse("¡Hola desde Django!")

def fecha_actual(request):
    """Vista que muestra la fecha actual."""
    from datetime import datetime
    ahora = datetime.now()
    return HttpResponse(f"La fecha actual es: {ahora}")
```

### Renderizar Templates

```python
# blog/views.py
from django.shortcuts import render

def inicio(request):
    """Vista que usa una plantilla HTML."""
    return render(request, 'blog/inicio.html')
```

---

## 🔗 2. Sistema de URLs

### urls.py del Proyecto

```python
# mi_proyecto/urls.py
from django.contrib import admin
from django.urls import path, include
from blog import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.inicio, name='inicio'),
    path('articulos/', views.lista_articulos, name='lista_articulos'),
]
```

### urls.py de la App

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'  # Namespace de la app

urlpatterns = [
    path('', views.inicio, name='inicio'),
    path('articulos/', views.lista_articulos, name='lista'),
    path('articulo/<int:id>/', views.detalle_articulo, name='detalle'),
]
```

### Conectar urls de app al proyecto

```python
# mi_proyecto/urls.py
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('blog/', include('blog.urls')),  # ← Conecta las URLs de blog
]
```

---

## 🎯 3. URLs con Parámetros

### Path Converters

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| `int` | Entero | `articulo/<int:id>/` |
| `str` | String | `articulo/<str:slug>/` |
| `slug` | Slug (texto-url) | `articulo/<slug:slug>/` |
| `uuid` | UUID | `articulo/<uuid:id>/` |
| `path` | Ruta completa | `files/<path:ruta>/` |

### Ejemplos de URLs con parámetros

```python
# URLs con diferentes tipos
path('articulo/<int:id>/', views.detalle_articulo)
path('articulo/<slug:slug>/', views.detalle_slug)
path('usuario/<str:username>/', views.perfil_usuario)
path('categoria/<path:categorias>/', views.ver_categorias)
```

###接收 parámetros en la vista

```python
def detalle_articulo(request, id):
    """Vista que recibe el ID del artículo."""
    return HttpResponse(f"Artículo número: {id}")

def perfil_usuario(request, username):
    """Vista que recibe el nombre de usuario."""
    return HttpResponse(f"Perfil de: {username}")
```

---

## 📋 4. Vistas Completas

### Vista de Lista

```python
# blog/views.py
from django.shortcuts import render, get_object_or_404
from .models import Articulo, Categoria

def lista_articulos(request):
    """Lista todos los artículos publicados."""
    articulos = Articulo.objects.filter(publicado=True).order_by('-fecha_publicacion')
    
    context = {
        'titulo': 'Artículos',
        'articulos': articulos,
    }
    return render(request, 'blog/lista.html', context)
```

### Vista de Detalle

```python
def detalle_articulo(request, id):
    """Muestra el detalle de un artículo."""
    # Obtiene el artículo o devuelve 404
    articulo = get_object_or_404(Articulo, id=id, publicado=True)
    
    context = {
        'articulo': articulo,
    }
    return render(request, 'blog/detalle.html', context)
```

### Vista con Filtros

```python
def articulos_por_categoria(request, categoria_id):
    """Lista artículos de una categoría."""
    categoria = get_object_or_404(Categoria, id=categoria_id)
    articulos = Articulo.objects.filter(
        categoria=categoria,
        publicado=True
    )
    
    context = {
        'categoria': categoria,
        'articulos': articulos,
    }
    return render(request, 'blog/categoria.html', context)
```

---

## 📝 5. Request y Response

### El objeto Request

```python
def ejemplo_request(request):
    """Muestra información del request."""
    
    # Método HTTP
    print(request.method)  # 'GET' o 'POST'
    
    # GET (diccionario)
    print(request.GET)  # {'clave': 'valor'}
    nombre = request.GET.get('nombre', 'anonimo')
    
    # POST (diccionario)
    print(request.POST)  # {'clave': 'valor'}
    email = request.POST.get('email', '')
    
    # Headers
    print(request.headers)  # Todos los headers
    print(request.META['HTTP_USER_AGENT'])  # Navegador
    
    # Cookies
    print(request.COOKIES)  # {'cookie': 'valor'}
    
    # Sesión
    print(request.session)  # Datos de sesión
    
    return HttpResponse("Info del request")
```

### Query Strings

```
# URL: /buscar?q=python&categoria=1
# Request: GET /buscar?q=python&categoria=1

def buscar(request):
    q = request.GET.get('q', '')  # 'python'
    cat = request.GET.get('categoria', None)  # '1'
    
    # Hacer búsqueda...
```

---

## 🎨 6. Renderizar con Templates

### La función render()

```python
render(request, template_name, context=None, content_type=None, status=200)
```

### Ejemplo completo

```python
# blog/views.py
def inicio(request):
    """Página de inicio del blog."""
    ultimos_articulos = Articulo.objects.filter(
        publicado=True
    ).order_by('-fecha_publicacion')[:5]
    
    context = {
        'titulo': 'Mi Blog',
        'articulos': ultimos_articulos,
        'total_articulos': Articulo.objects.count(),
    }
    return render(request, 'blog/inicio.html', context)
```

---

## 📄 7. Templates HTML

### Ubicación

```
mi_proyecto/
│
├── blog/
│   ├── ...
│   └── templates/
│       └── blog/
│           ├── base.html
│           ├── inicio.html
│           ├── lista.html
│           └── detalle.html
│
└── templates/
    └── base.html
```

### Template Inicio

```html
<!-- blog/templates/blog/inicio.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}Inicio - {{ block.super }}{% endblock %}

{% block content %}
<h1>Bienvenido a Mi Blog</h1>

<p>Total de artículos: {{ total_articulos }}</p>

<h2>Últimos Artículos</h2>

{% if articulos %}
    {% for articulo in articulos %}
        <article>
            <h3>
                <a href="{% url 'blog:detalle' articulo.id %}">
                    {{ articulo.titulo }}
                </a>
            </h3>
            <p>{{ articulo.fecha_publicacion|date:"d M Y" }}</p>
            <p>{{ articulo.contenido|truncatewords:30 }}</p>
        </article>
    {% endfor %}
{% else %}
    <p>No hay artículos publicados aún.</p>
{% endif %}

{% endblock %}
```

### Template Detalle

```html
<!-- blog/templates/blog/detalle.html -->
{% extends 'base.html' %}

{% block content %}
<article class="articulo-detalle">
    <h1>{{ articulo.titulo }}</h1>
    
    <div class="meta">
        <span>Por {{ articulo.autor.username }}</span>
        <span>{{ articulo.fecha_publicacion|date:"d M Y" }}</span>
        <span>{{ articulo.categoria.nombre }}</span>
    </div>
    
    <div class="contenido">
        {{ articulo.contenido|linebreaks }}
    </div>
    
    <a href="{% url 'blog:lista' %}">← Volver a la lista</a>
</article>
{% endblock %}
```

---

## 🔗 8. Named URLs y Namespace

### Named URLs

```python
# blog/urls.py
path('articulos/', views.lista_articulos, name='lista_articulos'),
path('articulo/<int:id>/', views.detalle, name='detalle'),
```

### Usar en templates

```html
<!-- En templates -->
<a href="{% url 'blog:lista_articulos' %}">Ver todos</a>
<a href="{% url 'blog:detalle' articulo.id %}">Leer más</a>

<!-- Con namespace -->
{% url 'blog:lista_articulos' %}
```

### Namespace

```python
# blog/urls.py
app_name = 'blog'

# Ahora se usa: {% url 'blog:lista_articulos' %}
```

---

## 💻 Ejemplo Completo: Blog

### 1. views.py

```python
# blog/views.py
from django.shortcuts import render, get_object_or_404
from .models import Articulo

def inicio(request):
    """Página de inicio."""
    articulos = Articulo.objects.filter(
        publicado=True
    ).order_by('-fecha_publicacion')[:10]
    
    return render(request, 'blog/inicio.html', {
        'articulos': articulos,
    })

def lista_articulos(request):
    """Lista de todos los artículos."""
    articulos = Articulo.objects.filter(
        publicado=True
    ).order_by('-fecha_publicacion')
    
    return render(request, 'blog/lista.html', {
        'articulos': articulos,
    })

def detalle_articulo(request, id):
    """Detalle de un artículo."""
    articulo = get_object_or_404(Articulo, id=id, publicado=True)
    
    return render(request, 'blog/detalle.html', {
        'articulo': articulo,
    })
```

### 2. urls.py

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    path('', views.inicio, name='inicio'),
    path('articulos/', views.lista_articulos, name='lista'),
    path('articulo/<int:id>/', views.detalle_articulo, name='detalle'),
]
```

### 3. urls.py del proyecto

```python
# mi_proyecto/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('blog.urls')),
]
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Views = funciones que reciben request y devuelven resp. │
│  • render() = renderiza template con contexto              │
│  • get_object_or_404() = obtiene objeto o 404             │
│  • path() = mapa URLs a vistas                            │
│  • <int:id>/, <str:slug>/ = parámetros en URLs          │
│  • {% url 'app:name' %} = generar URLs en templates       │
│  • request.GET / request.POST = datos del formulario    │
│  • app_name = namespace para evitar conflictos            │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Templates](./04_templates/README.md)
