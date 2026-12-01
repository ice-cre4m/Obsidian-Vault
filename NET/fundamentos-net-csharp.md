# Fundamentos de .NET y C#

Guía de referencia que cubre los temas del curso de fundamentos de .NET: el motor de ejecución, la CLI, argumentos, conversiones seguras, `null`, métodos, modelado con clases, `enum` y `record`, guard clauses, colecciones, LINQ, archivos, serialización JSON y el patrón Facade.

---

## 1. El motor de .NET y cómo ejecuta tu código

C# no se ejecuta directamente en el hardware. El flujo general es:

1. El compilador (Roslyn) convierte tu código C# en **IL** (Intermediate Language), guardado en una DLL o EXE.
2. Al ejecutarse, el **CLR** (Common Language Runtime) compila el IL a código nativo de la máquina con el compilador **JIT** (Just-In-Time).
3. El CLR también gestiona la memoria (recolector de basura), las excepciones y la seguridad de tipos.

### Ejecución en tres sistemas

.NET puede correr en distintos entornos:

- **Windows**: .NET en Windows, con soporte para aplicaciones de escritorio (WPF, WinForms).
- **Linux / macOS**: .NET multiplataforma, ideal para APIs y servicios.
- **Navegador y móviles**: mediante Blazor WebAssembly, MAUI, etc.

---

## 2. Proyectos y la CLI de .NET

La CLI (`dotnet`) permite crear y gestionar proyectos desde la terminal.

```bash
dotnet new console -n MiApp     # crea un proyecto de consola
cd MiApp
dotnet build                    # compila el proyecto
dotnet run                      # compila y ejecuta
dotnet run -- Ana 25            # ejecuta pasando argumentos
dotnet test                     # ejecuta pruebas
dotnet clean                    # borra archivos generados
dotnet add package Newtonsoft.Json   # agrega un paquete NuGet
```

### Carpetas `bin` y `obj`

- **`bin/`**: contiene los archivos compilados (DLL, EXE). Es la salida final.
- **`obj/`**: contiene archivos temporales de compilación que usa el compilador internamente.

Ninguna de las dos carpetas se versiona en Git. En `.gitignore` se suelen excluir así:

```
bin/
obj/
```

---

## 3. Argumentos de línea de comandos

Los argumentos llegan al método `Main` como un arreglo de cadenas:

```csharp
static void Main(string[] args)
{
    Console.WriteLine($"Recibí {args.Length} argumentos");
    foreach (var arg in args)
        Console.WriteLine(arg);
}
```

En programas de nivel superior, la misma variable existe como `args`:

```csharp
Console.WriteLine($"Primer argumento: {args[0]}");
```

Ejecución:

```bash
dotnet run -- Ana 25
```

Siempre valida que existan argumentos antes de usarlos, porque acceder a `args[0]` sin argumentos lanza `IndexOutOfRangeException`:

```csharp
if (args.Length < 2)
{
    Console.WriteLine("Uso: MiApp <nombre> <edad>");
    return 1;   // código de salida de error
}
```

---

## 4. Conversión segura con `TryParse`

`int.Parse` lanza una excepción si el texto no es válido. `TryParse` devuelve `true` o `false` sin lanzar excepciones:

```csharp
Console.Write("Escribe tu edad: ");
string? entrada = Console.ReadLine();

if (int.TryParse(entrada, out int edad))
{
    Console.WriteLine($"Tienes {edad} años.");
}
else
{
    Console.WriteLine("Eso no es un número válido.");
}
```

Otros `TryParse` comunes: `double.TryParse`, `decimal.TryParse`, `DateTime.TryParse`, `bool.TryParse`.

---

## 5. `null`: validar la entrada del usuario

`null` significa "sin valor". Los tipos de referencia (como `string`) pueden ser `null`, y `Console.ReadLine()` puede devolver `null`.

### Tipos anulables y nulabilidad

```csharp
string? nombre = null;     // puede ser null
string apellido = "Ochoa"; // no debería ser null
```

### Validar antes de usar

```csharp
string? nombre = Console.ReadLine();

if (string.IsNullOrWhiteSpace(nombre))
{
    Console.WriteLine("El nombre no puede estar vacío.");
    return;
}

Console.WriteLine(nombre.ToUpper());   // seguro: ya sabemos que no es null
```

### Operadores para null

```csharp
string? texto = null;

int longitud = texto?.Length ?? 0;   // ?. evita el error y ?? da un valor por defecto
texto ??= "valor por defecto";       // asigna solo si es null
```

---

## 6. Exit codes

Un programa puede devolver un código al sistema operativo. Por convención, `0` indica éxito y cualquier otro valor indica error.

```csharp
if (args.Length == 0)
{
    Console.Error.WriteLine("Error: falta un argumento.");
    return 1;   // código de error
}

Console.WriteLine("Todo bien.");
return 0;       // éxito
```

En Bash puedes consultarlo con `echo $?`; en PowerShell, con `$LASTEXITCODE`.

---

## 7. Anatomía de un método

```csharp
// modificador  tipo de retorno  nombre   parámetros
public static     int             Sumar(int a, int b)
{
    return a + b;
}
```

Partes de la firma:

- **Modificador de acceso**: `public`, `private`, `internal`, `protected`.
- **Modificadores**: `static` (pertenece a la clase, no a una instancia).
- **Tipo de retorno**: `void` si no devuelve nada.
- **Parámetros**: pueden tener valores por defecto y modificadores como `out`, `ref`, `in` y `params`.

Llamada:

```csharp
int total = Sumar(3, 4);
```

Expresiones de cuerpo:

```csharp
static int Doble(int x) => x * 2;
```

---

## 8. Clases, `enum` y `record`

### Clases

Una clase agrupa datos y comportamiento:

```csharp
public class Producto
{
    public string Nombre { get; set; } = "";
    public decimal Precio { get; set; }

    public decimal ConIva() => Precio * 1.19m;
}
```

### `enum`

Un conjunto de valores con nombre, en lugar de números sueltos:

```csharp
public enum EstadoPedido
{
    Pendiente,
    Enviado,
    Entregado,
    Cancelado
}

EstadoPedido estado = EstadoPedido.Enviado;
```

### `record`

Un tipo pensado para datos inmutables. Compara por valor, no por referencia:

```csharp
public record Punto(int X, int Y);

var p1 = new Punto(1, 2);
var p2 = new Punto(1, 2);
Console.WriteLine(p1 == p2);       // True

var p3 = p1 with { Y = 5 };        // copia con un cambio
Console.WriteLine(p3);             // Punto { X = 1, Y = 5 }
```

Un `record` es útil para DTOs, respuestas de API o cualquier objeto que no debería cambiar después de creado.

---

## 9. Guard clauses: validación temprana

Una guard clause revisa las condiciones inválidas al principio del método y sale antes. Evita anidar muchos `if`:

```csharp
// Con anidamiento (difícil de leer)
public decimal Descuento(decimal precio, int cantidad)
{
    if (precio > 0)
    {
        if (cantidad > 0)
        {
            return cantidad >= 10 ? precio * 0.1m : 0;
        }
    }
    return 0;
}

// Con guard clauses (más claro)
public decimal Descuento(decimal precio, int cantidad)
{
    if (precio <= 0) throw new ArgumentOutOfRangeException(nameof(precio));
    if (cantidad <= 0) return 0;

    return cantidad >= 10 ? precio * 0.1m : 0;
}
```

---

## 10. Factory y `enum` juntos

Un método de fábrica crea objetos a partir de una entrada y centraliza la lógica de creación:

```csharp
public interface IFigura
{
    double Area();
}

public class Circulo : IFigura
{
    private readonly double _radio;
    public Circulo(double radio) => _radio = radio;
    public double Area() => Math.PI * _radio * _radio;
}

public class Cuadrado : IFigura
{
    private readonly double _lado;
    public Cuadrado(double lado) => _lado = lado;
    public double Area() => _lado * _lado;
}

public enum TipoFigura { Circulo, Cuadrado }

public static class FiguraFactory
{
    public static IFigura Crear(TipoFigura tipo, double medida) => tipo switch
    {
        TipoFigura.Circulo => new Circulo(medida),
        TipoFigura.Cuadrado => new Cuadrado(medida),
        _ => throw new ArgumentException("Tipo desconocido", nameof(tipo))
    };
}

// Uso
IFigura f = FiguraFactory.Crear(TipoFigura.Circulo, 3);
Console.WriteLine(f.Area());
```

---

## 11. Colecciones

### `List<T>`: lista ordenada y dinámica

```csharp
var nombres = new List<string> { "Ana", "Luis" };
nombres.Add("Marta");
nombres.Remove("Luis");
Console.WriteLine(nombres.Contains("Ana"));   // True
```

### `Dictionary<TClave, TValor>`: búsqueda por clave

```csharp
var precios = new Dictionary<string, decimal>
{
    ["Café"] = 4500m,
    ["Pan"] = 1200m
};

if (precios.TryGetValue("Café", out decimal valor))
{
    Console.WriteLine(valor);
}
```

### `HashSet<T>`: valores únicos

```csharp
var etiquetas = new HashSet<string> { "csharp", "dotnet", "csharp" };
Console.WriteLine(etiquetas.Count);   // 2  (no admite duplicados)
```

---

## 12. LINQ: consultas sobre colecciones

LINQ (Language Integrated Query) permite filtrar, transformar y agrupar datos con una sintaxis parecida a SQL o a métodos encadenados.

```csharp
using System.Linq;

var numeros = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };

// Filtrar
var pares = numeros.Where(n => n % 2 == 0);

// Transformar
var cuadrados = numeros.Select(n => n * n);

// Calcular
int suma = numeros.Sum();
int maximo = numeros.Max();
int cantidad = numeros.Count(n => n > 4);

// Ordenar
var descendente = numeros.OrderByDescending(n => n);

// Agrupar
var productos = new[]
{
    new { Nombre = "Café", Categoria = "Bebida" },
    new { Nombre = "Té", Categoria = "Bebida" },
    new { Nombre = "Pan", Categoria = "Panadería" }
};

var grupos = productos.GroupBy(p => p.Categoria);

foreach (var g in grupos)
{
    Console.WriteLine($"{g.Key}: {g.Count()} producto(s)");
}
```

Sintaxis de consulta equivalente:

```csharp
var pares2 = from n in numeros
             where n % 2 == 0
             select n;
```

### Consultar y transformar después de `Where`

```csharp
var resumen = numeros
    .Where(n => n > 2)
    .OrderBy(n => n)
    .Select(n => $"Número {n}")
    .ToList();
```

---

## 13. Manejo de archivos

### Leer y escribir texto

```csharp
using System.IO;

// Escribir (sobrescribe)
File.WriteAllText("datos.txt", "Hola, archivo");

// Agregar al final
File.AppendAllText("datos.txt", "\nOtra línea");

// Leer todo
string contenido = File.ReadAllText("datos.txt");

// Leer por líneas
string[] lineas = File.ReadAllLines("datos.txt");

// Comprobar existencia
if (File.Exists("datos.txt")) { /* ... */ }
```

### Rutas multiplataforma

```csharp
string ruta = Path.Combine("datos", "inventario.json");
```

Usa `Path.Combine` en lugar de concatenar con `\` o `/`, para que funcione en Windows y en Linux.

### Directorios

```csharp
Directory.CreateDirectory("datos");
```

---

## 14. Serialización JSON

Serializar es convertir un objeto en texto JSON. Deserializar es hacer lo inverso. Se usa `System.Text.Json`, incluido en .NET:

```csharp
using System.Text.Json;

public class Producto
{
    public string Nombre { get; set; } = "";
    public int Stock { get; set; }
}

var producto = new Producto { Nombre = "Café", Stock = 20 };

// Objeto -> JSON
string json = JsonSerializer.Serialize(producto, new JsonSerializerOptions
{
    WriteIndented = true
});

File.WriteAllText("producto.json", json);

// JSON -> objeto
string leido = File.ReadAllText("producto.json");
Producto? recuperado = JsonSerializer.Deserialize<Producto>(leido);

Console.WriteLine(recuperado?.Nombre);
```

Siempre revisa si el resultado de `Deserialize` es `null`, porque el JSON puede estar mal formado o vacío.

---

## 15. `StringBuilder`: construir texto eficientemente

Cada concatenación con `+` dentro de un bucle crea un `string` nuevo. `StringBuilder` modifica un mismo búfer:

```csharp
using System.Text;

var sb = new StringBuilder();

sb.AppendLine("REPORTE DE INVENTARIO");
sb.AppendLine("---------------------");

foreach (var p in productos)
{
    sb.AppendLine($"{p.Nombre,-10} {p.Categoria}");
}

string reporte = sb.ToString();
Console.WriteLine(reporte);
```

Úsalo cuando armes textos largos o generes muchas líneas en un bucle.

---

## 16. Patrón Facade

Facade ofrece una interfaz sencilla que oculta varias clases internas que trabajan juntas:

```csharp
// Subsistemas
public class GestorInventario
{
    public void Agregar(string nombre, int cantidad) { /* ... */ }
}

public class GestorArchivos
{
    public void Guardar(string ruta, string contenido) => File.WriteAllText(ruta, contenido);
}

public class GeneradorReportes
{
    public string Generar() => "Reporte...";
}

// Facade: una sola puerta de entrada
public class InventarioFacade
{
    private readonly GestorInventario _inventario = new();
    private readonly GestorArchivos _archivos = new();
    private readonly GeneradorReportes _reportes = new();

    public void AgregarProducto(string nombre, int cantidad)
    {
        _inventario.Agregar(nombre, cantidad);
    }

    public void ExportarReporte(string ruta)
    {
        _archivos.Guardar(ruta, _reportes.Generar());
    }
}

// Uso: el cliente no necesita conocer los subsistemas
var inv = new InventarioFacade();
inv.AgregarProducto("Café", 20);
inv.ExportarReporte("reporte.txt");
```

---

## 17. Ejemplo integrador: menú con persistencia JSON

Este ejemplo junta varios temas del curso: argumentos, `TryParse`, `null`, enums, colecciones, LINQ, JSON y guard clauses.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text.Json;

public enum Accion { Listar, Agregar, Salir }

public class Producto
{
    public string Nombre { get; set; } = "";
    public int Stock { get; set; }
}

public static class Almacen
{
    private const string Ruta = "inventario.json";

    public static List<Producto> Cargar()
    {
        if (!File.Exists(Ruta)) return new List<Producto>();

        string json = File.ReadAllText(Ruta);
        return JsonSerializer.Deserialize<List<Producto>>(json) ?? new List<Producto>();
    }

    public static void Guardar(List<Producto> productos)
    {
        string json = JsonSerializer.Serialize(productos, new JsonSerializerOptions { WriteIndented = true });
        File.WriteAllText(Ruta, json);
    }
}

public static class Program
{
    public static int Main(string[] args)
    {
        var productos = Almacen.Cargar();
        bool continuar = true;

        while (continuar)
        {
            Console.WriteLine("\n1. Listar  2. Agregar  3. Salir");
            Console.Write("Opción: ");

            if (!int.TryParse(Console.ReadLine(), out int opcion))
            {
                Console.WriteLine("Opción no válida.");
                continue;
            }

            switch (opcion)
            {
                case 1:
                    productos
                        .OrderBy(p => p.Nombre)
                        .ToList()
                        .ForEach(p => Console.WriteLine($"{p.Nombre}: {p.Stock}"));
                    break;

                case 2:
                    Console.Write("Nombre: ");
                    string? nombre = Console.ReadLine();
                    if (string.IsNullOrWhiteSpace(nombre))
                    {
                        Console.WriteLine("El nombre no puede estar vacío.");
                        break;
                    }

                    Console.Write("Stock: ");
                    if (!int.TryParse(Console.ReadLine(), out int stock) || stock < 0)
                    {
                        Console.WriteLine("Stock no válido.");
                        break;
                    }

                    productos.Add(new Producto { Nombre = nombre, Stock = stock });
                    Almacen.Guardar(productos);
                    Console.WriteLine("Producto guardado.");
                    break;

                case 3:
                    continuar = false;
                    break;

                default:
                    Console.WriteLine("Opción fuera de rango.");
                    break;
            }
        }

        return 0;
    }
}
```

---

## Resumen rápido

- **Ejecución**: código C# → IL → JIT → código nativo, administrado por el CLR.
- **CLI**: `dotnet new`, `build`, `run`, `test`, `add package`. `bin/` y `obj/` no se versionan.
- **Entrada**: `args` para argumentos, `TryParse` para conversiones seguras, `??`/`?.` para `null`.
- **Salida**: `return 0` para éxito, distinto de 0 para error.
- **Modelado**: clases, `enum` para estados fijos, `record` para datos inmutables.
- **Validación**: guard clauses al inicio de los métodos.
- **Colecciones**: `List<T>`, `Dictionary<K,V>`, `HashSet<T>`; LINQ para consultarlas.
- **Persistencia**: `File` y `Path` para archivos, `System.Text.Json` para JSON.
- **Diseño**: Factory para crear objetos, Facade para simplificar subsistemas.
