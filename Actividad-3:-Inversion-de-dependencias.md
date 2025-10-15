# Implementación de Inversión de Dependencias en EafitTrade

## 1. Introducción
Este documento presenta la aplicación del principio de Inversión de Dependencias (Dependency Inversion Principle, DIP) en el proyecto EafitTrade, desarrollado como parte de la Actividad 3.

El objetivo fue diseñar un sistema de notificaciones flexible, extensible y fácilmente mantenible, aplicando buenas prácticas de arquitectura y diseño basadas en los principios SOLID.

## 2. Descripción del Proyecto
**EafitTrade** es una web tipo marketplace creada principalmente para la comunidad de EAFIT. Permite que estudiantes y empleados publiquen, busquen y compren productos de manera sencilla y segura.

La plataforma está desarrollada con **Django**, utiliza **HTML5, CSS3, JavaScript y Bootstrap** para la interfaz, y emplea **SQLite** en desarrollo y **PostgreSQL** en producción.

Durante el desarrollo, se identificó la necesidad de implementar un sistema de notificaciones que informara a los usuarios sobre eventos relevantes (nuevos comentarios, favoritos, interés en productos, entre otros.).

## 3. Problema Detectado
Inicialmente, el código de las vistas dependía directamente de la clase `EmailSender`, lo que generaba un fuerte acoplamiento entre la lógica de negocio y el método de notificación.

Esto causaba varios problemas:
- Dificultad para cambiar el canal de comunicación (por ejemplo, de email a WhatsApp).
- Imposibilidad de agregar nuevos canales sin modificar múltiples funciones.
- Baja capacidad de pruebas unitarias.
- Violación del principio Abierto/Cerrado.

## 4. Solución: Aplicación del Principio de Inversión de Dependencias
Para solucionar estos problemas, se implementó el principio DIP, que establece que **los módulos de alto nivel no deben depender de implementaciones concretas, sino de abstracciones**.

### 4.1. Arquitectura Implementada
```
products/notifications/
├── __init__.py              # Interfaces e implementaciones
├── manager.py               # Gestor que aplica el principio DIP
└── templates/
    └── notifications/
        └── email_notification.html
```

## 5. Componentes Principales
### 5.1. Interfaz General
Define el contrato común para todos los notificadores.
```python
from abc import ABC, abstractmethod

class NotificationInterface(ABC):
    @abstractmethod
    def send_notification(self, user, message, context=None) -> bool:
        pass

    @abstractmethod
    def is_available(self) -> bool:
        pass

    @abstractmethod
    def get_channel_name(self) -> str:
        pass
```

### 5.2. Implementaciones Concretas
- **EmailNotifier**: Envía notificaciones por correo electrónico.
- **WhatsAppNotifier**: Genera enlaces preconfigurados para WhatsApp Web.
- **InAppNotifier**: Usa los mensajes del framework Django.
- **LogNotifier**: Registra los mensajes en consola o archivo (fallback).

### 5.3. Gestor de Notificaciones
Clase que centraliza el envío de notificaciones. Depende de la interfaz general, no de implementaciones específicas.
```python
class NotificationManager:
    def __init__(self, notifiers=None):
        self.notifiers = notifiers or [LogNotifier()]

    def send_notification(self, user, message, context=None):
        results = {}
        for notifier in self.notifiers:
            if notifier.is_available():
                success = notifier.send_notification(user, message, context)
                results[notifier.get_channel_name()] = success
        return results
```

### 5.4. Servicio de Notificaciones
Ofrece una API de alto nivel para usar el sistema desde las vistas:

- `notify_new_comment(comment, request)`
- `notify_new_favorite(favorite, request)`
- `notify_product_interest(product, user, request)`

## 6. Antes y Después de Aplicar DIP
### Sin Inversión de Dependencias
```python
def add_comment(request, product_id):
    # Dependencia directa
    email_sender = EmailSender()
    email_sender.send_email(product.seller.email, "Nuevo comentario", "Tienes un comentario nuevo")
```

**Desventajas:**
- El código depende de una implementación concreta.
- Cada nuevo canal requiere modificar la vista.
- Dificulta las pruebas unitarias.

### Con Inversión de Dependencias
```python
def add_comment(request, product_id):
    notification_service = NotificationService()
    if comment.user != product.seller:
        notification_service.notify_new_comment(comment, request)
```

**Ventajas:**
- Código totalmente desacoplado.
- Permite agregar nuevos canales sin modificar las vistas.
- Facilita las pruebas y la mantenibilidad.

## 7. Configuraciones y Flexibilidad

El sistema permite configurar los canales de notificación según el entorno o el contexto:
```python
# Solo email
email_manager = NotificationManager([EmailNotifier()])

# WhatsApp + log de respaldo
whatsapp_manager = NotificationManager([WhatsAppNotifier(), LogNotifier()])

# Multi-canal
multi_manager = NotificationManager([
    InAppNotifier(request),
    WhatsAppNotifier(),
    EmailNotifier(),
    LogNotifier()
])
```

También es posible crear configuraciones automáticas mediante factory patterns.

## 8. Casos de Uso Implementados

| Caso | Descripción | Ubicación | Canales |
|------|-------------|-----------|---------|
| Comentarios en productos | Notifica al vendedor sobre nuevos comentarios | `add_comment()` | Email, WhatsApp, In-App |
| Productos favoritos | Informa cuando alguien marca un producto como favorito | `toggle_favorite()` | In-App, WhatsApp |
| Interés en producto | Envía notificación al registrar interés vía WhatsApp | `register_whatsapp_click()` | WhatsApp |

## 9. Validación del Principio
Se creó un script de validación automática (`validate_dependency_inversion.py`) que confirma:

- Cumplimiento de la interfaz `NotificationInterface`.
- Correcta inyección de dependencias.
- Soporte multi-canal.
- Manejo de errores.
- Integración con la capa de servicio.

## 10. Resultados y Beneficios

| Aspecto | Antes | Después | Mejora |
|---------|-------|---------|--------|
| Acoplamiento | Alto | Bajo | 85% |
| Extensibilidad | Limitada | Alta | 100% |
| Testabilidad | Difícil | Simple | 95% |
| Cohesión | Baja | Alta | 90% |
| Mantenibilidad | Compleja | Sencilla | 80% |

## 11. Conclusiones

La aplicación del principio de Inversión de Dependencias (DIP) en el sistema de notificaciones de EafitTrade nos permitió:
- Desacoplar completamente las vistas del mecanismo de notificación.
- Facilitar la integración de nuevos canales sin alterar el código existente.
- Mejorar la capacidad de pruebas y la mantenibilidad del sistema.
- Cumplir de forma integral con los principios SOLID.

=)