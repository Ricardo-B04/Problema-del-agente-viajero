# Solución del Problema del Agente Viajero (TSP)

## Descripción General

Este proyecto presenta una solución completa al **Problema del Agente Viajero (Traveling Salesman Problem - TSP)** mediante:

1. **Algoritmo Heurístico**: Implementación del algoritmo Nearest Neighbor (Vecino Más Cercano)
2. **Análisis Teórico**: Pseudocódigo, diagrama de flujo y análisis de complejidad
3. **Solución Exacta**: Modelado y resolución mediante GAMS/Pyomo
4. **Comparación**: Evaluación de resultados entre ambos enfoques

## Contenido del Proyecto

### Archivo Principal
- **`TSP_Solution.ipynb`**: Jupyter Notebook con la solución completa

### Visualizaciones Generadas
- `tsp_solution_visualization.png`: Grafo original y ruta heurística encontrada
- `operation_analysis.png`: Análisis del número de operaciones por iteración
- `complexity_analysis.png`: Análisis empírico de la complejidad del algoritmo
- `comparison_results.png`: Comparación visual entre heurística y GAMS

## Problema Planteado

**Entrada**: 7 ciudades con una matriz de distancias

**Objetivo**: Encontrar la ruta más corta que:
- Comience en la ciudad 1
- Visite cada ciudad exactamente una vez
- Regrese a la ciudad 1

## Soluciones Encontradas

### Algoritmo Heurístico (Nearest Neighbor)
- **Ruta**: 1 → 3 → 5 → 6 → 7 → 2 → 4 → 1
- **Distancia Total**: 78
- **Pasos del Algoritmo**: 28
- **Complejidad Temporal**: O(n²)
- **Complejidad Espacial**: O(n²)

### Solución Óptima (GAMS)
- **Ruta**: 1 → 3 → 5 → 6 → 7 → 2 → 4 → 1
- **Distancia Total**: 78
- **Brecha de Optimalidad**: 0.00%

## Secciones del Notebook

### 1. Diseño del Algoritmo Heurístico
- Descripción del algoritmo Nearest Neighbor
- Pseudocódigo detallado
- Diagrama de flujo

### 2. Implementación en Python
- Clase `TSPSolver` para ejecutar el algoritmo
- Inicialización y lógica del algoritmo
- Historial de iteraciones

### 3. Ejecución y Visualización
- Ejecución paso a paso del algoritmo
- Historial detallado de movimientos
- Gráficos de la red y la ruta encontrada

### 4. Análisis de Pasos
- Desglose de operaciones por iteración
- Cálculo matemático de comparaciones
- Resumen total de pasos ejecutados

### 5. Análisis de Complejidad
- Análisis teórico de complejidad temporal
- Análisis de complejidad espacial
- Prueba empírica con diferentes tamaños de problema
- Gráficas de validación

### 6. Modelado en GAMS/Pyomo
- Formulación matemática del modelo
- Definición de variables y restricciones
- Función objetivo

### 7. Comparación de Resultados
- Tabla comparativa de métricas
- Análisis de brecha de optimalidad
- Ventajas y desventajas de cada enfoque
- Recomendaciones de uso

## Metodología

### Algoritmo Nearest Neighbor
```
1. Comenzar en la ciudad inicial
2. Mientras queden ciudades por visitar:
   a. Encontrar la ciudad más cercana no visitada
   b. Moverse a esa ciudad
   c. Marcar como visitada
3. Regresar a la ciudad inicial
```

**Complejidad**: 
- **Tiempo**: O(n²) 
- **Espacio**: O(n²)

### Modelo GAMS
Programación Entera Mixta con:
- **Variables**: x_ij (flujo entre ciudades), u_i (orden de visita)
- **Restricciones**: Conservación de flujo, eliminación de subtours (MTZ)
- **Objetivo**: Minimizar distancia total

## Resultados Clave

| Métrica | Heurística | GAMS |
|---------|-----------|------|
| Distancia | 78 | 78 |
| Optimalidad | No garantizada | Garantizada |
| Complejidad | O(n²) | O(2^n) |
| Tiempo | < 1 ms | Variable |
| Pasos | 28 | N/A |

## Conclusiones

1. **Efectividad**: El algoritmo Nearest Neighbor encontró la solución óptima en este caso (0% brecha)

2. **Escalabilidad**: 
   - Heurística: Viable para n > 1000
   - GAMS: Viable para n < 50

3. **Recomendaciones**:
   - Use heurísticas para problemas grandes y respuesta rápida
   - Use GAMS para problemas pequeños/medianos cuando requiera certeza de optimalidad

## Requisitos

```
numpy
pandas
matplotlib
networkx
pyomo
```

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
jupyter notebook TSP_Solution.ipynb
```

## Autor
Solución del Problema del Agente Viajero
Algoritmos Matemáticos Bioinspirados - ITESM

## Fecha
Noviembre 2025

## Referencias

- Lawler, E. L., et al. (1985). "The Traveling Salesman Problem: A Guided Tour of Combinatorial Optimization"
- Christofides, N. (1976). "Worst-case analysis of a new heuristic for the travelling salesman problem"
- Miller, C. E., Tucker, A. W., & Zemlin, R. A. (1960). "Integer Programming Formulation of Traveling Salesman Problems"

---

**Notebook Completo**: TSP_Solution.ipynb
Contiene código ejecutable, visualizaciones interactivas y análisis detallado.
