# Lección 07: Listas y Tuplas

## 🎯 Objetivos de Aprendizaje

- Comprender qué son listas y tuplas
- Crear y manipular listas
- Acceder a elementos y subconjuntos (slicing)
- Usar métodos de listas
- Diferenciar listas de tuplas
- Conocer cuándo usar cada una

---

## 📖 ¿Qué son las Colecciones?

Imagina un **armario con cajones**. Cada cajón puede guardar algo diferente. Las listas y tuplas son como ese armario: **contenedores que guardan múltiples elementos**.

```
┌─────────────────────────────────────────────────────────────┐
│  LISTA = [1, 2, 3]     →  Mutable (puedes cambiarla)       │
│  TUPLA = (1, 2, 3)     →  Inmutable (no puedes cambiarla)  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Listas

Una lista es una **colección ordenada y mutable** de elementos.

### Crear Listas

```python
# Varios tipos de datos
números = [1, 2, 3, 4, 5]
nombres = ["Ana", "Carlos", "María"]
mixta = [1, "hola", 3.14, True]

# Lista vacía
vacía = []
vacía = list()

# Lista con range
print(list(range(1, 11)))  # [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Lista de comprensión
cuadrados = [x**2 for x in range(1, 6)]  # [1, 4, 9, 16, 25]
```

---

## 🎯 2. Acceder a Elementos

Los elementos se acceden por su **índice** (comienza en 0):

```
┌─────────────────────────────────────────────────────────────┐
│  lista = ["A", "B", "C", "D", "E"]                          │
│  índice  =   0    1    2    3    4                          │
│  índice- =  -5   -4   -3   -2   -1                          │
└─────────────────────────────────────────────────────────────┘
```

```python
frutas = ["manzana", "pera", "uva", "plátano", "kiwi"]

print(frutas[0])   # "manzana" (primer elemento)
print(frutas[2])   # "uva"
print(frutas[-1])  # "kiwi" (último)
print(frutas[-2])  # "plátano" (penúltimo)
```

### ⚠️ Index Fuera de Rango

```python
lista = [1, 2, 3]
print(lista[10])  # IndexError: list index out of range
```

---

## 🔪 3. Slicing (Rebanado)

Obtener subconjuntos con `[inicio:fin:paso]`:

```python
números = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(números[2:6])    # [2, 3, 4, 5] (índice 2 a 5)
print(números[:5])     # [0, 1, 2, 3, 4] (desde el inicio)
print(números[5:])     # [5, 6, 7, 8, 9] (hasta el final)
print(números[::2])    # [0, 2, 4, 6, 8] (cada 2 elementos)
print(números[::-1])   # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] (invertido)
```

### Diagrama de Slicing

```
números = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
          0  1  2  3  4  5  6  7  8  9  (índices positivos)
         -10 -9 -8 -7 -6 -5 -4 -3 -2 -1  (índices negativos)

números[2:6]  → [2, 3, 4, 5]
números[:5]   → [0, 1, 2, 3, 4]
números[::2]  → [0, 2, 4, 6, 8]
números[::-1] → [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

---

## ✏️ 4. Modificar Listas

```python
frutas = ["manzana", "pera", "uva"]

# Cambiar un elemento
frutas[0] = "kiwi"
print(frutas)  # ["kiwi", "pera", "uva"]

# Añadir elementos
frutas.append("plátano")    # Al final
frutas.insert(1, "mango")   # En índice específico
frutas.extend(["fresa", "sandía"])  # Otra lista al final

print(frutas)
# ['kiwi', 'mango', 'pera', 'uva', 'plátano', 'fresa', 'sandía']

# Concatenar listas
nueva_lista = frutas + ["cereza", "mora"]
print(nueva_lista)
```

---

## 🗑️ 5. Eliminar Elementos

```python
frutas = ["manzana", "pera", "uva", "kiwi"]

# Por índice - pop()
eliminado = frutas.pop(1)    # Elimina "pera", lo devuelve
print(f"Eliminado: {eliminado}")  # pera
print(frutas)  # ['manzana', 'uva', 'kiwi']

# Por valor - remove()
frutas.remove("uva")         # Elimina primera aparición
print(frutas)  # ['manzana', 'kiwi']

# Por índice - del
del frutas[0]                # Elimina sin devolver
print(frutas)  # ['kiwi']

# Limpiar toda la lista
frutas.clear()
print(frutas)  # []
```

---

## 🔧 6. Métodos de Listas

| Método | Descripción | Ejemplo |
|--------|-------------|---------|
| `append(x)` | Añade x al final | `lista.append(5)` |
| `insert(i, x)` | Inserta x en índice i | `lista.insert(0, 5)` |
| `extend(lista)` | Añade elementos de otra lista | `lista.extend([1,2])` |
| `remove(x)` | Elimina primera aparición de x | `lista.remove(5)` |
| `pop(i)` | Elimina y devuelve elemento en i | `lista.pop(0)` |
| `index(x)` | Devuelve índice de x | `lista.index(5)` |
| `count(x)` | Cuenta apariciones de x | `lista.count(5)` |
| `sort()` | Ordena la lista (modifica) | `lista.sort()` |
| `sorted()` | Ordena (función, no modifica) | `sorted(lista)` |
| `reverse()` | Invierte la lista | `lista.reverse()` |
| `copy()` | Devuelve una copia | `lista.copy()` |

### Ejemplos de Métodos

```python
números = [3, 1, 4, 1, 5, 9, 2, 6]

print(números.index(4))    # 2
print(números.count(1))    # 2
números.sort()
print(números)              # [1, 1, 2, 3, 4, 5, 6, 9]
números.reverse()
print(números)              # [9, 6, 5, 4, 3, 2, 1, 1]
```

---

## 🔍 7. Buscar en Listas

```python
números = [10, 20, 30, 40, 50]

print(30 in números)        # True
print(25 in números)        # False
print(números.index(30))   # 2
print(números.count(30))   # 1
```

---

## 🔄 8. Iterar sobre Listas

```python
frutas = ["manzana", "pera", "uva"]

# Básico
for fruta in frutas:
    print(fruta)

# Con enumerate
for índice, fruta in enumerate(frutas):
    print(f"{índice + 1}. {fruta}")

# Con comprensión de listas
cuadrados = [x ** 2 for x in range(1, 6)]
print(cuadrados)  # [1, 4, 9, 16, 25]

# Con condición (filtrar)
pares = [x for x in range(1, 11) if x % 2 == 0]
print(pares)  # [2, 4, 6, 8, 10]
```

---

## 📦 9. Tuplas

Una tupla es una **colección ordenada e inmutable**.

### Crear Tuplas

```python
# Varios tipos de datos
coordenadas = (10, 20)
colores = ("rojo", "verde", "azul")
mixta = (1, "hola", 3.14)

# Tupla de un elemento (requiere coma)
tupla_un_elemento = (42,)  # ¡La coma es necesaria!

# Sin paréntesis
números = 1, 2, 3

# Convertir a lista
tupla = (1, 2, 3)
lista = list(tupla)
```

### ¿Por qué usar Tuplas?

```
┌─────────────────────────────────────────────────────────────┐
│                    VENTAJAS DE LAS TUPLAS                   │
├─────────────────────────────────────────────────────────────┤
│  ✅ Más rápidas que las listas                             │
│  ✅ Ocupan menos memoria                                   │
│  ✅ Pueden usarse como claves de diccionario               │
│  ✅ Protegen datos que no deben cambiar                    │
│  ✅ Son hashables (si contienen solo hashables)            │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚖️ 10. Comparación: Listas vs Tuplas

| Característica | Lista | Tupla |
|----------------|-------|-------|
| Sintaxis | `[1, 2, 3]` | `(1, 2, 3)` |
| Mutable | ✅ Sí | ❌ No |
| Rendimiento | Más lenta | Más rápida |
| Memoria | Más espacio | Menos espacio |
| Uso típico | Datos que cambian | Datos fijos |

### Ejemplo: Cuándo Usar Tuplas

```python
# Coordenadas (no cambian)
punto = (10, 20)

# Fecha
fecha = (2024, 1, 15)

# Datos de configuración
CONFIG = ("localhost", 8080, True)

# Retornar múltiples valores
def obtener_dimensiones():
    return (1920, 1080)

ancho, alto = obtener_dimensiones()
```

---

## 📤 11. Desempaquetado (Unpacking)

```python
# Listas
x, y, z = [1, 2, 3]
print(x, y, z)  # 1 2 3

# Tuplas
a, b = (10, 20)
print(a, b)  # 10 20

# Con *
primeros, *resto = [1, 2, 3, 4, 5]
print(primeros)  # 1
print(resto)     # [2, 3, 4, 5]

# Intercambiar valores (swap)
a, b = b, a

# Desempaquetado anidado
anidada = [(1, 2), (3, 4)]
for a, b in anidada:
    print(f"a={a}, b={b}")
```

---

## 🔧 12. Funciones Útiles

```python
números = [4, 2, 8, 1, 5]

len(números)      # 5 (longitud)
max(números)      # 8 (máximo)
min(números)      # 1 (mínimo)
sum(números)      # 20 (suma)
sorted(números)   # [1, 2, 4, 5, 8] (ordenada, no modifica)
números.sort()    # Modifica la lista directamente
```

---

## 💻 Ejemplo Integrador: Gestión de Tareas

```python
# ========================================
# Sistema de Gestión de Tareas
# ========================================

tareas = ["Aprender Python", "Hacer ejercicios", "Crear proyecto"]

def mostrar_tareas():
    """Muestra todas las tareas"""
    if not tareas:
        print("No hay tareas")
        return
    print("\nTus tareas:")
    for i, tarea in enumerate(tareas, 1):
        print(f"  {i}. {tarea}")

def añadir_tarea():
    """Añade una nueva tarea"""
    tarea = input("Nueva tarea: ")
    tareas.append(tarea)
    print(f"✓ Añadida: {tarea}")

def completar_tarea():
    """Marca una tarea como completada"""
    mostrar_tareas()
    if tareas:
        num = int(input("Número de tarea completada: ")) - 1
        if 0 <= num < len(tareas):
            tarea = tareas.pop(num)
            print(f"✓ Completada: {tarea}")

def eliminar_tarea():
    """Elimina una tarea"""
    mostrar_tareas()
    if tareas:
        num = int(input("Número de tarea a eliminar: ")) - 1
        if 0 <= num < len(tareas):
            tarea = tareas.pop(num)
            print(f"✗ Eliminada: {tarea}")

# Menú principal
while True:
    print("\n=== GESTOR DE TAREAS ===")
    print("1. Ver tareas")
    print("2. Añadir tarea")
    print("3. Completar tarea")
    print("4. Eliminar tarea")
    print("5. Salir")
    
    opcion = input("Elige opción: ")
    
    if opcion == "1":
        mostrar_tareas()
    elif opcion == "2":
        añadir_tarea()
    elif opcion == "3":
        completar_tarea()
    elif opcion == "4":
        eliminar_tarea()
    elif opcion == "5":
        print("¡Hasta luego!")
        break
```

---

## ❌ Errores Comunes

```python
# ❌ Modificar tupla (causa error)
tupla = (1, 2, 3)
tupla[0] = 10  # TypeError!

# ✅ Convertir a lista, modificar, volver a tupla
tupla = (1, 2, 3)
tupla = tuple(sorted(tupla))

# ❌ Index fuera de rango
lista = [1, 2, 3]
print(lista[10])  # IndexError

# ✅ Verificar primero
if len(lista) > 10:
    print(lista[10])
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Lista de Compras

Crea un programa que:
- Permita añadir productos
- Muestre la lista
- Permita eliminar productos

### Ejercicio 2: Filtrar Números

Dada una lista de números, separa los pares e impares.

### Ejercicio 3: Estadísticas

Calcula la media, mediana y moda de una lista de números.

### Ejercicio 4: Eliminar Duplicados

Dada una lista con duplicados, elimina los repetidos.

### Ejercicio 5: Tupla de Configuración

Crea una tupla con configuración de base de datos:
- host, puerto, base de datos, usuario

### Ejercicio 6: Buscador

Busca un elemento en una lista y devuelve su índice o -1 si no existe.

### Ejercicio 7: Ordenar por Longitud

Ordena una lista de palabras por su longitud.

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Listas: [1, 2, 3] - mutables, más flexibles            │
│  • Tuplas: (1, 2, 3) - inmutables, más eficientes         │
│  • Índices: 0, 1, 2, ... o -1, -2, ...                    │
│  • Slicing: lista[inicio:fin:paso]                        │
│  • append(), insert(), extend() - añadir                  │
│  • pop(), remove(), del - eliminar                        │
│  • sort(), sorted(), reverse() - ordenar                 │
│  • in para buscar, enumerate() para índices              │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Diccionarios](./08_diccionarios/README.md)
