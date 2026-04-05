# 🎯 Proyecto de Verificación: Sistema de Gestión de Tareas

Este es tu "puerta de nivel" para avanzar de Python a Django. Complétalo exitosamente para demostrar que estás listo para el siguiente nivel.

---

## 📋 Descripción del Proyecto

Crea un **Sistema de Gestión de Tareas por Línea de Comandos (CLI)** que permita:

1. ✅ Crear tareas
2. ✅ Listar tareas
3. ✅ Marcar tareas como completadas
4. ✅ Eliminar tareas
5. ✅ Guardar datos en archivo JSON
6. ✅ Cargar datos al iniciar

---

## 📝 Requisitos Funcionales

### 1. Estructura de Datos

Cada tarea debe tener:
- `id`: Identificador único (número)
- `titulo`: Título de la tarea (string)
- `descripcion`: Descripción opcional (string)
- `completada`: Si está completada o no (boolean, default: False)
- `fecha_creacion`: Fecha de creación (string ISO)

### 2. Menú de Opciones

```
=== GESTOR DE TAREAS ===
1. Crear tarea
2. Ver todas las tareas
3. Ver tareas pendientes
4. Ver tareas completadas
5. Completar tarea
6. Eliminar tarea
7. Buscar tarea
8. Estadísticas
9. Guardar y salir
```

### 3. Operaciones

#### Crear Tarea
- Solicitar título (obligatorio)
- Solicitar descripción (opcional)
- Asignar ID automáticamente
- Guardar fecha de creación

#### Listar Tareas
- Mostrar todas las tareas con formato
- Indicar si está completada o pendiente
- Mostrar fecha de creación

#### Completar Tarea
- Solicitar ID de tarea
- Marcar como completada

#### Eliminar Tarea
- Solicitar ID de tarea
- Confirmar eliminación

#### Buscar Tarea
- Buscar por título (búsqueda parcial)
- Mostrar resultados

#### Estadísticas
- Total de tareas
- Tareas completadas
- Tareas pendientes
- Porcentaje de completion

---

## 📁 Estructura del Proyecto

```
sistema_tareas/
│
├── tarea.py              # Clase Tarea
├── gestor.py             # Clase GestorTareas
├── main.py               # Punto de entrada
├── tareas.json           # Archivo de datos (generado)
└── test_gestor.py        # Pruebas básicas
```

---

## 💻 Código de Referencia

### tarea.py

```python
"""
Módulo que define la clase Tarea.
"""

from dataclasses import dataclass, asdict
from datetime import datetime
from typing import Optional


@dataclass
class Tarea:
    """
    Representa una tarea en el sistema.
    """
    titulo: str
    descripcion: str = ""
    completada: bool = False
    id: Optional[int] = None
    fecha_creacion: Optional[str] = None
    
    def __post_init__(self):
        """Inicializa campos automáticos."""
        if self.fecha_creacion is None:
            self.fecha_creacion = datetime.now().isoformat()
    
    def completar(self) -> None:
        """Marca la tarea como completada."""
        self.completada = True
    
    def a_dict(self) -> dict:
        """Convierte la tarea a diccionario."""
        return asdict(self)
    
    @classmethod
    def desde_dict(cls, datos: dict) -> "Tarea":
        """Crea una tarea desde un diccionario."""
        return cls(**datos)
    
    def __str__(self) -> str:
        """Representación en string de la tarea."""
        estado = "✅" if self.completada else "⏳"
        return f"{estado} [{self.id}] {self.titulo}"
```

### gestor.py

```python
"""
Módulo que define la clase GestorTareas.
"""

import json
import os
from typing import Optional
from tarea import Tarea


class GestorTareas:
    """
    Gestiona las operaciones con tareas.
    """
    
    def __init__(self, archivo: str = "tareas.json"):
        self.archivo = archivo
        self.tareas: dict[int, Tarea] = {}
        self._next_id = 1
        self.cargar()
    
    def cargar(self) -> None:
        """Carga las tareas desde el archivo JSON."""
        if os.path.exists(self.archivo):
            with open(self.archivo, "r") as f:
                datos = json.load(f)
                self._next_id = datos.get("next_id", 1)
                for tarea_dict in datos.get("tareas", []):
                    tarea = Tarea.desde_dict(tarea_dict)
                    self.tareas[tarea.id] = tarea
    
    def guardar(self) -> None:
        """Guarda las tareas en el archivo JSON."""
        datos = {
            "next_id": self._next_id,
            "tareas": [tarea.a_dict() for tarea in self.tareas.values()]
        }
        with open(self.archivo, "w") as f:
            json.dump(datos, f, indent=4, ensure_ascii=False)
    
    def crear(self, titulo: str, descripcion: str = "") -> Tarea:
        """Crea una nueva tarea."""
        tarea = Tarea(
            id=self._next_id,
            titulo=titulo,
            descripcion=descripcion
        )
        self.tareas[tarea.id] = tarea
        self._next_id += 1
        self.guardar()
        return tarea
    
    def obtener(self, id: int) -> Optional[Tarea]:
        """Obtiene una tarea por su ID."""
        return self.tareas.get(id)
    
    def listar_todas(self) -> list[Tarea]:
        """Lista todas las tareas."""
        return list(self.tareas.values())
    
    def listar_pendientes(self) -> list[Tarea]:
        """Lista solo las tareas pendientes."""
        return [t for t in self.tareas.values() if not t.completada]
    
    def listar_completadas(self) -> list[Tarea]:
        """Lista solo las tareas completadas."""
        return [t for t in self.tareas.values() if t.completada]
    
    def completar(self, id: int) -> bool:
        """Marca una tarea como completada."""
        tarea = self.obtener(id)
        if tarea:
            tarea.completar()
            self.guardar()
            return True
        return False
    
    def eliminar(self, id: int) -> bool:
        """Elimina una tarea."""
        if id in self.tareas:
            del self.tareas[id]
            self.guardar()
            return True
        return False
    
    def buscar(self, texto: str) -> list[Tarea]:
        """Busca tareas por título."""
        texto = texto.lower()
        return [
            t for t in self.tareas.values()
            if texto in t.titulo.lower()
        ]
    
    def estadisticas(self) -> dict:
        """Retorna estadísticas del sistema."""
        total = len(self.tareas)
        completadas = len(self.listar_completadas())
        pendientes = total - completadas
        porcentaje = (completadas / total * 100) if total > 0 else 0
        
        return {
            "total": total,
            "completadas": completadas,
            "pendientes": pendientes,
            "porcentaje": round(porcentaje, 1)
        }
```

### main.py

```python
"""
Punto de entrada del Sistema de Gestión de Tareas.
"""

from gestor import GestorTareas


def mostrar_menu():
    """Muestra el menú principal."""
    print("\n=== GESTOR DE TAREAS ===")
    print("1. Crear tarea")
    print("2. Ver todas las tareas")
    print("3. Ver tareas pendientes")
    print("4. Ver tareas completadas")
    print("5. Completar tarea")
    print("6. Eliminar tarea")
    print("7. Buscar tarea")
    print("8. Estadísticas")
    print("9. Guardar y salir")


def mostrar_tareas(tareas: list):
    """Muestra una lista de tareas."""
    if not tareas:
        print("No hay tareas para mostrar")
        return
    
    print()
    for tarea in tareas:
        print(f"  {tarea}")
        if tarea.descripcion:
            print(f"     └─ {tarea.descripcion}")


def main():
    """Función principal."""
    gestor = GestorTareas()
    
    while True:
        mostrar_menu()
        opcion = input("\nElige opción: ")
        
        if opcion == "1":
            titulo = input("Título: ").strip()
            if not titulo:
                print("El título es obligatorio")
                continue
            descripcion = input("Descripción (opcional): ").strip()
            tarea = gestor.crear(titulo, descripcion)
            print(f"✅ Tarea creada: {tarea}")
        
        elif opcion == "2":
            tareas = gestor.listar_todas()
            mostrar_tareas(tareas)
        
        elif opcion == "3":
            tareas = gestor.listar_pendientes()
            mostrar_tareas(tareas)
        
        elif opcion == "4":
            tareas = gestor.listar_completadas()
            mostrar_tareas(tareas)
        
        elif opcion == "5":
            id_str = input("ID de tarea a completar: ")
            try:
                id_tarea = int(id_str)
                if gestor.completar(id_tarea):
                    print("✅ Tarea completada")
                else:
                    print("❌ Tarea no encontrada")
            except ValueError:
                print("❌ ID inválido")
        
        elif opcion == "6":
            id_str = input("ID de tarea a eliminar: ")
            try:
                id_tarea = int(id_str)
                if gestor.eliminar(id_tarea):
                    print("🗑️ Tarea eliminada")
                else:
                    print("❌ Tarea no encontrada")
            except ValueError:
                print("❌ ID inválido")
        
        elif opcion == "7":
            texto = input("Texto a buscar: ").strip()
            tareas = gestor.buscar(texto)
            mostrar_tareas(tareas)
        
        elif opcion == "8":
            stats = gestor.estadisticas()
            print("\n📊 ESTADÍSTICAS:")
            print(f"  Total: {stats['total']}")
            print(f"  Completadas: {stats['completadas']}")
            print(f"  Pendientes: {stats['pendientes']}")
            print(f"  Progreso: {stats['porcentaje']}%")
        
        elif opcion == "9":
            gestor.guardar()
            print("💾 Cambios guardados. ¡Hasta luego!")
            break
        
        else:
            print("❌ Opción no válida")


if __name__ == "__main__":
    main()
```

---

## ✅ Criterios de Éxito

Para considerar este proyecto completado exitosamente, debes:

1. **El código compila y funciona** sin errores
2. **Todas las operaciones funcionan**:
   - [ ] Crear tarea
   - [ ] Listar tareas (todas, pendientes, completadas)
   - [ ] Completar tarea
   - [ ] Eliminar tarea
   - [ ] Buscar tarea
   - [ ] Estadísticas
   - [ ] Guardar/Cargar datos
3. **Los datos persisten** entre ejecuciones
4. **El código es legible** con docstrings
5. **Los errores se manejan** apropiadamente

---

## 🧪 Pruebas Mínimas

```python
# test_gestor.py
"""Pruebas básicas para el Gestor de Tareas."""

import unittest
from gestor import GestorTareas
import os


class TestGestorTareas(unittest.TestCase):
    """Pruebas del gestor de tareas."""
    
    def setUp(self):
        """Prepara el entorno de pruebas."""
        self.gestor = GestorTareas("test_tareas.json")
        self.gestor.tareas = {}
        self.gestor._next_id = 1
    
    def tearDown(self):
        """Limpia después de las pruebas."""
        if os.path.exists("test_tareas.json"):
            os.remove("test_tareas.json")
    
    def test_crear_tarea(self):
        """Prueba crear una tarea."""
        tarea = self.gestor.crear("Tarea de prueba")
        self.assertEqual(tarea.titulo, "Tarea de prueba")
        self.assertEqual(tarea.id, 1)
        self.assertFalse(tarea.completada)
    
    def test_completar_tarea(self):
        """Prueba completar una tarea."""
        tarea = self.gestor.crear("Tarea test")
        self.assertFalse(tarea.completada)
        self.gestor.completar(1)
        self.assertTrue(tarea.completada)
    
    def test_eliminar_tarea(self):
        """Prueba eliminar una tarea."""
        self.gestor.crear("Tarea test")
        self.assertEqual(len(self.gestor.tareas), 1)
        self.gestor.eliminar(1)
        self.assertEqual(len(self.gestor.tareas), 0)
    
    def test_buscar_tarea(self):
        """Prueba buscar tareas."""
        self.gestor.crear("Comprar comida")
        self.gestor.crear("Hacer ejercicio")
        resultados = self.gestor.buscar("comida")
        self.assertEqual(len(resultados), 1)
        self.assertEqual(resultados[0].titulo, "Comprar comida")


if __name__ == "__main__":
    unittest.main()
```

---

## 🚀 Cómo Ejecutar

```bash
# Navega a la carpeta del proyecto
cd sistema_tareas

# Ejecuta el programa
python3 main.py
```

---

## 📤 Resultado Esperado

```
=== GESTOR DE TAREAS ===
1. Crear tarea
2. Ver todas las tareas
3. Ver tareas pendientes
4. Ver tareas completadas
5. Completar tarea
6. Eliminar tarea
7. Buscar tarea
8. Estadísticas
9. Guardar y salir

Elige opción: 1
Título: Aprender Django
Descripción (opcional): Completar el tutorial oficial
✅ Tarea creada: ⏳ [1] Aprender Django

Elige opción: 2

  ⏳ [1] Aprender Django
     └─ Completar el tutorial oficial
```

---

## 🎉 ¡Completado!

Si lograste hacer funcionar todo el sistema y las pruebas pasan, **¡Estás listo para Django!** 🎊

Continúa con Django Básico:
➡️ [Ir a Django Básico](../django_basico/README.md)
