# Lección 04: Entornos Virtuales

## 🎯 Objetivos de Aprendizaje

- Comprender qué son los entornos virtuales
- Crear y gestionar entornos virtuales
- Usar pip para instalar dependencias
- Documentar dependencias con requirements.txt

---

## 📖 ¿Qué es un Entorno Virtual?

Un **entorno virtual** es un espacio aislado donde puedes instalar paquetes de Python sin afectar otros proyectos o el sistema global.

```
┌─────────────────────────────────────────────────────────────┐
│              CON vs SIN ENTORNO VIRTUAL                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SIN ENTORNO VIRTUAL                                      │
│  ─────────────────────                                     │
│  ┌─────────────────────────────────────────────────────┐  │
│  │          Python Global (Sistema)                    │  │
│  │  proyecto1 → necesita Django 2.0                    │  │
│  │  proyecto2 → necesita Django 4.0  ❌ CONFLICTO!    │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                             │
│  CON ENTORNO VIRTUAL                                       │
│  ──────────────────────                                    │
│  ┌──────────────────────┐  ┌──────────────────────┐       │
│  │   Entorno A          │  │   Entorno B          │       │
│  │   Django 2.0         │  │   Django 4.0         │       │
│  │   proyecto1          │  │   proyecto2          │       │
│  └──────────────────────┘  └──────────────────────┘       │
│                                                             │
│  ¡Aislados y sin conflictos!                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ 1. Crear un Entorno Virtual

### En Linux/Mac

```bash
# Crear el entorno
python3 -m venv mi_entorno

# Activar el entorno
source mi_entorno/bin/activate

# Verás (mi_entorno) al inicio de tu terminal
(mi_entorno) usuario@pc:~$
```

### En Windows (PowerShell)

```powershell
# Crear el entorno
python -m venv mi_entorno

# Activar el entorno
.\mi_entorno\Scripts\Activate.ps1

# Si hay error de ejecución, primero:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### En Windows (CMD)

```cmd
# Crear el entorno
python -m venv mi_entorno

# Activar el entorno
mi_entorno\Scripts\activate.bat
```

---

## 📦 2. Usar pip

`pip` es el gestor de paquetes de Python.

### Comandos Básicos

```bash
# Instalar un paquete
pip install nombre_paquete

# Instalar versión específica
pip install django==4.2.0

# Instalar múltiples paquetes
pip install django==4.2.0 requests==2.31.0

# Ver paquetes instalados
pip list

# Ver información de un paquete
pip show django

# Actualizar paquete
pip install --upgrade django

# Desinstalar paquete
pip uninstall django
```

### Instalar desde requirements.txt

```bash
# Crear requirements.txt
pip freeze > requirements.txt

# Instalar desde requirements.txt
pip install -r requirements.txt
```

---

## 📝 3. El Archivo requirements.txt

Este archivo lista todas las dependencias de tu proyecto.

### Crear el archivo

```bash
# Generar desde entorno actual
pip freeze > requirements.txt
```

### Ejemplo de requirements.txt

```
django==4.2.0
requests==2.31.0
python-dotenv==1.0.0
pillow==10.0.0
djangorestframework==3.14.0
```

### Instalar en otro entorno

```bash
pip install -r requirements.txt
```

### Formato Flexible

```
# Versión exacta
django==4.2.0

# Versión mínima
django>=4.2.0

# Versión mínima y máxima
requests>=2.28.0,<3.0.0

# Comentarios
# Paquetes de desarrollo
-r requirements-dev.txt
```

---

## 🔄 4. Gestionar el Entorno

### Desactivar

```bash
# Solo escribe esto
deactivate
```

### Eliminar

```bash
# Elimina la carpeta del entorno
rm -rf mi_entorno
```

### Volver a usar

```bash
# Si ya existe el entorno
source mi_entorno/bin/activate
```

### Estructura Típica de Proyecto

```
mi_proyecto/
│
├── entorno/                  # Entorno virtual
│   ├── bin/
│   ├── lib/
│   └── ...
│
├── src/                     # Código fuente
│   ├── __init__.py
│   ├── main.py
│   └── models.py
│
├── tests/                   # Pruebas
├── requirements.txt         # Dependencias
├── .gitignore               # Archivos ignorados
└── README.md
```

---

## 📋 5. Ejemplo: Proyecto Django

### Paso 1: Crear estructura

```bash
mkdir mi_blog_django
cd mi_blog_django

python3 -m venv entorno
source entorno/bin/activate
```

### Paso 2: Instalar dependencias

```bash
pip install django

# Si quieres crear requirements.txt después
pip freeze > requirements.txt
```

### Paso 3: Crear proyecto Django

```bash
django-admin startproject mi_proyecto .

python manage.py startapp blog
```

### Paso 4: Trabajar

```bash
# Ejecutar servidor
python manage.py runserver

# Hacer migraciones
python manage.py makemigrations
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser
```

### Archivo .gitignore

```
# Entorno virtual
entorno/

# Archivos de Python
__pycache__/
*.py[cod]
*$py.class

# Archivos de Django
*.log
db.sqlite3
media/

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

---

## 🐍 6. Virtualenv vs venv

| Característica | `venv` | `virtualenv` |
|----------------|--------|--------------|
| Incluido con Python | ✅ (3.3+) | ❌ (instalar) |
| Instalación | Integrado | `pip install virtualenv` |
| Velocidad | Rápido | Rápido |
| Comandos | igua | similar |

### Instalar virtualenv (opcional)

```bash
pip install virtualenv

# Crear entorno
virtualenv mi_entorno

# Especificar Python
virtualenv -p python3.11 mi_entorno
```

---

## 📚 7. Paquetes Útiles para Empezar

### Django (Desarrollo Web)

```bash
pip install django
```

### Científico/Data Science

```bash
pip install numpy pandas matplotlib jupyter
```

### APIs/Web Services

```bash
pip install requests httpx fastapi uvicorn
```

### Testing

```bash
pip install pytest pytest-django
```

### Productividad

```bash
pip install black flake8 pylint
```

---

## 💻 Ejemplo: Proyecto Paso a Paso

```bash
# 1. Crear carpeta del proyecto
mkdir mi_calculadora
cd mi_calculadora

# 2. Crear entorno virtual
python3 -m venv venv

# 3. Activar entorno
source venv/bin/activate

# 4. Instalar dependencias
pip install pytest

# 5. Crear requirements.txt
pip freeze > requirements.txt

# 6. Verificar
pip list
# debería mostrar algo como:
# pip    - 23.1.2
# pytest - 7.4.0
# setuptools - 67.8.0

# 7. Crear archivo .gitignore
echo "venv/" > .gitignore
echo "__pycache__/" >> .gitignore

# 8. Desactivar cuando termines
deactivate
```

---

## ⚠️ Errores Comunes

### Error: command not found

```bash
# Instalar python3-venv
sudo apt install python3-venv
```

### Error: Cannot open environment

```bash
# En Windows, ejecutar PowerShell como Administrador
# o habilitar ejecución de scripts
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Problemas con pip

```bash
# Actualizar pip
pip install --upgrade pip

# Si hay problemas, limpiar caché
pip cache purge
```

---

## ✅ Buenas Prácticas

```
┌─────────────────────────────────────────────────────────────┐
│                    BUENAS PRÁCTICAS                         │
├─────────────────────────────────────────────────────────────┤
│  ✅ Un entorno virtual por proyecto                        │
│  ✅ No incluir entorno en el repositorio (usar .gitignore) │
│  ✅ Documentar dependencias en requirements.txt          │
│  ✅ Usar versiones fijas en producción                    │
│  ✅ Activar entorno antes de instalar paquetes            │
│  ✅ Desactivar entorno cuando termines                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • python3 -m venv entorno → crear                         │
│  • source entorno/bin/activate → activar                  │
│  • deactivate → desactivar                                 │
│  • pip install paquete → instalar                         │
│  • pip freeze > requirements.txt → documentar             │
│  • pip install -r requirements.txt → instalar todo        │
│  • No subir entorno a repositorios                        │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Mejores Prácticas](./05_mejores_practicas/README.md)
