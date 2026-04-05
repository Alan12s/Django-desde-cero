# Lección 05: Mejores Prácticas

## 🎯 Objetivos de Aprendizaje

- Escribir código limpio siguiendo PEP 8
- Documentar funciones y clases
- Escribir pruebas básicas
- Usar type hints
- Aplicar principios SOLID básicos

---

## 📖 ¿Por qué Importan las Buenas Prácticas?

El código se escribe una vez pero se lee muchas veces. Las buenas prácticas hacen que tu código sea:

```
┌─────────────────────────────────────────────────────────────┐
│                    CÓDIGO BUENO                            │
├─────────────────────────────────────────────────────────────┤
│  ✅ Legible - otros pueden entenderlo                      │
│  ✅ Mantenible - fácil de modificar                        │
│  ✅ Testeable - se puede verificar                        │
│  ✅ Reutilizable - se puede usar en otros proyectos        │
│  ✅ Profesional - refleja calidad                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 1. PEP 8 - Guía de Estilo

PEP 8 es la guía oficial de estilo para Python.

### Indentación

```python
# ✅ Correcto: 4 espacios
def funcion():
    print("4 espacios")

# ❌ Incorrecto: tabs o espacios inconsistentes
def funcion():
  print("incorrecto")

# Alineación con argumentos
def funcion_larga(
        argumento1,
        argumento2,
        argumento3
):
    pass
```

### Longitud de Línea

```python
# Máximo 79 caracteres por línea
# Si es muy larga, usa backslash o paréntesis

# Continuar en la siguiente línea
resultado = una_funcion_muy_larga(argumento1, argumento2) + \
            otra_funcion_larga(argumento3, argumento4)

# O usa paréntesis
resultado = (
    una_funcion_muy_larga(argumento1, argumento2) +
    otra_funcion_larga(argumento3, argumento4)
)
```

### Espacios en Blanco

```python
# ✅ Correcto
if x == 4:
    print(x)

# ❌ Incorrecto
if x==4:
    print(x)

# ✅ Espacios alrededor de operadores
x = 1 + 2

# ❌ Sin espacios
x = 1+2

# ✅ Espacios después de coma
mi_lista = [1, 2, 3]

# ❌ Sin espacios después de coma
mi_lista = [1,2,3]
```

### Nombres

```python
# Variables: snake_case
nombre_usuario = "María"
contador = 0

# Constantes: UPPER_SNAKE_CASE
MAXIMO_INTENTOS = 3
PI = 3.14159

# Funciones: snake_case
def calcular_area():
    pass

# Clases: PascalCase
class UsuarioRegistro:
    pass

# Módulos: short, lowercase
import utils
import mi_modulo_util
```

---

## 📚 2. Docstrings y Comentarios

### Docstrings

Documentan qué hace una función/clase.

```python
def calcular_imc(peso, altura):
    """
    Calcula el Índice de Masa Corporal.
    
    Parámetros:
        peso (float): Peso en kilogramos
        altura (float): Altura en metros
    
    Retorna:
        float: El IMC redondeado a 2 decimales
    
    Raises:
        ValueError: Si peso o altura son menores o iguales a 0
    
    Ejemplo:
        >>> calcular_imc(70, 1.75)
        22.86
    """
    if peso <= 0 or altura <= 0:
        raise ValueError("Peso y altura deben ser positivos")
    
    imc = peso / (altura ** 2)
    return round(imc, 2)
```

### Tipos de Docstrings

```python
# Una línea para funciones simples
def get_nombre():
    """Retorna el nombre del usuario."""
    return self.nombre

# Múltiples líneas para funciones complejas
def procesar_datos(datos, opciones):
    """
    Procesa los datos según las opciones especificadas.
    
    Args:
        datos: Lista de diccionarios con los datos
        opciones: Diccionario con opciones de procesamiento
    
    Returns:
        dict: Resultado del procesamiento
    """
    pass
```

### Comentarios

```python
# ✅ Comentarios que explican el POR QUÉ
# Usamos un algoritmo recursivo porque es más simple
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# ❌ Comentarios que explican el QUÉ (obvio del código)
x = x + 1  # Incrementar x

# ❌ Comentarios desactualizados
# Esta función ya no hace lo que dice el comentario
```

---

## 🔍 3. Type Hints

Los type hints indican el tipo de datos esperado.

```python
def saludar(nombre: str) -> str:
    """Saluda a una persona por su nombre"""
    return f"Hola, {nombre}"

def sumar(a: int, b: int) -> int:
    return a + b

def obtener_usuario(id: int) -> dict | None:
    """Retorna usuario o None si no existe"""
    pass

# Listas con tipos
def procesar_numeros(numeros: list[int]) -> list[int]:
    return [n * 2 for n in numeros]

# Diccionarios con tipos
def get_config() -> dict[str, int]:
    return {"timeout": 30, "retries": 3}

# Clases
class Persona:
    def __init__(self, nombre: str, edad: int) -> None:
        self.nombre = nombre
        self.edad = edad
```

---

## 🧪 4. Testing Básico

### unittest - Testing Framework Integrado

```python
# calculadora.py
"""Módulo de calculadora"""

def sumar(a: int, b: int) -> int:
    return a + b

def dividir(a: int, b: int) -> float:
    if b == 0:
        raise ValueError("No se puede dividir entre cero")
    return a / b
```

```python
# test_calculadora.py
"""Pruebas para el módulo calculadora"""
import unittest
from calculadora import sumar, dividir

class TestCalculadora(unittest.TestCase):
    """Pruebas de la calculadora"""
    
    def test_sumar(self):
        """Prueba la función sumar"""
        self.assertEqual(sumar(2, 3), 5)
        self.assertEqual(sumar(-1, 1), 0)
        self.assertEqual(sumar(0, 0), 0)
    
    def test_dividir(self):
        """Prueba la función dividir"""
        self.assertEqual(dividir(10, 2), 5)
        self.assertEqual(dividir(9, 3), 3)
    
    def test_dividir_entre_cero(self):
        """Prueba que dividir entre cero lance error"""
        with self.assertRaises(ValueError):
            dividir(10, 0)

if __name__ == "__main__":
    unittest.main()
```

### Ejecutar Pruebas

```bash
python -m unittest test_calculadora.py
# o simplemente
python test_calculadora.py
```

### pytest (más moderno)

```bash
pip install pytest
```

```python
# test_calculadora_pytest.py
"""Pruebas con pytest"""
from calculadora import sumar, dividir

def test_sumar():
    assert sumar(2, 3) == 5
    assert sumar(-1, 1) == 0

def test_dividir():
    assert dividir(10, 2) == 5

def test_dividir_entre_cero():
    with pytest.raises(ValueError):
        dividir(10, 0)
```

```bash
pytest test_calculadora_pytest.py
```

---

## 🎯 5. Principios SOLID (Básicos)

### S - Single Responsibility (Responsabilidad Única)

```python
# ❌ Una clase hace muchas cosas
class Usuario:
    def guardar(self): pass
    def enviar_email(self): pass
    def generar_reporte(self): pass
    def calcular_estadisticas(self): pass

# ✅ Cada clase tiene una responsabilidad
class Usuario:
    def guardar(self): pass

class GestorEmail:
    def enviar_email(self): pass

class GeneradorReportes:
    def generar_reporte(self): pass
```

### O - Open/Closed (Abierto/Cerrado)

```python
# ❌ Modificar código existente
def calcular_area(figura):
    if figura["tipo"] == "rectangulo":
        return figura["ancho"] * figura["alto"]
    elif figura["tipo"] == "circulo":
        return 3.14 * figura["radio"] ** 2

# ✅ Extender sin modificar
class Figura:
    def calcular_area(self): pass

class Rectangulo(Figura):
    def __init__(self, ancho, alto):
        self.ancho = ancho
        self.alto = alto
    
    def calcular_area(self):
        return self.ancho * self.alto

class Circulo(Figura):
    def __init__(self, radio):
        self.radio = radio
    
    def calcular_area(self):
        return 3.14 * self.radio ** 2
```

---

## 🔧 6. Pre-commit Hooks y Linters

### black - Formateador Automático

```bash
pip install black
black mi_archivo.py
```

### flake8 - Linter

```bash
pip install flake8
flake8 mi_archivo.py
```

### Pre-commit

```bash
pip install pre-commit
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  - repo: https://github.com/psf/black
    rev: 23.3.0
    hooks:
      - id: black
        language_version: python3
```

---

## 📁 7. Estructura de Proyecto

```
mi_proyecto/
│
├── src/                       # Código fuente
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py
│   └── utils/
│       ├── __init__.py
│       └── helpers.py
│
├── tests/                     # Pruebas
│   ├── __init__.py
│   ├── test_models/
│   └── test_utils/
│
├── docs/                      # Documentación
├── requirements.txt
├── requirements-dev.txt
├── .gitignore
├── .pre-commit-config.yaml
└── README.md
```

### setup.py o pyproject.toml

```toml
# pyproject.toml (moderno)
[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[project]
name = "mi-proyecto"
version = "1.0.0"
description = "Mi proyecto increíble"
requires-python = ">=3.8"
dependencies = [
    "django>=4.2",
    "requests>=2.28",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "black>=23.0",
    "flake8>=6.0",
]
```

---

## 💻 Ejemplo: Código Profesional

```python
"""
Módulo de gestión de usuarios.

Proporciona funcionalidades para crear, actualizar y
administrar usuarios en el sistema.
"""

from dataclasses import dataclass
from typing import Optional


@dataclass
class Usuario:
    """Representa un usuario del sistema."""
    
    nombre: str
    email: str
    edad: Optional[int] = None
    id: Optional[int] = None
    
    def __post_init__(self) -> None:
        """Valida los datos después de inicializar."""
        self._validar_email()
        self._validar_edad()
    
    def _validar_email(self) -> None:
        """Valida el formato del email."""
        if "@" not in self.email:
            raise ValueError(f"Email inválido: {self.email}")
    
    def _validar_edad(self) -> None:
        """Valida que la edad sea razonable."""
        if self.edad is not None:
            if self.edad < 0 or self.edad > 150:
                raise ValueError(f"Edad inválida: {self.edad}")
    
    def __str__(self) -> str:
        """Representación en string del usuario."""
        return f"{self.nombre} ({self.email})"


class GestorUsuarios:
    """Gestiona las operaciones con usuarios."""
    
    def __init__(self) -> None:
        self._usuarios: dict[int, Usuario] = {}
        self._next_id: int = 1
    
    def crear_usuario(
        self,
        nombre: str,
        email: str,
        edad: Optional[int] = None
    ) -> Usuario:
        """Crea un nuevo usuario.
        
        Args:
            nombre: Nombre completo del usuario
            email: Correo electrónico
            edad: Edad opcional del usuario
        
        Returns:
            El usuario creado
        
        Raises:
            ValueError: Si el email ya existe
        """
        # Verificar email único
        for usuario in self._usuarios.values():
            if usuario.email == email:
                raise ValueError(f"Email ya registrado: {email}")
        
        usuario = Usuario(
            id=self._next_id,
            nombre=nombre,
            email=email,
            edad=edad
        )
        self._usuarios[usuario.id] = usuario
        self._next_id += 1
        return usuario
    
    def obtener_usuario(self, id: int) -> Optional[Usuario]:
        """Obtiene un usuario por su ID."""
        return self._usuarios.get(id)
    
    def listar_usuarios(self) -> list[Usuario]:
        """Lista todos los usuarios."""
        return list(self._usuarios.values())
```

---

## 🔑 Resumen

```
┌─────────────────────────────────────────────────────────────┐
│                    PUNTOS CLAVE                             │
├─────────────────────────────────────────────────────────────┤
│  • PEP 8: Guía oficial de estilo                          │
│  • Docstrings: Documentar funciones y clases              │
│  • Type hints: Indicar tipos de datos                     │
│  • Tests: unittest o pytest                              │
│  • SOLID: Responsabilidad única, abierto/cerrado          │
│  • black: Formateador automático                         │
│  • Estructura clara de proyecto                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎉 ¡Felicitaciones! Has completado Python Intermedio

Ahora estás listo para el **Proyecto de Verificación**. Demuestra lo que has aprendido:

➡️ [Ir al Proyecto de Verificación](../python_project_check/README.md)
