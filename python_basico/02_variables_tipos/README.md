# Lección 02: Variables y Tipos de Datos

## 🎯 Objetivos de Aprendizaje

- Comprender qué son las variables
- Conocer los tipos de datos básicos en Python
- Aprender a declarar y usar variables
- Realizar conversiones entre tipos
- Entender la diferencia entre tipos mutables e inmutables

---

## 📖 ¿Qué es una Variable?

Imagina una **caja etiquetada** en un almacén. Cada caja tiene:
- Un **nombre** en la etiqueta (nombre de la variable)
- Un **contenido** dentro (valor de la variable)

**Las variables son espacios de memoria donde guardamos información para usarla después.**

```
┌─────────────────────────────────────────────────────────────┐
│                     VARIABLE                                │
│  ┌──────────────────┐                                      │
│  │    nombre        │  Etiqueta (nombre de variable)       │
│  │    ────────      │                                      │
│  │                  │                                      │
│  │      42          │  Contenido (valor)                   │
│  │                  │                                      │
│  └──────────────────┘                                      │
└─────────────────────────────────────────────────────────────┘
```

### Ejemplo Práctico

```python
# "caja_edad" contiene el valor 25
edad = 25

# "caja_nombre" contiene el texto "María"
nombre = "María"

print(edad)    # Muestra: 25
print(nombre)  # Muestra: María
```

---

## 📝 Reglas para Nombres de Variables

| Regla | Correcto ❌ | Incorrecto ❌ | Razón |
|-------|------------|--------------|-------|
| Sin espacios | `mi_variable` | `mi variable` | Los espacios separan comandos |
| Sin números al inicio | `variable1` | `1variable` | Causa error de sintaxis |
| Sin palabras reservadas | `mi_contador` | `for`, `if`, `class` | Son palabras del lenguaje |
| Case sensitive | `Nombre`, `nombre` | - | Son variables diferentes |
| Sin caracteres especiales | `mi_var` | `mi-var` | El guion causa confusión |

### Nomenclatura Recomendada

```
┌─────────────────────────────────────────────────────────────┐
│  CONVENCIÓN        │  EJEMPLO        │  USO                │
├────────────────────┼─────────────────┼────────────────────┤
│  snake_case        │  mi_variable    │  Variables         │
│  UPPER_SNAKE_CASE  │  MI_CONSTANTE   │  Constantes        │
│  PascalCase        │  MiClase        │  Clases            │
└─────────────────────────────────────────────────────────────┘
```

### Palabras Reservadas de Python

```python
and       del       from      None      True
as        elif      global    nonlocal  try
assert    else      if        not       while
break     except    import    or        with
class     False     in        pass       yield
continue  finally   is        raise     
def       for       lambda    return
```

---

## 🔤 Tipos de Datos Básicos

Python tiene **tipos de datos fundamentales**. Puedes conocer el tipo con `type()`:

```python
x = 10
print(type(x))  # <class 'int'>
```

### Tabla de Tipos

| Tipo | Ejemplo | Descripción | ¿Mutable? |
|------|---------|-------------|-----------|
| `int` | `42`, `-7`, `0` | Números enteros | No |
| `float` | `3.14`, `-0.5` | Números con decimales | No |
| `str` | `"hola"`, `'mundo'` | Texto (cadenas) | No |
| `bool` | `True`, `False` | Valores lógicos | No |
| `list` | `[1, 2, 3]` | Colección ordenada | Sí |
| `dict` | `{"a": 1}` | Pares clave-valor | Sí |
| `tuple` | `(1, 2, 3)` | Colección inmutable | No |
| `set` | `{1, 2, 3}` | Colección sin duplicados | Sí |

---

## 🔢 Tipo 1: Números Enteros (int)

Números sin parte decimal.

```python
edad = 25
año = 2024
temperatura = -5
habitantes = 7_900_000_000  # Guion bajo para leer mejor

print(type(edad))  # <class 'int'>
print(habitantes)  # 7900000000
```

---

## 🔢 Tipo 2: Números Decimales (float)

Números con parte decimal.

```python
altura = 1.75
precio = 19.99
pi = 3.14159
temperatura = -2.5

print(type(altura))  # <class 'float'>
print(pi)            # 3.14159
```

---

## 📝 Tipo 3: Cadenas de Texto (str)

Texto entre comillas.

```python
nombre = "María García"
mensaje = 'Hola, ¿cómo estás?'
parrafo = """Este es un texto
que ocupa varias
líneas"""

# Secuencias de escape
ruta = "C:\\Users\\Ana\\Documentos"  # Dobles backslash
salto = "Línea 1\nLínea 2"         # Salto de línea
tab = "Col1\tCol2"                  # Tabulación

print(nombre)    # María García
print(parrafo)   # Texto multilínea
```

### Operaciones con Strings

```python
texto = "Hola"

# Concatenar (unir)
saludo = "Hola" + " " + "Mundo"    # "Hola Mundo"

# Repetir
eco = "Hola" * 3                   # "HolaHolaHola"

# Longitud
longitud = len("Python")           # 6

# Indexación (cada carácter tiene un índice)
palabra = "Python"
print(palabra[0])  # "P" (primer carácter)
print(palabra[-1]) # "n" (último carácter)
```

---

## ✔️ Tipo 4: Booleanos (bool)

Valores de verdad: `True` (verdadero) o `False` (falso).

```python
es_mayor = True
tiene_permiso = False
esta_vacio = bool("")  # False
es_cero = bool(0)      # False

print(type(es_mayor))  # <class 'bool'>
print(True and False)  # False
print(True or False)   # True
print(not True)        # False
```

---

## 🔄 Conversión entre Tipos

Puedes **convertir** un tipo a otro usando funciones de conversión:

```python
# Entero a texto
numero = 42
texto = str(numero)    # "42"

# Texto a entero
edad_str = "25"
edad = int(edad_str)    # 25

# Entero a decimal
numero = 10
decimal = float(numero) # 10.0

# Decimal a entero (recorta decimales)
precio = 19.99
precio_entero = int(precio)  # 19 (¡cuidado! se pierde precisión)

# Texto a decimal
altura_str = "1.75"
altura = float(altura_str)    # 1.75
```

### Ejemplo Práctico

```python
# Solicitar edad como texto y convertirla
edad_texto = input("¿Cuántos años tienes? ")
edad = int(edad_texto)  # Convertir texto a número

print(f"En 10 años tendrás {edad + 10} años")
```

---

## 📦 Tipos Mutables vs Inmutables

```
┌─────────────────────────────────────────────────────────────┐
│                  MUTABLES vs INMUTABLES                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  INMUTABLES (no puedes cambiarlos después de crearlos)     │
│  ─────────────────────────────────────────────             │
│  • int    →  42                                            │
│  • float  →  3.14                                          │
│  • str    →  "hola"                                        │
│  • bool   →  True                                          │
│  • tuple  →  (1, 2, 3)                                     │
│                                                             │
│  MUTABLES (puedes modificarlos después)                   │
│  ─────────────────────────────────────────────             │
│  • list   →  [1, 2, 3]                                    │
│  • dict   →  {"nombre": "Ana"}                            │
│  • set    →  {1, 2, 3}                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Ejemplo de Mutabilidad

```python
# Lista MUTABLE - puedes cambiarla
frutas = ["manzana", "pera"]
frutas[0] = "kiwi"      # ✅ Funciona
print(frutas)           # ['kiwi', 'pera']

# Tupla INMUTABLE - no puedes cambiarla
colores = ("rojo", "azul")
colores[0] = "verde"     # ❌ ¡Error!
# TypeError: 'tuple' object does not support item assignment
```

---

## 💻 Ejemplo Práctico: Mi Perfil

```python
# ========================================
# Programa: Información Personal
# ========================================

# Variables de perfil
nombre = "Carlos García"
edad = 28
altura = 1.82
peso = 75.5
es_estudiante = True

# Mostrar información
print("=" * 40)
print("        MI PERFIL PERSONAL")
print("=" * 40)
print(f"Nombre:      {nombre}")
print(f"Edad:        {edad} años")
print(f"Altura:      {altura} metros")
print(f"Peso:        {peso} kg")
print(f"Estudiante: {es_estudiante}")
print("=" * 40)

# Calcular IMC (Índice de Masa Corporal)
imc = peso / (altura ** 2)
print(f"\nMi IMC es: {imc:.2f}")

# Mostrar tipos de datos
print("\nTipos de datos:")
print(f"  nombre       → {type(nombre)}")
print(f"  edad         → {type(edad)}")
print(f"  altura       → {type(altura)}")
print(f"  es_estudiante → {type(es_estudiante)}")
```

**Salida:**
```
========================================
        MI PERFIL PERSONAL
========================================
Nombre:      Carlos García
Edad:        28 años
Altura:      1.82 metros
Peso:        75.5 kg
Estudiante:  True
========================================

Mi IMC es: 22.79

Tipos de datos:
  nombre       → <class 'str'>
  edad         → <class 'int'>
  altura       → <class 'float'>
  es_estudiante → <class 'bool'>
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Variables Simples

Crea un programa con:
- Tu nombre (str)
- Tu edad (int)
- Tu altura en metros (float)
- Si eres estudiante o no (bool)

Muestra todos los valores con un formato atractivo.

### Ejercicio 2: Conversión de Temperaturas

Crea un programa que:
1. Pida una temperatura en grados Celsius
2. La convierta a Fahrenheit usando la fórmula: F = C × 9/5 + 32
3. Muestre el resultado

```python
# Ejemplo de ejecución:
# Ingresa la temperatura en Celsius: 25
# 25°C equivale a 77.0°F
```

### Ejercicio 3: Calculadora Simple

Crea un programa que:
1. Pida dos números
2. Muestre la suma, resta, multiplicación y división

**Pista:** Usa `float()` para permitir decimales.

### Ejercicio 4: Calculadora de Área

Calcula el área de un rectángulo:
1. Pide el ancho
2. Pide el alto
3. Muestra el área (ancho × alto)

### Ejercicio 5: Presentación

Crea una presentación más completa que incluya:
- Nombre completo
- Edad
- Ciudad
- Profesión
- Un hobby
- Calcula los días vividos (edad × 365)

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Variables: espacios de memoria para guardar datos       │
│  • Nombres: snake_case, sin espacios ni números al inicio  │
│  • Tipos: int, float, str, bool                             │
│  • Conversión: str(), int(), float()                       │
│  • Mutables: list, dict, set                               │
│  • Inmutables: int, float, str, bool, tuple               │
│  • input() para recibir datos del usuario                   │
│  • type() para conocer el tipo de una variable            │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Operadores](./03_operadores/README.md)
