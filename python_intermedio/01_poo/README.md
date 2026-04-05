# Lección 01: Programación Orientada a Objetos (POO)

## 🎯 Objetivos de Aprendizaje

- Comprender qué es la POO y por qué es útil
- Crear clases y objetos
- Definir atributos y métodos
- Implementar encapsulamiento
- Usar herencia y polimorfismo
- Entender el método __init__ y otros métodos especiales

---

## 📖 ¿Qué es la Programación Orientada a Objetos?

La POO es un **paradigma de programación** que organiza el código usando "objetos". Un objeto es una representación de algo del mundo real con:

- **Atributos**: Características (como variables)
- **Métodos**: Acciones que puede realizar (como funciones)

```
┌─────────────────────────────────────────────────────────────┐
│                    PARADIGMA POO                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   CLASE = Plantilla/Blueprint                              │
│   ──────                              OBJETO = Instancia    │
│   ┌──────────────┐                  ┌──────────────┐       │
│   │   Persona    │ ──crea──→        │   persona1   │       │
│   ├──────────────┤                  ├──────────────┤       │
│   │ atributos:   │                  │ nombre: Ana  │       │
│   │  - nombre    │                  │ edad: 28     │       │
│   │  - edad      │                  │ ciudad: Madrid│       │
│   ├──────────────┤                  └──────────────┘       │
│   │ métodos:     │                  ┌──────────────┐       │
│   │  - saludar() │ ──crea──→        │   persona2   │       │
│   │  - cumplir() │                  ├──────────────┤       │
│   └──────────────┘                  │ nombre: Carlos│       │
│                                    │ edad: 35     │       │
│                                    │ ciudad: Barcelona│     │
│                                    └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

### ¿Por qué usar POO?

```
┌─────────────────────────────────────────────────────────────┐
│                    VENTAJAS DE LA POO                       │
├─────────────────────────────────────────────────────────────┤
│  ✅ Organización: Código más estructurado                  │
│  ✅ Reutilización: Herencia entre clases                   │
│  ✅ Mantenimiento: Fácil de modificar                      │
│  ✅ Abstracción: Modelar el mundo real                     │
│  ✅ Encapsulamiento: Proteger datos                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. Crear una Clase

### Sintaxis Básica

```python
class NombreClase:
    """Documentación de la clase"""
    
    def __init__(self, parámetros):
        """Constructor - se llama al crear el objeto"""
        self.atributo = valor
    
    def método(self):
        """Método de instancia"""
        # código
```

### Primer Ejemplo: La Clase Persona

```python
class Persona:
    """Representa una persona"""
    
    def __init__(self, nombre, edad):
        """Constructor"""
        self.nombre = nombre
        self.edad = edad
    
    def saludar(self):
        """Método para saludar"""
        print(f"Hola, soy {self.nombre}")
    
    def cumplir_años(self):
        """Incrementa la edad en 1"""
        self.edad += 1
        print(f"¡Feliz cumpleaños! Ahora tengo {self.edad} años")

# Crear objetos (instancias)
persona1 = Persona("María", 28)
persona2 = Persona("Carlos", 35)

# Usar métodos
persona1.saludar()       # "Hola, soy María"
persona2.saludar()       # "Hola, soy Carlos"
persona1.cumplir_años()  # "¡Feliz cumpleaños! Ahora tengo 29 años"
```

---

## 🔧 2. El Método __init__

El `__init__` es el **constructor**. Se ejecuta automáticamente cuando creas un objeto.

```python
class Perro:
    def __init__(self, nombre, raza, edad):
        # Atributos de instancia
        self.nombre = nombre
        self.raza = raza
        self.edad = edad
        self.esta_dormido = False
    
    def ladrar(self):
        print(f"¡{self.nombre} dice: Guau guau!")
    
    def dormir(self):
        self.esta_dormido = True
        print(f"{self.nombre} se durmió")
    
    def despertar(self):
        self.esta_dormido = False
        print(f"{self.nombre} se despertó")
    
    def __str__(self):
        """Representación en string del objeto"""
        estado = "dormido" if self.esta_dormido else "despierto"
        return f"{self.nombre} ({self.raza}, {self.edad} años, {estado})"

# Crear objetos
mi_perro = Perro("Rex", "Pastor Alemán", 3)
tu_perro = Perro("Luna", "Golden Retriever", 5)

# Usar
print(mi_perro)          # Usa __str__
mi_perro.ladrar()         # "¡Rex dice: Guau guau!"
mi_perro.dormir()
print(mi_perro)           # "Rex (Pastor Alemán, 3 años, dormido)"
```

---

## 🛡️ 3. Encapsulamiento

El encapsulamiento **oculta los detalles internos** de una clase y expone solo lo necesario.

### Atributos Públicos, Protegidos y Privados

```python
class CuentaBancaria:
    def __init__(self, titular, saldo_inicial):
        self.titular = titular        # Público
        self._saldo = saldo_inicial   # Protegido (convención)
        self.__pin = "1234"           # Privado (name mangling)
    
    def consultar_saldo(self):
        """Consulta el saldo (método público)"""
        return f"Saldo de {self.titular}: ${self._saldo}"
    
    def depositar(self, cantidad):
        """Deposita dinero"""
        if cantidad > 0:
            self._saldo += cantidad
            return True
        return False
    
    def retirar(self, cantidad):
        """Retira dinero"""
        if 0 < cantidad <= self._saldo:
            self._saldo -= cantidad
            return True
        return False
    
    def _verificar_pin(self, pin):
        """Método protegido"""
        return self.__pin == pin

# Uso
cuenta = CuentaBancaria("María García", 1000)

print(cuenta.titular)           # "María García" (acceso público)
print(cuenta.consultar_saldo())# "Saldo de María García: $1000"

cuenta.depositar(500)
print(cuenta.consultar_saldo())# "Saldo de María García: $1500"

cuenta.retirar(200)
print(cuenta.consultar_saldo())# "Saldo de María García: $1300"

# cuenta.__pin  # ❌ Error - es privado
```

### Getters y Setters

```python
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self.__precio = precio  # Privado
    
    # Getter
    @property
    def precio(self):
        return self.__precio
    
    # Setter
    @precio.setter
    def precio(self, nuevo_precio):
        if nuevo_precio >= 0:
            self.__precio = nuevo_precio
        else:
            print("El precio no puede ser negativo")
    
    @property
    def precio_con_iva(self):
        return self.__precio * 1.21

# Uso
producto = Producto("Laptop", 1000)
print(producto.precio)         # 1000 (usa el getter)
producto.precio = 1200        # Usa el setter
print(producto.precio)         # 1200
print(producto.precio_con_iva) # 1452.0
```

---

## 👨‍👩‍👧 4. Herencia

La herencia permite **crear una clase basada en otra**, heredando sus atributos y métodos.

```
┌─────────────────────────────────────────────────────────────┐
│                      HERENCIA                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    Animal                                   │
│                    ┌───────┐                                │
│                    │  fed()│                                │
│                    │ speak()│                               │
│                    └───────┘                                │
│                         ▲                                  │
│           ┌─────────────┴─────────────┐                     │
│           │                           │                     │
│      ┌────┴────┐                ┌─────┴─────┐               │
│      │   Perro │                │    Gato   │               │
│      ├─────────┤                ├───────────┤               │
│      │ ladrar()│                │ maullar() │               │
│      └─────────┘                └───────────┘               │
│                                                             │
│   Perro y Gato heredan de Animal                           │
│   Perro es-un Animal, Gato es-un Animal                    │
└─────────────────────────────────────────────────────────────┘
```

### Ejemplo de Herencia

```python
# Clase padre (superclase)
class Animal:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    
    def hablar(self):
        """Método que será sobrescrito"""
        pass
    
    def describir(self):
        return f"{self.nombre}, {self.edad} años"

# Clase hija (subclase)
class Perro(Animal):
    def __init__(self, nombre, edad, raza):
        super().__init__(nombre, edad)  # Llama al constructor del padre
        self.raza = raza
    
    def hablar(self):
        print(f"{self.nombre} dice: ¡Guau guau!")
    
    def mover_cola(self):
        print(f"{self.nombre} mueve la cola")

# Otra clase hija
class Gato(Animal):
    def __init__(self, nombre, edad, color):
        super().__init__(nombre, edad)
        self.color = color
    
    def hablar(self):
        print(f"{self.nombre} dice: ¡Miau!")
    
    def ronronear(self):
        print(f"{self.nombre} está ronroneando")

# Uso
perro = Perro("Rex", 3, "Pastor Alemán")
gato = Gato("Michi", 2, "Gris")

perro.hablar()        # "Rex dice: ¡Guau guau!"
gato.hablar()         # "Michi dice: ¡Miau!"
print(perro.describir())  # "Rex, 3 años"
```

### Herencia Múltiple

```python
class Volador:
    def volar(self):
        print("Estoy volando")

class Nadador:
    def nadar(self):
        print("Estoy nadando")

class Pato(Volador, Nadador):
    def cuac(self):
        print("¡Cuac cuac!")

pato = Pato()
pato.volar()   # "Estoy volando"
pato.nadar()   # "Estoy nadando"
pato.cuac()    # "¡Cuac cuac!"
```

---

## 🔄 5. Polimorfismo

El polimorfismo permite que **diferentes clases usen el mismo método** de diferentes maneras.

```python
class FiguraGeometrica:
    def calcular_area(self):
        """Método que será sobrescrito"""
        raise NotImplementedError("Subclases deben implementar este método")

class Rectangulo(FiguraGeometrica):
    def __init__(self, base, altura):
        self.base = base
        self.altura = altura
    
    def calcular_area(self):
        return self.base * self.altura

class Circulo(FiguraGeometrica):
    def __init__(self, radio):
        self.radio = radio
    
    def calcular_area(self):
        import math
        return math.pi * self.radio ** 2

class Triangulo(FiguraGeometrica):
    def __init__(self, base, altura):
        self.base = base
        self.altura = altura
    
    def calcular_area(self):
        return (self.base * self.altura) / 2

# Polimorfismo: misma interfaz, diferentes implementaciones
figuras = [
    Rectangulo(5, 3),
    Circulo(4),
    Triangulo(6, 4)
]

for figura in figuras:
    print(f"Área: {figura.calcular_area():.2f}")
```

---

## 🔧 6. Métodos Especiales (Dunder Methods)

Python tiene métodos especiales rodeados por `__` (dunder = double underscore).

| Método | Descripción |
|--------|-------------|
| `__init__` | Constructor |
| `__str__` | Representación en string (print) |
| `__repr__` | Representación técnica (debug) |
| `__len__` | Longitud (len()) |
| `__getitem__` | Indexación ([]) |
| `__eq__` | Comparación (==) |
| `__add__` | Suma (+) |
| `__lt__` | Menor que (<) |

### Ejemplo Completo

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __str__(self):
        return f"({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"
    
    def __len__(self):
        """Magnitud del vector"""
        import math
        return int(math.sqrt(self.x**2 + self.y**2))
    
    def __eq__(self, otro):
        return self.x == otro.x and self.y == otro.y
    
    def __add__(self, otro):
        return Vector(self.x + otro.x, self.y + otro.y)
    
    def __mul__(self, escalar):
        return Vector(self.x * escalar, self.y * escalar)

# Uso
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)              # (3, 4)
print(repr(v1))        # Vector(3, 4)
print(len(v1))         # 5
print(v1 == v2)        # False
print(v1 + v2)         # (4, 6)
print(v1 * 3)          # (9, 12)
```

---

## 💻 Ejemplo Integrador: Sistema de Empleados

```python
# ========================================
# Sistema de Gestión de Empleados
# ========================================

class Persona:
    """Clase base para personas"""
    
    def __init__(self, nombre, edad, dni):
        self.nombre = nombre
        self.edad = edad
        self.dni = dni
    
    def __str__(self):
        return f"{self.nombre} (DNI: {self.dni})"


class Empleado(Persona):
    """Clase para empleados"""
    
    def __init__(self, nombre, edad, dni, salario, departamento):
        super().__init__(nombre, edad, dni)
        self.salario = salario
        self.departamento = departamento
    
    def calcular_salario_anual(self):
        return self.salario * 12
    
    def __str__(self):
        return f"{self.nombre} - {self.departamento} - ${self.salario}/mes"


class Gerente(Empleado):
    """Gerente con bonificaciones"""
    
    def __init__(self, nombre, edad, dni, salario, departamento, bonificacion):
        super().__init__(nombre, edad, dni, salario, departamento)
        self.bonificacion = bonificacion
    
    def calcular_salario_anual(self):
        # Sobrescribe el método del padre
        base = super().calcular_salario_anual()
        return base + self.bonificacion


# Programa principal
empleados = [
    Empleado("María García", 28, "12345678A", 2000, "Ventas"),
    Empleado("Carlos López", 35, "87654321B", 2500, "Marketing"),
    Empleado("Ana Martínez", 42, "11223344C", 3000, "IT"),
    Gerente("Pedro Sánchez", 50, "55667788D", 4000, "Dirección", 10000)
]

print("=" * 60)
print("        SISTEMA DE GESTIÓN DE EMPLEADOS")
print("=" * 60)

for emp in empleados:
    print(emp)
    print(f"  Salario anual: ${emp.calcular_salario_anual():,.2f}")
    print()

# Polimorfismo
print("\n--- Empleados con salario > $2500 ---")
for emp in empleados:
    if emp.calcular_salario_anual() > 30000:
        print(f"✓ {emp.nombre}")
```

---

## ✅ Ejercicios Prácticos

### Ejercicio 1: Clase Rectángulo

Crea una clase Rectángulo con:
- Atributos: ancho, alto
- Métodos: calcular_area(), calcular_perimetro()

### Ejercicio 2: Clase Cuenta Bancaria

Mejora la clase CuentaBancaria con:
- Depósito y retiro con validación
- Historial de transacciones

### Ejercicio 3: Sistema de Figuras

Crea un sistema con:
- Clase base Figura
- subclases: Círculo, Rectángulo, Triángulo
- Método calcular_area() polimórfico

### Ejercicio 4: Herencia: Vehículos

Crea:
- Clase base Vehículo
- subclases: Auto, Moto, Camión
- Cada uno con características específicas

### Ejercicio 5: Clase Pila (Stack)

Implementa una pila con:
- push(), pop(), peek(), is_empty()
- Usa una lista internamente

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • class: define una clase                                 │
│  • __init__: constructor                                   │
│  • self: referencia al objeto                              │
│  • Herencia: class Hija(Padre)                             │
│  • super(): llama al padre                                 │
│  • @property: getter/setter                               │
│  • Polimorfismo: mismo método, diferente comportamiento   │
│  • Encapsulamiento: _protegido, __privado                 │
└─────────────────────────────────────────────────────────────┘
```

---

## ➡️ Siguiente Lección

[Siguiente: Módulos y Paquetes](./02_modulos_paquetes/README.md)
