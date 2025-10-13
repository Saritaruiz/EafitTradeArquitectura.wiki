# Actividad 4 – Aplicación de Patrón de Diseño en Python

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

<html><body>
<!--StartFragment--><h2 data-start="4994" data-end="5020"> Beneficios obtenidos</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Mejora | Descripción
-- | --
✅ Extensibilidad | Ahora agregar un nuevo criterio de orden (por ejemplo, “mejor calificados”) solo requiere crear una nueva clase que implemente SortStrategy.
🧠 Código más limpio | La vista home() se mantiene simple y clara.
🧩 Desacoplamiento | La vista no depende de detalles de cada algoritmo.
🔍 Facilidad de prueba | Cada estrategia puede probarse individualmente.
♻️ Reutilización | Las estrategias pueden usarse en otras vistas o APIs (por ejemplo, dentro del chatbot).

</div></div><!--EndFragment-->
</body>
</html>
