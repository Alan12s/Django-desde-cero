# Lección 02: Autenticación de Usuarios

## 🎯 Objetivos de Aprendizaje

- Implementar login, logout y registro
- Proteger vistas con @login_required
- Usar el modelo User de Django
- Gestionar contraseñas de forma segura

---

## 📖 Sistema de Autenticación de Django

Django incluye un sistema completo de autenticación:

```
┌─────────────────────────────────────────────────────────────┐
│                    DJANGO AUTH                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ Modelo User integrado                                 │
│   ✅ Login/Logout                  │
│   ✅ Registro de usuarios                                  │
│   ✅ Contraseñas encriptadas                              │
│   ✅ Permisos y grupos                                    │
│   ✅ Decoradores de protección                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. El Modelo User

Django proporciona `django.contrib.auth.models.User`:

### Campos Principales

| Campo | Descripción |
|-------|-------------|
| `username` | Nombre de usuario (único) |
| `email` | Correo electrónico |
| `password` | Contraseña (hasheada) |
| `first_name` | Nombre |
| `last_name` | Apellido |
| `is_staff` | Puede acceder al admin |
| `is_active` | Cuenta activa |
| `is_superuser` | Acceso total |
| `date_joined` | Fecha de registro |
| `last_login` | Último inicio de sesión |

---

## 🔐 2. Vistas de Autenticación

### urls.py

```python
# proyecto/urls.py
from django.contrib import admin
from django.urls import path, include
from django.contrib.auth import views as auth_views

urlpatterns = [
    path('admin/', admin.site.urls),
    
    # Auth URLs
    path('login/', auth_views.LoginView.as_view(), name='login'),
    path('logout/', auth_views.LogoutView.as_view(), name='logout'),
    path('password_change/', auth_views.PasswordChangeView.as_view(), name='password_change'),
    path('password_change/done/', auth_views.PasswordChangeDoneView.as_view(), name='password_change_done'),
]
```

### settings.py - Redirecciones

```python
LOGIN_URL = '/login/'
LOGIN_REDIRECT_URL = '/'
LOGOUT_REDIRECT_URL = '/'
```

---

## 📋 3. Registro de Usuarios

### forms.py

```python
# usuarios/forms.py
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User

class RegistroForm(UserCreationForm):
    """Formulario de registro de usuarios."""
    
    email = forms.EmailField(
        required=True,
        widget=forms.EmailInput(attrs={
            'class': 'form-control',
            'placeholder': 'tu@email.com'
        })
    )
    
    first_name = forms.CharField(
        max_length=30,
        required=True,
        widget=forms.TextInput(attrs={
            'class': 'form-control'
        })
    )
    
    class Meta:
        model = User
        fields = ['username', 'first_name', 'email', 'password1', 'password2']
        widgets = {
            'username': forms.TextInput(attrs={
                'class': 'form-control'
            }),
        }
    
    def save(self, commit=True):
        user = super().save(commit=False)
        user.email = self.cleaned_data['email']
        user.first_name = self.cleaned_data['first_name']
        if commit:
            user.save()
        return user
```

### views.py

```python
# usuarios/views.py
from django.shortcuts import render, redirect
from django.contrib.auth import login
from django.contrib import messages
from .forms import RegistroForm

def registro(request):
    """Vista para registrar nuevos usuarios."""
    
    if request.user.is_authenticated:
        return redirect('inicio')
    
    if request.method == 'POST':
        form = RegistroForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)  # Iniciar sesión automáticamente
            messages.success(request, '¡Registro exitoso! Bienvenido.')
            return redirect('inicio')
    else:
        form = RegistroForm()
    
    return render(request, 'usuarios/registro.html', {
        'form': form
    })
```

### urls.py

```python
# usuarios/urls.py
from django.urls import path
from . import views

app_name = 'usuarios'

urlpatterns = [
    path('registro/', views.registro, name='registro'),
]
```

### Template de Registro

```html
<!-- usuarios/templates/usuarios/registro.html -->
{% extends 'base.html' %}

{% block content %}
<div class="row">
    <div class="col-md-6 offset-md-3">
        <h2>Crear Cuenta</h2>
        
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
            
            <button type="submit" class="btn btn-primary w-100">
                Crear Cuenta
            </button>
        </form>
        
        <p class="mt-3 text-center">
            ¿Ya tienes cuenta? <a href="{% url 'usuarios:login' %}">Inicia sesión</a>
        </p>
    </div>
</div>
{% endblock %}
```

---

## 🔒 4. Proteger Vistas

### Decorador @login_required

```python
from django.contrib.auth.decorators import login_required
from django.shortcuts import render

@login_required
def perfil(request):
    return render(request, 'usuarios/perfil.html')

@login_required
def crear_articulo(request):
    # Solo usuarios logueados pueden crear artículos
    pass
```

### LoginRequiredMixin (CBV)

```python
from django.contrib.auth.mixins import LoginRequiredMixin

class CrearArticuloView(LoginRequiredMixin, CreateView):
    model = Articulo
    form_class = ArticuloForm
    template_name = 'blog/crear.html'
    success_url = reverse_lazy('blog:lista')
    
    def form_valid(self, form):
        form.instance.autor = self.request.user
        return super().form_valid(form)
```

### Redirección cuando no está logueado

```python
# Por defecto redirige a /accounts/login/
# Puedes cambiarlo en settings.py:
LOGIN_URL = '/login/'
```

---

## 👤 5. Acceso al Usuario

### En Vistas

```python
def mi_vista(request):
    if request.user.is_authenticated:
        print(request.user.username)
        print(request.user.email)
        print(request.user.first_name)
    else:
        print("Usuario anónimo")
```

### En Templates

```html
{% if user.is_authenticated %}
    <p>Hola, {{ user.username }}!</p>
    <a href="{% url 'logout' %}">Cerrar sesión</a>
{% else %}
    <a href="{% url 'login' %}">Iniciar sesión</a>
{% endif %}
```

---

## 📝 6. Templates de Login/Logout

### Login Template

```html
<!-- registration/login.html -->
{% extends 'base.html' %}

{% block content %}
<div class="row">
    <div class="col-md-4 offset-md-4">
        <h2>Iniciar Sesión</h2>
        
        {% if form.errors %}
            <div class="alert alert-danger">
                <p>Usuario o contraseña incorrectos.</p>
            </div>
        {% endif %}
        
        <form method="post">
            {% csrf_token %}
            
            <div class="mb-3">
                <label class="form-label">Usuario</label>
                <input type="text" name="username" class="form-control" required>
            </div>
            
            <div class="mb-3">
                <label class="form-label">Contraseña</label>
                <input type="password" name="password" class="form-control" required>
            </div>
            
            <button type="submit" class="btn btn-primary w-100">
                Iniciar Sesión
            </button>
            
            <input type="hidden" name="next" value="{{ next }}">
        </form>
        
        <p class="mt-3 text-center">
            ¿No tienes cuenta? <a href="{% url 'usuarios:registro' %}">Regístrate</a>
        </p>
    </div>
</div>
{% endblock %}
```

### Logout Template (opcional)

```html
<!-- registration/logged_out.html -->
{% extends 'base.html' %}

{% block content %}
<div class="alert alert-info">
    <h4>Sesión cerrada</h4>
    <p>Has cerrado sesión exitosamente.</p>
    <a href="{% url 'login' %}" class="btn btn-primary">Volver a iniciar sesión</a>
</div>
{% endblock %}
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • UserCreationForm → formulario de registro              │
│  • login() → iniciar sesión                              │
│  • @login_required → proteger vistas                     │
│  • request.user → usuario actual                         │
│  • user.is_authenticated → verificar si está logueado   │
│  • LOGIN_REDIRECT_URL → url tras login                   │
│  • auth_views.LoginView → vista de login de Django     │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: CRUD Completo](./03_crud/README.md)
