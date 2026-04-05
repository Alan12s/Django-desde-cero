# Lección 02: Módulos y Paquetes

## 🎯 Objetivos de Aprendizaje

- Comprender qué son los módulos
- Crear e importar módulos
- Usar paquetes para organizar código
- Trabajar con imports
- Conocer la biblioteca estándar de Python

---

## 📖 ¿Qué es un Módulo?

Un **módulo** es simplemente un archivo `.py` que contiene código Python. Permite organizar y reutilizar código.

```
┌─────────────────────────────────────────────────────────────┐
│                    MÓDULOS                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   mi_modulo.py                                              │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  # Variables                                         │  │
│   │  PI = 3.14159                                       │  │
│   │                                                     │  │
│   │  # Funciones                                        │  │
│   │  def calcular_area(radio):                          │  │
│   │      return PI * radio ** 2                        │  │
│   │                                                     │  │
│   │  # Clases                                           │  │
│   │  class Circulo:                                     │  │
│   │      ...                                            │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   otro_archivo.py                                           │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  import mi_modulo                                   │  │
│   │  area = mi_modulo.calcular_area(5)                 │  │
│   │  print(area)  # 78.54                              │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Crear un Módulo

### Paso 1: Crear el archivo

Crea un archivo llamado `matematicas.py`:

```python
# matematicas.py
"""Módulo de operaciones matemáticas básicas"""

# Constantes
PI = 3.14159
E = 2.71828

# Funciones
def sumar(a, b):
    """Suma dos números"""
    return a + b

def restar(a, b):
    """Resta dos números"""
    return a - b

def multiplicar(a, b):
    """Multiplica dos números"""
    return a * b

def dividir(a, b):
    """Divide dos números"""
    if b == 0:
        raise ValueError("No se puede dividir entre cero")
    return a / b

def factorial(n):
    """Calcula el factorial de n"""
    if n < 0:
        raise ValueError("El factorial no existe para números negativos")
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def es_primo(n):
    """Verifica si un número es primo"""
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True
```

---

## 📥 2. Importar Módulos

### Importar todo

```python
import matematicas

print(matematicas.PI)                    # 3.14159
print(matematicas.sumar(5, 3))           # 8
print(matematicas.factorial(5))          # 120
```

### Importar elementos específicos

```python
from matematicas import PI, sumar, factorial

print(PI)              # 3.14159
print(sumar(5, 3))     # 8
print(factorial(5))    # 120
```

### Importar con alias

```python
import matematicas as mat

print(mat.PI)
print(mat.sumar(5, 3))
```

```python
from matematicas import factorial as fact, es_primo as primo

print(fact(5))   # 120
print(primo(7))  # True
```

### Importar todo (no recomendado)

```python
# ⚠️ No recomendado - ensuicia el namespace
from matematicas import *

print(PI)  # Puede chocar con otros PI
```

---

## 📦 3. Paquetes (Packages)

Un **paquete** es una carpeta que contiene múltiples módulos y un archivo `__init__.py`.

```
mi_paquete/
│
├── __init__.py          # Indica que es un paquete
├── modulo1.py            # Módulo 1
├── modulo2.py            # Módulo 2
└── subpaquete/
    ├── __init__.py
    └── modulo3.py
```

### Crear un Paquete

```
mis_operaciones/
│
├── __init__.py
├── basicas.py
├── avanzadas.py
└── helpers.py
```

#### __init__.py

```python
# mis_operaciones/__init__.py
"""Mis operaciones matemáticas"""

# Exportar lo más importante
from .basicas import sumar, restar, multiplicar, dividir
from .avanzadas import factorial, fibonacci, es_primo

__all__ = ['sumar', 'restar', 'multiplicar', 'dividir', 
           'factorial', 'fibonacci', 'es_primo']
```

#### basicas.py

```python
# mis_operaciones/basicas.py
"""Operaciones matemáticas básicas"""

def sumar(a, b):
    return a + b

def restar(a, b):
    return a - b

def multiplicar(a, b):
    return a * b

def dividir(a, b):
    if b == 0:
        raise ValueError("No se puede dividir entre cero")
    return a / b
```

### Usar el Paquete

```python
# Importar todo desde el paquete
from mis_operaciones import sumar, factorial

print(sumar(5, 3))        # 8
print(factorial(5))       # 120

# Importar submódulo
from mis_operaciones.avanzadas import fibonacci

print(fibonacci(10))     # 55
```

---

## 📚 4. La Biblioteca Estándar

Python viene con muchos módulos preinstalados:

### Módulos Comunes

| Módulo | Descripción |
|--------|-------------|
| `math` | Funciones matemáticas |
| `random` | Números aleatorios |
| `datetime` | Fechas y horas |
| `os` | Interacción con el SO |
| `sys` | Parámetros del sistema |
| `json` | Trabajar con JSON |
| `re` | Expresiones regulares |
| `collections` | Estructuras de datos |
| `itertools` | Iteradores eficientes |

### Ejemplos

```python
# math
import math

print(math.sqrt(16))      # 4.0
print(math.pi)            # 3.141592653589793
print(math.sin(math.pi/2))# 1.0

# random
import random

print(random.randint(1, 10))       # Número aleatorio 1-10
print(random.choice(['a', 'b', 'c']))  # Elemento aleatorio
print(random.shuffle([1, 2, 3, 4]))  # Mezclar lista

# datetime
from datetime import datetime, timedelta

ahora = datetime.now()
print(ahora)

mañana = ahora + timedelta(days=1)
print(mañana)

# os
import os

print(os.getcwd())        # Directorio actual
print(os.listdir('.'))    # Archivos en directorio
os.mkdir('nueva_carpeta') # Crear carpeta
```

---

## 🔍 5. Instalar Paquetes Externos (pip)

`pip` es el gestor de paquetes de Python.

### Comandos Básicos

```bash
# Instalar un paquete
pip install nombre_paquete

# Instalar versión específica
pip install nombre_paquete==1.2.3

# Instalar desde requirements.txt
pip install -r requirements.txt

# Ver paquetes instalados
pip list

# Desinstalar
pip uninstall nombre_paquete
```

### Ejemplo: Instalarrequests

```bash
pip install requests
```

```python
import requests

respuesta = requests.get('https://api.github.com')
print(respuesta.status_code)
print(respuesta.json())
```

---

## 📂 6. Estructura de un Proyecto

```
mi_proyecto/
│
├── mi_proyecto/              # Paquete principal
│   ├── __init__.py
│   ├── main.py               # Punto de entrada
│   ├── models.py             # Modelos de datos
│   ├── views.py              # Vistas/Controladores
│   └── utils.py              # Utilidades
│
├── tests/                    # Pruebas
│   ├── __init__.py
│   ├── test_models.py
│   └── test_views.py
│
├── docs/                     # Documentación
├── requirements.txt          # Dependencias
├── README.md
└── setup.py                  # Configuración de instalación
```

### requirements.txt

```
django==4.2.0
requests==2.31.0
python-dotenv==1.0.0
```

---

## 🛠️ 7. Módulo __name__

Cada módulo tiene una variable `__name__`:
- Si el archivo se ejecuta directamente: `__name__ == "__main__"`
- Si se importa: `__name__` es el nombre del módulo

### Ejemplo

```python
# mi_modulo.py

def saludar():
    print("¡Hola desde mi_modulo!")

if __name__ == "__main__":
    # Este código solo se ejecuta si corremos este archivo directamente
    print("Ejecutando mi_modulo.py como programa principal")
    saludar()
else:
    # Este código se ejecuta si importamos el módulo
    print("mi_modulo ha sido importado")
```

```bash
# Si ejecutamos directamente
python mi_modulo.py
# Salida:
# Ejecutando mi_modulo.py como programa principal
# ¡Hola desde mi_modulo!

# Si importamos desde otro archivo
# Salida: mi_modulo ha sido importado
```

### Uso Común

```python
# utilities.py

def helper_function():
    pass

# Para probar la función
if __name__ == "__main__":
    # Código de prueba
    print("Probando helper_function...")
    helper_function()
```

---

## 💻 Ejemplo Práctico: Calculadora Modular

### Estructura

```
calculadora/
│
├── __init__.py
├── operaciones.py
├── validators.py
└── main.py
```

### operaciones.py

```python
"""Operaciones matemáticas"""

def sumar(a, b):
    return a + b

def restar(a, b):
    return a - b

def multiplicar(a, b):
    return a * b

def dividir(a, b):
    if b == 0:
        raise ZeroDivisionError("No se puede dividir entre cero")
    return a / b

def potencia(a, b):
    return a ** b
```

### validators.py

```python
"""Validadores de entrada"""

def es_numero(valor):
    """Verifica si el valor es un número"""
    try:
        float(valor)
        return True
    except (ValueError, TypeError):
        return False

def convertir_a_numero(valor):
    """Convierte a número o lanza excepción"""
    try:
        numero = float(valor)
        # Devolver int si es entero
        if numero.is_integer():
            return int(numero)
        return numero
    except (ValueError, TypeError):
        raise ValueError(f"No se puede convertir '{valor}' a número")
```

### main.py

```python
"""Calculadora modular"""

from operaciones import sumar, restar, multiplicar, dividir, potencia
from validators import es_numero, convertir_a_numero

def calculadora():
    print("=== CALCULADORA MODULAR ===\n")
    
    while True:
        print("Operaciones: +, -, *, /, **")
        opcion = input("Elige operación (q para salir): ")
        
        if opcion == 'q':
            print("¡Hasta luego!")
            break
        
        if opcion not in ['+', '-', '*', '/', '**']:
            print("Operación no válida")
            continue
        
        num1 = input("Primer número: ")
        num2 = input("Segundo número: ")
        
        if not es_numero(num1) or not es_numero(num2):
            print("Error: Ambos deben ser números\n")
            continue
        
        n1 = convertir_a_numero(num1)
        n2 = convertir_a_numero(num2)
        
        try:
            if opcion == '+':
                resultado = sumar(n1, n2)
            elif opcion == '-':
                resultado = restar(n1, n2)
            elif opcion == '*':
                resultado = multiplicar(n1, n2)
            elif opcion == '/':
                resultado = dividir(n1, n2)
            elif opcion == '**':
                resultado = potencia(n1, n2)
            
            print(f"Resultado: {resultado}\n")
        except ZeroDivisionError as e:
            print(f"Error: {e}\n")

if __name__ == "__main__":
    calculadora()
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Módulo de Cadenas

Crea un módulo `cadenas.py` con funciones:
- contar_vocales(texto)
- invertir_texto(texto)
- es_palindromo(texto)

### Ejercicio 2: Paquete de Estadísticas

Crea un paquete `estadisticas` con:
- `basicas.py`: media, mediana
- `avanzadas.py`: desviación estándar, varianza

### Ejercicio 3: Módulo de Fecha

Crea un módulo `fecha_utils.py` que:
- calcule días entre dos fechas
- diga qué día de la semana es una fecha

### Ejercicio 4: Calculadora de Figuras

Crea un paquete con:
- `circulo.py`: área, perímetro
- `rectangulo.py`: área, perímetro
- `triangulo.py`: área, perímetro

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Módulo = archivo .py                                    │
│  • Paquete = carpeta con __init__.py                      │
│  • import modulo / from modulo import cosa                 │
│  • __name__ == "__main__": código solo en ejecución directa│
│  • pip install: instalar paquetes                        │
│  • requirements.txt: lista de dependencias                │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Manejo de Archivos](./03_archivos/README.md)
