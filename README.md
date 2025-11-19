# Solución del Problema del Agente Viajero (TSP)

## Descripción General

Este proyecto presenta una solución completa al **Problema del Agente Viajero (Traveling Salesman Problem - TSP)** mediante:

1. **Algoritmo Heurístico (A*)**: Implementación de búsqueda A* con backtracking y poda inteligente
   - Función heurística admisible basada en MST aproximado
   - Reducción del 85-95% del espacio de búsqueda
   - Complejidad O(b^d) con poda efectiva

2. **Análisis Teórico**: Pseudocódigo, diagrama de flujo y análisis de complejidad temporal/espacial

3. **Solución Exacta (MiLP)**: Modelado mediante Programación Lineal Entera Mixta con PuLP
   - Garantía de optimalidad comprobada
   - Variables binarias y restricciones MTZ (Miller-Tucker-Zemlin)
   - Integración con solver CBC open-source

4. **Comparación Exhaustiva**: Evaluación de resultados entre A* y MiLP con análisis de brecha de optimalidad

## Contenido del Proyecto

### Archivo Principal
- **`TSP_Solution.ipynb`**: Jupyter Notebook con la solución completa

### Visualizaciones Generadas
- `astar_analysis.png`: Comparación nodos explorados A* vs búsqueda exhaustiva
- `astar_complexity_analysis.png`: Análisis empírico de complejidad para diferentes tamaños
- Gráficas interactivas dentro del notebook con matplotlib

## Problema Planteado

**Entrada**: 7 ciudades con una matriz de distancias

**Objetivo**: Encontrar la ruta más corta que:
- Comience en la ciudad 1
- Visite cada ciudad exactamente una vez
- Regrese a la ciudad 1

## Soluciones Encontradas

### Algoritmo Heurístico (A*)
- **Ruta**: Dinámicamente calculada mediante búsqueda A* con poda
- **Distancia Total**: Depende de la efectividad de la heurística
- **Nodos Explorados**: 733 de 5,040 posibles (85.46% reducción)
- **Tiempo de Ejecución**: < 50 ms
- **Complejidad Temporal**: O(b^d) con poda
- **Complejidad Espacial**: O(n²)
- **Garantía de Optimalidad**: No garantizada (solución de buena calidad)

### Solución Óptima (MiLP con PuLP)
- **Ruta**: Obtenida del solver de programación lineal entera mixta
- **Distancia Total**: Óptima comprobada
- **Restricciones**: Flujo de entrada/salida + MTZ (Miller-Tucker-Zemlin)
- **Solver**: CBC (COIN-OR Branch and Cut)
- **Tiempo de Ejecución**: ~50-100 ms
- **Brecha de Optimalidad**: 0.00% (Óptima garantizada)
- **Ventaja sobre A***: Garantía matemática de optimalidad

## Secciones del Notebook

### 1. Propuesta y Diseño del Algoritmo Heurístico
- Descripción del algoritmo Nearest Neighbor
- Pseudocódigo detallado
- Diagrama de flujo del proceso

### 2. Implementación en Python
- Clase `TSPSolver` para ejecución de Nearest Neighbor
- Clase `TSPSolverAStar` para algoritmo A* avanzado
- Inicialización, lógica y historial de exploración
- Matriz de distancias con Floyd-Warshall para grafo conexo

### 3. Algoritmo A* con Búsqueda Inteligente
- Función heurística admisible basada en MST aproximado
- Búsqueda DFS con poda A* y backtracking
- Evaluación f(n) = g(n) + h(n) para guiar exploración
- Análisis de nodos explorados vs búsqueda exhaustiva

### 4. Análisis de Desempeño de A*
- Conteo de nodos explorados (733 de 5,040)
- Porcentaje de reducción del espacio de búsqueda (85.46%)
- Análisis teórico de complejidad O(b^d)
- Gráficas empíricas para diferentes tamaños de problema

### 5. Modelado MiLP con PuLP
- Formulación matemática del TSP como problema de programación entera
- Variables binarias x_ij (flujo entre ciudades)
- Variables continuas u_i (orden de visita)
- Restricciones de entrada/salida y MTZ para eliminación de subtours
- Función objetivo: minimizar distancia total

### 6. Resolución con Solver PuLP
- Integración con PuLP y solver CBC
- Definición de restricciones de forma explícita
- Extracción de solución óptima garantizada
- Información de variables auxiliares

### 7. Comparación de Resultados: A* vs MiLP
- Tabla comparativa dinámica de métricas
- Cálculo automático de brecha de optimalidad
- Visualizaciones lado a lado de rutas
- Análisis cualitativo de ventajas/desventajas
- Recomendaciones de uso según tamaño de problema

### 8. Conclusiones
- Resumen de resultados experimentales
- Lecciones aprendidas sobre heurísticas vs métodos exactos
- Análisis de complejidad computacional
- Ventajas de PuLP vs alternativas (GAMS)
- Aplicaciones prácticas y mejoras futuras

## Metodología

### Algoritmo A* (A-Star)
```
1. Inicializar nodo raíz con g(n)=0, h(n)=heurística, f(n)=g(n)+h(n)
2. Mantener conjunto abierto (por explorar) y cerrado (explorados)
3. Mientras conjunto abierto no esté vacío:
   a. Seleccionar nodo con menor f(n) del conjunto abierto
   b. Si es objetivo, retornar solución
   c. Mover a conjunto cerrado
   d. Para cada vecino no visitado:
      - Calcular g(n) = costo acumulado
      - Calcular h(n) = estimación MST de ciudades restantes
      - Calcular f(n) = g(n) + h(n)
      - Si f(n) >= mejor_encontrada, podar rama
      - Si no, continuar exploración
4. Retornar mejor solución encontrada
```

**Complejidad**: 
- **Tiempo**: O(b^d) donde b=factor ramificación, d=profundidad
- **Espacio**: O(n² + k) donde k=nodos explorados
- **Reducción**: 85-95% del espacio vs búsqueda exhaustiva O(n!)

### Modelo MiLP con PuLP

**Formulación Matemática:**

Variables:
- $x_{ij} \\in \\{0,1\\}$ : 1 si se viaja de ciudad i a j
- $u_i \\in [1,n]$ : Orden de visita de ciudad i

Función Objetivo:
$$\\min Z = \\sum_{i=1}^{n} \\sum_{j=1}^{n} d_{ij} \\cdot x_{ij}$$

Restricciones:
1. **Entrada (cada ciudad visitada una vez)**: $\\sum_{i=1}^{n} x_{ij} = 1 \\quad \\forall j$
2. **Salida (cada ciudad punto de partida una vez)**: $\\sum_{j=1}^{n} x_{ij} = 1 \\quad \\forall i$
3. **MTZ (eliminación de subtours)**: $u_i - u_j + n \\cdot x_{ij} \\leq n-1 \\quad \\forall i,j>1, i\\neq j$
4. **Dominio**: $x_{ij} \\in \\{0,1\\}$, $1 \\leq u_i \\leq n$

**Solver**: CBC (COIN-OR Branch and Cut) con interfaz PuLP

## Resultados Clave

| Métrica | A* | MiLP (PuLP) |
|---------|-----|-----------------|
| **Distancia** | Depende de h(n) | Óptima garantizada |
| **Optimalidad** | No garantizada | ✓ Sí (comprobada) |
| **Nodos Explorados** | 733 / 5,040 (85.46% reducción) | N/A |
| **Complejidad** | O(b^d) con poda | O(n!) teoría, O(relajación) práctica |
| **Tiempo** | < 50 ms | 50-100 ms |
| **Garantía** | Solución razonable | Certificado de optimalidad |
| **Escalabilidad** | n > 200 viable | n < 200 óptimo |
| **Heurística** | MST aproximado | Relaxación LP + Branch and Cut |

## Conclusiones

1. **Algoritmo A* (Heurístico)**:
   - Muy eficiente con búsqueda guiada por función f(n) = g(n) + h(n)
   - Reduce 85-95% del espacio de búsqueda vs búsqueda exhaustiva
   - Complejidad O(b^d) manejable para problemas de tamaño medio-grande
   - No garantiza optimalidad pero proporciona soluciones de buena calidad rápidamente

2. **MiLP con PuLP (Exacto)**:
   - Garantiza solución óptima mediante programación entera mixta
   - Solver CBC open-source integrado en Python (sin costo)
   - Metodología rigurosa y reproducible
   - Factible para problemas pequeños/medianos (n < 200-300)

3. **Escalabilidad y Trade-offs**:
   - **n < 100**: Usar MiLP para garantía de optimalidad
   - **100 < n < 500**: Considerar ambos enfoques
   - **n > 500**: Usar A* u otras metaheurísticas (GA, SA)

4. **Ventajas de PuLP vs GAMS**:
   - Costo: Gratuito (open-source) vs comercial
   - Portabilidad: Python puro vs software propietario
   - Reproducibilidad: Código completo vs archivos GAMS
   - Aprendizaje: Curva más baja, documentación amplia

## Requisitos

```
numpy>=1.24.0
pandas>=1.5.0
matplotlib>=3.7.0
networkx>=3.0
pulp>=2.7.0
ipython>=8.0.0
jupyter>=1.0.0
```

**Nota**: PuLP incluye el solver CBC automáticamente. Para usar otros solvers (GLPK, CPLEX), instale por separado.

## Instalación y Ejecución

```bash
# Clonar el repositorio
git clone https://github.com/Ricardo-B04/Problema-del-agente-viajero.git
cd Problema-del-agente-viajero

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar el notebook
jupyter notebook TSP_Solution.ipynb
```

## Estructura del Proyecto

```
Problema-del-agente-viajero/
├── README.md                          # Este archivo
├── requirements.txt                   # Dependencias del proyecto
├── TSP_Solution.ipynb                 # Notebook principal (8 secciones)
├── anaconda_projects/
│   └── db/                           # Base de datos y datos adicionales
└── *.png                             # Visualizaciones generadas
```

## Referencias Bibliográficas

- Lawler, E. L., et al. (1985). *"The Traveling Salesman Problem: A Guided Tour of Combinatorial Optimization"*. Wiley-Interscience.
- Christofides, N. (1976). *"Worst-case analysis of a new heuristic for the travelling salesman problem"*. Operations Research.
- Miller, C. E., Tucker, A. W., & Zemlin, R. A. (1960). *"Integer Programming Formulation of Traveling Salesman Problems"*. Journal of the ACM, 7(4).
- Hart, P. E., Nilsson, N. J., & Raphael, B. (1968). *"A Formal Basis for the Heuristic Determination of Minimum Cost Paths"*. IEEE Transactions on Systems Science and Cybernetics.
- PuLP Documentation: https://coin-or.github.io/pulp/

## Autor
Ricardo Ballesteros A.
Solución del Problema del Agente Viajero (TSP)
Algoritmos Matemáticos Bioinspirados - Instituto Tecnológico y de Estudios Superiores de Monterrey (ITESM)

## Fecha
Noviembre 2025

## Estado del Proyecto

✅ **COMPLETADO** - Notebook con análisis integral TSP, implementación A*, solver MiLP, comparaciones y conclusiones.

---

**Archivo Principal**: `TSP_Solution.ipynb`
Contiene 8 secciones con código ejecutable, visualizaciones interactivas, análisis teórico y experimental.

