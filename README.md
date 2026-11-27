# Unidad 1 · Tarea 1.3 — Búsqueda lineal y búsqueda binaria

Proyecto académico en C# (.NET 8, Windows Forms) que implementa la **búsqueda lineal** y la **búsqueda binaria** sobre arreglos de enteros, y compara su costo en número de comparaciones y en tiempo de ejecución.

**Autora:** Kenia Aide Martínez Vallesteros · **Matrícula:** I25050370

---

## Tabla de contenido

- [Objetivo](#objetivo)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Algoritmos implementados](#algoritmos-implementados)
- [Funcionamiento de la aplicación](#funcionamiento-de-la-aplicación)
- [Metodología de medición](#metodología-de-medición)
- [Requisitos](#requisitos)
- [Cómo ejecutar el proyecto](#cómo-ejecutar-el-proyecto)

---

## Objetivo

Conocer y comparar dos métodos de búsqueda sobre colecciones de datos, observando cómo crece el número de comparaciones y el tiempo a medida que aumenta el tamaño de la entrada.

## Estructura del repositorio

```
Unidad1_T1.3/
├── Analisis/
│   └── Busquedas.cs        # Implementación de la búsqueda lineal y la binaria
├── MainForm.cs             # Interfaz gráfica y medición de desempeño
├── Program.cs              # Punto de entrada de la aplicación
├── Unidad1_T1.3.csproj     # Proyecto Windows Forms (net8.0-windows)
├── Unidad1_T1.3.sln        # Solución de Visual Studio
└── README.md
```

## Algoritmos implementados

Ambos métodos están en la clase estática `Busquedas` y devuelven una tupla `(Indice, Comparaciones)`: la posición del valor encontrado (o `-1` si no existe) y el número de comparaciones realizadas.

### Búsqueda lineal · `BusquedaLineal`

Recorre el arreglo de izquierda a derecha, comparando cada elemento con el objetivo hasta encontrarlo o llegar al final.

- **No requiere** que el arreglo esté ordenado.
- **Peor caso:** O(n) comparaciones, cuando el elemento no está o se encuentra al final.
- **Espacio:** O(1).

### Búsqueda binaria · `BusquedaBinaria`

Versión iterativa. Compara el objetivo con el elemento central del intervalo actual y descarta la mitad donde no puede estar.

- **Requiere** un arreglo **ordenado** ascendentemente.
- **Peor caso:** O(log n) comparaciones.
- **Espacio:** O(1).
- Calcula el punto medio como `izquierda + (derecha - izquierda) / 2` para evitar desbordamiento de enteros.

## Funcionamiento de la aplicación

La ventana muestra una tabla con los resultados para cuatro tamaños de entrada: **1 000**, **10 000**, **100 000** y **1 000 000** elementos.

| Control | Acción |
|---|---|
| **Repeticiones por medición** | Número de veces que se repite cada búsqueda para promediar el tiempo (1 a 1 000; valor inicial 100). |
| **Medir** | Ejecuta las mediciones y llena la tabla. |

La tabla contiene, para cada tamaño `n`:

- Comparaciones de la búsqueda lineal.
- Comparaciones de la búsqueda binaria.
- El valor de log₂(n), como referencia teórica.
- El tiempo promedio de cada búsqueda, en milisegundos.

## Metodología de medición

- Cada arreglo contiene los enteros del 1 al `n` en orden ascendente, lo que cumple el requisito de la búsqueda binaria.
- Se busca un valor **ausente** (`n + 1`), de modo que ambos algoritmos recorren su peor caso.
- El tiempo promedio es el tiempo total de las repeticiones dividido entre el número de repeticiones.
- Los tiempos dependen del equipo y de la carga del sistema; el número de comparaciones, en cambio, es reproducible.

**Resultados esperados:** la búsqueda lineal realiza exactamente `n` comparaciones, y la binaria realiza aproximadamente log₂(n), por lo que la diferencia crece rápidamente con `n`.

## Requisitos

- **Visual Studio** (2022 o posterior) con la carga de trabajo *Desarrollo de escritorio con .NET*.
- **.NET 8 SDK** con soporte para Windows (`net8.0-windows`).
- Sistema operativo **Windows**, requerido por Windows Forms.

## Cómo ejecutar el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/kniaaide/Unidad1_T1.3.git
   ```
2. Abre `Unidad1_T1.3.sln` en Visual Studio.
3. Presiona **F5** (o *Depurar › Iniciar depuración*) para compilar y ejecutar.
4. Pulsa **Medir** para generar la tabla de resultados.

También puede compilarse desde la terminal:

```bash
dotnet build Unidad1_T1.3.csproj
dotnet run --project Unidad1_T1.3.csproj
```
