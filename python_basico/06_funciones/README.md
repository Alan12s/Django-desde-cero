# Lección 06: Funciones

## 🎯 Objetivos de Aprendizaje

- Comprender qué es una función y por qué usarla
- Definir y llamar funciones
- Trabajar con parámetros y argumentos
- Devolver valores con return
- Entender el alcance de las variables (scope)
- Usar argumentos por defecto y *args/**kwargs

---

## 📖 ¿Por qué Usar Funciones?

Imagina una receta de cocina. En lugar de escribir los pasos para hervir agua cada vez que cocinas, simplemente dices "hervir agua". Las funciones son **bloques de código reutilizables** que realizan una tarea específica.

```
┌─────────────────────────────────────────────────────────────┐
│               SIN FUNCIONES        │   CON FUNCIONES        │
├────────────────────────────────────┼────────────────────────┤
│  • Código duplicado                │  • Código reutilizable  │
│  • Difícil de mantener            │  • Fácil de mantener    │
│  • Difícil de leer                │  • Mejor organización   │
│  • Cambios en un lugar afectan    │  • Cambios centralizados│
│    a muchos lugares               │                        │
└────────────────────────────────────┴────────────────────────┘
```

---

## 📝 1. Definir una Función

### Sintaxis Básica

```python
def nombre_funcion():
    """Documentación de la función"""
    # código de la función
```

### Primer Ejemplo

```python
# Definir la función
def saludar():
    """Muestra un saludo por pantalla"""
    print("¡Hola! Bienvenido al curso")
    print("Espero que disfrutes aprendiendo")

# Llamar a la función
saludar()
saludar()
saludar()
```

**Salida:**
```
¡Hola! Bienvenido al curso
Espero que disfrutes aprendiendo
¡Hola! Bienvenido al curso
Espero que disfrutes aprendiendo
¡Hola! Bienvenido al curso
Espero que disfrutes aprendiendo
```

---

## 📥 2. Parámetros y Argumentos

**Parámetros**: Variables en la definición de la función
**Argumentos**: Valores reales que pasas al llamar la función

### Ejemplo Simple

```python
# Definición con parámetros
def saludar_persona(nombre):
    """Saluda a una persona por su nombre"""
    print(f"¡Hola, {nombre}!")
    print(f"¿Cómo estás hoy, {nombre}?")

# Llamadas con diferentes argumentos
saludar_persona("María")
saludar_persona("Carlos")
saludar_persona("Lucía")
```

**Salida:**
```
¡Hola, María!
¿Cómo estás hoy, María?
¡Hola, Carlos!
¿Cómo estás hoy, Carlos?
¡Hola, Lucía!
¿Cómo estás hoy, Lucía?
```

### Múltiples Parámetros

```python
def saludar(nombre, edad):
    """Saluda a una persona con su edad"""
    print(f"Hola {nombre}, tienes {edad} años")

saludar("Ana", 25)
saludar("Carlos", 30)
```

---

## ↩️ 3. Devolver Valores con return

Sin `return`, la función devuelve `None`:

```python
def sumar_sin_return(a, b):
    resultado = a + b
    # No hay return, devuelve None

def sumar_con_return(a, b):
    resultado = a + b
    return resultado

print(sumar_sin_return(5, 3))  # None
print(sumar_con_return(5, 3)) # 8
```

### Retornar Múltiples Valores

```python
def operaciones(a, b):
    """Retorna suma, resta y multiplicación"""
    return a + b, a - b, a * b

resultado = operaciones(10, 3)
print(resultado)  # (13, 7, 30)

# Desempaquetar
suma, resta, mult = operaciones(10, 3)
print(f"Suma: {suma}, Resta: {resta}, Mult: {mult}")
```

---

## 📌 4. Argumentos por Defecto

```python
def saludar(nombre, idioma="español"):
    """Saluda en el idioma especificado"""
    if idioma == "español":
        print(f"¡Hola, {nombre}!")
    elif idioma == "inglés":
        print(f"Hello, {nombre}!")
    elif idioma == "francés":
        print(f"Bonjour, {nombre}!")
    else:
        print(f"Hola, {nombre}!")

# Usando valor por defecto
saludar("Ana")                    # ¡Hola, Ana!
saludar("John", "inglés")         # Hello, John!
saludar("Marie", idioma="francés") # Bonjour, Marie!
```

### ⚠️ Importante

Los parámetros con valores por defecto deben ir **al final**:

```python
# ✅ Correcto
def saludar(nombre, idioma="español"):

# ❌ Incorrecto
def saludar(nombre="Ana", idioma):
```

---

## 🔤 5. Argumentos por Nombre (Keyword Arguments)

```python
def crear_usuario(nombre, edad, email, ciudad):
    print(f"Nombre: {nombre}")
    print(f"Edad: {edad}")
    print(f"Email: {email}")
    print(f"Ciudad: {ciudad}")

# Llamada por posición
crear_usuario("Ana", 25, "ana@mail.com", "Madrid")

# Llamada por nombre
crear_usuario(
    nombre="Carlos",
    email="carlos@mail.com",
    ciudad="Barcelona",
    edad=30
)
```

---

## ✨ 6. *args - Argumentos Variables

Cuando no sabes cuántos argumentos recibirá la función:

```python
def sumar_todos(*args):
    """Suma todos los números recibidos"""
    print(f"Recibí: {args}")
    total = 0
    for número in args:
        total += número
    return total

print(sumar_todos(1, 2, 3))           # Recibí (1, 2, 3) → 6
print(sumar_todos(10, 20, 30, 40))  # Recibí (10, 20, 30, 40) → 100
print(sumar_todos(5))                 # Recibí (5,) → 5
```

---

## 🔑 7. **kwargs - Argumentos por Nombre Variables

```python
def mostrar_info(**kwargs):
    """Muestra cualquier información proporcionada"""
    print("Información del usuario:")
    for clave, valor in kwargs.items():
        print(f"  {clave}: {valor}")

mostrar_info(nombre="Ana", edad=25, ciudad="Madrid")
```

**Salida:**
```
Información del usuario:
  nombre: Ana
  edad: 25
  ciudad: Madrid
```

### Combinando *args y **kwargs

```python
def funcion_completa(*args, **kwargs):
    print(f"Args: {args}")
    print(f"Kwargs: {kwargs}")

funcion_completa(1, 2, 3, nombre="Ana", edad=25)
```

---

## 🌐 8. Alcance de Variables (Scope)

```
┌─────────────────────────────────────────────────────────────┐
│                    LEGB - ALCANCE DE VARIABLES              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  L - Local: Dentro de la función                          │
│  E - Enclosing: En funciones anidadas                     │
│  G - Global: Fuera de todas las funciones                  │
│  B - Built-in: Funciones predefinidas de Python           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Ejemplo de Alcance

```python
# Variable global
contador = 10

def modificar_global():
    """Intenta modificar la variable global"""
    # Sin global, crea una variable local
    contador = 20  # Esto crea una NUEVA variable local
    print(f"Local: {contador}")

def modificar_global_correcto():
    """Modifica la variable global"""
    global contador
    contador = 20
    print(f"Global modificada: {contador}")

print(f"Antes: {contador}")  # 10
modificar_global()
print(f"Después de modificar_global(): {contador}")  # 10 (no cambió)
modificar_global_correcto()
print(f"Después de modificar_global_correcto(): {contador}")  # 20
```

### Ejemplo de Enclosing (Función Anidada)

```python
def funcion_externa():
    """Función externa"""
    x = "externa"
    
    def funcion_interna():
        """Función interna"""
        nonlocal x
        x = "interna modificada"
        print(f"Interior: {x}")
    
    print(f"Antes: {x}")  # externa
    funcion_interna()
    print(f"Después: {x}")  # interna modificada

funcion_externa()
```

---

## 📚 9. Documentación de Funciones (Docstrings)

```python
def calcular_imc(peso, altura):
    """
    Calcula el Índice de Masa Corporal.
    
    Parámetros:
        peso (float): Peso en kilogramos
        altura (float): Altura en metros
    
    Retorna:
        float: El IMC calculado redondeado a 2 decimales
    
    Ejemplo:
        >>> calcular_imc(70, 1.75)
        22.86
    """
    imc = peso / (altura ** 2)
    return round(imc, 2)

# Ver la documentación
print(calcular_imc.__doc__)

# O usar help()
help(calcular_imc)
```

---

## 🔧 10. Funciones como Objetos de Primera Clase

En Python, las funciones son **objetos**. Puedes:

### Asignar función a variable

```python
def duplicar(x):
    return x * 2

mi_funcion = duplicar
print(mi_funcion(5))  # 10
```

### Pasar función como argumento

```python
def aplicar_funcion(func, valor):
    """Aplica una función a un valor"""
    return func(valor)

def duplicar(x):
    return x * 2

print(aplicar_funcion(duplicar, 5))  # 10
```

### Devolver función

```python
def crear_multiplicador(factor):
    """Crea una función que multiplica por un factor"""
    def multiplicar(número):
        return número * factor
    return multiplicar

duplicar = crear_multiplicador(2)
triplicar = crear_multiplicador(3)

print(duplicar(5))  # 10
print(triplicar(5)) # 15
```

---

## 💻 Ejemplo Integrador: Calculadora de Estadísticas

```python
# ========================================
# Calculadora de Estadísticas
# ========================================

def calcular_estadísticas(números):
    """Calcula estadísticas básicas de una lista de números"""
    if not números:
        return None
    
    return {
        "cantidad": len(números),
        "suma": sum(números),
        "promedio": round(sum(números) / len(números), 2),
        "mínimo": min(números),
        "máximo": max(números)
    }

def mostrar_estadísticas(números):
    """Muestra las estadísticas de forma bonita"""
    stats = calcular_estadísticas(números)
    
    if stats is None:
        print("No hay números para analizar")
        return
    
    print("\n" + "=" * 40)
    print("        ESTADÍSTICAS CALCULADAS")
    print("=" * 40)
    print(f"  Números analizados: {stats['cantidad']}")
    print(f"  Suma total:         {stats['suma']}")
    print(f"  Promedio:           {stats['promedio']}")
    print(f"  Valor mínimo:       {stats['mínimo']}")
    print(f"  Valor máximo:       {stats['máximo']}")
    print("=" * 40)

# Programa principal
datos = [85, 90, 78, 92, 88, 73, 95, 82]

print("Datos a analizar:", datos)
mostrar_estadísticas(datos)

# Otro conjunto
nuevos_datos = [10, 20, 30, 40, 50]
print("\nDatos a analizar:", nuevos_datos)
mostrar_estadísticas(nuevos_datos)
```

**Salida:**
```
Datos a analizar: [85, 90, 78, 92, 88, 73, 95, 82]

========================================
        ESTADÍSTICAS CALCULADAS
========================================
  Números analizados: 8
  Suma total:         683
  Promedio:           85.38
  Valor mínimo:       73
  Valor máximo:       95
========================================
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Función de Saludo

Crea una función que reciba un nombre y muestre:
```
Hola, [nombre]!
Bienvenido al programa.
```

### Ejercicio 2: Calculadora Simple

Crea funciones para:
- sumar(a, b)
- restar(a, b)
- multiplicar(a, b)
- dividir(a, b)

### Ejercicio 3: Factorial

Crea una función que calcule el factorial de un número.

### Ejercicio 4: es_primo

Crea una función que determine si un número es primo.

### Ejercicio 5: Conversor de Temperatura

Crea funciones para convertir entre Celsius y Fahrenheit.

```python
def celsius_a_fahrenheit(c):
    # Tu código aquí

def fahrenheit_a_celsius(f):
    # Tu código aquí
```

### Ejercicio 6: Validador de Contraseña

Crea una función que valide una contraseña:
- Mínimo 8 caracteres
- Al menos una mayúscula
- Al menos un número

### Ejercicio 7: Calculadora Flexible

Crea una función que reciba (*args) y un operador, y devuelva el resultado.

### Ejercicio 8: Inventario

Crea un programa con funciones para:
- agregar_producto(inventario, producto, cantidad)
- quitar_producto(inventario, producto, cantidad)
- ver_inventario(inventario)

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • def nombre(): define una función                        │
│  • Parámetros: variables en la definición                 │
│  • Argumentos: valores al llamar la función               │
│  • return: devuelve un valor                               │
│  • *args: argumentos variables posicionales               │
│  • **kwargs: argumentos variables por nombre              │
│  • global: acceder a variables globales                   │
│  • Docstrings: documentar funciones                      │
│  • Funciones son objetos de primera clase                │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Listas y Tuplas](./07_listas_tuplas/README.md)
