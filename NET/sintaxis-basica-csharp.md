# Fundamentos de sintaxis básica de C#

Guía de referencia con los conceptos básicos del lenguaje C# (versión moderna, .NET 8 o superior).

---

## 1. Estructura de un programa

### Forma clásica

```csharp
using System;

namespace MiPrimerPrograma
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("¡Hola, mundo!");
        }
    }
}
```

### Forma moderna (instrucciones de nivel superior)

Desde C# 9, un programa puede ser solo esto:

```csharp
Console.WriteLine("¡Hola, mundo!");
```

### Puntos clave

- `using` importa un espacio de nombres (por ejemplo, `using System;`).
- `namespace` agrupa clases relacionadas.
- Cada instrucción termina con punto y coma `;`.
- C# distingue entre mayúsculas y minúsculas (`Console` no es lo mismo que `console`).
- Los bloques de código se delimitan con llaves `{ }`.

---

## 2. Comentarios

```csharp
// Comentario de una línea

/* Comentario
   de varias líneas */

/// <summary>
/// Comentario de documentación XML (se usa en métodos y clases).
/// </summary>
```

---

## 3. Variables y tipos de datos

### Tipos básicos

| Tipo      | Descripción                          | Ejemplo                  |
|-----------|--------------------------------------|--------------------------|
| `int`     | Entero de 32 bits                    | `int edad = 25;`         |
| `long`    | Entero de 64 bits                    | `long poblacion = 8000000000L;` |
| `float`   | Decimal de precisión simple          | `float altura = 1.75f;`  |
| `double`  | Decimal de precisión doble (por defecto) | `double pi = 3.14159;` |
| `decimal` | Decimal de alta precisión (dinero)   | `decimal precio = 19.99m;` |
| `bool`    | Verdadero o falso                    | `bool activo = true;`    |
| `char`    | Un solo carácter                     | `char letra = 'A';`      |
| `string`  | Cadena de texto                      | `string nombre = "Ana";` |

### Declaración e inicialización

```csharp
int x;          // declaración
x = 10;         // asignación
int y = 20;     // declaración e inicialización
```

### Inferencia de tipos con `var`

El compilador deduce el tipo a partir del valor asignado:

```csharp
var numero = 42;          // int
var texto = "hola";       // string
var precio = 9.99;        // double
```

### Constantes

```csharp
const double IVA = 0.19;  // no puede cambiar después
```

### Conversión de tipos

```csharp
// Implícita (sin pérdida de datos)
int entero = 100;
double decimalConv = entero;      // 100.0

// Explícita (casting, puede perder datos)
double d = 9.8;
int i = (int)d;                   // 9

// Desde texto
int n = int.Parse("123");
bool ok = int.TryParse("abc", out int resultado);  // ok = false
```

---

## 4. Operadores

### Aritméticos

```csharp
int a = 10, b = 3;
Console.WriteLine(a + b);   // 13
Console.WriteLine(a - b);   // 7
Console.WriteLine(a * b);   // 30
Console.WriteLine(a / b);   // 3  (división entera)
Console.WriteLine(a % b);   // 1  (módulo, resto)
```

### Asignación compuesta e incremento

```csharp
int c = 5;
c += 3;     // c = c + 3  → 8
c -= 2;     // c = c - 2  → 6
c *= 2;     // c = c * 2  → 12
c /= 4;     // c = c / 4  → 3

c++;        // incremento → 4
c--;        // decremento → 3
```

### Comparación

```csharp
==   igual a
!=   distinto de
<    menor que
>    mayor que
<=   menor o igual
>=   mayor o igual
```

### Lógicos

```csharp
&&   Y (AND)          // cortocircuito: si el izquierdo es false, no evalúa el derecho
||   O (OR)           // cortocircuito: si el izquierdo es true, no evalúa el derecho
!    NO (NOT)
^    O exclusivo (XOR) // true solo si los dos valores son distintos
&    AND sin cortocircuito (evalúa ambos lados)
|    OR sin cortocircuito (evalúa ambos lados)
```

```csharp
bool a = true, b = false;

Console.WriteLine(a && b);  // False
Console.WriteLine(a || b);  // True
Console.WriteLine(!a);      // False
Console.WriteLine(a ^ b);   // True  (son distintos)
Console.WriteLine(a ^ true);// False (son iguales)
```

### Ternario

```csharp
int edad = 20;
string mensaje = edad >= 18 ? "Mayor de edad" : "Menor de edad";
```

### Null-coalescing

```csharp
string? nombre = null;
string mostrar = nombre ?? "Desconocido";   // "Desconocido"
nombre ??= "Invitado";                      // asigna solo si es null
```

---

## 5. Entrada y salida por consola

```csharp
Console.Write("Escribe tu nombre: ");   // sin salto de línea
string nombre = Console.ReadLine();     // lee una línea (string)
Console.WriteLine($"Hola, {nombre}");   // con salto de línea
```

---

## 6. Cadenas de texto

```csharp
string a = "Hola";

// Interpolación (la forma recomendada)
string saludo = $"Hola, {a}. Tienes {2 + 3} años.";

// Cadena literal (no necesita escapar \)
string ruta = @"C:\Users\Ana\Documentos";

// Caracteres de escape comunes
string texto = "Línea 1\nLínea 2\tTabulado \"comillas\"";

// Cadenas en bloque (C# 11)
string json = """
    {
        "nombre": "Ana"
    }
    """;
```

### Métodos útiles

```csharp
string s = "  C# es genial  ";
s.Length;                 // longitud
s.ToUpper();              // "  C# ES GENIAL  "
s.Trim();                 // "C# es genial"
s.Contains("genial");     // true
s.Replace("genial", "útil");
s.Split(' ');             // arreglo de palabras
string.IsNullOrEmpty(s);  // comprueba nulo o vacío
```

---

## 7. Estructuras de control condicionales

### `if` / `else if` / `else`

```csharp
int nota = 85;

if (nota >= 90)
{
    Console.WriteLine("Excelente");
}
else if (nota >= 70)
{
    Console.WriteLine("Aprobado");
}
else
{
    Console.WriteLine("Reprobado");
}
```

### `switch` (instrucción)

```csharp
int dia = 3;

switch (dia)
{
    case 1:
        Console.WriteLine("Lunes");
        break;
    case 2:
        Console.WriteLine("Martes");
        break;
    case 3:
        Console.WriteLine("Miércoles");
        break;
    default:
        Console.WriteLine("Otro día");
        break;
}
```

### `switch` expression (C# 8+)

```csharp
string nombreDia = dia switch
{
    1 => "Lunes",
    2 => "Martes",
    3 => "Miércoles",
    _ => "Otro día"
};
```

---

## 8. Bucles

### `for`

```csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);   // 0, 1, 2, 3, 4
}
```

### `foreach`

```csharp
string[] frutas = { "manzana", "pera", "uva" };

foreach (string fruta in frutas)
{
    Console.WriteLine(fruta);
}
```

### `while`

```csharp
int contador = 0;
while (contador < 3)
{
    Console.WriteLine(contador);
    contador++;
}
```

### `do-while` (se ejecuta al menos una vez)

```csharp
int opcion;
do
{
    Console.Write("Elige 1 o 2: ");
    opcion = int.Parse(Console.ReadLine()!);
} while (opcion != 1 && opcion != 2);
```

### `break` y `continue`

```csharp
for (int i = 0; i < 10; i++)
{
    if (i == 2) continue;   // salta a la siguiente iteración
    if (i == 5) break;      // sale del bucle
    Console.WriteLine(i);
}
```

---

## 9. Arreglos y colecciones

### Arreglos (tamaño fijo)

```csharp
int[] numeros = { 1, 2, 3, 4, 5 };
int[] ceros = new int[10];          // 10 posiciones con valor 0
Console.WriteLine(numeros[0]);      // 1  (índices desde 0)
Console.WriteLine(numeros.Length);  // 5
```

### Listas (tamaño dinámico)

```csharp
using System.Collections.Generic;

List<string> nombres = new List<string>();
nombres.Add("Ana");
nombres.Add("Luis");
nombres.Remove("Ana");
Console.WriteLine(nombres.Count);
```

### Diccionarios (clave-valor)

```csharp
Dictionary<string, int> edades = new()
{
    ["Ana"] = 25,
    ["Luis"] = 30
};

Console.WriteLine(edades["Ana"]);  // 25
```

---

## 10. Métodos

```csharp
// Método sin retorno
static void Saludar(string nombre)
{
    Console.WriteLine($"Hola, {nombre}");
}

// Método con retorno
static int Sumar(int a, int b)
{
    return a + b;
}

// Parámetro opcional
static string Presentar(string nombre, string ciudad = "Medellín")
{
    return $"{nombre} vive en {ciudad}";
}

// Expresión de cuerpo (una línea)
static int Doble(int x) => x * 2;

// Parámetros out (devuelven más de un valor)
static void Dividir(int a, int b, out int cociente, out int resto)
{
    cociente = a / b;
    resto = a % b;
}

// Uso
Saludar("Ana");
int suma = Sumar(3, 4);                 // 7
Dividir(10, 3, out int q, out int r);   // q = 3, r = 1
```

Modificadores de parámetro útiles:

- `ref`: pasa una referencia a la variable (puede modificarla).
- `out`: el método debe asignar el valor.
- `in`: pasa por referencia solo de lectura.
- `params`: número variable de argumentos (`params int[] valores`).

---

## 11. Tipos anulables (nullable)

```csharp
int? edad = null;          // puede ser null
bool tieneEdad = edad.HasValue;
int valor = edad ?? 0;     // 0 si es null

string? apodo = null;      // referencia que puede ser null
int? largo = apodo?.Length; // ?. evita error si es null
```

---

## 12. Clases básicas

```csharp
public class Persona
{
    // Propiedades
    public string Nombre { get; set; }
    public int Edad { get; set; }

    // Constructor
    public Persona(string nombre, int edad)
    {
        Nombre = nombre;
        Edad = edad;
    }

    // Método
    public void Presentarse()
    {
        Console.WriteLine($"Soy {Nombre} y tengo {Edad} años.");
    }
}

// Uso
var p = new Persona("Ana", 25);
p.Presentarse();
```

---

## 13. Manejo de excepciones

```csharp
try
{
    int resultado = 10 / int.Parse("0");
}
catch (DivideByZeroException ex)
{
    Console.WriteLine($"Error de división: {ex.Message}");
}
catch (Exception ex)
{
    Console.WriteLine($"Error general: {ex.Message}");
}
finally
{
    Console.WriteLine("Este bloque siempre se ejecuta.");
}
```

---

## 14. Palabras reservadas más comunes

```
abstract    as        base      bool      break     byte      case
catch       char      class     const     continue  decimal   default
delegate    do        double    else      enum      event     explicit
false       finally   fixed     float     for       foreach   goto
if          implicit  in        int       interface internal is
lock        long      namespace new       null      object    operator
out         override  params    private   protected public   readonly
ref         return    sbyte     sealed    short     sizeof    stackalloc
static      string    struct    switch    this      throw     true
try         typeof    uint      ulong     unchecked unsafe    ushort
using       virtual   void      volatile  while
```

---

## 15. Ejemplo completo

```csharp
using System;

int total = 0;
Console.Write("¿Cuántos números quieres sumar? ");
int cantidad = int.Parse(Console.ReadLine()!);

for (int i = 1; i <= cantidad; i++)
{
    Console.Write($"Número {i}: ");
    int numero = int.Parse(Console.ReadLine()!);

    if (numero % 2 == 0)
        Console.WriteLine("  (par)");
    else
        Console.WriteLine("  (impar)");

    total += numero;
}

Console.WriteLine($"La suma total es: {total}");
```

---

## Resumen rápido

- Instrucciones terminan en `;`, bloques van entre `{ }`.
- Tipos: `int`, `double`, `decimal`, `bool`, `char`, `string`; usa `var` para inferencia.
- Interpolación: `$"Texto {variable}"`.
- Control: `if`, `switch`, `for`, `foreach`, `while`, `do-while`.
- Colecciones: arreglos `[]`, `List<T>`, `Dictionary<K,V>`.
- Métodos: `static tipo Nombre(parámetros) { ... }` o `=>` para una línea.
