# Lección 01: Introducción a Python

## 🎯 Objetivos de Aprendizaje

- Comprender qué es Python y por qué es tan popular
- Conocer la historia y evolución del lenguaje
- Identificar las áreas donde Python destaca
- Instalar Python en tu sistema
- Escribir y ejecutar tu primer programa

---

## 📖 ¿Qué es Python?

Python es un **lenguaje de programación de alto nivel, interpretado y de propósito general**. Fue creado por **Guido van Rossum** y lanzado por primera vez en 1991.

### Características principales:

```
┌─────────────────────────────────────────────────────────────┐
│  PYTHON - CARACTERÍSTICAS PRINCIPALES                       │
├─────────────────────────────────────────────────────────────┤
│  ✅ Fácil de aprender     → Sintaxis clara y legible        │
│  ✅ Versátil             → Web, datos, IA, automatización   │
│  ✅ Interpretado         → No necesita compilación          │
│  ✅ Dinámicamente tipado → No declares tipos manualmente   │
│  ✅ Gran comunidad       → Millones de desarrolladores      │
│  ✅ Bibliotecas extensas → +300,000 paquetes disponibles    │
└─────────────────────────────────────────────────────────────┘
```

---

## 📜 Historia Breve

| Año | Evento |
|-----|--------|
| 1989 | Guido van Rossum comenzó a desarrollar Python en Navidades |
| 1991 | Se lanza Python 0.9.0 con clases, herencia, excepciones |
| 2000 | Python 2.0 con Unicode y list comprehensions |
| 2008 | Python 3.0 con cambios importantes (no compatible con 2.x) |
| Actual | Python 3.11+, Django 4+, Flask, FastAPI... |

### ¿Por qué "Python"?

El nombre viene del grupo de comedia británico **Monty Python**, no de la serpiente. Guido era fan del programa "Monty Python's Flying Circus".

---

## 💼 Áreas de Aplicación

```
┌─────────────────────────────────────────────────────────────┐
│                     ÁREAS DE PYTHON                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   🌐 DESARROLLO WEB                                        │
│      Django, Flask, FastAPI, Pyramid                        │
│                                                             │
│   🤖 INTELIGENCIA ARTIFICIAL                               │
│      TensorFlow, PyTorch, Keras, scikit-learn               │
│                                                             │
│   📊 CIENCIA DE DATOS                                      │
│      Pandas, NumPy, Matplotlib, SciPy                      │
│                                                             │
│   🔧 AUTOMATIZACIÓN Y SCRIPTS                              │
│      Automatización de tareas, APIs, bots                   │
│                                                             │
│   🎮 DESARROLLO DE JUEGOS                                  │
│      Pygame, Panda3D                                       │
│                                                             │
│   🧪 TESTING Y QA                                          │
│      pytest, unittest, Selenium                             │
│                                                             │
│   📱 APLICACIONES DE ESCRITORIO                            │
│      Tkinter, PyQt, Kivy                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🖥️ Instalación en Linux Mint

### Paso 1: Actualizar paquetes

```bash
sudo apt update
```

### Paso 2: Instalar Python y pip

```bash
sudo apt install python3 python3-pip python3-venv
```

### Paso 3: Verificar instalación

```bash
python3 --version
pip3 --version
```

Deberías ver algo como:
```
Python 3.10.12
pip 22.0.2
```

---

## ✏️ Tu Primer Programa

### Paso 1: Crear un archivo

```bash
mkdir ~/python_practica
cd ~/python_practica
nano hola_mundo.py
```

### Paso 2: Escribir el código

```python
# Mi primer programa en Python
# Este programa muestra un mensaje de saludo

print("¡Hola, Mundo!")
print("Bienvenido al curso de Python")
print("Hoy es", "un gran día para programar")
```

### Paso 3: Ejecutar el programa

```bash
python3 hola_mundo.py
```

### Resultado esperado:

```
¡Hola, Mundo!
Bienvenido al curso de Python
Hoy es un gran día para programar
```

---

## 📝 Explicación del Código

```python
# Esto es un comentario - Python lo ignora
# Los comentarios comienzan con #

print("¡Hola, Mundo!")
#    │
#    └── print() es una función que muestra texto en pantalla
#        Lo que está entre comillas es el texto a mostrar
```

### ¿Qué hace print()?

La función `print()` en Python sirve para **mostrar información en la pantalla**. Es una de las funciones más básicas y utilizadas.

```python
print("Texto")           # Muestra texto entre comillas
print(12345)            # Muestra números (sin comillas)
print(1 + 2)            # Muestra el resultado de una operación
print("A" + "B")        # Puede concatenar texto con +
```

---

## 🔧 Configuración del Entorno (Opcional pero Recomendado)

### Crear un entorno virtual

Un entorno virtual es un espacio aislado donde puedes instalar paquetes sin afectar otros proyectos.

```bash
# Crear el entorno
python3 -m venv ~/python_practica/venv

# Activar el entorno
source ~/python_practica/venv/bin/activate

# Verás (venv) al inicio de tu terminal:
(venv) alan@pc:~/python_practica$

# Instalar un paquete de prueba
pip install python-dateutil

# Ver paquetes instalados
pip list

# Salir del entorno
deactivate
```

---

## 🧠 El Zen de Python

Python tiene una filosofía de diseño resumida en "El Zen de Python". Puedes verla ejecutando:

```bash
python3 -c "import this"
```

Principios destacados:

| Principio | Significado |
|-----------|-------------|
| Bello es mejor que feo | Código bonito es más mantenible |
| Explícito es mejor que implícito | Di las cosas claras |
| Simple es mejor que complejo | Menos código, menos errores |
| Legibilidad cuenta | Tu código lo leerán otros |
| Los errores nunca deberían pasar silenciosamente | Muestra los problemas |

---

## 🛠️ Editores Recomendados

| Editor | Tipo | Ideal para |
|--------|------|------------|
| **VS Code** | Editor gratuito | Principiantes y profesionales |
| **PyCharm** | IDE profesional | Proyectos grandes |
| **Thonny** | IDE simple | Total principiantes |
| **Sublime Text** | Editor rápido | Escritura rápida |
| **nano/vim** | Terminal | Usuarios avanzados |

### Instalar VS Code:

```bash
# Método 1: Snap (recomendado)
sudo snap install code --classic

# Método 2: .deb desde web
# Descarga desde https://code.visualstudio.com/
```

Extensiones necesarias para VS Code:
1. Python (Microsoft)
2. Pylance
3. Python Debugger

---

## 📋 Comandos Resumen

```bash
# Verificar Python
python3 --version

# Ejecutar un script
python3 archivo.py

# Ejecutar código directo
python3 -c "print('Hola')"

# Instalar paquete
pip3 install nombre_paquete

# Crear entorno virtual
python3 -m venv nombre_entorno

# Activar entorno
source nombre_entorno/bin/activate

# Desactivar entorno
deactivate
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Saludo Personal

Crea un programa que muestre:
- Tu nombre
- Tu edad
- Tu película favorita

```python
# Resultado esperado:
# Mi nombre es: [tu nombre]
# Mi edad es: [tu edad]
# Mi película favorita es: [tu película]
```

### Ejercicio 2: Operaciones Básicas

Crea un programa que muestre el resultado de:
- 10 + 5
- 20 - 8
- 4 * 3
- 15 / 3

### Ejercicio 3: Múltiples Mensajes

Crea un programa que imprima los números del 1 al 5, cada uno en una línea diferente.

---

## 🔑 Resumen de la Lección

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Python es un lenguaje de alto nivel, interpretado      │
│  • Creado por Guido van Rossum en 1991                     │
│  • Se usa en web, IA, ciencia de datos, automatización     │
│  • Para ejecutar: python3 archivo.py                        │
│  • print() muestra información en pantalla                 │
│  • Los comentarios comienzan con #                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 📚 Material Adicional

- [Documentación oficial de Python](https://docs.python.org/3/)
- [Tutorial oficial de Python](https://docs.python.org/3/tutorial/)
- [Python Tutor - Visualiza ejecución](https://pythontutor.com/)

---

## ➡️ Siguiente Lección

[Siguiente: Variables y Tipos de Datos](./02_variables_tipos/README.md)

---

**¡Felicidades por completar tu primera lección! 🎉**
