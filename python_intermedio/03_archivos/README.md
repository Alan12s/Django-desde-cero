# Lección 03: Manejo de Archivos

## 🎯 Objetivos de Aprendizaje

- Abrir y cerrar archivos
- Leer archivos de texto
- Escribir en archivos
- Trabajar con archivos CSV y JSON
- Usar el módulo os para manipular archivos

---

## 📖 ¿Por qué Trabajar con Archivos?

Los programas necesitan **guardar datos** para que persistan después de cerrarlos. Los archivos permiten:

- Guardar configuraciones
- Almacenar datos de usuarios
- Registrar logs
- Compartir información

```
┌─────────────────────────────────────────────────────────────┐
│                    ARCHIVOS EN PYTHON                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   PROGRAMA ──escribir──→ ARCHIVO                          │
│   PROGRAMA ←──leer────── ARCHIVO                          │
│                                                             │
│   Tipos comunes:                                            │
│   • .txt - Texto plano                                     │
│   • .csv - Valores separados por comas                    │
│   • .json - Datos estructurados                           │
│   • .log - Registros de eventos                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📂 1. Abrir y Cerrar Archivos

### Sintaxis Básica

```python
# Forma tradicional
archivo = open("ruta/del/archivo.txt", "modo")
# ... trabajar con el archivo ...
archivo.close()

# Forma recomendada (with)
with open("ruta/del/archivo.txt", "modo") as archivo:
    # trabajar con el archivo
# El archivo se cierra automáticamente
```

### Modos de Apertura

| Modo | Descripción |
|------|-------------|
| `'r'` | Solo lectura (default) |
| `'w'` | Solo escritura (sobrescribe) |
| `'a'` | Añadir al final |
| `'x'` | Crear archivo (error si existe) |
| `'r+'` | Leer y escribir |
| `'b'` | Modo binario (añadir a cualquier modo) |

```
┌─────────────────────────────────────────────────────────────┐
│  MODOS DE APERTURA                                        │
├──────────────────┬──────────────────────────────────────────┤
│  r  (read)      │ Solo lectura, archivo debe existir      │
│  w  (write)     │ Escritura, crea archivo o sobrescribe   │
│  a  (append)    │ Añadir al final, crea si no existe      │
│  x  (create)    │ Crear archivo, falla si ya existe       │
├──────────────────┼──────────────────────────────────────────┤
│  t  (text)      │ Modo texto (default)                   │
│  b  (binary)    │ Modo binario (imágenes, etc.)          │
└──────────────────┴──────────────────────────────────────────┘
```

---

## 📖 2. Leer Archivos

### Leer Todo el Contenido

```python
with open("archivo.txt", "r") as archivo:
    contenido = archivo.read()
    print(contenido)
```

### Leer Línea por Línea

```python
with open("archivo.txt", "r") as archivo:
    for linea in archivo:
        print(linea.strip())  # strip() elimina saltos de línea
```

### Leer Líneas en Lista

```python
with open("archivo.txt", "r") as archivo:
    lineas = archivo.readlines()
    for i, linea in enumerate(lineas, 1):
        print(f"{i}. {linea.strip()}")
```

### Leer una Línea Específica

```python
with open("archivo.txt", "r") as archivo:
    lineas = archivo.readlines()
    print(lineas[0])  # Primera línea
    print(lineas[-1]) # Última línea
```

---

## ✏️ 3. Escribir Archivos

### Escribir (sobrescribe)

```python
contenido = """Línea 1
Línea 2
Línea 3"""

with open("nuevo_archivo.txt", "w") as archivo:
    archivo.write(contenido)
```

### Añadir al Final

```python
with open("archivo_existente.txt", "a") as archivo:
    archivo.write("\nNueva línea añadida")
```

### Escribir Múltiples Líneas

```python
lineas = ["Línea 1", "Línea 2", "Línea 3"]

with open("archivo.txt", "w") as archivo:
    for linea in lineas:
        archivo.write(linea + "\n")

# O usar writelines
with open("archivo.txt", "w") as archivo:
    archivo.writelines(linea + "\n" for linea in lineas)
```

---

## 📊 4. Archivos CSV

CSV = **Comma Separated Values** (valores separados por comas)

### Leer CSV

```python
import csv

with open("datos.csv", "r") as archivo:
    lector = csv.reader(archivo)
    for fila in lector:
        print(fila)

# Con encabezado
with open("datos.csv", "r") as archivo:
    lector = csv.DictReader(archivo)
    for fila in lector:
        print(fila['nombre'], fila['edad'])
```

### Escribir CSV

```python
import csv

datos = [
    ["Nombre", "Edad", "Ciudad"],
    ["María", 28, "Madrid"],
    ["Carlos", 35, "Barcelona"],
    ["Ana", 42, "Valencia"]
]

with open("nuevo_datos.csv", "w", newline="") as archivo:
    escritor = csv.writer(archivo)
    escritor.writerows(datos)

# Con DictWriter
datos = [
    {"nombre": "María", "edad": 28, "ciudad": "Madrid"},
    {"nombre": "Carlos", "edad": 35, "ciudad": "Barcelona"}
]

with open("nuevo_datos.csv", "w", newline="") as archivo:
    campos = ["nombre", "edad", "ciudad"]
    escritor = csv.DictWriter(archivo, fieldnames=campos)
    escritor.writeheader()
    escritor.writerows(datos)
```

### Ejemplo de archivo CSV

```csv
Nombre,Edad,Ciudad
María,28,Madrid
Carlos,35,Barcelona
Ana,42,Valencia
```

---

## 📋 5. Archivos JSON

JSON = **JavaScript Object Notation** - Formato estándar para datos estructurados.

### Leer JSON

```python
import json

# Desde archivo
with open("datos.json", "r") as archivo:
    datos = json.load(archivo)
    print(datos)

# Desde string
json_string = '{"nombre": "María", "edad": 28}'
datos = json.loads(json_string)
print(datos)
```

### Escribir JSON

```python
import json

datos = {
    "nombre": "María García",
    "edad": 28,
    "ciudad": "Madrid",
    "intereses": ["Python", "Django", "Música"]
}

# A archivo
with open("datos.json", "w") as archivo:
    json.dump(datos, archivo, indent=4)

# A string
json_string = json.dumps(datos, indent=4)
print(json_string)
```

### Opciones de indent

```python
# Sin indentación (más compacto)
json.dumps(datos)  # {"nombre": "María", "edad": 28}

# Con indentación (más legible)
json.dumps(datos, indent=4)
```

### Ejemplo de JSON

```json
{
    "usuarios": [
        {
            "nombre": "María García",
            "edad": 28,
            "roles": ["admin", "editor"]
        },
        {
            "nombre": "Carlos López",
            "edad": 35,
            "roles": ["usuario"]
        }
    ]
}
```

---

## 📁 6. Módulo os

El módulo `os` permite interactuar con el sistema de archivos.

### Operaciones Básicas

```python
import os

# Directorio actual
print(os.getcwd())  # /home/usuario/proyectos

# Listar archivos
print(os.listdir("."))  # ['archivo1.txt', 'carpeta2', ...]

# Crear carpeta
os.mkdir("nueva_carpeta")

# Eliminar carpeta (vacía)
os.rmdir("carpeta_vacia")

# Crear ruta
ruta = os.path.join("carpeta", "subcarpeta", "archivo.txt")
print(ruta)  # carpeta/subcarpeta/archivo.txt
```

### Verificar Existencias

```python
import os

# ¿Existe el archivo?
os.path.exists("archivo.txt")  # True/False

# ¿Es archivo?
os.path.isfile("archivo.txt")  # True/False

# ¿Es carpeta?
os.path.isdir("carpeta")  # True/False
```

### Rutas Absolutas y Relativas

```python
import os

# Ruta absoluta
ruta_absoluta = os.path.abspath("archivo.txt")
print(ruta_absoluta)  # /home/usuario/proyectos/archivo.txt

# Directorio de un archivo
directorio = os.path.dirname(ruta_absoluta)
print(directorio)  # /home/usuario/proyectos

# Nombre del archivo
nombre = os.path.basename(ruta_absoluta)
print(nombre)  # archivo.txt
```

### Eliminar y Renombrar

```python
import os

# Renombrar
os.rename("viejo.txt", "nuevo.txt")

# Eliminar archivo
os.remove("archivo.txt")

# Recorrer árbol de directorios
for carpeta, subcarpetas, archivos in os.walk("."):
    print(f"Carpeta: {carpeta}")
    print(f"  Subcarpetas: {subcarpetas}")
    print(f"  Archivos: {archivos}")
```

---

## 💻 Ejemplo Integrador: Agenda con Persistencia

```python
# ========================================
# Agenda de Contactos con Persistencia
# ========================================

import json
import os

ARCHIVO = "agenda.json"

class Agenda:
    def __init__(self):
        self.contactos = {}
        self.cargar()
    
    def cargar(self):
        """Carga contactos desde archivo JSON"""
        if os.path.exists(ARCHIVO):
            with open(ARCHIVO, "r") as f:
                self.contactos = json.load(f)
            print(f"Cargados {len(self.contactos)} contactos")
        else:
            print("No existe agenda previa")
    
    def guardar(self):
        """Guarda contactos en archivo JSON"""
        with open(ARCHIVO, "w") as f:
            json.dump(self.contactos, f, indent=4)
        print("Agenda guardada correctamente")
    
    def añadir(self, nombre, telefono, email):
        """Añade un nuevo contacto"""
        self.contactos[nombre] = {
            "telefono": telefono,
            "email": email
        }
        self.guardar()
        print(f"✓ Contacto '{nombre}' añadido")
    
    def buscar(self, nombre):
        """Busca un contacto"""
        if nombre in self.contactos:
            info = self.contactos[nombre]
            print(f"\n{nombre}:")
            print(f"  Teléfono: {info['telefono']}")
            print(f"  Email: {info['email']}")
        else:
            print(f"No se encontró '{nombre}'")
    
    def listar(self):
        """Lista todos los contactos"""
        if not self.contactos:
            print("La agenda está vacía")
            return
        
        print(f"\n{'='*40}")
        print(f"  AGENDA ({len(self.contactos)} contactos)")
        print(f"{'='*40}")
        for nombre, info in self.contactos.items():
            print(f"\n{nombre}:")
            print(f"  Tel: {info['telefono']}")
            print(f"  Email: {info['email']}")
    
    def eliminar(self, nombre):
        """Elimina un contacto"""
        if nombre in self.contactos:
            del self.contactos[nombre]
            self.guardar()
            print(f"✓ Contacto '{nombre}' eliminado")
        else:
            print(f"No se encontró '{nombre}'")


def menu():
    agenda = Agenda()
    
    while True:
        print("\n=== AGENDA DE CONTACTOS ===")
        print("1. Añadir contacto")
        print("2. Buscar contacto")
        print("3. Ver todos")
        print("4. Eliminar contacto")
        print("5. Salir")
        
        opcion = input("\nElige opción: ")
        
        if opcion == "1":
            nombre = input("Nombre: ")
            telefono = input("Teléfono: ")
            email = input("Email: ")
            agenda.añadir(nombre, telefono, email)
        elif opcion == "2":
            nombre = input("Nombre a buscar: ")
            agenda.buscar(nombre)
        elif opcion == "3":
            agenda.listar()
        elif opcion == "4":
            nombre = input("Nombre a eliminar: ")
            agenda.eliminar(nombre)
        elif opcion == "5":
            print("¡Hasta luego!")
            break

if __name__ == "__main__":
    menu()
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Contador de Palabras

Lee un archivo de texto y cuenta:
- Total de palabras
- Frecuencia de cada palabra

### Ejercicio 2: Registro de Temperatura

Guarda temperaturas diarias en CSV:
- Fecha y temperatura
- Lee y muestra promedio semanal

### Ejercicio 3: Lista de Tareas con JSON

Crea una lista de tareas persistente con JSON.

### Ejercicio 4: Copia de Seguridad

Crea un programa que copie archivos de una carpeta a otra.

### Ejercicio 5: Buscador en Archivos

Busca un texto en todos los archivos .txt de una carpeta.

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • open() / with open() para abrir archivos               │
│  • Modos: r, w, a, r+, b                                │
│  • read(), readline(), readlines() para leer              │
│  • write(), writelines() para escribir                    │
│  • csv: csv.reader(), csv.writer()                        │
│  • json: json.load(), json.dump()                         │
│  • os: mkdir, remove, rename, path                        │
│  • with open() cierra automáticamente                    │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Entornos Virtuales](./04_entornos_virtuales/README.md)
