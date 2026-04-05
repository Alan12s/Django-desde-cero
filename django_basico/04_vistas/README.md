# Lección 04: Templates (Plantillas)

## 🎯 Objetivos de Aprendizaje

- Comprender el sistema de templates de Django
- Crear plantillas base y extenderlas
- Usar variables y filtros
- Usar etiquetas de control (tags)
- Crear templates parciales (includes)

---

## 📖 ¿Qué son los Templates?

Los templates son archivos HTML con **sintaxis especial** de Django que permiten:

- Mostrar datos dinámicos
- Repetir contenido (bucles)
- Condicionar contenido (if/else)
- Extender plantillas base

```
┌─────────────────────────────────────────────────────────────┐
│                    SISTEMA DE TEMPLATES                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   views.py                          template.html          │
│   ┌──────────────────┐              ┌──────────────────┐   │
│   │ context = {      │    ──────→   │ <h1>{{ titulo }}</h1>│ │
│   │   'titulo': 'Hi'│              │ <p>{{ contenido }}</p>│ │
│   │   'contenido':...│              │ {% for item in items%}│
│   │ }                │              │   <li>{{ item }}</li>│ │
│   │ render(req, ..., │              │ {% endfor %}          │ │
│   │     context)     │              └──────────────────┘   │
│   └──────────────────┘                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 1. Configuración de Templates

### settings.py

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],  # ← Directorio global
        'APP_DIRS': True,  # Busca en app/templates/
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

### Estructura de directorios

```
mi_proyecto/
│
├── templates/                  # Templates globales
│   └── base.html
│
└── blog/
    └── templates/
        └── blog/              # Templates de la app
            ├── inicio.html
            ├── lista.html
            └── detalle.html
```

---

## 📝 2. Variables en Templates

### Sintaxis

```html
<!-- Mostrar variable -->
{{ variable }}

<!-- Mostrar atributo -->
{{ objeto.atributo }}

<!-- Mostrar elemento de diccionario -->
{{ diccionario.clave }}
```

### Ejemplo

```python
# views.py
def saludar(request):
    return render(request, 'saludo.html', {
        'nombre': 'María',
        'edad': 28,
        'aficiones': ['lectura', 'música', 'cocina'],
        'usuario': {
            'email': 'maria@ejemplo.com',
            'ciudad': 'Madrid'
        }
    })
```

```html
<!-- saludo.html -->
<h1>Hola, {{ nombre }}</h1>
<p>Tienes {{ edad }} años</p>
<p>Email: {{ usuario.email }}</p>
<p>Vives en {{ usuario.ciudad }}</p>

<h2>Tus aficiones:</h2>
<ul>
{% for aficion in aficiones %}
    <li>{{ aforion }}</li>
{% endfor %}
</ul>
```

---

## 🔧 3. Filtros

Los filtros transforman el valor de una variable.

### Sintaxis

```
{{ variable|fitro }}
{{ variable|fitro:argumento }}
```

### Filtros Comunes

| Filtro | Descripción | Ejemplo |
|--------|-------------|---------|
| `upper` | Mayúsculas | `{{ texto\|upper }}` |
| `lower` | Minúsculas | `{{ texto\|lower }}` |
| `title` | Título | `{{ texto\|title }}` |
| `truncatewords:n` | Truncar palabras | `{{ texto\|truncatewords:20 }}` |
| `truncatechars:n` | Truncar caracteres | `{{ texto\|truncatechars:100 }}` |
| `date:"d M Y"` | Formato fecha | `{{ fecha\|date:"d M Y" }}` |
| `length` | Longitud | `{{ lista\|length }}` |
| `default:valor` | Valor por defecto | `{{ var\|default:"N/A" }}` |
| `linebreaks` | Saltos de línea | `{{ texto\|linebreaks }}` |
| `safe` | No escapar HTML | `{{ html\|safe }}` |
| `add:n` | Sumar número | `{{ numero\|add:5 }}` |
| `first` | Primer elemento | `{{ lista\|first }}` |
| `last` | Último elemento | `{{ lista\|last }}` |

### Ejemplos

```html
<!-- Mayúsculas -->
{{ nombre|upper }}  <!-- MARÍA -->

<!-- Fecha formateada -->
{{ articulo.fecha|date:"d F Y" }}  <!-- 15 Enero 2024 -->

<!-- Truncar -->
{{ articulo.contenido|truncatewords:30 }}

<!-- Valor por defecto -->
{{ usuario.telefono|default:"No proporcionado" }}

<!-- Longitud -->
<p>Tienes {{ aficiones|length }} aficiones</p>
```

---

## 🔄 4. Tags (Etiquetas)

Las etiquetas.controlan la lógica del template.

### if / elif / else

```html
{% if user.is_authenticated %}
    <p>Hola, {{ user.username }}</p>
{% elif user.is_staff %}
    <p>Bienvenido, staff</p>
{% else %}
    <p><a href="/login/">Inicia sesión</a></p>
{% endif %}
```

### for

```html
<ul>
{% for articulo in articulos %}
    <li>
        <a href="{{ articulo.get_absolute_url }}">
            {{ forloop.counter }}. {{ articulo.titulo }}
        </a>
    </li>
{% empty %}
    <li>No hay artículos</li>
{% endfor %}
</ul>
```

### Variables de forloop

| Variable | Descripción |
|----------|-------------|
| `forloop.counter` | Contador empezando en 1 |
| `forloop.counter0` | Contador empezando en 0 |
| `forloop.first` | True si es el primer elemento |
| `forloop.last` | True si es el último elemento |
| `forloop.revcounter` | Contador inverso |

### with

```html
{% with total=articulos.count %}
    <p>Tienes {{ total }} artículos</p>
{% endwith %}
```

### comment

```html
{% comment "Notas del desarrollador" %}
    <p>Este código se ignora</p>
{% endcomment %}
```

### verbatim

```html
{% verbatim %}
    {{ Esto no se interpreta }}
{% endverbatim %}
```

---

## 📦 5. Herencia de Templates

### Template Base

```html
<!-- templates/base.html -->
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}Mi Sitio{% endblock %}</title>
    {% block extra_css %}{% endblock %}
</head>
<body>
    <header>
        <nav>
            <a href="{% url 'inicio' %}">Inicio</a>
            <a href="{% url 'blog:lista' %}">Blog</a>
            <a href="{% url 'contacto' %}">Contacto</a>
        </nav>
    </header>
    
    <main>
        {% block content %}
        <!-- Contenido de las páginas -->
        {% endblock %}
    </main>
    
    <footer>
        <p>&copy; 2024 Mi Sitio</p>
    </footer>
    
    {% block extra_js %}{% endblock %}
</body>
</html>
```

### Template Hijo

```html
<!-- blog/templates/blog/lista.html -->
{% extends 'base.html' %}

{% block title %}Artículos - {{ block.super }}{% endblock %}

{% block content %}
<h1>Lista de Artículos</h1>

{% if articulos %}
    {% for articulo in articulos %}
        <article>
            <h2>
                <a href="{% url 'blog:detalle' articulo.id %}">
                    {{ articulo.titulo }}
                </a>
            </h2>
            <p class="meta">
                {{ articulo.fecha|date:"d M Y" }} - 
                {{ articulo.categoria }}
            </p>
            <p>{{ articulo.resumen|truncatewords:50 }}</p>
        </article>
    {% endfor %}
{% else %}
    <p>No hay artículos disponibles.</p>
{% endif %}

{% endblock %}
```

---

## 📥 6. Include (Templates Parciales)

### Crear parciales

```html
<!-- templates/blog/articulo_card.html -->
<article class="articulo-card">
    <h3>
        <a href="{% url 'blog:detalle' articulo.id %}">
            {{ articulo.titulo }}
        </a>
    </h3>
    <p>{{ articulo.resumen|truncatewords:30 }}</p>
    <span class="fecha">{{ articulo.fecha|date:"d M Y" }}</span>
</article>
```

### Incluir en templates

```html
<!-- blog/templates/blog/lista.html -->
{% extends 'base.html' %}

{% block content %}
<h1>Artículos</h1>

<div class="articulos">
    {% for articulo in articulos %}
        {% include 'blog/articulo_card.html' %}
    {% endfor %}
</div>

{% endblock %}
```

---

## 🔗 7. URLs en Templates

```html
<!-- URL absoluta -->
<a href="{% url 'nombre_url' %}">Enlace</a>

<!-- URL con argumentos -->
<a href="{% url 'blog:detalle' articulo.id %}">Leer más</a>

<!-- URL con argumentos múltiples -->
<a href="{% url 'productos:categoria' cat.id cat.slug %}">
    {{ cat.nombre }}
</a>

<!-- Enlace al admin -->
<a href="{% url 'admin:index' %}">Admin</a>

<!-- Enlace a archivos estáticos (con static) -->
{% load static %}
<img src="{% static 'images/logo.png' %}" alt="Logo">
```

---

## 📤 8. CSRF en Formularios

### Formularios POST

```html
<form method="post" action="{% url 'blog:crear' %}">
    {% csrf_token %}
    
    <label>Título:</label>
    <input type="text" name="titulo">
    
    <label>Contenido:</label>
    <textarea name="contenido"></textarea>
    
    <button type="submit">Enviar</button>
</form>
```

### Fetch/AJAX

```javascript
// Incluir CSRF en headers
function getCookie(name) {
    let cookieValue = null;
    if (document.cookie && document.cookie !== '') {
        const cookies = document.cookie.split(';');
        for (let i = 0; i < cookies.length; i++) {
            const cookie = cookies[i].trim();
            if (cookie.substring(0, name.length + 1) === (name + '=')) {
                cookieValue = decodeURIComponent(cookie.substring(name.length + 1));
                break;
            }
        }
    }
    return cookieValue;
}

const csrftoken = getCookie('csrftoken');

fetch('/api/endpoint/', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'X-CSRFToken': csrftoken,
    },
    body: JSON.stringify(data),
});
```

---

## 💻 Ejemplo Completo: Templates del Blog

### 1. Template Base

```html
<!-- templates/base.html -->
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Mi Blog{% endblock %}</title>
    
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; }
        header { border-bottom: 2px solid #333; padding-bottom: 10px; margin-bottom: 20px; }
        nav a { margin-right: 15px; text-decoration: none; color: #0066cc; }
        nav a:hover { text-decoration: underline; }
        article { margin-bottom: 30px; border-bottom: 1px solid #eee; padding-bottom: 20px; }
        .meta { color: #666; font-size: 0.9em; }
        footer { margin-top: 40px; padding-top: 20px; border-top: 1px solid #eee; text-align: center; }
    </style>
</head>
<body>
    <header>
        <nav>
            <a href="{% url 'blog:inicio' %}">Inicio</a>
            <a href="{% url 'blog:lista' %}">Artículos</a>
        </nav>
    </header>
    
    <main>
        {% block content %}{% endblock %}
    </main>
    
    <footer>
        <p>&copy; 2024 Mi Blog Django</p>
    </footer>
</body>
</html>
```

### 2. Template de Lista

```html
<!-- blog/templates/blog/inicio.html -->
{% extends 'base.html' %}

{% block title %}Inicio - Mi Blog{% endblock %}

{% block content %}
<h1>Bienvenido a Mi Blog</h1>

{% if articulos %}
    <p>Tenemos {{ articulos|length }} artículos disponibles.</p>
    
    {% for articulo in articulos %}
    <article>
        <h2>
            <a href="{% url 'blog:detalle' articulo.id %}">
                {{ articulo.titulo|title }}
            </a>
        </h2>
        <p class="meta">
            Por {{ articulo.autor.username }} | 
            {{ articulo.fecha_publicacion|date:"d M Y" }} |
            {{ articulo.categoria.nombre }}
        </p>
        <p>{{ articulo.contenido|truncatewords:50|linebreaks }}</p>
    </article>
    {% endfor %}
{% else %}
    <p>No hay artículos publicados todavía. 
       <a href="{% url 'admin:blog_articulo_add' %}">Crea el primero</a>.
    </p>
{% endif %}

{% endblock %}
```

### 3. Template de Detalle

```html
<!-- blog/templates/blog/detalle.html -->
{% extends 'base.html' %}

{% block title %}{{ articulo.titulo }} - Mi Blog{% endblock %}

{% block content %}
<article class="articulo-completo">
    <h1>{{ articulo.titulo|title }}</h1>
    
    <p class="meta">
        <strong>Autor:</strong> {{ articulo.autor.username }}<br>
        <strong>Fecha:</strong> {{ articulo.fecha_publicacion|date:"d F Y" }}<br>
        <strong>Categoría:</strong> {{ articulo.categoria.nombre }}
    </p>
    
    <div class="contenido">
        {{ articulo.contenido|linebreaks }}
    </div>
    
    <p>
        <a href="{% url 'blog:lista' %}">&larr; Volver a la lista</a>
    </p>
</article>
{% endblock %}
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • {{ variable }} → mostrar variable                       │
│  • {{ var|filter }} → aplicar filtro                      │
│  • {% tag %} → lógica de control                          │
│  • {% extends 'base.html' %} → heredar template           │
│  • {% block name %} → definir bloques                      │
│  • {% include 'partial.html' %} → incluir parcial         │
│  • {% url 'name' arg %} → generar URLs                    │
│  • {% csrf_token %} → seguridad en formularios            │
│  • {% for item in list %} → iterar                        │
│  • {% if condition %} → condicionar                        │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Panel de Administración](./05_admin/README.md)
