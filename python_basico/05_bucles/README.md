# Lección 05: Bucles (Loops)

## 🎯 Objetivos de Aprendizaje

- Comprender la necesidad de los bucles
- Dominar el bucle for
- Dominar el bucle while
- Controlar bucles con break y continue
- Usar else en bucles
- Evitar bucles infinitos

---

## 📖 ¿Por qué Necesitamos Bucles?

Imagina que debes imprimir "Hola" 100 veces. Sin bucles:

```python
print("Hola")
print("Hola")
print("Hola")
# ... 97 líneas más de print("Hola")
```

Los **bucles** resuelven este problema repitiendo código automáticamente:

```python
for i in range(100):
    print("Hola")
```

---

## 🔁 1. El Bucle for

El bucle `for` es ideal cuando **sabes cuántas veces** repetir.

### Sintaxis Básica

```python
for variable in secuencia:
    # código a repetir
```

### Ejemplo Simple

```python
for i in range(5):
    print(f"Iteración número: {i}")
```

**Salida:**
```
Iteración número: 0
Iteración número: 1
Iteración número: 2
Iteración número: 3
Iteración número: 4
```

---

## 📋 2. La Función range()

Genera una secuencia de números.

| Sintaxis | Descripción | Ejemplo |
|----------|-------------|---------|
| `range(fin)` | 0 hasta fin-1 | `range(5)` → 0,1,2,3,4 |
| `range(inicio, fin)` | inicio hasta fin-1 | `range(1,6)` → 1,2,3,4,5 |
| `range(inicio, fin, paso)` | con salto | `range(0,10,2)` → 0,2,4,6,8 |

### Ejemplos

```python
# Del 0 al 4
for i in range(5):
    print(i, end=" ")  # 0 1 2 3 4

print()

# Del 1 al 5
for i in range(1, 6):
    print(i, end=" ")  # 1 2 3 4 5

print()

# Números pares del 0 al 10
for i in range(0, 11, 2):
    print(i, end=" ")  # 0 2 4 6 8 10

print()

# Cuenta regresiva
for i in range(5, 0, -1):
    print(i, end=" ")  # 5 4 3 2 1
```

---

## 📝 3. Iterar sobre Colecciones

### Iterar sobre una Lista

```python
frutas = ["manzana", "pera", "uva", "plátano"]

for fruta in frutas:
    print(f"Me gusta la {fruta}")
```

**Salida:**
```
Me gusta la manzana
Me gusta la pera
Me gusta la uva
Me gusta el plátano
```

### Con enumerate()

Cuando necesitas el **índice junto con el valor**:

```python
frutas = ["manzana", "pera", "uva"]

for índice, fruta in enumerate(frutas):
    print(f"{índice + 1}. {fruta}")
```

**Salida:**
```
1. manzana
2. pera
3. uva
```

### Iterar sobre un Diccionario

```python
capitales = {
    "España": "Madrid",
    "Francia": "París",
    "Italia": "Roma"
}

# Solo claves
print("Países:")
for país in capitales:
    print(f"  - {país}")

print("\nCapitales:")
# Claves y valores
for país, capital in capitales.items():
    print(f"{capital} es la capital de {país}")
```

---

## 🔄 4. El Bucle while

El bucle `while` repite mientras una **condición sea True**.

```python
while condición:
    # código a repetir
```

### Ejemplo Simple

```python
contador = 0

while contador < 5:
    print(f"Contador: {contador}")
    contador += 1  # ¡Importante! Actualizar la condición

print("¡Fin del bucle!")
```

**Salida:**
```
Contador: 0
Contador: 1
Contador: 2
Contador: 3
Contador: 4
¡Fin del bucle!
```

### Cuando Usar while vs for

```
┌─────────────────────────────────────────────────────────────┐
│                    ¿CUÁNDO USAR CADA UNO?                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  for                               while                   │
│  ───                               ─────                   │
│  • Conoces las iteraciones         • No sabes cuándo termina│
│  • Recorrer colecciones            • Esperando una condición │
│  • range() o enumerate()           • Menú interactivo        │
│                                                             │
│  "Repetir 10 veces"                "Repetir hasta que        │
│                                     el usuario salga"       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛑 5. Control de Bucles

### break - Salir del Bucle

```python
for número in range(1, 101):
    if número == 10:
        print("¡Encontré el 10!")
        break  # Sale del bucle inmediatamente
    print(número)

print("Bucle terminado")
```

**Salida:**
```
1
2
3
4
5
6
7
8
9
¡Encontré el 10!
Bucle terminado
```

### continue - Saltar a la Siguiente Iteración

```python
for número in range(1, 6):
    if número == 3:
        continue  # Salta el resto del código y pasa a la siguiente
    print(número)

print("Bucle terminado")
```

**Salida:**
```
1
2
4
5
Bucle terminado
```

### else en Bucles

El bloque `else` se ejecuta cuando el bucle **termina normalmente** (sin break):

```python
# Bucle que completa todas las iteraciones
for número in range(1, 4):
    print(número)
else:
    print("Bucle completado sin interrupciones")
```

**Salida:**
```
1
2
3
Bucle completado sin interrupciones
```

### Ejemplo Práctico: Búsqueda

```python
números = [1, 3, 5, 7, 9]
objetivo = 6

for número in números:
    if número == objetivo:
        print(f"¡Encontrado: {objetivo}!")
        break
else:
    print(f"{objetivo} no está en la lista")
```

---

## ⚠️ 6. Bucle Infinito y Cómo Evitarlo

Un bucle infinito ocurre cuando la condición **nunca se vuelve False**.

### ❌ ¡PELIGRO! Bucle Infinito

```python
# Ejemplo 1: Condición siempre True
while True:
    print("¡Ayuda, no puedo parar!")

# Ejemplo 2: La variable no cambia
contador = 0
while contador < 10:
    print(contador)
    # ¡Olvidaste incrementar!
    # contador += 1  <-- Esto falta
```

### ✅ Solución

```python
# Ejemplo corregido
contador = 0
while contador < 10:
    print(contador)
    contador += 1  # ¡Importante!
```

### Ejemplo: Menú Interactivo

```python
while True:
    print("\n=== MENÚ ===")
    print("1. Saludar")
    print("2. Despedirse")
    print("3. Salir")
    
    opcion = input("Elige opción: ")
    
    if opcion == "1":
        print("¡Hola! 👋")
    elif opcion == "2":
        print("¡Adiós! 👋")
    elif opcion == "3":
        print("¡Hasta luego!")
        break  # Sale del bucle
    else:
        print("Opción no válida")
```

---

## 📊 7. Bucles Anidados

Puedes poner un bucle dentro de otro:

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(f"({i}, {j})", end=" ")
    print()  # Salto de línea al final de cada fila
```

**Salida:**
```
(1, 1) (1, 2) (1, 3)
(2, 1) (2, 2) (2, 3)
(3, 1) (3, 2) (3, 3)
```

### Ejemplo: Tabla de Multiplicar

```python
print("=== TABLA DE MULTIPLICAR DEL 5 ===")

for i in range(1, 11):
    resultado = 5 * i
    print(f"5 × {i} = {resultado}")
```

---

## 💻 Ejemplo Integrador: Gestión de Tareas

```python
# ========================================
# Sistema de Gestión de Tareas
# ========================================

tareas = []

while True:
    print("\n=== GESTOR DE TAREAS ===")
    print("1. Añadir tarea")
    print("2. Ver tareas")
    print("3. Completar tarea")
    print("4. Eliminar tarea")
    print("5. Salir")
    
    opcion = input("\nElige una opción: ")
    
    if opcion == "1":
        tarea = input("Nueva tarea: ")
        tareas.append(tarea)
        print(f"✓ Tarea '{tarea}' añadida")
    
    elif opcion == "2":
        if not tareas:
            print("No hay tareas pendientes")
        else:
            print("\nTus tareas:")
            for i, tarea in enumerate(tareas, 1):
                print(f"  {i}. {tarea}")
    
    elif opcion == "3":
        if not tareas:
            print("No hay tareas para completar")
        else:
            ver_tareas()
            num = int(input("Número de tarea a completar: "))
            if 1 <= num <= len(tareas):
                tarea = tareas.pop(num - 1)
                print(f"✓ Tarea '{tarea}' completada")
    
    elif opcion == "4":
        if not tareas:
            print("No hay tareas para eliminar")
        else:
            ver_tareas()
            num = int(input("Número de tarea a eliminar: "))
            if 1 <= num <= len(tareas):
                tarea = tareas.pop(num - 1)
                print(f"✗ Tarea '{tarea}' eliminada")
    
    elif opcion == "5":
        print("¡Hasta luego!")
        break
    
    else:
        print("Opción no válida")
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Números del 1 al 10

Usa un bucle for para imprimir los números del 1 al 10.

### Ejercicio 2: Tabla de Multiplicar

Pide un número y muestra su tabla de multiplicar del 1 al 10.

```
Ejemplo:输入 5
5 × 1 = 5
5 × 2 = 10
...
5 × 10 = 50
```

### Ejercicio 3: Suma de Números

Pide números al usuario hasta que ingrese 0, luego muestra la suma.

### Ejercicio 4: Contador de Vocales

Pide una palabra y cuenta cuántas vocales tiene.

### Ejercicio 5: Factorial

Calcula el factorial de un número (n! = n × (n-1) × ... × 1).

### Ejercicio 6: Números Primos

Pide un número e indica si es primo o no.

### Ejercicio 7: Pirámide de Asteriscos

Imprime una pirámide:
```
*
**
***
****
*****
```

### Ejercicio 8: Adivina el Número

Crea un juego donde:
1. La computadora genera un número aleatorio (1-100)
2. El usuario intenta adivinar
3. La computadora dice "mayor" o "menor"
4. Continúa hasta acertar

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • for: Cuando conoces las iteraciones                     │
│  • while: Cuando no sabes cuándo termina                  │
│  • range(): Genera secuencias de números                  │
│  • enumerate(): Índice y valor juntos                     │
│  • break: Sale del bucle inmediatamente                   │
│  • continue: Salta a la siguiente iteración              │
│  • else en bucles: Se ejecuta si NO hubo break            │
│  • ¡Cuidado con los bucles infinitos!                     │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Funciones](./06_funciones/README.md)
