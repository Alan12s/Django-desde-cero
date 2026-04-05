# Lección 03: Operadores

## 🎯 Objetivos de Aprendizaje

- Conocer los operadores aritméticos
- Dominar los operadores de comparación
- Entender los operadores lógicos
- Aprender los operadores de asignación
- Aplicar operadores en ejemplos prácticos

---

## 📖 ¿Qué son los Operadores?

Los **operadores** son símbolos que le dicen a Python qué operación realizar. Son como los verbos de las matemáticas: sumar, restar, comparar, etc.

```
       operación
          ↓
    5 + 3 = 8
    ↑   ↑
  operando  operando
```

---

## 🔢 1. Operadores Aritméticos

Realizan cálculos matemáticos.

| Operador | Nombre | Ejemplo | Resultado |
|----------|--------|---------|-----------|
| `+` | Suma | `5 + 3` | `8` |
| `-` | Resta | `5 - 3` | `2` |
| `*` | Multiplicación | `5 * 3` | `15` |
| `/` | División | `5 / 3` | `1.666...` |
| `//` | División entera | `5 // 3` | `1` |
| `%` | Módulo (resto) | `5 % 3` | `2` |
| `**` | Potencia | `5 ** 3` | `125` |

### Ejemplos Prácticos

```python
a, b = 10, 3

print(f"Suma:              {a} + {b} = {a + b}")
print(f"Resta:             {a} - {b} = {a - b}")
print(f"Multiplicación:    {a} * {b} = {a * b}")
print(f"División:          {a} / {b} = {a / b:.2f}")
print(f"División entera:   {a} // {b} = {a // b}")
print(f"Módulo:            {a} % {b} = {a % b}")
print(f"Potencia:          {a} ** {b} = {a ** b}")
```

**Salida:**
```
Suma:              10 + 3 = 13
Resta:             10 - 3 = 7
Multiplicación:    10 * 3 = 30
División:          10 / 3 = 1.67
División entera:   10 // 3 = 3
Módulo:            10 % 3 = 1
Potencia:          10 ** 3 = 1000
```

### Casos de Uso del Módulo (%)

```python
# Determinar si un número es par o impar
numero = 7
if numero % 2 == 0:
    print(f"{numero} es par")
else:
    print(f"{numero} es impar")  # Salida: 7 es impar

# Obtener el último dígito
telefono = 123456789
ultimo_digito = telefono % 10    # 9

# Validar formato (último dígito debe ser 0-9)
ultimo_digito = 123 % 10         # 3
```

---

## ⚖️ 2. Operadores de Comparación

Comparan valores y devuelven `True` o `False`.

| Operador | Significado | Ejemplo | Resultado |
|----------|-------------|---------|-----------|
| `==` | Igual a | `5 == 5` | `True` |
| `!=` | Diferente de | `5 != 3` | `True` |
| `>` | Mayor que | `5 > 3` | `True` |
| `<` | Menor que | `5 < 3` | `False` |
| `>=` | Mayor o igual | `5 >= 5` | `True` |
| `<=` | Menor o igual | `5 <= 3` | `False` |

### Ejemplos Prácticos

```python
edad = 18

print(f"{edad} == 18 → {edad == 18}")    # True
print(f"{edad} != 18 → {edad != 18}")    # False
print(f"{edad} > 18  → {edad > 18}")     # False
print(f"{edad} >= 18 → {edad >= 18}")    # True
print(f"{edad} < 18  → {edad < 18}")     # False
print(f"{edad} <= 18 → {edad <= 18}")    # True
```

### ⚠️ Error Común

```python
# ❌ NO confundir = (asignación) con == (comparación)
x = 5       # Asigna 5 a x
x == 5      # Compara si x es igual a 5

# Esto es un error lógico:
if x = 5:   # ❌ SyntaxError
    print("x es 5")

# Esto es correcto:
if x == 5:  # ✅ Compara
    print("x es 5")
```

---

## 🔗 3. Operadores Lógicos

Combinan condiciones booleanas.

| Operador | Descripción | Tabla de verdad |
|----------|-------------|-----------------|
| `and` | Ambas condiciones deben ser True | True and True = True |
| `or` | Al menos una condición debe ser True | True or False = True |
| `not` | Invierte el valor booleano | not True = False |

### Tablas de Verdad Completas

```
┌─────────────────────────────────────────────────────────────┐
│                        AND                                  │
├───────┬───────┬─────────┐                                  │
│   A   │   B   │ A and B │                                  │
├───────┼───────┼─────────┤                                  │
│ True  │ True  │  True   │                                  │
│ True  │ False │  False  │                                  │
│ False │ True  │  False  │                                  │
│ False │ False │  False  │                                  │
└───────┴───────┴─────────┘

┌─────────────────────────────────────────────────────────────┐
│                         OR                                  │
├───────┬───────┬────────┐                                   │
│   A   │   B   │ A or B │                                   │
├───────┼───────┼────────┤                                   │
│ True  │ True  │  True  │                                   │
│ True  │ False │  True  │                                   │
│ False │ True  │  True  │                                   │
│ False │ False │  False │                                   │
└───────┴───────┴────────┘
```

### Ejemplos Prácticos

```python
edad = 25
tiene_credito = True
esta_bloqueado = False

# ¿Puede acceder?
puede_acceder = edad >= 18 and tiene_credito and not esta_bloqueado
print(f"¿Puede acceder? {puede_acceder}")  # True

# Ejemplo con or
es_fin_de_semana = False
es_día_libre = True

puede_descansar = es_fin_de_semana or es_día_libre
print(f"¿Puede descansar? {puede_descansar}")  # True
```

---

## ➕ 4. Operadores de Asignación

Asignan o modifican valores.

| Operador | Ejemplo | Equivalente |
|----------|---------|-------------|
| `=` | `x = 5` | Asigna 5 a x |
| `+=` | `x += 3` | `x = x + 3` |
| `-=` | `x -= 3` | `x = x - 3` |
| `*=` | `x *= 3` | `x = x * 3` |
| `/=` | `x /= 3` | `x = x / 3` |
| `//=` | `x //= 3` | `x = x // 3` |
| `%=` | `x %= 3` | `x = x % 3` |
| `**=` | `x **= 3` | `x = x ** 3` |

### Ejemplos Prácticos

```python
# Contador
contador = 0
contador += 1   # 1
contador += 1   # 2
contador += 1   # 3
print(contador)  # 3

# Descuento
precio = 100
precio *= 0.8    # Aplicar 20% de descuento → 80.0
print(precio)

# Acumulador
total = 0
total += 10     # 10
total += 20     # 30
total += 30     # 60
print(total)
```

---

## 🔍 5. Operadores de Identidad

| Operador | Descripción |
|----------|-------------|
| `is` | Verifica si dos objetos son el mismo en memoria |
| `is not` | Verifica si dos objetos son diferentes en memoria |

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(f"a == b: {a == b}")      # True (mismo contenido)
print(f"a is b: {a is b}")      # False (objetos diferentes)
print(f"a is c: {a is c}")      # True (mismo objeto)
print(f"a is not b: {a is not b}")  # True
```

---

## 📦 6. Operadores de Pertenencia

| Operador | Descripción |
|----------|-------------|
| `in` | Verifica si un valor está en una secuencia |
| `not in` | Verifica si un valor NO está en una secuencia |

```python
frutas = ["manzana", "pera", "uva"]

print("manzana" in frutas)       # True
print("kiwi" in frutas)         # False
print("kiwi" not in frutas)     # True

texto = "Hola mundo"
print("Hola" in texto)          # True
print("Mundo" in texto)         # False (distingue mayúsculas)
```

---

## 📊 Precedencia de Operadores

Python evalúa en este orden (de mayor a menor prioridad):

| Prioridad | Operador | Descripción |
|-----------|----------|-------------|
| 1 | `()` | Paréntesis |
| 2 | `**` | Potencia |
| 3 | `*`, `/`, `//`, `%` | Multiplicación y división |
| 4 | `+`, `-` | Suma y resta |
| 5 | `==`, `!=`, `<`, `>`, `<=`, `>=` | Comparación |
| 6 | `not` | Negación |
| 7 | `and` | Conjunción |
| 8 | `or` | Disyunción |

### Ejemplos de Precedencia

```python
# Sin paréntesis - sigue la precedencia
resultado = 2 + 3 * 4   # 2 + 12 = 14 (NO 20)
print(resultado)

# Con paréntesis - forzamos el orden
resultado = (2 + 3) * 4  # 5 * 4 = 20
print(resultado)

# Ejemplo complejo
resultado = (10 - 5) * 2 ** 2 / 4 + 1
# Paso 1: 5 * 2 ** 2 / 4 + 1
# Paso 2: 5 * 4 / 4 + 1
# Paso 3: 20 / 4 + 1
# Paso 4: 5 + 1
# Resultado: 6
```

---

## 💻 Ejemplo Integrador: Calculadora de IMC

```python
# ========================================
# Calculadora de Índice de Masa Corporal
# ========================================

print("=" * 50)
print("     CALCULADORA DE ÍNDICE DE MASA CORPORAL")
print("=" * 50)

# Solicitar datos al usuario
peso = float(input("\nIngresa tu peso (kg): "))
altura = float(input("Ingresa tu altura (m): "))

# Calcular IMC
imc = peso / (altura ** 2)

# Mostrar resultado
print(f"\nTu IMC es: {imc:.2f}")

# Clasificación según OMS
print("\nClasificación:")
if imc < 18.5:
    print("  ▸ Bajo peso")
elif imc >= 18.5 and imc < 25:
    print("  ▸ Peso normal")
elif imc >= 25 and imc < 30:
    print("  ▸ Sobrepeso")
else:
    print("  ▸ Obesidad")

# Información adicional
print(f"\nPeso ideal (IMC 21.75): {21.75 * altura ** 2:.1f} kg")
print("=" * 50)
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Calculadora Básica

Crea una calculadora que:
1. Pida dos números
2. Muestre: suma, resta, multiplicación, división y potencia

### Ejercicio 2: Par o Impar

Pide un número e indica si es par o impar usando el operador `%`.

### Ejercicio 3: Validador de Edad

Pide la edad y verifica:
- Si es mayor de edad (18+)
- Si tiene exactamente 18 años
- Si es menor de edad

### Ejercicio 4: Calculadora de Descuento

Una tienda ofrece:
- 10% de descuento si compras +$100
- 20% de descuento si compras +$200
- Sin descuento si compras menos

Pide el monto y muestra el precio final.

### Ejercicio 5: Verificador de Acceso

Crea un sistema que verifique si un usuario puede acceder:
- Debe tener +18 años
- Debe tener membresía activa
- NO debe estar bloqueado

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • Aritméticos: +, -, *, /, //, %, **                      │
│  • Comparación: ==, !=, >, <, >=, <=                       │
│  • Lógicos: and, or, not                                  │
│  • Asignación: =, +=, -=, *=, /=                          │
│  • Identidad: is, is not                                  │
│  • Pertenencia: in, not in                                │
│  • Precedencia: () > ** > */%// > +- > comparación       │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Condicionales](./04_condicionales/README.md)
