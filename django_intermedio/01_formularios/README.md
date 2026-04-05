# Lección 01: Formularios

## 🎯 Objetivos de Aprendizaje

- Crear formularios con Django Forms
- Usar ModelForms
- Validar datos
- Mostrar errores
- Procesar formularios en vistas

---

## 📖 ¿Qué son los Formularios?

Los formularios en Django permiten:

- Recibir datos del usuario
- Validar la información
- Guardar en la base de datos

```
┌─────────────────────────────────────────────────────────────┐
│                    FLUJO DE UN FORMULARIO                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   GET /crear-articulo/                                      │
│       │                                                     │
│       ▼                                                     │
│   Vista muestra formulario (vacío)                         │
│       │                                                     │
│       ▼                                                     │
│   Usuario llena y envía (POST)                             │
│       │                                                     │
│       ▼                                                     │
│   Vista procesa:                                           │
│     1. Valida datos                                        │
│     2. Si válido → guardar y redireccionar                 │
│     3. Si inválido → mostrar errores                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Django Forms

### Crear un Formulario

```python
# blog/forms.py
from django import forms

class ContactoForm(forms.Form):
    """Formulario de contacto."""
    
    nombre = forms.CharField(
        max_length=100,
        label='Nombre completo',
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Tu nombre'
        })
    )
    
    email = forms.EmailField(
        label='Correo electrónico',
        widget=forms.EmailInput(attrs={
            'class': 'form-control',
            'placeholder': 'tu@email.com'
        })
    )
    
    asunto = forms.CharField(
        max_length=200,
        widget=forms.TextInput(attrs={
            'class': 'form-control'
        })
    )
    
    mensaje = forms.CharField(
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 5
        })
    )
    
    def clean_mensaje(self):
        """Validación personalizada para mensaje."""
        mensaje = self.cleaned_data['mensaje']
        if len(mensaje) < 10:
            raise forms.ValidationError(
                'El mensaje debe tener al menos 10 caracteres.'
            )
        return mensaje
```

---

## 📋 2. ModelForms

Los ModelForms generan formularios automáticamente desde un modelo.

```python
# blog/forms.py
from django import forms
from .models import Articulo, Comentario

class ArticuloForm(forms.ModelForm):
    """Formulario para crear/editar artículos."""
    
    class Meta:
        model = Articulo
        fields = ['titulo', 'slug', 'contenido', 'categoria', 'publicado']
        
        widgets = {
            'titulo': forms.TextInput(attrs={
                'class': 'form-control'
            }),
            'slug': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'url-amigable'
            }),
            'contenido': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 10
            }),
            'categoria': forms.Select(attrs={
                'class': 'form-control'
            }),
            'publicado': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
        }
    
    def clean_slug(self):
        """Validar que el slug sea único."""
        slug = self.cleaned_data['slug']
        if self.instance.pk:
            # Editing existing article
            if Articulo.objects.exclude(pk=self.instance.pk).filter(slug=slug).exists():
                raise forms.ValidationError('Este slug ya está en uso.')
        else:
            # New article
            if Articulo.objects.filter(slug=slug).exists():
                raise forms.ValidationError('Este slug ya está en uso.')
        return slug


class ComentarioForm(forms.ModelForm):
    """Formulario para comentarios."""
    
    class Meta:
        model = Comentario
        fields = ['autor', 'contenido']
        
        widgets = {
            'autor': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Tu nombre'
            }),
            'contenido': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Tu comentario...'
            }),
        }
```

---

## 🎯 3. Usar Formularios en Vistas

### Vista para Crear

```python
# blog/views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import ArticuloForm
from .models import Articulo

def crear_articulo(request):
    """Vista para crear un nuevo artículo."""
    
    if request.method == 'POST':
        # Formulario con datos
        form = ArticuloForm(request.POST)
        if form.is_valid():
            # Guardar con autor
            articulo = form.save(commit=False)
            articulo.autor = request.user
            articulo.save()
            
            messages.success(request, '¡Artículo creado exitosamente!')
            return redirect('blog:detalle', id=articulo.id)
    else:
        # Formulario vacío
        form = ArticuloForm()
    
    return render(request, 'blog/form_articulo.html', {
        'form': form,
        'titulo': 'Crear Artículo'
    })
```

### Vista para Editar

```python
def editar_articulo(request, id):
    """Vista para editar un artículo."""
    articulo = get_object_or_404(Articulo, id=id)
    
    # Verificar que sea el autor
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
        'titulo': 'Editar Artículo'
    })
```

---

## 📄 4. Templates de Formularios

### Template del Formulario

```html
<!-- blog/templates/blog/form_articulo.html -->
{% extends 'base.html' %}

{% block content %}
<div class="row">
    <div class="col-md-8 offset-md-2">
        <h1>{{ titulo }}</h1>
        
        <form method="post" novalidate>
            {% csrf_token %}
            
            {# Errores generales del formulario #}
            {% if form.non_field_errors %}
                <div class="alert alert-danger">
                    {% for error in form.non_field_errors %}
                        <p>{{ error }}</p>
                    {% endfor %}
                </div>
            {% endif %}
            
            {# Renderizar cada campo #}
            {% for field in form %}
                <div class="mb-3">
                    <label for="{{ field.id_for_label }}" class="form-label">
                        {{ field.label }}
                    </label>
                    
                    {{ field }}
                    
                    {# Errores del campo #}
                    {% if field.errors %}
                        <div class="text-danger">
                            {% for error in field.errors %}
                                <small>{{ error }}</small><br>
                            {% endfor %}
                        </div>
                    {% endif %}
                    
                    {# Help text #}
                    {% if field.help_text %}
                        <small class="form-text text-muted">
                            {{ field.help_text }}
                        </small>
                    {% endif %}
                </div>
            {% endfor %}
            
            <button type="submit" class="btn btn-primary">
                Guardar
            </button>
            <a href="{% url 'blog:lista' %}" class="btn btn-secondary">
                Cancelar
            </a>
        </form>
    </div>
</div>
{% endblock %}
```

### Renderizado Automático

```html
<!-- Opción 1: Render completo -->
{{ form.as_p }}

<!-- Opción 2: Render en tabla -->
{{ form.as_table }}

<!-- Opción 3: Render en ul -->
{{ form.as_ul }}

<!-- Opción 4: Campos individuales (más control) -->
{{ form.titulo }}
{{ form.contenido }}
```

---

## ✅ 5. Validación

### Validaciones del Modelo

```python
# models.py
class Articulo(models.Model):
    titulo = models.CharField(
        max_length=200,
        validators=[
            MinLengthValidator(10, 'El título debe tener al menos 10 caracteres.')
        ]
    )
    email = models.EmailField()
```

### Validaciones en el Form

```python
# forms.py
class ArticuloForm(forms.ModelForm):
    
    def clean(self):
        """Validación a nivel de formulario."""
        cleaned_data = super().clean()
        titulo = cleaned_data.get('titulo')
        contenido = cleaned_data.get('contenido')
        
        if titulo and contenido:
            if titulo.lower() in contenido.lower():
                raise forms.ValidationError(
                    'El título no debe aparecer en el contenido.'
                )
        
        return cleaned_data
    
    def clean_titulo(self):
        """Validación específica del campo título."""
        titulo = self.cleaned_data['titulo']
        
        # Palabras prohibidas
        palabras_prohibidas = ['spam', 'oferta', 'gratis']
        for palabra in palabras_prohibidas:
            if palabra in titulo.lower():
                raise forms.ValidationError(
                    f'La palabra "{palabra}" no está permitida.'
                )
        
        return titulo
```

---

## 📥 6. Formularios con Archivos

### Modelo con Imagen

```python
# models.py
class Producto(models.Model):
    nombre = models.CharField(max_length=100)
    imagen = models.ImageField(upload_to='productos/')
```

### Formulario con Archivo

```python
# forms.py
class ProductoForm(forms.ModelForm):
    class Meta:
        model = Producto
        fields = ['nombre', 'imagen']
```

### Vista para Manejar Archivos

```python
# views.py
def crear_producto(request):
    if request.method == 'POST':
        form = ProductoForm(request.POST, request.FILES)
        if form.is_valid():
            form.save()
            return redirect('productos:lista')
    else:
        form = ProductoForm()
    
    return render(request, 'productos/form.html', {
        'form': form
    })
```

### Template con Archivo

```html
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Guardar</button>
</form>
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • forms.Form → formulario simple                         │
│  • forms.ModelForm → formulario desde modelo              │
│  • form.is_valid() → validar formulario                   │
│  • form.clean() → validación personalizada               │
│  • form.save() → guardar en BD                            │
│  • form.errors → mostrar errores                          │
│  • request.FILES → subir archivos                         │
│  • enctype="multipart/form-data" → para subir archivos    │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Autenticación](./02_autenticacion/README.md)
