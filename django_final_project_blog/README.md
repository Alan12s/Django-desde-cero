# 🎉 Proyecto Final: Blog Completo con Django

Este es tu proyecto final. Construirás un blog completo con todas las funcionalidades aprendidas.

---

## 📋 Funcionalidades del Blog

```
┌─────────────────────────────────────────────────────────────┐
│                    BLOG - FUNCIONALIDADES                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  👤 AUTENTICACIÓN                                         │
│     • Registro de usuarios                                 │
│     • Login / Logout                                      │
│     • Perfil de usuario                                   │
│                                                             │
│  📝 ARTÍCULOS                                             │
│     • Crear artículos (usuarios autenticados)             │
│     • Editar artículos (solo autor)                       │
│     • Eliminar artículos (solo autor)                      │
│     • Ver artículos (público)                             │
│                                                             │
│  💬 COMENTARIOS                                           │
│     • Añadir comentarios (usuarios autenticados)          │
│     • Eliminar comentarios (autor del comentario)         │
│                                                             │
│  🎨 DISEÑO                                                │
│     • Template base con Bootstrap                         │
│     • Diseño responsive                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Estructura del Proyecto

```
blog_django/
│
├── manage.py
├── requirements.txt
├── db.sqlite3
│
├── blog_project/              # Proyecto Django
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── blog/                      # App principal
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── migrations/
│
├── usuarios/                  # App de usuarios
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   └── urls.py
│
└── templates/
    ├── base.html
    ├── blog/
    │   ├── lista.html
    │   ├── detalle.html
    │   ├── crear.html
    │   ├── editar.html
    │   └── eliminar.html
    ├── usuarios/
    │   ├── login.html
    │   └── registro.html
    └── registration/
        └── logged_out.html
```

---

## 📝 Paso 1: Crear el Proyecto

### 1.1 Crear carpeta y entorno

```bash
mkdir blog_django
cd blog_django

python3 -m venv entorno
source entorno/bin/activate
```

### 1.2 Instalar Django

```bash
pip install django
pip freeze > requirements.txt
```

### 1.3 Crear proyecto y apps

```bash
django-admin startproject blog_project .
python manage.py startapp blog
python manage.py startapp usuarios
```

---

## 🗄️ Paso 2: Modelos

### 2.1 models.py del blog

```python
# blog/models.py
from django.db import models
from django.contrib.auth.models import User
from django.urls import reverse
from django.utils.text import slugify


class Categoria(models.Model):
    """Modelo para categorías de artículos."""
    
    nombre = models.CharField(max_length=100, unique=True)
    slug = models.SlugField(max_length=100, unique=True)
    
    class Meta:
        verbose_name = "Categoría"
        verbose_name_plural = "Categorías"
        ordering = ['nombre']
    
    def __str__(self):
        return self.nombre
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.nombre)
        super().save(*args, **kwargs)


class Articulo(models.Model):
    """Modelo para artículos del blog."""
    
    titulo = models.CharField(max_length=200)
    slug = models.SlugField(max_length=200, unique=True)
    contenido = models.TextField()
    fecha_publicacion = models.DateTimeField(auto_now_add=True)
    fecha_actualizacion = models.DateTimeField(auto_now=True)
    publicado = models.BooleanField(default=False)
    
    # Relaciones
    autor = models.ForeignKey(User, on_delete=models.CASCADE, related_name='articulos')
    categoria = models.ForeignKey(
        Categoria, 
        on_delete=models.SET_NULL,
        null=True,
        related_name='articulos'
    )
    
    class Meta:
        ordering = ['-fecha_publicacion']
    
    def __str__(self):
        return self.titulo
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.titulo)
        super().save(*args, **kwargs)
    
    def get_absolute_url(self):
        return reverse('blog:detalle', kwargs={'slug': self.slug})


class Comentario(models.Model):
    """Modelo para comentarios."""
    
    articulo = models.ForeignKey(Articulo, on_delete=models.CASCADE, related_name='comentarios')
    autor = models.ForeignKey(User, on_delete=models.CASCADE, related_name='comentarios')
    contenido = models.TextField()
    fecha_creacion = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-fecha_creacion']
    
    def __str__(self):
        return f"Comentario de {self.autor.username} en {self.articulo.titulo}"
```

### 2.2 Registrar en admin

```python
# blog/admin.py
from django.contrib import admin
from .models import Categoria, Articulo, Comentario


@admin.register(Categoria)
class CategoriaAdmin(admin.ModelAdmin):
    list_display = ['nombre', 'slug']
    prepopulated_fields = {'slug': ('nombre',)}


@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    list_display = ['titulo', 'autor', 'categoria', 'fecha_publicacion', 'publicado']
    list_filter = ['publicado', 'fecha_publicacion', 'categoria']
    search_fields = ['titulo', 'contenido']
    prepopulated_fields = {'slug': ('titulo',)}
    raw_id_fields = ['autor']


@admin.register(Comentario)
class ComentarioAdmin(admin.ModelAdmin):
    list_display = ['autor', 'articulo', 'fecha_creacion']
    list_filter = ['fecha_creacion']
    search_fields = ['contenido']
```

### 2.3 Migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 📝 Paso 3: Forms

```python
# blog/forms.py
from django import forms
from .models import Articulo, Comentario


class ArticuloForm(forms.ModelForm):
    """Formulario para crear/editar artículos."""
    
    class Meta:
        model = Articulo
        fields = ['titulo', 'categoria', 'contenido', 'publicado']
        
        widgets = {
            'titulo': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Título del artículo'
            }),
            'categoria': forms.Select(attrs={
                'class': 'form-select'
            }),
            'contenido': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 10,
                'placeholder': 'Escribe tu artículo aquí...'
            }),
            'publicado': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
        }


class ComentarioForm(forms.ModelForm):
    """Formulario para comentarios."""
    
    class Meta:
        model = Comentario
        fields = ['contenido']
        
        widgets = {
            'contenido': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Escribe tu comentario...'
            }),
        }
```

---

## 👁️ Paso 4: Vistas

```python
# blog/views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.core.paginator import Paginator
from .models import Articulo, Categoria
from .forms import ArticuloForm, ComentarioForm


def lista_articulos(request):
    """Lista de artículos publicados."""
    articulos = Articulo.objects.filter(publicado=True).order_by('-fecha_publicacion')
    
    # Paginación
    paginator = Paginator(articulos, 5)
    page = request.GET.get('page')
    articulos = paginator.get_page(page)
    
    return render(request, 'blog/lista.html', {
        'articulos': articulos
    })


def detalle_articulo(request, slug):
    """Detalle de un artículo con comentarios."""
    articulo = get_object_or_404(Articulo, slug=slug, publicado=True)
    
    # Comentarios del artículo
    comentarios = articulo.comentarios.filter().order_by('-fecha_creacion')
    
    # Formulario de comentario
    if request.user.is_authenticated:
        if request.method == 'POST':
            form = ComentarioForm(request.POST)
            if form.is_valid():
                comentario = form.save(commit=False)
                comentario.articulo = articulo
                comentario.autor = request.user
                comentario.save()
                messages.success(request, '¡Comentario añadido!')
                return redirect('blog:detalle', slug=slug)
        else:
            form = ComentarioForm()
    else:
        form = None
    
    return render(request, 'blog/detalle.html', {
        'articulo': articulo,
        'comentarios': comentarios,
        'form': form
    })


@login_required
def crear_articulo(request):
    """Crear un nuevo artículo."""
    if request.method == 'POST':
        form = ArticuloForm(request.POST)
        if form.is_valid():
            articulo = form.save(commit=False)
            articulo.autor = request.user
            articulo.save()
            messages.success(request, '¡Artículo creado exitosamente!')
            return redirect('blog:detalle', slug=articulo.slug)
    else:
        form = ArticuloForm()
    
    return render(request, 'blog/crear.html', {
        'form': form
    })


@login_required
def editar_articulo(request, slug):
    """Editar un artículo existente."""
    articulo = get_object_or_404(Articulo, slug=slug)
    
    # Solo el autor puede editar
    if articulo.autor != request.user:
        messages.error(request, 'No tienes permiso para editar este artículo.')
        return redirect('blog:lista')
    
    if request.method == 'POST':
        form = ArticuloForm(request.POST, instance=articulo)
        if form.is_valid():
            form.save()
            messages.success(request, '¡Artículo actualizado!')
            return redirect('blog:detalle', slug=articulo.slug)
    else:
        form = ArticuloForm(instance=articulo)
    
    return render(request, 'blog/editar.html', {
        'form': form,
        'articulo': articulo
    })


@login_required
def eliminar_articulo(request, slug):
    """Eliminar un artículo."""
    articulo = get_object_or_404(Articulo, slug=slug)
    
    if articulo.autor != request.user:
        messages.error(request, 'No tienes permiso para eliminar este artículo.')
        return redirect('blog:lista')
    
    if request.method == 'POST':
        articulo.delete()
        messages.success(request, '¡Artículo eliminado!')
        return redirect('blog:lista')
    
    return render(request, 'blog/eliminar.html', {
        'articulo': articulo
    })


@login_required
def mis_articulos(request):
    """Lista de artículos del usuario actual."""
    articulos = Articulo.objects.filter(autor=request.user).order_by('-fecha_publicacion')
    return render(request, 'blog/mis_articulos.html', {
        'articulos': articulos
    })


@login_required
def eliminar_comentario(request, pk, slug):
    """Eliminar un comentario."""
    from .models import Comentario
    comentario = get_object_or_404(Comentario, pk=pk)
    
    if comentario.autor != request.user:
        messages.error(request, 'No tienes permiso para eliminar este comentario.')
        return redirect('blog:detalle', slug=slug)
    
    if request.method == 'POST':
        comentario.delete()
        messages.success(request, '¡Comentario eliminado!')
    
    return redirect('blog:detalle', slug=slug)
```

---

## 🔗 Paso 5: URLs

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    path('', views.lista_articulos, name='lista'),
    path('articulo/<slug:slug>/', views.detalle_articulo, name='detalle'),
    path('crear/', views.crear_articulo, name='crear'),
    path('editar/<slug:slug>/', views.editar_articulo, name='editar'),
    path('eliminar/<slug:slug>/', views.eliminar_articulo, name='eliminar'),
    path('mis-articulos/', views.mis_articulos, name='mis_articulos'),
    path('comentario/<int:pk>/eliminar/<slug:slug>/', 
         views.eliminar_comentario, 
         name='eliminar_comentario'),
]
```

```python
# blog_project/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('blog.urls')),
    path('usuarios/', include('django.contrib.auth.urls')),
    path('usuarios/', include('usuarios.urls')),
]
```

```python
# usuarios/urls.py
from django.urls import path
from . import views

app_name = 'usuarios'

urlpatterns = [
    path('registro/', views.registro, name='registro'),
]
```

---

## 📝 Paso 6: Vistas de Usuarios

```python
# usuarios/views.py
from django.shortcuts import render, redirect
from django.contrib.auth import login
from django.contrib import messages
from django.contrib.auth.forms import UserCreationForm


def registro(request):
    """Vista para registrar nuevos usuarios."""
    if request.user.is_authenticated:
        return redirect('blog:lista')
    
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            messages.success(request, '¡Registro exitoso! Bienvenido.')
            return redirect('blog:lista')
    else:
        form = UserCreationForm()
    
    return render(request, 'usuarios/registro.html', {
        'form': form
    })
```

---

## 📄 Paso 7: Templates

### templates/base.html

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Mi Blog{% endblock %}</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { min-height: 100vh; display: flex; flex-direction: column; }
        main { flex: 1; }
        footer { margin-top: auto; }
    </style>
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="{% url 'blog:lista' %}">Mi Blog</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" 
                    data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="{% url 'blog:lista' %}">Inicio</a>
                    </li>
                </ul>
                <ul class="navbar-nav">
                    {% if user.is_authenticated %}
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'blog:mis_articulos' %}">Mis Artículos</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'blog:crear' %}">Nuevo Artículo</a>
                        </li>
                        <li class="nav-item">
                            <span class="nav-link text-white">Hola, {{ user.username }}</span>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'logout' %}">Cerrar Sesión</a>
                        </li>
                    {% else %}
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'usuarios:registro' %}">Registrarse</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'login' %}">Iniciar Sesión</a>
                        </li>
                    {% endif %}
                </ul>
            </div>
        </div>
    </nav>

    <!-- Mensajes -->
    {% if messages %}
        <div class="container mt-3">
            {% for message in messages %}
                <div class="alert alert-{{ message.tags }} alert-dismissible fade show">
                    {{ message }}
                    <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                </div>
            {% endfor %}
        </div>
    {% endif %}

    <!-- Contenido -->
    <main class="container my-4">
        {% block content %}{% endblock %}
    </main>

    <!-- Footer -->
    <footer class="bg-light py-3 text-center">
        <div class="container">
            <p class="text-muted mb-0">&copy; 2024 Mi Blog con Django</p>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### blog/lista.html

```html
{% extends 'base.html' %}

{% block title %}Artículos - Mi Blog{% endblock %}

{% block content %}
<h1 class="mb-4">Artículos</h1>

{% if articulos %}
    {% for articulo in articulos %}
        <article class="card mb-4">
            <div class="card-body">
                <h2 class="card-title">
                    <a href="{% url 'blog:detalle' articulo.slug %}" class="text-decoration-none">
                        {{ articulo.titulo }}
                    </a>
                </h2>
                <p class="card-text text-muted">
                    Por {{ articulo.autor.username }} | 
                    {{ articulo.fecha_publicacion|date:"d M Y" }} |
                    {{ articulo.categoria }}
                </p>
                <p class="card-text">{{ articulo.contenido|truncatewords:50|linebreaks }}</p>
                <a href="{% url 'blog:detalle' articulo.slug %}" class="btn btn-primary">
                    Leer más
                </a>
            </div>
        </article>
    {% endfor %}

    <!-- Paginación -->
    {% if articulos.has_other_pages %}
        <nav>
            <ul class="pagination justify-content-center">
                {% if articulos.has_previous %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ articulos.previous_page_number }}">Anterior</a>
                    </li>
                {% endif %}
                <li class="page-item disabled">
                    <span class="page-link">Página {{ articulos.number }} de {{ articulos.paginator.num_pages }}</span>
                </li>
                {% if articulos.has_next %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ articulos.next_page_number }}">Siguiente</a>
                    </li>
                {% endif %}
            </ul>
        </nav>
    {% endif %}
{% else %}
    <p class="alert alert-info">No hay artículos publicados todavía.</p>
{% endif %}
{% endblock %}
```

### blog/detalle.html

```html
{% extends 'base.html' %}

{% block title %}{{ articulo.titulo }} - Mi Blog{% endblock %}

{% block content %}
<article>
    <h1 class="mb-3">{{ articulo.titulo }}</h1>
    <p class="text-muted">
        Por <strong>{{ articulo.autor.username }}</strong> | 
        {{ articulo.fecha_publicacion|date:"d M Y" }} |
        <span class="badge bg-secondary">{{ articulo.categoria }}</span>
    </p>
    
    {% if user == articulo.autor %}
        <div class="mb-3">
            <a href="{% url 'blog:editar' articulo.slug %}" class="btn btn-sm btn-secondary">
                Editar
            </a>
            <a href="{% url 'blog:eliminar' articulo.slug %}" class="btn btn-sm btn-danger">
                Eliminar
            </a>
        </div>
    {% endif %}
    
    <hr>
    
    <div class="contenido-articulo mb-5">
        {{ articulo.contenido|linebreaks }}
    </div>
</article>

<!-- Comentarios -->
<section class="comentarios">
    <h3>Comentarios ({{ comentarios.count }})</h3>
    
    {% if user.is_authenticated %}
        <form method="post" class="mb-4">
            {% csrf_token %}
            <div class="mb-2">
                {{ form.as_p }}
            </div>
            <button type="submit" class="btn btn-primary">Comentar</button>
        </form>
    {% else %}
        <p class="alert alert-info">
            <a href="{% url 'login' %}">Inicia sesión</a> para comentar.
        </p>
    {% endif %}
    
    {% for comentario in comentarios %}
        <div class="card mb-2">
            <div class="card-body">
                <div class="d-flex justify-content-between">
                    <strong>{{ comentario.autor.username }}</strong>
                    <small class="text-muted">{{ comentario.fecha_creacion|date:"d M Y H:i" }}</small>
                </div>
                <p class="mb-0 mt-2">{{ comentario.contenido }}</p>
                {% if user == comentario.autor %}
                    <form method="post" action="{% url 'blog:eliminar_comentario' comentario.pk articulo.slug %}" class="mt-2">
                        {% csrf_token %}
                        <button type="submit" class="btn btn-sm btn-outline-danger">Eliminar</button>
                    </form>
                {% endif %}
            </div>
        </div>
    {% empty %}
        <p class="text-muted">No hay comentarios todavía. ¡Sé el primero!</p>
    {% endfor %}
</section>
{% endblock %}
```

### blog/crear.html

```html
{% extends 'base.html' %}

{% block title %}Crear Artículo - Mi Blog{% endblock %}

{% block content %}
<h1 class="mb-4">Crear Nuevo Artículo</h1>

<form method="post">
    {% csrf_token %}
    
    {% for field in form %}
        <div class="mb-3">
            <label class="form-label">{{ field.label }}</label>
            {{ field }}
            {% if field.errors %}
                {% for error in field.errors %}
                    <small class="text-danger">{{ error }}</small>
                {% endfor %}
            {% endif %}
        </div>
    {% endfor %}
    
    <button type="submit" class="btn btn-primary">Publicar</button>
    <a href="{% url 'blog:lista' %}" class="btn btn-secondary">Cancelar</a>
</form>
{% endblock %}
```

### blog/editar.html

```html
{% extends 'base.html' %}

{% block title %}Editar Artículo - Mi Blog{% endblock %}

{% block content %}
<h1 class="mb-4">Editar Artículo</h1>

<form method="post">
    {% csrf_token %}
    
    {% for field in form %}
        <div class="mb-3">
            <label class="form-label">{{ field.label }}</label>
            {{ field }}
        </div>
    {% endfor %}
    
    <button type="submit" class="btn btn-primary">Guardar Cambios</button>
    <a href="{% url 'blog:detalle' articulo.slug %}" class="btn btn-secondary">Cancelar</a>
</form>
{% endblock %}
```

### blog/eliminar.html

```html
{% extends 'base.html' %}

{% block title %}Eliminar Artículo - Mi Blog{% endblock %}

{% block content %}
<div class="alert alert-danger">
    <h4>¿Eliminar artículo?</h4>
    <p>¿Estás seguro de que quieres eliminar "<strong>{{ articulo.titulo }}</strong>"?</p>
    <p>Esta acción no se puede deshacer.</p>
    
    <form method="post">
        {% csrf_token %}
        <button type="submit" class="btn btn-danger">Eliminar</button>
        <a href="{% url 'blog:detalle' articulo.slug %}" class="btn btn-secondary">Cancelar</a>
    </form>
</div>
{% endblock %}
```

### usuarios/registro.html

```html
{% extends 'base.html' %}

{% block title %}Registro - Mi Blog{% endblock %}

{% block content %}
<div class="row justify-content-center">
    <div class="col-md-6">
        <h1 class="mb-4 text-center">Crear Cuenta</h1>
        
        <form method="post">
            {% csrf_token %}
            
            {% for field in form %}
                <div class="mb-3">
                    <label class="form-label">{{ field.label }}</label>
                    {{ field }}
                    {% if field.errors %}
                        {% for error in field.errors %}
                            <small class="text-danger">{{ error }}</small>
                        {% endfor %}
                    {% endif %}
                </div>
            {% endfor %}
            
            <button type="submit" class="btn btn-primary w-100">Registrarse</button>
        </form>
        
        <p class="text-center mt-3">
            ¿Ya tienes cuenta? <a href="{% url 'login' %}">Inicia sesión</a>
        </p>
    </div>
</div>
{% endblock %}
```

---

## ⚙️ Paso 8: Configuración

### settings.py - Configuración adicional

```python
# Añadir a INSTALLED_APPS
INSTALLED_APPS = [
    # ...
    'blog',
    'usuarios',
]

# Redirecciones de autenticación
LOGIN_URL = '/usuarios/login/'
LOGIN_REDIRECT_URL = '/'
LOGOUT_REDIRECT_URL = '/'

# Configuración de idioma y zona horaria
LANGUAGE_CODE = 'es'
TIME_ZONE = 'America/Mexico_City'
USE_I18N = True
USE_TZ = True
```

---

## 🚀 Paso 9: Ejecutar

```bash
# 1. Migraciones
python manage.py makemigrations
python manage.py migrate

# 2. Crear superusuario
python manage.py createsuperuser

# 3. Ejecutar servidor
python manage.py runserver
```

---

## 🎉 ¡Felicitaciones!

Has completado el proyecto final. Tu blog incluye:

- ✅ Sistema de autenticación (registro, login, logout)
- ✅ CRUD de artículos (crear, leer, editar, eliminar)
- ✅ Sistema de comentarios
- ✅ Panel de administración
- ✅ Diseño con Bootstrap

---

## 🚀 Próximos Pasos

Mejoras que puedes añadir:

- Perfil de usuario con avatar
- Categorías dinámicas
- Buscador de artículos
- Likes/reacciones
- Despliegue en producción (Railway, Render, PythonAnywhere)

---

**¡Sigue aprendiendo y creando!** 🚀
