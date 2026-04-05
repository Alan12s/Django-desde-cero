# 🐍 Python y Django Desde Cero - Ruta de Aprendizaje

Bienvenido a tu ruta de aprendizaje para dominar Python y Django desde cero. Este repositorio te guiará paso a paso desde los fundamentos de Python hasta crear un blog completo con Django.

---

## 📚 Estructura del Curso

```
Python_Django_Aprende/
├── python_basico/        # Fundamentos de Python
├── python_intermedio/    # Python orientado a objetos
├── python_project_check/  # Proyecto evaluador - ¡Pase al siguiente nivel!
├── django_basico/        # Fundamentos de Django
├── django_intermedio/    # Django intermedio
├── django_final_project_blog/  # 🎯 Proyecto final: Blog completo
├── recursos/             # Recursos adicionales
└── docs/                 # Documentación
```

---

## 🚀 Cómo Usar Este Repositorio

### 1. Instala Python en Linux Mint

```bash
# Actualizar paquetes
sudo apt update

# Instalar Python 3 y pip
sudo apt install python3 python3-pip python3-venv

# Verificar instalación
python3 --version
pip3 --version
```

### 2. Configura tu Entorno de Desarrollo

```bash
# Crear carpeta de proyectos
mkdir ~/proyectos_python
cd ~/proyectos_python

# Crear entorno virtual (para proyectos Python)
python3 -m venv mi_entorno
source mi_entorno/bin/activate

# Instalar Django (más adelante)
pip install django
```

### 3. Navegación Sugerida

```
Semana 1-2  → python_basico/
Semana 3-4  → python_intermedio/
Semana 5    → python_project_check/ (Evaluación)
Semana 6-7  → django_basico/
Semana 8-9  → django_intermedio/
Semana 10-12 → django_final_project_blog/ (Proyecto Final)
```

---

## 📖 Estructura de Cada Tema

Cada carpeta de tema contiene:

```
nombre_tema/
├── README.md          # Explicación teórica
├── ejemplos/          # Código de ejemplo
└── ejercicios/       # Prácticas para reforzar
```

### Formato de cada tema:

1. **Objetivos de aprendizaje** - Qué aprenderás
2. **Explicación teórica** - Conceptos con analogías
3. **Ejemplos de código** - Código funcional
4. **Ejercicios prácticos** - Para practicar

---

## 🛠️ Comandos Útiles de Terminal

### Navegación
```bash
pwd                    # Ver directorio actual
ls                     # Listar archivos
cd carpeta/           # Entrar en carpeta
cd ..                 # Ir atrás
```

### Archivos
```bash
mkdir nombre/         # Crear carpeta
touch archivo.py      # Crear archivo
rm archivo.py         # Eliminar archivo
rm -r carpeta/        # Eliminar carpeta
```

### Python
```bash
python3 archivo.py     # Ejecutar script
python3 -c "código"   # Ejecutar código directo
pip3 install paquete   # Instalar paquete
pip3 list             # Ver paquetes instalados
```

### Entornos Virtuales
```bash
python3 -m venv env   # Crear entorno
source env/bin/activate    # Activar (Linux/Mac)
env\Scripts\activate       # Activar (Windows)
deactivate                 # Desactivar
```

### Git (opcional)
```bash
git init               # Iniciar repositorio
git add .              # Añadir archivos
git commit -m "mensaje" # Confirmar cambios
git status             # Ver estado
```

---

## 🎯 Ruta de Progreso

```
┌─────────────┐
│   INICIO    │
│  (Principiante)  │
└──────┬──────┘
       ▼
┌─────────────────┐
│  Python Básico  │
│  01-09 temas    │
└──────┬──────────┘
       ▼
┌─────────────────┐
│ Python Intermedio│
│ 01-05 temas     │
└──────┬──────────┘
       ▼
┌─────────────────┐
│ PROJECT CHECK   │ ← ¿Estás listo?
│  CLI App        │
└──────┬──────────┘
       ▼
┌─────────────────┐
│  Django Básico  │
│  01-07 temas    │
└──────┬──────────┘
       ▼
┌─────────────────┐
│ Django Intermedio│
│  01-05 temas    │
└──────┬──────────┘
       ▼
┌─────────────────┐
│ 🎉 BLOG PROJECT │
│  Proyecto Final │
└──────┬──────────┘
       ▼
┌─────────────┐
│   ¡LISTO!   │
│ Siguiente nivel │
└─────────────┘
```

---

## 📦 Requisitos del Sistema

| Herramienta | Versión Mínima | Instalación |
|-------------|----------------|-------------|
| Python | 3.8+ | `sudo apt install python3` |
| pip | 21.0+ | `sudo apt install python3-pip` |
| Django | 4.0+ | `pip install django` |
| Editor de texto | - | VS Code, PyCharm, o nano |

### Recomendación: Instalar VS Code

```bash
# En Linux Mint XFCE
sudo snap install code --classic

# O descargar desde https://code.visualstudio.com/
```

Extensiones recomendadas para VS Code:
- Python (Microsoft)
- Python Debugger
- Pylance

---

## 🔥 Primeros Pasos Inmediatos

### Tu primer programa

```bash
# 1. Crea una carpeta para práctica
mkdir ~/python_practica
cd ~/python_practica

# 2. Crea tu primer archivo
touch hola_mundo.py

# 3. Edita el archivo con nano o tu editor preferido
nano hola_mundo.py
```

Escribe este código:

```python
# Mi primer programa en Python
print("¡Hola, Mundo!")
print("Bienvenido al curso de Python")
```

```bash
# 4. Ejecuta tu programa
python3 hola_mundo.py
```

Deberías ver:
```
¡Hola, Mundo!
Bienvenido al curso de Python
```

---

## 📂 Índice de Contenidos

### Python Básico
1. 📖 Introducción a Python
2. 🔤 Variables y Tipos de Datos
3. 🔢 Operadores
4. 🔀 Condicionales (if/elif/else)
5. 🔁 Bucles (for/while)
6. 📦 Funciones
7. 📋 Listas y Tuplas
8. 📚 Diccionarios
9. ⚠️ Manejo de Excepciones

### Python Intermedio
1. 🏗️ Programación Orientada a Objetos (POO)
2. 📁 Módulos y Paquetes
3. 📄 Manejo de Archivos
4. 🖥️ Entornos Virtuales
5. ✅ Mejores Prácticas de Código

### Proyecto de Verificación
- 📝 CLI App: Sistema de Tareas
- ✅ Demuestra tu dominio de Python

### Django Básico
1. 🌐 ¿Qué es Django?
2. 🚀 Configuración y primera app
3. 🗄️ Modelos y Base de Datos
4. 👁️ Vistas
5. 🔗 URLs y Enrutamiento
6. 📄 Plantillas (Templates)
7. 👨‍💼 Panel de Administración

### Django Intermedio
1. 📝 Formularios
2. 🔐 Autenticación de Usuarios
3. ➕➖✏️❌ CRUD Completo
4. 🎨 Archivos Estáticos y Media
5. 🔒 Seguridad Básica

### Proyecto Final: Blog
- 📝 Sistema de Blog Completo con Django
- 💬 Comentarios
- 👤 Autenticación
- ✏️ CRUD de Posts

---

## 💡 Consejos para el Éxito

1. **Practica diariamente** - 30 minutos son mejores que 2 horas una vez a la semana
2. **Escribe código** - No solo leas, escribe. Comete errores y aprende de ellos
3. **Haz los ejercicios** - Son obligatorios para consolidar el aprendizaje
4. **Pregunta** - Si algo no funciona, investiga primero, luego pregunta
5. **Crea tu propio proyecto** - Aplica lo aprendido creando algo que te interese

---

## 📞 Recursos Adicionales

- [Documentación oficial de Python](https://docs.python.org/3/)
- [Documentación oficial de Django](https://docs.djangoproject.com/)
- [PEP 8 - Guía de estilo](https://pep8.org/)
- [Python Tutor - Visualiza código](https://pythontutor.com/)

---

## 📜 Licencia

Este material es de uso educativo gratuito. Siéntete libre de usarlo, compartirlo y modificarlo.

---

**¡Empieza tu viaje de aprendizaje ahora! 🚀**

Elige tu primer tema: [Comenzar con Python Básico](./python_basico/)
