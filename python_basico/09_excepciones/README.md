# Lección 09: Manejo de Excepciones

## 🎯 Objetivos de Aprendizaje

- Comprender qué son las excepciones
- Manejar errores con try/except
- Usar else y finally
- Crear excepciones personalizadas
- Buenas prácticas en manejo de errores

---

## 📖 ¿Qué es una Excepción?

Una **excepción** es un evento que ocurre durante la ejecución de un programa y que **interrumpe el flujo normal** del código. Cuando esto sucede, Python genera un objeto de excepción.

```
┌─────────────────────────────────────────────────────────────┐
│               FLUJO NORMAL vs EXCEPCIÓN                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SIN EXCEPCIÓN          │       CON EXCEPCIÓN              │
│  ─────────────          │       ─────────────              │
│  inicio ──→ proceso ──→ fin        │                      │
│                                     ▼                      │
│                          ┌──────────────────┐              │
│                          │      ERROR!       │              │
│                          │  (se interrumpe)  │              │
│                          └──────────────────┘              │
│                                                             │
│  El programa termina              El programa CRASHEA      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Errores Comunes en Python

```python
# ZeroDivisionError
10 / 0  # No se puede dividir entre cero

# TypeError
"hola" + 5  # No se puede sumar string con número

# ValueError
int("abc")  # No se puede convertir "abc" a número

# IndexError
lista = [1, 2, 3]
lista[10]  # Índice fuera de rango

# KeyError
dic = {"a": 1}
dic["b"]  # Clave no existe

# FileNotFoundError
open("archivo_inexistente.txt")  # El archivo no existe
```

---

## 🛡️ 1. try/except: Manejo Básico

La estructura básica para capturar excepciones:

```python
try:
    # Código que PUEDE lanzar una excepción
    resultado = 10 / 0
except:
    # Código que se ejecuta SI hay una excepción
    print("Ocurrió un error")
```

### Ejemplo Práctico

```python
try:
    numero = int(input("Ingresa un número: "))
    print(f"El número es: {numero}")
except:
    print("Error: Debes ingresar un número válido")
```

**Si el usuario ingresa "abc":**
```
Error: Debes ingresar un número válido
```

### Especificar el Tipo de Error

```python
try:
    numero = int(input("Ingresa un número: "))
    resultado = 10 / numero
    print(f"10 / {numero} = {resultado}")
except ValueError:
    print("Error: Debes ingresar un número válido")
except ZeroDivisionError:
    print("Error: No puedes dividir entre cero")
```

---

## 📋 2. try/except/else

El bloque `else` se ejecuta **solo si NO hubo excepción**.

```python
try:
    numero = int(input("Ingresa un número: "))
    resultado = 10 / numero
except ValueError:
    print("Error: Debes ingresar un número válido")
except ZeroDivisionError:
    print("Error: No puedes dividir entre cero")
else:
    # Solo se ejecuta si NO hubo error
    print(f"Resultado: {resultado}")
    print("¡Cálculo completado exitosamente!")
```

---

## 🧹 3. try/except/finally

El bloque `finally` se ejecuta **siempre**, Haya o no excepción.

```python
try:
    archivo = open("datos.txt", "r")
    contenido = archivo.read()
except FileNotFoundError:
    print("El archivo no existe")
else:
    print("Archivo leído correctamente")
    print(contenido)
finally:
    # Siempre se ejecuta, incluso si hay error
    print("Limpiando recursos...")
    if 'archivo' in locals():
        archivo.close()
```

### Caso de Uso: Conexión a Base de Datos

```python
try:
    conexion = conectar_base_datos()
    datos = conexion.consulta("SELECT * FROM usuarios")
except ErrorDeConexion:
    print("No se pudo conectar a la base de datos")
finally:
    # Siempre cerrar la conexión
    if conexion:
        conexion.close()
```

---

## 📝 4. Capturar Múltiples Excepciones

### Opción 1: Múltiples except

```python
try:
    numero = int(input("Número: "))
    resultado = 10 / numero
except ValueError:
    print("No es un número válido")
except ZeroDivisionError:
    print("División entre cero")
```

### Opción 2: Tupla de excepciones

```python
try:
    numero = int(input("Número: "))
    resultado = 10 / numero
except (ValueError, ZeroDivisionError):
    print("Error de entrada o división")
```

### Opción 3: Capturar el detalle

```python
try:
    numero = int(input("Número: "))
    resultado = 10 / numero
except Exception as e:
    print(f"Error: {e}")
    print(f"Tipo: {type(e).__name__}")
```

---

## 📤 5. Lanzar Excepciones (raise)

Puedes **lanzar** tus propias excepciones:

```python
def dividir(a, b):
    if b == 0:
        raise ZeroDivisionError("No se puede dividir entre cero")
    return a / b

try:
    resultado = dividir(10, 0)
except ZeroDivisionError as e:
    print(e)  # "No se puede dividir entre cero"
```

### Ejemplo: Validación

```python
def calcular_imc(peso, altura):
    if peso <= 0:
        raise ValueError("El peso debe ser mayor que cero")
    if altura <= 0:
        raise ValueError("La altura debe ser mayor que cero")
    
    return peso / (altura ** 2)

try:
    imc = calcular_imc(-70, 1.75)
except ValueError as e:
    print(f"Error de validación: {e}")
```

---

## 🎯 6. Excepciones Personalizadas

Crea tus propias clases de excepción:

```python
class ErrorDeNegocio(Exception):
    """Excepción para errores de negocio"""
    pass

class SaldoInsuficiente(ErrorDeNegocio):
    """Excepción cuando el saldo es insuficiente"""
    def __init__(self, saldo, monto):
        self.saldo = saldo
        self.monto = monto
        super().__init__(f"Saldo insuficiente: tienes {saldo}, necesitas {monto}")

class UsuarioNoEncontrado(ErrorDeNegocio):
    """Excepción cuando no se encuentra un usuario"""
    pass

# Usar las excepciones
def retirar_dinero(saldo, monto):
    if monto > saldo:
        raise SaldoInsuficiente(saldo, monto)
    return saldo - monto

try:
    nuevo_saldo = retirar_dinero(100, 200)
except SaldoInsuficiente as e:
    print(f"Error: {e}")
```

---

## 🔄 7. La Expresión else vs finally

| Bloque | Cuándo se ejecuta |
|--------|-------------------|
| `else` | Solo si NO hubo excepción |
| `finally` | **Siempre**, haya o no excepción |

```python
try:
    print("En try")
    # código...
except:
    print("En except")
else:
    print("En else (no hubo error)")
finally:
    print("En finally (siempre)")
```

---

## 💻 Ejemplo Integrador: Calculadora con Manejo de Errores

```python
# ========================================
# Calculadora con Manejo de Excepciones
# ========================================

def calculadora():
    """Calculadora segura con manejo de errores"""
    print("\n=== CALCULADORA SEGURA ===")
    
    try:
        num1 = float(input("Primer número: "))
        num2 = float(input("Segundo número: "))
    except ValueError:
        print("Error: Debes ingresar números válidos")
        return
    
    print("\nOperaciones:")
    print("1. Suma (+)")
    print("2. Resta (-)")
    print("3. Multiplicación (×)")
    print("4. División (/)")
    print("5. División entera (//)")
    print("6. Módulo (%)")
    print("7. Potencia (**)")
    
    opcion = input("\nElige operación: ")
    
    try:
        if opcion == "1":
            resultado = num1 + num2
            operacion = "+"
        elif opcion == "2":
            resultado = num1 - num2
            operacion = "-"
        elif opcion == "3":
            resultado = num1 * num2
            operacion = "×"
        elif opcion == "4":
            if num2 == 0:
                raise ZeroDivisionError("No se puede dividir entre cero")
            resultado = num1 / num2
            operacion = "/"
        elif opcion == "5":
            if num2 == 0:
                raise ZeroDivisionError("No se puede dividir entre cero")
            resultado = num1 // num2
            operacion = "//"
        elif opcion == "6":
            if num2 == 0:
                raise ZeroDivisionError("No se puede dividir entre cero")
            resultado = num1 % num2
            operacion = "%"
        elif opcion == "7":
            resultado = num1 ** num2
            operacion = "**"
        else:
            print("Opción no válida")
            return
    except ZeroDivisionError as e:
        print(f"Error: {e}")
        return
    
    print(f"\n{num1} {operacion} {num2} = {resultado}")

# Ejecutar
calculadora()
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Validador de Edad

Pide la edad y maneja:
- ValueError si no es número
- Validación si está fuera de rango (0-150)

### Ejercicio 2: Lector de Archivos Seguro

Lee un archivo y maneja:
- FileNotFoundError
- PermissionError
- Otros errores genéricos

### Ejercicio 3: Conversor de Temperatura

Convierte Celsius a Fahrenheit:
- Maneja ValueError
- Maneja temperaturas absolutas

### Ejercicio 4: Acceso a Diccionario Seguro

Busca en un diccionario manejando:
- KeyError
- TypeError si la clave no es válida

### Ejercicio 5: Sistema de Login

Simula un login con manejo de excepciones:
- Usuario no existe
- Contraseña incorrecta
- Cuenta bloqueada

### Ejercicio 6: Excepción Personalizada

Crea una excepción `EdadInvalidaError` para validar edades.

---

## 📊 Jerarquía de Excepciones

```
BaseException
├── SystemExit
├── KeyboardInterrupt
└── Exception
    ├── StopIteration
    ├── ArithmeticError
    │   ├── FloatingPointError
    │   ├── OverflowError
    │   └── ZeroDivisionError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── ValueError
    ├── TypeError
    ├── RuntimeError
    └── ...
```

---

## ⚠️ Buenas Prácticas

```
┌─────────────────────────────────────────────────────────────┐
│                    BUENAS PRÁCTICAS                         │
├─────────────────────────────────────────────────────────────┤
│  1. Ser específico en los except                            │
│  2. No usar except: solo (captura todo)                    │
│  3. Mantener el try lo más pequeño posible                 │
│  4. Limpiar recursos con finally                           │
│  5. No ocultar errores (al menos registrarlos)             │
│  6. Usar excepciones para casos excepcionales             │
│  7. Crear excepciones personalizadas cuando sea necesario  │
└─────────────────────────────────────────────────────────────┘
```

### ❌ Mal Practice

```python
# Capturar todo sin discriminate
try:
    riesgo = algo_peligroso()
except:
    pass  # ¡Estamos ocultando el error!
```

### ✅ Buena Práctica

```python
# Ser específico
try:
    resultado = datos["clave"]
except KeyError:
    print("La clave no existe")
    resultado = valor_por_defecto
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • try/except: captura excepciones                         │
│  • else: se ejecuta si NO hubo excepción                  │
│  • finally: se ejecuta SIEMPRE                             │
│  • except TipoError: capturar tipo específico             │
│  • except Exception as e: capturar con detalle            │
│  • raise: lanzar excepciones                               │
│  • raise ValueError(): excepciones personalizadas          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎉 ¡Felicitaciones! Has completado Python Básico

Ahora tienes una base sólida en Python. Continúa con:

- [Python Intermedio: Programación Orientada a Objetos](../python_intermedio/01_poo/README.md)

---

## Recursos Adicionales

- [Documentación oficial de excepciones](https://docs.python.org/3/tutorial/errors.html)
- [Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
