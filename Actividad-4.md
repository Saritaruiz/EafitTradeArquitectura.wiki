# Aplicación de Patrón de Diseño en Python

## Patrón elegido: Strategy Pattern

El **Patrón Strategy** permite definir una familia de algoritmos, encapsularlos y hacerlos intercambiables dinámicamente sin modificar el código del cliente.

En nuestro proyecto **EAFIT Trade**, aplicamos este patrón en la funcionalidad de **listado y ordenamiento de productos** dentro de la vista 'home()'.
  
Antes, la vista tenía condicionales que elegían cómo ordenar los productos (por precio, fecha, popularidad, etc.).  
Ahora, cada estrategia de ordenamiento está separada en su propia clase, lo que facilita agregar, modificar o eliminar estrategias sin alterar el código principal.

---

## Motivo de la elección:

Elegimos el **patrón Strategy** porque:

- El algoritmo de ordenamiento de productos podía cambiar frecuentemente según nuevos criterios (fecha, precio, popularidad, relevancia, etc.).  
- Queríamos eliminar la lógica rígida basada en `if/else` y reemplazarla con una solución extensible y mantenible.
- Permite aplicar el **principio de abierto/cerrado (Open/Closed Principle)**: el código puede extenderse sin modificarse.

---

## Antes (sin patrón)

Antes, el ordenamiento estaba directamente dentro de la vista principal 'home()':

```python
def home(request):
    products = Product.objects.all()
    sort = request.GET.get('sort', '')

    if sort == 'price_asc':
        products = products.order_by('price')
    elif sort == 'price_desc':
        products = products.order_by('-price')
    elif sort == 'popularity':
        products = products.order_by('-favorites')
    else:
        products = products.order_by('-published_at')

    return render(request, 'products/home.html', {'products': products})
```

Problemas del enfoque anterior:

- Alta dependencia del código: cualquier nuevo tipo de ordenamiento requería modificar esta vista.
- Violación del principio Open/Closed.
- Dificultad para realizar pruebas unitarias sobre cada algoritmo de ordenamiento.
- Aumento del acoplamiento y del tamaño del método home.

## Ahora (con patrón)

```python
from .strategies.product_sorting import (
    RecentStrategy, PriceAscStrategy, PriceDescStrategy, PopularityStrategy
)

def home(request):
    products = Product.objects.all()
    sort = request.GET.get('sort', 'recent')

    # Selecciona estrategia de ordenamiento
    strategies = {
        'recent': RecentStrategy(),
        'price_asc': PriceAscStrategy(),
        'price_desc': PriceDescStrategy(),
        'popularity': PopularityStrategy(),
    }
    strategy = strategies.get(sort, RecentStrategy())

    # Aplica la estrategia seleccionada
    products = strategy.sort(products)

    return render(request, 'products/home.html', {'products': products})
```

Beneficios del enfoque anterior:
- Extensibilidad: Ahora agregar un nuevo criterio de orden (por ejemplo, “mejor calificados”) solo requiere crear una nueva clase que implemente SortStrategy.
- Código más limpio: La vista home() se mantiene simple y clara.
- Desacoplamiento: La vista no depende de detalles de cada algoritmo.
- Reutilización: Las estrategias pueden usarse en otras vistas o APIs (por ejemplo, dentro del chatbot).


---
## Conclusión
El patrón Strategy permitió refactorizar una lógica rígida en un sistema modular y flexible.
Gracias a este patrón, el sistema cumple mejor con los principios SOLID, y puede adaptarse a nuevos requerimientos sin riesgo de romper la funcionalidad existente.


## Patrón 2: Singleton Pattern

El **Patrón Singleton** garantiza que una clase tenga una única instancia en todo el sistema y proporciona un punto de acceso global a ella.
Su objetivo es controlar la creación de objetos cuando solo debe existir una instancia compartida, optimizando el uso de recursos y evitando configuraciones repetitivas.

En nuestro proyecto **EAFIT Trade**, aplicamos este patrón en la clase GeminiProcessor, encargada de procesar las consultas del chatbot inteligente que utiliza la API de Gemini para generar palabras clave de búsqueda.

Antes, cada vez que se realizaba una consulta, se creaba una nueva instancia de GeminiProcessor, lo que implicaba volver a cargar la clave de API y la configuración del modelo en cada petición.
Ahora, con Singleton, solo se crea una instancia única y se reutiliza durante toda la ejecución del servidor.

---

## Motivo de la elección:

Elegimos el **patrón Singleton** porque:
- La clase GeminiProcessor se usa frecuentemente y siempre requiere la misma configuración (API Key, modelo, endpoint).
- Repetir la inicialización en cada solicitud generaba carga innecesaria y posible consumo adicional de recursos.
- Este patrón mejora la eficiencia y consistencia, asegurando que el procesador de consultas se inicialice una sola vez.
- Se mantiene el mismo comportamiento externo (la vista no cambia), cumpliendo con el principio de sustitución de Liskov.

---

## Antes (sin patrón)

```python
class GeminiProcessor:
    def __init__(self):
        load_dotenv('GEMINI_API_KEY.env')
        self.api_key = os.getenv('GEMINI_API_KEY')
        self.model_name = "gemini-1.5-flash"
        self.api_url = f"https://generativelanguage.googleapis.com/v1beta/models/{self.model_name}:generateContent"

    def process_query(self, query):
        # Envía la consulta a la API de Gemini
        response = requests.post(
            self.api_url,
            headers={
                "Content-Type": "application/json",
                "x-goog-api-key": self.api_key
            },
            json={"contents": [{"parts": [{"text": query}]}]}
        )
        return response.json()
```

Problemas del enfoque anterior:

- Cada vez que se llamaba a GeminiProcessor(), se recargaba la configuración del modelo y la API Key.
- Ineficiencia: múltiples instancias innecesarias.
- Potencial duplicación de recursos y pérdida de rendimiento.

## Ahora (con patrón)

```python
class GeminiProcessor:
    _instance = None  # Almacena la instancia única

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super(GeminiProcessor, cls).__new__(cls)
            cls._instance._initialize()
        return cls._instance

    def _initialize(self):
        # Inicialización única
        load_dotenv('GEMINI_API_KEY.env')
        self.api_key = os.getenv('GEMINI_API_KEY')
        self.model_name = "gemini-1.5-flash"
        self.api_url = f"https://generativelanguage.googleapis.com/v1beta/models/{self.model_name}:generateContent"

    def process_query(self, query):
        # Procesamiento idéntico al anterior
        response = requests.post(
            self.api_url,
            headers={
                "Content-Type": "application/json",
                "x-goog-api-key": self.api_key
            },
            json={"contents": [{"parts": [{"text": query}]}]}
        )
        return response.json()
```

Beneficios del enfoque anterior:
- Instancia única: la configuración del modelo se realiza solo una vez.
- Mayor eficiencia: se evita recargar la API Key o reconectarse en cada búsqueda.
- Menor consumo de recursos: menos llamadas redundantes a la API y al archivo .env.
- Interfaz idéntica: no fue necesario modificar las vistas (views.py), garantizando compatibilidad completa.
- Cumple principios SOLID: especialmente el de Responsabilidad Única y el de Abierto/Cerrado (la clase puede extenderse sin ser modificada).

---
## Conclusión
El **patrón Singleton** permitió optimizar la inicialización de la clase GeminiProcessor sin alterar su comportamiento externo ni las vistas del sistema.
Gracias a esta refactorización, el proyecto es más eficiente, mantiene un único punto de configuración y reduce la duplicación de recursos.
En conjunto con el patrón Strategy, mejora la arquitectura general del sistema, promoviendo modularidad, reutilización y mantenimiento a largo plazo.
