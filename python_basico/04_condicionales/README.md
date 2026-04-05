# Lección 04: Condicionales (if, elif, else)

## 🎯 Objetivos de Aprendizaje

- Comprender la necesidad de los condicionales
- Dominar if, elif y else
- Anidar condicionales
- Usar operadores de comparación y lógicos
- Simplificar condiciones con el operador ternario

---

## 📖 ¿Por qué Necesitamos Condicionales?

Los programas deben **tomar decisiones**. Imagina un cajero automático:

```
¿El usuario tiene saldo suficiente?
    ├─ SÍ → Entregar dinero
    └─ NO → Mostrar mensaje de error
```

Los **condicionales** permiten ejecutar código diferente según las condiciones.

---

## 🔀 1. La Estructura if

La estructura más simple:

```python
if condición:
    # Código que se ejecuta si la condición es True
```

### Ejemplo

```python
edad = 18

if edad >= 18:
    print("Eres mayor de edad")
    print("Puedes votar")

print("Este mensaje SIEMPRE se muestra")
```

**Salida:**
```
Eres mayor de edad
Puedes votar
Este mensaje SIEMPRE se muestra
```

### ⚠️ Importante: La Indentación

En Python, **la indentación (espacios al inicio) define los bloques de código**:

```python
# ✅ CORRECTO
if True:
    print("Dentro del if")
    print("También dentro")

# ❌ INCORRECTO - Causará IndentationError
if True:
print("Causa error")

# ❌ INCORRECTO - Mezcla de espacios
if True:
    print("OK")
  print("Problema")
```

---

## ⚖️ 2. if...else

Cuando necesitas una alternativa:

```python
if condición:
    # Se ejecuta si True
else:
    # Se ejecuta si False
```

### Ejemplo

```python
edad = 15

if edad >= 18:
    print("Puedes entrar al bar")
else:
    print("No puedes entrar, eres menor de edad")
```

---

## 🔀 3. if...elif...else

Para múltiples condiciones:

```python
if condición1:
    # Se ejecuta si condición1 es True
elif condición2:
    # Se ejecuta si condición2 es True
elif condición3:
    # Se ejecuta si condición3 es True
else:
    # Se ejecuta si ninguna condición anterior fue True
```

### Ejemplo: Clasificación de Notas

```python
nota = 85

if nota >= 90:
    print("Excelente - A")
elif nota >= 80:
    print("Muy bien - B")
elif nota >= 70:
    print("Bien - C")
elif nota >= 60:
    print("Suficiente - D")
else:
    print("Insuficiente - F")
```

**Salida:** `Muy bien - B`

### Diagrama de Flujo

```
┌─────────────┐
│ ¿nota >= 90?│
└──────┬──────┘
       │
   ┌───┴───┐
   │ True  │ False
   ▼       ▼
┌───────┐ ┌──────────────┐
│  "A"  │ │ ¿nota >= 80? │
└───────┘ └──────┬───────┘
                 │
             ┌───┴───┐
             │ True  │ False
             ▼       ▼
         ┌───────┐ ┌──────┐
         │  "B"  │ │ ...  │
         └───────┘ └──────┘
```

---

## 🔗 4. Combinando Condiciones

### Con operadores lógicos

```python
edad = 25
tiene_dinero = True

# En lugar de anidar, usamos and
if edad >= 18 and tiene_dinero:
    print("Puedes comprar el producto")
else:
    print("No puedes comprar")
```

### Con or

```python
dia = "sábado"

if dia == "sábado" or dia == "domingo":
    print("¡Es fin de semana!")
else:
    print("Es día laboral")
```

### Con not

```python
esta_bloqueado = False

if not esta_bloqueado:
    print("Puedes acceder al sistema")
else:
    print("Tu cuenta está bloqueada")
```

---

## 🔄 5. Anidamiento

Puedes poner condicionales dentro de condicionales:

```python
edad = 20
tiene_entrada = True

if edad >= 18:
    print("Eres mayor de edad")
    if tiene_entrada:
        print("Puedes entrar al concierto")
    else:
        print("Pero necesitas comprar entrada")
else:
    print("No puedes entrar, eres menor de edad")
```

### ¿Cuándo Anidar vs Combinar?

```python
# ANIDAR cuando necesitas verificar algo adicional
if usuario_existe:
    if contraseña_correcta:
        print("Acceso concedido")

# COMBINAR cuando es una sola condición
if usuario_existe and contraseña_correcta:
    print("Acceso concedido")
```

---

## 🎯 6. Operador Ternario

Para asignaciones simples, puedes usar una forma compacta:

```python
# Sintaxis: valor_si_true if condición else valor_si_false

edad = 20

# Forma tradicional
if edad >= 18:
    categoria = "Adulto"
else:
    categoria = "Menor"

# Forma compacta (operador ternario)
categoria = "Adulto" if edad >= 18 else "Menor"
```

### Más ejemplos

```python
# Par o impar
numero = 7
resultado = "par" if numero % 2 == 0 else "impar"
print(resultado)  # "impar"

# Mayor de dos números
a, b = 10, 20
mayor = a if a > b else b
print(mayor)  # 20

# Descuento
compra = 150
descuento = 10 if compra >= 100 else 0
print(f"Descuento: {descuento}%")
```

---

## 📝 Casos Típicos de Uso

### 1. Validación de Datos

```python
edad = int(input("Ingresa tu edad: "))

if edad < 0:
    print("Error: La edad no puede ser negativa")
elif edad > 150:
    print("Error: La edad no puede ser mayor a 150")
else:
    print(f"Edad válida: {edad} años")
```

### 2. Menú de Opciones

```python
print("\n=== MENÚ ===")
print("1. Nuevo archivo")
print("2. Abrir archivo")
print("3. Guardar")
print("4. Salir")

opcion = input("\nElige una opción: ")

if opcion == "1":
    print("Creando nuevo archivo...")
elif opcion == "2":
    print("Abriendo archivo...")
elif opcion == "3":
    print("Guardando...")
elif opcion == "4":
    print("¡Hasta luego!")
else:
    print("Opción no válida")
```

### 3. Clasificación con Múltiples Criterios

```python
usuario = {
    "nombre": "Ana",
    "edad": 17,
    "es_premium": True
}

if usuario["edad"] >= 18 and usuario["es_premium"]:
    print(f"{usuario['nombre']}, tienes acceso completo")
elif usuario["edad"] >= 18:
    print(f"{usuario['nombre']}, tienes acceso básico")
else:
    print(f"{usuario['nombre']}, eres menor de edad")
```

---

## 💻 Ejemplo Integrador: Sistema de Login

```python
# ========================================
# Sistema de Inicio de Sesión
# ========================================

print("=" * 40)
print("       SISTEMA DE INICIO DE SESIÓN")
print("=" * 40)

# Base de datos simulada
usuarios_registrados = {
    "admin": "1234",
    "usuario1": "password",
    "carlos": "django2024"
}

# Solicitar credenciales
nombre = input("\nUsuario: ")
contraseña = input("Contraseña: ")

# Verificar credenciales
if nombre in usuarios_registrados:
    if usuarios_registrados[nombre] == contraseña:
        print("\n✅ ¡Bienvenido!")
        print(f"   Sesión iniciada como: {nombre}")
    else:
        print("\n❌ Contraseña incorrecta")
        print("   Intenta de nuevo")
else:
    print("\n❌ Usuario no registrado")
    print("   Contacta al administrador")
```

---

## ❌ Errores Comunes

### 1. Usar `=` en lugar de `==`

```python
# ❌ Error lógico
if x = 5:
    print("x es 5")

# ✅ Correcto
if x == 5:
    print("x es 5")
```

### 2. Olvidar los dos puntos

```python
# ❌ SyntaxError
if x > 5
    print(x)

# ✅ Correcto
if x > 5:
    print(x)
```

### 3. Condiciones demasiado complejas

```python
# ❌ Difícil de leer
if (x > 5 and y < 10) or (x == 0 and not z) or w:

# ✅ Más legible
es_valido = (x > 5 and y < 10) or (x == 0 and not z) or w
if es_valido:
    print("Válido")
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Mayor de Dos Números

Pide dos números y muestra cuál es mayor.

```
Ejemplo:
Ingresa el primer número: 10
Ingresa el segundo número: 25
El mayor es: 25
```

### Ejercicio 2: Calculadora de Descuento

Pide el precio de un producto:
- Si es mayor a $100: 10% de descuento
- Si es mayor a $200: 20% de descuento
- Si es menor o igual a $100: Sin descuento

Muestra el precio final.

### Ejercicio 3: Clasificador de Temperatura

Pide una temperatura y clasifica:
- < 0°C: "Muy frío"
- 0-15°C: "Frío"
- 16-25°C: " templado"
- 26-35°C: "Caliente"
- > 35°C: "Muy caliente"

### Ejercicio 4: Aprobado o Reprobado

Pide una calificación (0-100):
- 60+: "Aprobado"
- < 60: "Reprobado"

### Ejercicio 5: Calculadora Simple con Menú

Crea una calculadora con menú:
1. Sumar
2. Restar
3. Multiplicar
4. Dividir

Pide dos números según la opción elegida.

### Ejercicio 6: Determinar el Signo

Pide un número e indica si es positivo, negativo o cero.

### Ejercicio 7: Año Bisiesto

Pide un año e indica si es bisiesto:
- divisible entre 4 Y (no divisible entre 100 OR divisible entre 400)

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • if: Ejecuta código si la condición es True             │
│  • else: Ejecuta código si el if es False                  │
│  • elif: Añade más condiciones                             │
│  • and, or, not: Combinan condiciones                      │
│  • Operador ternario: forma compacta de if/else           │
│  • La indentación ES OBLIGATORIA en Python                 │
│  • Usar == para comparar, = para asignar                   │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Bucles](./05_bucles/README.md)
