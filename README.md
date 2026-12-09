# Listas Simplemente Enlazadas en C# (.NET)

Taller académico de **Estructuras de Datos en C#** (Universitaria de Colombia) enfocado en la implementación propia de listas simplemente enlazadas aplicando encapsulamiento, separación de responsabilidades y manipulación directa de referencias, **sin utilizar colecciones predefinidas** (`List<T>`, `LinkedList<T>`, `ArrayList`, arreglos ni matrices).

---

## Estructura del repositorio

```text
Taller_ListasEnlazadas_CSharp/
├── .gitignore
├── README.md
├── TallerListasEnlazadas.sln           # Solución completa de Visual Studio
├── InventarioInteligente/              # Reto académico principal (Sección 10)
│   ├── InventarioInteligente.sln
│   ├── InventarioInteligente.csproj
│   ├── Producto.cs                     # Modelo de datos y validaciones de negocio
│   ├── NodoProducto.cs                 # Nodo con Dato (Producto) y Siguiente (NodoProducto?)
│   ├── ListaProductos.cs               # Lista simplemente enlazada propia + retos opcionales
│   └── Program.cs                      # Menú interactivo y validación de entradas
├── ListaEstudiantes/                   # Ejercicio guiado (Secciones 4 a 8)
│   ├── ListaEstudiantes.csproj
│   ├── Estudiante.cs
│   ├── Nodo.cs
│   ├── ListaEnlazada.cs
│   └── Program.cs
└── docs/
    ├── DIAGRAMAS.md                    # Diagramas UML y trazabilidad de nodos/enlaces
    ├── MATRIZ_PRUEBAS.md               # Matriz de pruebas funcionales (Moodle)
    └── SUSTENTACION.md                 # Respuestas a las 10 preguntas de sustentación
```

---

## Requisitos y ejecución

### Opción 1: Visual Studio Community (recomendado para el taller)
1. Abrir `TallerListasEnlazadas.sln` (o `InventarioInteligente/InventarioInteligente.sln`).
2. Establecer **InventarioInteligente** como proyecto de inicio (*Set as Startup Project*).
3. Presionar **F5** o **Ctrl + F5** para compilar y ejecutar en consola.

### Opción 2: Consola con .NET SDK (.NET 8 o superior)
```bash
# Ejecutar el reto principal (Inventario Inteligente)
dotnet run --project InventarioInteligente

# Ejecutar el ejercicio guiado (Registro Estudiantil)
dotnet run --project ListaEstudiantes
```

---

## Funcionalidades implementadas — Inventario Inteligente

| Opción | Método | Descripción | Complejidad (peor caso) |
| :---: | :--- | :--- | :---: |
| 1 | `InsertarInicio(Producto)` | Registra un producto al comienzo (rechaza códigos duplicados). | $O(n)$ (enlace $O(1)$) |
| 2 | `InsertarFinal(Producto)` | Registra un producto al final (rechaza códigos duplicados). | $O(n)$ |
| 3 | `MostrarProductos()` | Recorre desde `cabeza` mostrando toda la información de cada producto. | $O(n)$ |
| 4 | `BuscarProducto(int)` | Localiza un producto por su código único. | $O(n)$ |
| 5 | `EliminarProducto(int)` | Desvincula el nodo por código conservando los enlaces (inicio, medio, fin o único). | $O(n)$ |
| 6 | `ActualizarCantidad(int, int)` | Actualiza existencias validando que no sean negativas. | $O(n)$ |
| 7 | `ContarProductos()` / `ContarUnidadesTotales()` | Cuenta referencias (nodos) y total de unidades físicas en inventario. | $O(n)$ |
| 8 | `CalcularValorInventario()` | Suma `Precio × Cantidad` de todos los nodos. | $O(n)$ |
| 9 | `ProductoMasCaro()` | Identifica el producto con el mayor precio unitario. | $O(n)$ |
| 10 | `ProductosBajoStock(int)` | Lista productos con cantidad estrictamente menor que 5. | $O(n)$ |
| 11 | `OrdenarPorPrecio()` *(Reto adicional)* | Ordena de menor a mayor precio re-enlazando nodos directamente (sin arreglos). | $O(n^2)$ / Espacio $O(1)$ |
| 12 | `InvertirLista()` *(Reto adicional)* | Invierte el orden de los nodos reorientando referencias `Siguiente`. | $O(n)$ / Espacio $O(1)$ |
| 13 | `CargarDatosPrueba()` *(Utilidad)* | Carga automáticamente los 8 productos de prueba de la sección 10.4. | $O(n)$ |
| 0 | Salir | Finaliza la ejecución de la aplicación. | $O(1)$ |

### Validaciones contempladas
- Códigos repetidos o no positivos (`<= 0`) son rechazados.
- Nombres y categorías vacíos o compuestos solo por espacios son rechazados.
- Precios menores o iguales a cero (`<= 0`) o con formato inválido son rechazados.
- Cantidades negativas (`< 0`) son rechazadas tanto al registrar como al actualizar.
- Todas las operaciones contemplan listas vacías (`cabeza == null`) y códigos inexistentes sin provocar excepciones.
- **Sin colecciones predefinidas:** `<ImplicitUsings>disable</ImplicitUsings>` y cero uso de `List<T>`, `LinkedList<T>`, `ArrayList`, vectores o matrices.

---

## Diagrama UML de clases (`InventarioInteligente`)

```mermaid
classDiagram
    class Producto {
        +int Codigo
        +string Nombre
        +string Categoria
        +decimal Precio
        +int Cantidad
        +decimal ValorSubtotal
        +Producto(int codigo, string nombre, string categoria, decimal precio, int cantidad)
        +ActualizarCantidad(int nuevaCantidad) bool
        +FormatearMoneda(decimal valor)$ string
        +ToString() string
    }

    class NodoProducto {
        +Producto Dato
        +NodoProducto? Siguiente
        +NodoProducto(Producto producto)
    }

    class ListaProductos {
        -NodoProducto? cabeza
        +ListaProductos()
        +EstaVacia() bool
        +InsertarInicio(Producto producto) bool
        +InsertarFinal(Producto producto) bool
        +MostrarProductos() void
        +BuscarProducto(int codigo) Producto?
        +EliminarProducto(int codigo) bool
        +ActualizarCantidad(int codigo, int nuevaCantidad) bool
        +ContarProductos() int
        +ContarUnidadesTotales() int
        +CalcularValorInventario() decimal
        +ProductoMasCaro() Producto?
        +ProductosBajoStock(int umbral) void
        +OrdenarPorPrecio() bool
        +InvertirLista() bool
    }

    class Program {
        +Main()$ void
        -MostrarMenu()$ void
        -CargarDatosPrueba(ListaProductos inventario)$ void
        -LeerProducto()$ Producto
        -LeerEntero(string mensaje)$ int
        -LeerEnteroPositivo(string mensaje)$ int
        -LeerEnteroNoNegativo(string mensaje)$ int
        -LeerTextoNoVacio(string mensaje)$ string
        -LeerPrecioPositivo(string mensaje)$ decimal
    }

    NodoProducto --> Producto : contiene Dato
    NodoProducto --> NodoProducto : Siguiente
    ListaProductos o-- NodoProducto : cabeza
    Program --> ListaProductos : gestiona
```

---

## Diagrama de nodos y enlaces

Estado de la lista tras cargar los 8 productos de prueba mediante `InsertarFinal()`:

```mermaid
flowchart LR
    C["Cabeza"] --> N201["201: Teclado\n$85.000 | Cant: 10"]
    N201 --> N202["202: Mouse\n$45.000 | Cant: 15"]
    N202 --> N203["203: Monitor\n$650.000 | Cant: 3"]
    N203 --> N204["204: Disco SSD\n$220.000 | Cant: 8"]
    N204 --> N205["205: Memoria RAM\n$160.000 | Cant: 4"]
    N205 --> N206["206: Computador portátil\n$2.500.000 | Cant: 2"]
    N206 --> N207["207: Cámara web\n$120.000 | Cant: 12"]
    N207 --> N208["208: Audífonos\n$95.000 | Cant: 6"]
    N208 --> NULL(["null"])
```

> Ver más diagramas detallados (inserción, eliminación intermedia, ordenamiento e inversión) en [docs/DIAGRAMAS.md](docs/DIAGRAMAS.md).

---

## Datos de prueba y resultados de referencia (Sección 10.4)

| Código | Producto | Categoría | Precio (COP) | Cantidad | Subtotal (COP) | Bajo stock (< 5) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 201 | Teclado | Periféricos | \$85.000 | 10 | \$850.000 | No |
| 202 | Mouse | Periféricos | \$45.000 | 15 | \$675.000 | No |
| 203 | Monitor | Pantallas | \$650.000 | 3 | \$1.950.000 | **Sí** |
| 204 | Disco SSD | Almacenamiento | \$220.000 | 8 | \$1.760.000 | No |
| 205 | Memoria RAM | Componentes | \$160.000 | 4 | \$640.000 | **Sí** |
| 206 | Computador portátil | Equipos | \$2.500.000 | 2 | \$5.000.000 | **Sí** |
| 207 | Cámara web | Periféricos | \$120.000 | 12 | \$1.440.000 | No |
| 208 | Audífonos | Audio | \$95.000 | 6 | \$570.000 | No |

- **Referencias totales (`ContarProductos`):** `8`
- **Unidades totales (`ContarUnidadesTotales`):** `60`
- **Valor total del inventario (`CalcularValorInventario`):** `$12.885.000 COP`
- **Producto más caro (`ProductoMasCaro`):** `Computador portátil ($2.500.000 COP)`
- **Productos con bajo stock (`ProductosBajoStock`):** `Monitor (3)`, `Memoria RAM (4)` y `Computador portátil (2)`

---

## Documentación adicional del taller

- **Diagramas UML y de enlaces:** [docs/DIAGRAMAS.md](docs/DIAGRAMAS.md)
- **Matriz de pruebas funcionales:** [docs/MATRIZ_PRUEBAS.md](docs/MATRIZ_PRUEBAS.md)
- **Preguntas de sustentación resueltas:** [docs/SUSTENTACION.md](docs/SUSTENTACION.md)

---

## Conclusiones: ventajas y limitaciones de las listas simplemente enlazadas

### Ventajas
1. **Tamaño dinámico real:** la estructura crece y se reduce según la demanda del inventario sin necesidad de definir una capacidad máxima fija ni copiar elementos al redimensionar (a diferencia de arreglos/matrices estáticas).
2. **Inserciones y eliminaciones locales eficientes:** una vez localizado el punto de modificación, enlazar o desvincular un nodo únicamente requiere reasignar referencias ($O(1)$), sin desplazar bloques contiguos de memoria.
3. **Asignación de memoria flexible:** los nodos pueden ubicarse en direcciones no contiguas del *heap*, y al desvincularse un nodo inalcanzable, el *Garbage Collector* de .NET recupera su memoria automáticamente.

### Limitaciones
1. **Ausencia de acceso aleatorio por índice:** para consultar la posición $k$ o buscar por código es obligatorio recorrer secuencialmente desde `cabeza`, lo que implica complejidad $O(n)$.
2. **Sobrecarga de memoria por nodo:** cada elemento requiere espacio adicional para el objeto nodo y su referencia `Siguiente`, además de menor localidad de caché frente a arreglos contiguos.
3. **Recorrido unidireccional:** al existir únicamente el enlace `Siguiente`, no es posible retroceder desde un nodo dado; operaciones como eliminar un nodo intermedio exigen mantener una referencia `anterior`, y validar duplicados vuelve $O(n)$ incluso la inserción al inicio.
