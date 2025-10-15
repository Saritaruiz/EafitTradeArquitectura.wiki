# 📘 Documentación de Cambios — Actividad 5

Aplicación de Patrones de Diseño en Django (EafitTrade)

## 🧩 Patrón 1: Template Method Pattern
### 📍 Contexto

En las vistas CRUD de productos (add_product, edit_product, delete_product) existía lógica repetida: validaciones, mensajes, redirecciones y control de permisos.
Esto hacía el código menos mantenible y rompía el principio DRY (Don’t Repeat Yourself).

## 🏗️ Decisión de diseño

Se implementó el patrón Template Method, que define el flujo general de un proceso en una clase base y deja que las subclases personalicen pasos específicos.

### Objetivos:

Centralizar la lógica común del CRUD.

Permitir personalizar solo los pasos necesarios (GET y POST).

Facilitar la extensión del flujo sin modificar la estructura principal.

## ⚙️ Estructura implementada
```python
products/
├── views/
│   ├── base_product_view.py      # Clase base (Template Method)
│   ├── add_product_view.py       # Subclase concreta (Create)
│   ├── edit_product_view.py      # Subclase concreta (Update)
│   ├── delete_product_view.py    # Subclase concreta (Delete)
│   └── ...
```

## 🧱 Clase Base: BaseProductView

📍 Ubicación: products/views/base_product_view.py

```python
from abc import ABC, abstractmethod
from django.shortcuts import redirect
from django.contrib import messages

class BaseProductView(ABC):
    def dispatch(self, request, *args, **kwargs):
        """Flujo general de manejo de vistas CRUD"""
        try:
            if request.method == 'POST':
                return self.handle_post(request, *args, **kwargs)
            return self.handle_get(request, *args, **kwargs)
        except Exception as e:
            messages.error(request, f"Ocurrió un error: {str(e)}")
            return redirect('home')

    @abstractmethod
    def handle_get(self, request, *args, **kwargs): pass

    @abstractmethod
    def handle_post(self, request, *args, **kwargs): pass

```

Esta clase define el esqueleto del flujo CRUD y las subclases solo implementan la parte variable.

## ✅ Ventajas obtenidas

**Reutilización:** la clase base gestiona errores y permisos.

**Extensibilidad:** es fácil añadir nuevas acciones sin duplicar código.

**Consistencia:** todas las vistas CRUD siguen la misma estructura.

**Cumple SOLID:**

S: cada vista tiene una única responsabilidad.

O: abierto a extensión, cerrado a modificación.

L: las subclases respetan el comportamiento base.

## 🧩 Patrón 2: Normalización de modelos en products
### 🎯 Objetivo

Optimizar el modelo Product mediante la normalización de las entidades relacionadas (Category, Condition, FoodType), siguiendo buenas prácticas de diseño relacional.

## 📍 Contexto

Antes, Product usaba choices estáticos, lo que:

Limitaba la edición desde el panel de administración.

Impedía relaciones y consultas más completas.

Requería modificar el código para añadir o cambiar valores.

## ⚙️ Implementación
```python
products/
 ├── modelos_normalizados/
 │   ├── category.py
 │   ├── condition.py
 │   └── food_type.py
 └── models.py
```

Los antiguos campos con choices fueron reemplazados por ForeignKeys a estos modelos normalizados.
Se reinicializaron las migraciones y base de datos para evitar conflictos.

Carga de datos inicial (ejemplo):

```python
from products.modelos_normalizados.food_type import FoodType

for tipo in ['Panadería', 'Galletas', 'Repostería', 'Frutas', 'Frituras', 
             'Dulces', 'Helados', 'Snacks', 'Comida rápida', 'Otros']:
    FoodType.objects.get_or_create(name=tipo)
```

## ✅ Resultados

**Consistencia:** evita errores por datos duplicados o mal escritos.

**Administración flexible:** los valores se gestionan desde Django Admin.

**Escalabilidad:** permite añadir nuevas entidades (como subcategorías) sin alterar el modelo principal.

## 🧩 Conclusión

La aplicación del Template Method Pattern y la normalización de modelos mejoraron la organización, mantenibilidad y escalabilidad del proyecto EafitTrade, alineándolo con principios de diseño limpio y arquitectura sólida en Django.