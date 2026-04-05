# Lección 02: Modelos y Base de Datos

## 🎯 Objetivos de Aprendizaje

- Comprender qué son los modelos de Django
- Crear modelos con diferentes tipos de campos
- Realizar migraciones
- Usar el shell de Django
- Trabajar con el ORM

---

## 📖 ¿Qué son los Modelos?

Un **modelo** es la representación de una tabla en la base de datos. Cada modelo es una clase Python que hereda de `models.Model`.

```
┌─────────────────────────────────────────────────────────────┐
│                    MODELO → TABLA                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   class Article(models.Model):     ──→   articles           │
│   ┌─────────────────────────┐          ┌─────────────────┐  │
│   │ titulo = CharField()    │          │ id              │  │
│   │ contenido = TextField() │          │ titulo          │  │
│   │ fecha = DateField()     │          │ contenido       │  │
│   │ autor = ForeignKey()     │          │ fecha           │  │
│   └─────────────────────────┘          │ autor_id        │  │
│                                         └─────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Tipos de Campos Comunes

Django proporciona muchos tipos de campos:

| Campo | Tipo en BD | Descripción |
|-------|------------|-------------|
| `CharField` | VARCHAR | Texto corto/medio |
| `TextField` | TEXT | Texto largo |
| `IntegerField` | INT | Números enteros |
| `FloatField` | FLOAT | Números decimales |
| `BooleanField` | BOOL | True/False |
| `DateField` | DATE | Fecha |
| `DateTimeField` | DATETIME | Fecha y hora |
| `EmailField` | VARCHAR | Email (con validación) |
| `URLField` | VARCHAR | URL (con validación) |
| `FileField` | VARCHAR | Ruta de archivo |
| `ImageField` | VARCHAR | Ruta de imagen |
| `ForeignKey` | INT | Relación uno a muchos |
| `ManyToManyField` | Tabla intermedia | Relación muchos a muchos |
| `OneToOneField` | INT | Relación uno a uno |

---

## 🗄️ 2. Crear un Modelo

### Ejemplo: Blog con Artículos

```python
# blog/models.py
from django.db import models
from django.contrib.auth.models import User

class Categoria(models.Model):
    """Modelo para categorías de artículos."""
    
    nombre = models.CharField(max_length=100)
    descripcion = models.TextField(blank=True)
    
    class Meta:
        verbose_name = "Categoría"
        verbose_name_plural = "Categorías"
        ordering = ['nombre']
    
    def __str__(self):
        return self.nombre


class Articulo(models.Model):
    """Modelo para artículos del blog."""
    
    titulo = models.CharField(max_length=200)
    slug = models.SlugField(max_length=200, unique=True)
    contenido = models.TextField()
    fecha_publicacion = models.DateTimeField(auto_now_add=True)
    fecha_actualizacion = models.DateTimeField(auto_now=True)
    publicado = models.BooleanField(default=False)
    vistas = models.PositiveIntegerField(default=0)
    
    # Relaciones
    autor = models.ForeignKey(User, on_delete=models.CASCADE)
    categoria = models.ForeignKey(
        Categoria, 
        on_delete=models.SET_NULL,
        null=True
    )
    
    class Meta:
        ordering = ['-fecha_publicacion']
    
    def __str__(self):
        return self.titulo


class Comentario(models.Model):
    """Modelo para comentarios."""
    
    articulo = models.ForeignKey(Articulo, on_delete=models.CASCADE)
    autor = models.CharField(max_length=100)
    contenido = models.TextField()
    fecha_creacion = models.DateTimeField(auto_now_add=True)
    aprobado = models.BooleanField(default=True)
    
    def __str__(self):
        return f"Comentario de {self.autor} en {self.articulo}"
```

---

## 🔧 3. Opciones de Campos

### Parámetros Comunes

```python
class Ejemplo(models.Model):
    # Opciones básicas
    texto = models.CharField(max_length=100)
    texto_opcional = models.CharField(max_length=100, blank=True)
    texto_default = models.CharField(max_length=100, default="valor")
    
    # Opciones de CharField
    titulo = models.CharField(max_length=200, unique=True)
    
    # Opciones de DateTimeField
    fecha_auto = models.DateTimeField(auto_now_add=True)  # Solo al crear
    fecha_auto_now = models.DateTimeField(auto_now=True)  # Siempre al guardar
    
    # Opciones de relación
    categoria = models.ForeignKey(
        Categoria,
        on_delete=models.CASCADE,      # Eliminar en cascada
        # on_delete=models.SET_NULL,   # Poner NULL
        # on_delete=models.PROTECT,    # Proteger
        related_name='articulos'       # Nombre inverso
    )
```

### Parámetros de Meta

```python
class Articulo(models.Model):
    titulo = models.CharField(max_length=200)
    
    class Meta:
        ordering = ['-titulo']              # Orden por defecto
        verbose_name = "Artículo"           # Nombre singular
        verbose_name_plural = "Artículos"  # Nombre plural
        db_table = 'mi_tabla'              # Nombre de tabla personalizado
        indexes = [                        # Índices de BD
            models.Index(fields=['titulo']),
        ]
```

---

## 🔄 4. Migraciones

Las migraciones son el mecanismo de Django para **crear/modificar las tablas** de la base de datos.

### Comandos

```bash
# Crear migraciones (detecta cambios en modelos)
python manage.py makemigrations

# Aplicar migraciones
python manage.py migrate

# Ver estado de migraciones
python manage.py showmigrations

# Aplicar migraciones de una app específica
python manage.py migrate blog

# Deshacer última migración
python manage.py migrate blog 0001
```

### Proceso Completo

```bash
# 1. Editar models.py
# 2. Crear migraciones
python manage.py makemigrations

# 3. Ver el SQL que se ejecutará (opcional)
python manage.py sqlmigrate blog 0001_initial.py

# 4. Aplicar migraciones
python manage.py migrate
```

### Archivo de Migración

```python
# blog/migrations/0001_initial.py
from django.db import migrations, models
import django.db.models.deletion


class Migration(migrations.Migration):
    
    initial = True
    
    dependencies = [
    ]
    
    operations = [
        migrations.CreateModel(
            name='Categoria',
            fields=[
                ('id', models.BigAutoField(auto_created=True, 
                    primary_key=True, serialize=False, verbose_name='ID')),
                ('nombre', models.CharField(max_length=100)),
                ('descripcion', models.TextField(blank=True)),
            ],
        ),
        migrations.CreateModel(
            name='Articulo',
            fields=[
                ('id', models.BigAutoField(auto_created=True, 
                    primary_key=True, serialize=False, verbose_name='ID')),
                ('titulo', models.CharField(max_length=200)),
                ('contenido', models.TextField()),
                ('fecha_publicacion', models.DateTimeField(auto_now_add=True)),
                ('publicado', models.BooleanField(default=False)),
                ('autor_id', models.IntegerField()),
            ],
        ),
    ]
```

---

## 🐚 5. El Shell de Django

El shell te permite **interactuar con tus modelos** directamente.

### Iniciar el Shell

```bash
python manage.py shell
```

### Operaciones CRUD Básicas

```python
# ============ CREATE (Crear) ============
from blog.models import Articulo, Categoria

# Crear categoría
cat = Categoria(nombre="Tecnología")
cat.save()

# Crear artículo
articulo = Articulo(
    titulo="Mi primer artículo",
    contenido="Contenido del artículo...",
    autor_id=1,
    categoria=cat
)
articulo.save()

# Crear directamente (create)
articulo2 = Articulo.objects.create(
    titulo="Segundo artículo",
    contenido="Más contenido...",
    autor_id=1,
    categoria=cat
)

# ============ READ (Leer) ============
# Obtener todos
articulos = Articulo.objects.all()

# Obtener uno por ID
articulo = Articulo.objects.get(id=1)

# Filtrar
articulos = Articulo.objects.filter(publicado=True)
articulos = Articulo.objects.filter(titulo__contains="Python")
articulos = Articulo.objects.filter(fecha__year=2024)

# Excluir
articulos = Articulo.objects.exclude(publicado=False)

# Ordenar
articulos = Articulo.objects.order_by('-fecha_publicacion')

# ============ UPDATE (Actualizar) ============
articulo = Articulo.objects.get(id=1)
articulo.titulo = "Título actualizado"
articulo.save()

# Actualizar múltiples registros
Articulo.objects.filter(publicado=False).update(publicado=True)

# ============ DELETE (Eliminar) ============
articulo = Articulo.objects.get(id=1)
articulo.delete()

# Eliminar múltiples
Articulo.objects.filter(fecha_publicacion__year=2023).delete()
```

---

## 🔗 6. Relaciones entre Modelos

### ForeignKey (Uno a Muchos)

```python
class Autor(models.Model):
    nombre = models.CharField(max_length=100)

class Libro(models.Model):
    titulo = models.CharField(max_length=200)
    autor = models.ForeignKey(Autor, on_delete=models.CASCADE)
    # on_delete:
    #   CASCADE - Elimina libros si se elimina autor
    #   SET_NULL - Pone NULL en libros
    #   PROTECT - No permite eliminar autor
    #   SET_DEFAULT - Usa valor por defecto
```

### ManyToManyField (Muchos a Muchos)

```python
class Estudiante(models.Model):
    nombre = models.CharField(max_length=100)

class Curso(models.Model):
    nombre = models.CharField(max_length=100)
    estudiantes = models.ManyToManyField(Estudiante)
```

### OneToOneField (Uno a Uno)

```python
class Perfil(models.Model):
    usuario = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField()
    web = models.URLField()
```

---

## 🔍 7. Queries Avanzadas

### Filtros Comunes

```python
# Equals (por defecto)
Articulo.objects.filter(titulo="Python")

# Exact / Iexact (ignora mayúsculas)
Articulo.objects.filter(titulo__iexact="python")

# Contains / Icontains
Articulo.objects.filter(contenido__contains="Django")

# In (lista de valores)
Articulo.objects.filter(id__in=[1, 2, 3])

# Greater than / Less than
Articulo.objects.filter(vistas__gt=100)
Articulo.objects.filter(fecha__lt='2024-01-01')

# Range
Articulo.objects.filter(fecha__range=['2024-01-01', '2024-12-31'])

# Startswith / Endswith
Articulo.objects.filter(titulo__startswith="Cómo")

# Isnull
Articulo.objects.filter(categoria__isnull=True)
```

### Agregaciones

```python
from django.db.models import Count, Avg, Sum, Max, Min

# Contar
total = Articulo.objects.count()
total_publicados = Articulo.objects.filter(publicado=True).count()

# Agregar
total_vistas = Articulo.objects.aggregate(total=Sum('vistas'))

# Agrupar
from django.db.models import Count
categorias = Categoria.objects.annotate(
    num_articulos=Count('articulo')
)
for cat in categorias:
    print(f"{cat.nombre}: {cat.num_articulos} artículos")
```

### Consultas SQL Puras (Raw)

```python
# Consulta SQL directa
articulos = Articulo.objects.raw('SELECT * FROM blog_articulo WHERE publicado = 1')
```

---

## 💻 Ejemplo Práctico: Blog con Modelos

### 1. Crear proyecto y app

```bash
django-admin startproject blogproject
cd blogproject
python manage.py startapp blog
```

### 2. Configurar settings.py

```python
INSTALLED_APPS = [
    # ...
    'blog',
]
```

### 3. Definir modelos

```python
# blog/models.py
from django.db import models
from django.contrib.auth.models import User

class Categoria(models.Model):
    nombre = models.CharField(max_length=100)
    
    def __str__(self):
        return self.nombre

class Articulo(models.Model):
    titulo = models.CharField(max_length=200)
    contenido = models.TextField()
    fecha_publicacion = models.DateTimeField(auto_now_add=True)
    publicado = models.BooleanField(default=False)
    autor = models.ForeignKey(User, on_delete=models.CASCADE)
    categoria = models.ForeignKey(Categoria, on_delete=models.CASCADE)
    
    def __str__(self):
        return self.titulo
```

### 4. Migrar

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Registrar en admin

```python
# blog/admin.py
from django.contrib import admin
from .models import Categoria, Articulo

admin.site.register(Categoria)
admin.site.register(Articulo)
```

### 6. Crear superusuario

```bash
python manage.py createsuperuser
```

### 7. Ejecutar

```bash
python manage.py runserver
```

Visita http://127.0.0.1:8000/admin/ para gestionar los datos.

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • models.Model → heredar para crear modelos               │
│  • CharField, TextField, IntegerField → tipos de campos   │
│  • ForeignKey → relación uno a muchos                     │
│  • makemigrations → crear migraciones                    │
│  • migrate → aplicar migraciones                         │
│  • shell → interactuar con BD                            │
│  • objects.filter() → filtrar registros                   │
│  • objects.all() → obtener todos                         │
│  • .save() → guardar cambios                             │
│  • .delete() → eliminar registros                        │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Vistas y URLs](./03_vistas_urls/README.md)
