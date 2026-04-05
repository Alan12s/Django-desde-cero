# Lección 03: CRUD Completo

## 🎯 Objetivos de Aprendizaje

- Implementar operaciones CRUD completas
- Crear vistas para listar, crear, editar y eliminar
- Proteger operaciones con permisos
- Usar el sistema de mensajes

---

## 📖 ¿Qué es CRUD?

CRUD son las cuatro operaciones básicas:

```
┌─────────────────────────────────────────────────────────────┐
│                    OPERACIONES CRUD                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   C - Create  → Crear nuevos registros                     │
│   R - Read    → Leer/mostrar registros                     │
│   U - Update  → Actualizar registros                       │
│   D - Delete  → Eliminar registros                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Vistas CRUD para Artículos

### views.py

```python
# blog/views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from .models import Articulo
from .forms import ArticuloForm

# ============ READ (Lista) ============
def lista_articulos(request):
    """Lista todos los artículos publicados."""
    articulos = Articulo.objects.filter(publicado=True).order_by('-fecha_publicacion')
    
    return render(request, 'blog/lista.html', {
        'articulos': articulos
    })

def detalle_articulo(request, id):
    """Muestra el detalle de un artículo."""
    articulo = get_object_or_404(Articulo, id=id, publicado=True)
    
    return render(request, 'blog/detalle.html', {
        'articulo': articulo
    })

# ============ CREATE ============
@login_required
def crear_articulo(request):
    """Crea un nuevo artículo."""
    
    if request.method == 'POST':
        form = ArticuloForm(request.POST)
        if form.is_valid():
            articulo = form.save(commit=False)
            articulo.autor = request.user
            articulo.save()
            
            messages.success(request, '¡Artículo creado exitosamente!')
            return redirect('blog:detalle', id=articulo.id)
    else:
        form = ArticuloForm()
    
    return render(request, 'blog/form_articulo.html', {
        'form': form,
        'titulo': 'Crear Artículo'
    })

# ============ UPDATE ============
@login_required
def editar_articulo(request, id):
    """Edita un artículo existente."""
    articulo = get_object_or_404(Articulo, id=id)
    
    # Solo el autor puede editar
    if articulo.autor != request.user:
        messages.error(request, 'No tienes permiso para editar este artículo.')
        return redirect('blog:lista')
    
    if request.method == 'POST':
        form = ArticuloForm(request.POST, instance=articulo)
        if form.is_valid():
            form.save()
            messages.success(request, '¡Artículo actualizado!')
            return redirect('blog:detalle', id=articulo.id)
    else:
        form = ArticuloForm(instance=articulo)
    
    return render(request, 'blog/form_articulo.html', {
        'form': form,
        'titulo': 'Editar Artículo',
        'articulo': articulo
    })

# ============ DELETE ============
@login_required
def eliminar_articulo(request, id):
    """Elimina un artículo."""
    articulo = get_object_or_404(Articulo, id=id)
    
    # Solo el autor puede eliminar
    if articulo.autor != request.user:
        messages.error(request, 'No tienes permiso para eliminar este artículo.')
        return redirect('blog:lista')
    
    if request.method == 'POST':
        articulo.delete()
        messages.success(request, '¡Artículo eliminado!')
        return redirect('blog:lista')
    
    return render(request, 'blog/eliminar_confirmar.html', {
        'articulo': articulo
    })
```

---

## 🔗 2. URLs del CRUD

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    # Read
    path('', views.lista_articulos, name='lista'),
    path('articulo/<int:id>/', views.detalle_articulo, name='detalle'),
    
    # Create
    path('crear/', views.crear_articulo, name='crear'),
    
    # Update
    path('editar/<int:id>/', views.editar_articulo, name='editar'),
    
    # Delete
    path('eliminar/<int:id>/', views.eliminar_articulo, name='eliminar'),
]
```

---

## 📄 3. Templates CRUD

### Lista de Artículos

```html
<!-- blog/templates/blog/lista.html -->
{% extends 'base.html' %}

{% block content %}
<h1>Artículos</h1>

{% if user.is_authenticated %}
    <a href="{% url 'blog:crear' %}" class="btn btn-primary mb-3">
        + Nuevo Artículo
    </a>
{% endif %}

{% if articulos %}
    {% for articulo in articulos %}
        <article class="mb-4 pb-4 border-bottom">
            <h2>
                <a href="{% url 'blog:detalle' articulo.id %}">
                    {{ articulo.titulo }}
                </a>
            </h2>
            <p class="text-muted">
                Por {{ articulo.autor.username }} | 
                {{ articulo.fecha_publicacion|date:"d M Y" }} |
                {{ articulo.categoria }}
            </p>
            <p>{{ articulo.contenido|truncatewords:50|linebreaks }}</p>
            
            {% if user == articulo.autor %}
                <a href="{% url 'blog:editar' articulo.id %}" class="btn btn-sm btn-secondary">
                    Editar
                </a>
                <a href="{% url 'blog:eliminar' articulo.id %}" class="btn btn-sm btn-danger">
                    Eliminar
                </a>
            {% endif %}
        </article>
    {% endfor %}
{% else %}
    <p>No hay artículos publicados.</p>
{% endif %}
{% endblock %}
```

### Confirmación de Eliminación

```html
<!-- blog/templates/blog/eliminar_confirmar.html -->
{% extends 'base.html' %}

{% block content %}
<div class="row">
    <div class="col-md-6 offset-md-3">
        <div class="card">
            <div class="card-header bg-danger text-white">
                <h4>Confirmar Eliminación</h4>
            </div>
            <div class="card-body">
                <p>¿Estás seguro de que quieres eliminar el artículo:</p>
                <h5>"{{ articulo.titulo }}"</h5>
                <p class="text-muted">Esta acción no se puede deshacer.</p>
                
                <form method="post">
                    {% csrf_token %}
                    <button type="submit" class="btn btn-danger">
                        Eliminar
                    </button>
                    <a href="{% url 'blog:detalle' articulo.id %}" class="btn btn-secondary">
                        Cancelar
                    </a>
                </form>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

---

## 💬 4. Sistema de Mensajes

### Tipos de Mensajes

```python
from django.contrib import messages

messages.debug(request, 'Mensaje de debug')
messages.info(request, 'Mensaje de información')
messages.success(request, '¡Operación exitosa!')
messages.warning(request, 'Advertencia')
messages.error(request, 'Ocurrió un error')
```

### Mostrar Mensajes en Template

```html
<!-- templates/mensajes.html o en base.html -->
{% if messages %}
    {% for message in messages %}
        <div class="alert alert-{{ message.tags }} alert-dismissible fade show">
            {{ message }}
            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
        </div>
    {% endfor %}
{% endif %}
```

### Clases CSS por Tipo

| Tipo | Clase Bootstrap |
|------|-----------------|
| debug | warning |
| info | info |
| success | success |
| warning | warning |
| error | danger |

---

## 📊 5. CRUD con Vistas Basadas en Clases

Django también ofrece CBVs para CRUD:

```python
# blog/views.py
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.urls import reverse_lazy
from .models import Articulo
from .forms import ArticuloForm

class ArticuloListView(ListView):
    model = Articulo
    template_name = 'blog/lista.html'
    context_object_name = 'articulos'
    ordering = ['-fecha_publicacion']
    paginate_by = 10

class ArticuloDetailView(DetailView):
    model = Articulo
    template_name = 'blog/detalle.html'
    context_object_name = 'articulo'

class ArticuloCreateView(LoginRequiredMixin, CreateView):
    model = Articulo
    form_class = ArticuloForm
    template_name = 'blog/form_articulo.html'
    success_url = reverse_lazy('blog:lista')
    
    def form_valid(self, form):
        form.instance.autor = self.request.user
        return super().form_valid(form)

class ArticuloUpdateView(LoginRequiredMixin, UserPassesTestMixin, UpdateView):
    model = Articulo
    form_class = ArticuloForm
    template_name = 'blog/form_articulo.html'
    
    def test_func(self):
        articulo = self.get_object()
        return self.request.user == articulo.autor

class ArticuloDeleteView(LoginRequiredMixin, UserPassesTestMixin, DeleteView):
    model = Articulo
    template_name = 'blog/eliminar_confirmar.html'
    success_url = reverse_lazy('blog:lista')
    
    def test_func(self):
        articulo = self.get_object()
        return self.request.user == articulo.autor
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Create → form.save()                                   │
│  • Read → get_object_or_404 o .objects.get()              │
│  • Update → form con instance                             │
│  • Delete → .delete()                                     │
│  • @login_required → proteger vistas                      │
│  • messages.success/error → mostrar notificaciones       │
│  • reverse_lazy → url en CBVs                            │
│  • UserPassesTestMixin → verificar permisos               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎉 ¡Felicitaciones! Has completado Django Intermedio

Ahora estás listo para el **Proyecto Final**: Construir un Blog Completo.

➡️ [Ir al Proyecto Blog](../django_final_project_blog/README.md)
