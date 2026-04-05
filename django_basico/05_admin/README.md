# Lección 05: Panel de Administración

## 🎯 Objetivos de Aprendizaje

- Configurar el admin de Django
- Registrar modelos en el admin
- Personalizar la interfaz del admin
- Crear superusuarios
- Usar el admin para gestionar datos

---

## 📖 ¿Qué es el Admin de Django?

El **admin de Django** es un panel de gestión automático que Django genera para que puedas administrar tus modelos sin escribir código adicional.

```
┌─────────────────────────────────────────────────────────────┐
│                    DJANGO ADMIN                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ CRUD completo automático                              │
│   ✅ Búsqueda y filtros                                   │
│   ✅ Ordenamiento                                          │
│   ✅ Exportación                                           │
│   ✅ Personalizable                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Configuración Básica

### settings.py - Apps del Admin

Por defecto, el admin ya viene configurado:

```python
INSTALLED_APPS = [
    'django.contrib.admin',      # ← Ya incluido
    'django.contrib.auth',       # ← Sistema de usuarios
    'django.contrib.contenttypes',
    # ...
]
```

### urls.py - Rutas del Admin

```python
# mi_proyecto/urls.py
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),  # ← Ya incluido
]
```

---

## 📋 2. Registrar Modelos

### Registro Básico

```python
# blog/admin.py
from django.contrib import admin
from .models import Articulo, Categoria

# Registro simple
admin.site.register(Articulo)
admin.site.register(Categoria)
```

### Registro con Opciones

```python
# blog/admin.py
from django.contrib import admin
from .models import Articulo, Categoria

@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    pass

@admin.register(Categoria)
class CategoriaAdmin(admin.ModelAdmin):
    pass
```

---

## 🎨 3. Personalizar el Admin

### Mostrar Campos

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    # Columnas en la lista
    list_display = ['titulo', 'autor', 'fecha_publicacion', 'publicado']
    
    # Filtros en la barra lateral
    list_filter = ['publicado', 'fecha_publicacion', 'categoria']
    
    # Búsqueda
    search_fields = ['titulo', 'contenido']
    
    # Orden por defecto
    ordering = ['-fecha_publicacion']
```

### Campos de Solo Lectura

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    list_display = ['titulo', 'fecha_publicacion', 'fecha_actualizacion']
    readonly_fields = ['fecha_publicacion', 'fecha_actualizacion']
```

### Valores por Defecto

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    # Valores por defecto al crear
    def get_changeform_initial_data(self, request):
        return {'publicado': True}
```

### Prepopulate Slug

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    prepopulated_fields = {'slug': ('titulo',)}
```

### Agrupar por Campos

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    fieldsets = (
        ('Contenido', {
            'fields': ('titulo', 'slug', 'contenido')
        }),
        ('Metadatos', {
            'fields': ('autor', 'categoria', 'publicado')
        }),
        ('Fechas', {
            'fields': ('fecha_publicacion', 'fecha_actualizacion'),
            'classes': ('collapse',)  # Colapsable
        }),
    )
```

---

## 📦 4. Acciones Personalizadas

### Acción Simple

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    list_display = ['titulo', 'publicado']
    
    # Definir acción
    @admin.action(description='Marcar como publicados')
    def hacer_publicados(self, request, queryset):
        queryset.update(publicado=True)
    
    @admin.action(description='Marcar como no publicados')
    def hacer_no_publicados(self, request, queryset):
        queryset.update(publicado=False)
    
    # Registrar acciones
    actions = [hacer_publicados, hacer_no_publicados]
```

### Acción con Confirmación

```python
from django.contrib import admin
from django.contrib import messages

@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    actions = ['marcar_populares']
    
    @admin.action(description='Marcar como populares (>100 vistas)')
    def marcar_populares(self, request, queryset):
        count = queryset.filter(vistas__gte=100).count()
        queryset.update(popular=True)
        self.message_user(request, f'{count} artículos marcados como populares', messages.SUCCESS)
```

---

## 🔗 5. Inline Admin (Modelos Relacionados)

### Tabular Inline

```python
# admin.py
from django.contrib import admin
from .models import Articulo, Comentario

class ComentarioInline(admin.TabularInline):
    model = Comentario
    extra = 1  # Formularios vacíos adicionales
    readonly_fields = ['fecha_creacion']

@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    inlines = [ComentarioInline]
    list_display = ['titulo', 'autor', 'fecha_publicacion']
```

### Stacked Inline

```python
class ComentarioInline(admin.StackedInline):
    model = Comentario
    extra = 1
```

---

## 🔍 6. Filtros Personalizados

### Filter Horizontal/Vertical

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    filter_horizontal = ['categorias']  # ManyToMany
    # o
    filter_vertical = ['categorias']
```

### List Display Links

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    list_display = ['titulo', 'autor']
    list_display_links = ['titulo']  # Clickeable
```

### Paginación

```python
@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    list_per_page = 25  # Por defecto es 100
```

---

## 👤 7. Crear Superusuario

```bash
python manage.py createsuperuser
```

```
Username: admin
Email address: admin@ejemplo.com
Password: ********
Password (again): ********
Superuser created successfully.
```

### Cambiar Contraseña

```bash
python manage.py changepassword admin
```

### Desde el Admin Web

1. Ir a `/admin/`
2. Iniciar sesión
3. Ir a "Users"
4. Clic en usuario
5. "Change password"

---

## 🌐 8. Personalizar el Admin Global

### Custom Admin Site

```python
# my_admin.py
from django.contrib import admin

class MyAdminSite(admin.AdminSite):
    site_header = "Mi Panel de Administración"
    site_title = "Mi Admin"
    index_title = "Bienvenido al panel"

my_admin_site = MyAdminSite(name='myadmin')

# En urls.py
path('myadmin/', my_admin_site.urls),
```

### Decoradores

```python
from django.contrib import admin
from django.utils.html import format_html

@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    list_display = ['titulo', 'thumbnail', 'vistas']
    
    @admin.display(description='Miniatura', ordering='imagen')
    def thumbnail(self, obj):
        if obj.imagen:
            return format_html(
                '<img src="{}" style="width: 50px; height: auto;" />',
                obj.imagen.url
            )
        return '-'
```

---

## 💻 Ejemplo Completo: Admin del Blog

### models.py

```python
# blog/models.py
from django.db import models
from django.contrib.auth.models import User

class Categoria(models.Model):
    nombre = models.CharField(max_length=100)
    
    def __str__(self):
        return self.nombre
    
    class Meta:
        verbose_name = "Categoría"
        verbose_name_plural = "Categorías"

class Articulo(models.Model):
    titulo = models.CharField(max_length=200)
    slug = models.SlugField(max_length=200, unique=True)
    contenido = models.TextField()
    fecha_publicacion = models.DateTimeField(auto_now_add=True)
    publicado = models.BooleanField(default=False)
    autor = models.ForeignKey(User, on_delete=models.CASCADE)
    categoria = models.ForeignKey(Categoria, on_delete=models.SET_NULL, null=True)
    
    def __str__(self):
        return self.titulo
```

### admin.py

```python
# blog/admin.py
from django.contrib import admin
from .models import Categoria, Articulo

@admin.register(Categoria)
class CategoriaAdmin(admin.ModelAdmin):
    list_display = ['nombre']
    search_fields = ['nombre']

@admin.register(Articulo)
class ArticuloAdmin(admin.ModelAdmin):
    # Lista principal
    list_display = ['titulo', 'autor', 'categoria', 'fecha_publicacion', 'publicado']
    list_filter = ['publicado', 'fecha_publicacion', 'categoria', 'autor']
    search_fields = ['titulo', 'contenido']
    prepopulated_fields = {'slug': ('titulo',)}
    date_hierarchy = 'fecha_publicacion'
    
    # Fieldsets para el formulario
    fieldsets = (
        ('Contenido', {
            'fields': ('titulo', 'slug', 'contenido')
        }),
        ('Publicación', {
            'fields': ('autor', 'categoria', 'publicado')
        }),
    )
    
    # Acciones personalizadas
    actions = ['publicar_articulos', 'despublicar_articulos']
    
    @admin.action(description='Publicar los artículos seleccionados')
    def publicar_articulos(self, request, queryset):
        count = queryset.update(publicado=True)
        self.message_user(request, f'{count} artículos publicados.')
    
    @admin.action(description='Despublicar los artículos seleccionados')
    def despublicar_articulos(self, request, queryset):
        count = queryset.update(publicado=False)
        self.message_user(request, f'{count} artículos despublicados.')
```

---

## 📊 Resultado del Admin

El admin mostrará:

```
┌─────────────────────────────────────────────────────────────┐
│ DJANGO ADMIN - Blog                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Artículos                                                   │
│ + Añadir | Artículos | Categorías                          │
│                                                             │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ Buscar ───────────────────────────────────────────────│  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Acciones: [Publicar] [Despublicar] [Ir]                    │
│                                                             │
│ ☐ │ Título         │ Autor    │ Categoría │ Estado       │  │
│───┼────────────────┼──────────┼───────────┼──────────────│  │
│ ☐ │ Mi primer post │ admin    │ Tech      │ ✓ publicado │  │
│ ☐ │ Segundo post    │ admin    │ General   │ ○           │  │
│                                                             │
│ [1] [2] Siguiente                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • admin.site.register(Model) → registrar                  │
│  • @admin.register(Model) → decorador                     │
│  • list_display → columnas en lista                        │
│  • list_filter → filtros laterales                         │
│  • search_fields → búsqueda                               │
│  • fieldsets → organizar formulario                       │
│  • prepopulated_fields → auto slug                        │
│  • actions → acciones personalizadas                      │
│  • inlines → modelos relacionados                         │
│  • createsuperuser → crear admin                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎉 ¡Felicitaciones! Has completado Django Básico

Ahora tienes una base sólida en Django. Continúa con Django Intermedio:

➡️ [Ir a Django Intermedio](../django_intermedio/README.md)
