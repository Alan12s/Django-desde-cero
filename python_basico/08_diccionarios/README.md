# Lección 08: Diccionarios

## 🎯 Objetivos de Aprendizaje

- Comprender qué son los diccionarios
- Crear y manipular diccionarios
- Acceder y modificar valores
- Usar métodos de diccionarios
- Iterar sobre diccionarios
- Anidar diccionarios y listas

---

## 📖 ¿Qué es un Diccionario?

Imagina un **diccionario real** (el de palabras). Buscas una palabra y encuentras su definición. Los diccionarios en Python funcionan igual: buscas una **clave** y obtienes un **valor**.

```
┌─────────────────────────────────────────────────────────────┐
│                    DICCIONARIO                              │
│  ┌─────────────┬──────────────────┐                        │
│  │   CLAVE     │      VALOR        │                        │
│  ├─────────────┼──────────────────┤                        │
│  │  "nombre"   │  "María García"   │                        │
│  │  "edad"     │       28          │                        │
│  │  "ciudad"   │    "Madrid"      │                        │
│  └─────────────┴──────────────────┘                        │
│                                                             │
│  Busca "nombre"  →  Obtienes "María García"                │
└─────────────────────────────────────────────────────────────┘
```

### Características Clave

- **Clave**: Debe ser única e inmutable (strings, números, tuplas)
- **Valor**: Puede ser cualquier tipo de dato
- **No tienen orden** (en versiones antiguas de Python)
- **Son mutables**: Puedes añadir, modificar, eliminar

---

## 📝 1. Crear Diccionarios

```python
# Diccionario vacío
diccionario = {}
diccionario = dict()

# Con datos iniciales
usuario = {
    "nombre": "María García",
    "edad": 28,
    "ciudad": "Madrid"
}

# Usando dict()
otro_usuario = dict(nombre="Carlos", edad=30)

# De una lista de tuplas
pares = [("a", 1), ("b", 2)]
diccionario = dict(pares)
```

---

## 🎯 2. Acceder a Elementos

```python
usuario = {
    "nombre": "María García",
    "edad": 28,
    "ciudad": "Madrid"
}

# Acceder por clave
print(usuario["nombre"])    # "María García"
print(usuario["edad"])      # 28

# get() - más seguro
print(usuario.get("nombre"))              # "María García"
print(usuario.get("profesion"))            # None (no error)
print(usuario.get("profesion", "No info")) # "No info" (valor por defecto)
```

### ⚠️ Error al Acceder

```python
# ❌ Causa error si la clave no existe
print(usuario["profesion"])  # KeyError: 'profesion'

# ✅ Solución con get()
print(usuario.get("profesion", "No disponible"))
```

---

## ✏️ 3. Modificar Diccionarios

```python
usuario = {"nombre": "María", "edad": 28}

# Añadir nuevo par clave-valor
usuario["ciudad"] = "Madrid"
print(usuario)  # {'nombre': 'María', 'edad': 28, 'ciudad': 'Madrid'}

# Modificar valor existente
usuario["edad"] = 29
print(usuario)  # {'nombre': 'María', 'edad': 29, 'ciudad': 'Madrid'}

# Añadir múltiples valores
usuario.update({"profesion": "Ingeniera", "telefono": "123-456-789"})
print(usuario)
```

---

## 🗑️ 4. Eliminar Elementos

```python
usuario = {"nombre": "María", "edad": 28, "ciudad": "Madrid"}

# Por clave - del
del usuario["ciudad"]
print(usuario)  # {'nombre': 'María', 'edad': 28}

# Por clave - pop() (devuelve el valor)
edad = usuario.pop("edad")
print(edad)     # 28
print(usuario)  # {'nombre': 'María'}

# Eliminar todo
usuario.clear()
print(usuario)  # {}
```

---

## 🔧 5. Métodos de Diccionarios

| Método | Descripción | Ejemplo |
|--------|-------------|---------|
| `get(clave)` | Obtiene valor, None si no existe | `d.get("x")` |
| `keys()` | Devuelve todas las claves | `d.keys()` |
| `values()` | Devuelve todos los valores | `d.values()` |
| `items()` | Devuelve pares (clave, valor) | `d.items()` |
| `pop(clave)` | Elimina y devuelve valor | `d.pop("x")` |
| `update(dic)` | Añade pares de otro dic | `d.update({"x": 1})` |
| `copy()` | Devuelve una copia | `d.copy()` |
| `setdefault()` | Obtiene o crea valor | `d.setdefault("x", 0)` |

### Ejemplos de Métodos

```python
usuario = {"nombre": "María", "edad": 28, "ciudad": "Madrid"}

# keys(), values(), items()
print(usuario.keys())    # dict_keys(['nombre', 'edad', 'ciudad'])
print(usuario.values())   # dict_values(['María', 28, 'Madrid'])
print(usuario.items())    # dict_items([('nombre', 'María'), ...])

# Iterar
for clave in usuario.keys():
    print(clave)

for valor in usuario.values():
    print(valor)

for clave, valor in usuario.items():
    print(f"{clave}: {valor}")
```

---

## 🔍 6. Buscar en Diccionarios

```python
usuario = {"nombre": "María", "edad": 28, "ciudad": "Madrid"}

# ¿Existe la clave?
print("nombre" in usuario)       # True
print("profesion" in usuario)   # False

# Longitud
print(len(usuario))  # 3
```

---

## 📊 7. Diccionarios con Valores Complejos

### Lista dentro de diccionario

```python
curso = {
    "nombre": "Python Básico",
    "duracion": "4 semanas",
    "temas": ["Variables", "Condicionales", "Bucles", "Funciones"]
}

print(curso["temas"])           # ['Variables', 'Condicionales', 'Bucles', 'Funciones']
print(curso["temas"][0])        # 'Variables'
```

### Diccionario dentro de diccionario

```python
usuarios = {
    "usuario1": {"nombre": "María", "edad": 28},
    "usuario2": {"nombre": "Carlos", "edad": 35}
}

print(usuarios["usuario1"]["nombre"])  # "María"
```

---

## 🔄 8. Iterar sobre Diccionarios

```python
usuario = {"nombre": "María", "edad": 28, "ciudad": "Madrid"}

# Solo claves (forma más común)
for clave in usuario:
    print(clave)

# Con keys()
for clave in usuario.keys():
    print(f"Clave: {clave}")

# Con values()
for valor in usuario.values():
    print(f"Valor: {valor}")

# Con items() (clave y valor)
for clave, valor in usuario.items():
    print(f"{clave} → {valor}")
```

### Ejemplo Práctico

```python
notas = {
    "Matemáticas": 85,
    "Física": 90,
    "Química": 78,
    "Historia": 92
}

# Calcular promedio
total = sum(notas.values())
cantidad = len(notas)
promedio = total / cantidad
print(f"Promedio: {promedio:.2f}")

# Mostrar aprobadas (nota >= 70)
print("\nAsignaturas aprobadas:")
for materia, nota in notas.items():
    if nota >= 70:
        print(f"  {materia}: {nota}")
```

---

## 📋 9. Diccionarios desde Listas

```python
# Lista de tuplas a diccionario
pares = [("a", 1), ("b", 2), ("c", 3)]
diccionario = dict(pares)
print(diccionario)  # {'a': 1, 'b': 2, 'c': 3}

# Dos listas a diccionario
claves = ["nombre", "edad", "ciudad"]
valores = ["María", 28, "Madrid"]
diccionario = dict(zip(claves, valores))
print(diccionario)  # {'nombre': 'María', 'edad': 28, 'ciudad': 'Madrid'}
```

### Comprensión de Diccionarios

```python
# Números al cuadrado
cuadrados = {x: x**2 for x in range(1, 6)}
print(cuadrados)  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# Filtrar
notas = {"Ana": 85, "Carlos": 55, "María": 92, "Pedro": 48}
aprobados = {nombre: nota for nombre, nota in notas.items() if nota >= 70}
print(aprobados)  # {'Ana': 85, 'María': 92}
```

---

## 💻 Ejemplo Integrador: Agenda de Contactos

```python
# ========================================
# Agenda de Contactos
# ========================================

agenda = {}

def mostrar_menu():
    """Muestra el menú principal"""
    print("\n=== AGENDA DE CONTACTOS ===")
    print("1. Añadir contacto")
    print("2. Buscar contacto")
    print("3. Ver todos los contactos")
    print("4. Eliminar contacto")
    print("5. Salir")

def añadir_contacto():
    """Añade un nuevo contacto"""
    nombre = input("Nombre: ")
    if nombre in agenda:
        print("Este contacto ya existe")
        return
    
    telefono = input("Teléfono: ")
    email = input("Email: ")
    
    agenda[nombre] = {
        "teléfono": telefono,
        "email": email
    }
    print(f"✓ Contacto '{nombre}' añadido")

def buscar_contacto():
    """Busca un contacto por nombre"""
    nombre = input("Nombre a buscar: ")
    if nombre in agenda:
        print(f"\n=== {nombre} ===")
        print(f"Teléfono: {agenda[nombre]['teléfono']}")
        print(f"Email: {agenda[nombre]['email']}")
    else:
        print(f"No se encontró el contacto '{nombre}'")

def ver_contactos():
    """Muestra todos los contactos"""
    if not agenda:
        print("La agenda está vacía")
        return
    
    print("\n=== TODOS LOS CONTACTOS ===")
    for nombre, info in agenda.items():
        print(f"\n{nombre}:")
        print(f"  Teléfono: {info['teléfono']}")
        print(f"  Email: {info['email']}")

def eliminar_contacto():
    """Elimina un contacto"""
    nombre = input("Nombre del contacto a eliminar: ")
    if nombre in agenda:
        confirmacion = input(f"¿Eliminar a {nombre}? (s/n): ")
        if confirmacion.lower() == "s":
            agenda.pop(nombre)
            print(f"✓ Contacto '{nombre}' eliminado")
    else:
        print(f"No se encontró el contacto '{nombre}'")

# Menú principal
while True:
    mostrar_menu()
    opcion = input("\nElige opción: ")
    
    if opcion == "1":
        añadir_contacto()
    elif opcion == "2":
        buscar_contacto()
    elif opcion == "3":
        ver_contactos()
    elif opcion == "4":
        eliminar_contacto()
    elif opcion == "5":
        print("¡Hasta luego!")
        break
    else:
        print("Opción no válida")
```

---

## ❌ Errores Comunes

```python
# ❌ Usar clave inexistente
dic = {"a": 1}
print(dic["b"])  # KeyError

# ✅ Usar get()
print(dic.get("b"))            # None
print(dic.get("b", "No existe"))  # "No existe"

# ❌ Claves duplicadas (se sobrescriben)
dic = {"a": 1, "a": 2}
print(dic)  # {'a': 2}

# ❌ Claves mutables (listas como claves)
dic = {[1, 2]: "valor"}  # TypeError: unhashable type: 'list'

# ✅ Tuplas como claves (son inmutables)
dic = {(1, 2): "valor"}
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Inventario

Crea un inventario de productos con nombre, precio y cantidad.

### Ejercicio 2: Traductor

Crea un diccionario español-inglés y permite traducir palabras.

### Ejercicio 3: Contador de Palabras

Cuenta las veces que aparece cada palabra en un texto.

### Ejercicio 4: Agenda Mejorada

Mejora el ejemplo de agenda con más campos y funcionalidades.

### Ejercicio 5: Estadísticas de Estudiantes

Usando un diccionario, calcula:
- Promedio general
- Mejor estudiante
- Estudiantes aprobados

### Ejercicio 6: Registro de Temperaturas

Registra temperaturas por ciudad y calcula promedios.

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Diccionarios: {"clave": "valor"}                       │
│  • Claves: únicas e inmutables                            │
│  • Acceso: d["clave"] o d.get("clave")                   │
│  • Métodos: keys(), values(), items()                     │
│  • Iterar: for clave, valor in d.items()                 │
│  • Anidar: {"a": {"b": "c"}}                             │
│  • Comprensión: {k: v for k, v in d.items()}             │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Manejo de Excepciones](./09_excepciones/README.md)
