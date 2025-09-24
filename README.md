# Agente Memorice - Inteligencia Artificial

Implementación de un agente inteligente que resuelve el juego de memorice (memory game) utilizando algoritmos de búsqueda y memoria.

## Descripción del Proyecto

Este proyecto implementa un agente autónomo capaz de resolver un tablero de memorice de 36 cartas (18 pares) utilizando estrategias de exploración y explotación de memoria.

## Tipo de Agente Utilizado

### Greedy Best-First Search

Este proyecto implementa un **agente de búsqueda Greedy Best-First** que resuelve el memorice priorizando siempre la mejor acción inmediata disponible.

#### Justificación del Algoritmo

**¿Por qué Greedy Best-First Search?**

El algoritmo toma decisiones basándose en la heurística de "mejor opción inmediata":

1. **Heurística Simple**: En cada movimiento, el agente elige la acción que parece mejor en ese momento:
   - **Si conoce una pareja** → La empareja inmediatamente (mejor acción posible)
   - **Si no conoce parejas** → Explora 2 cartas nuevas (siguiente mejor acción)

2. **Función de Evaluación**:
   - `buscar_pareja_conocida()` (líneas 12-28) busca parejas en memoria
   - Si encuentra pareja, es la acción con mayor valor inmediato
   - Si no encuentra, explora para aumentar conocimiento

3. **Comportamiento Greedy**:
   - No planifica a futuro, actúa según el mejor resultado inmediato
   - En línea 36-44: Si hay pareja conocida → empareja (greedy choice)
   - En línea 45-53: Si no hay pareja → explora (siguiente mejor opción)

4. **Ventajas de este enfoque**:
   -  Simple de implementar
   -  Eficiente en tiempo de ejecución
   -  No requiere exploración exhaustiva
   -  Garantiza completitud (encuentra solución)

## Algoritmo Implementado

### Estrategia de Búsqueda Híbrida

El agente utiliza una combinación de dos estrategias:

#### 1. **Exploración (Exploration)**
- Cuando el agente no conoce parejas, explora **2 cartas nuevas por turno**
- Almacena cada carta descubierta en su memoria con su posición y valor
- Continúa explorando hasta encontrar parejas conocidas

#### 2. **Explotación (Exploitation)**
- Una vez que el agente identifica una pareja en memoria (2 posiciones con el mismo valor)
- Empareja inmediatamente esas cartas conocidas
- Marca las posiciones como emparejadas para no revisarlas nuevamente

### Estructura de Datos

```python
self.memoria = {}           # Diccionario {posicion: valor}
self.emparejadas = set()    # Conjunto de posiciones ya emparejadas
self.movimientos = 0        # Contador de movimientos realizados
```

### Pseudocódigo del Algoritmo

```
MIENTRAS existan cartas sin emparejar:
    1. Buscar pareja conocida en memoria
       - Agrupar posiciones por valor
       - Si hay 2+ posiciones con mismo valor → PAREJA ENCONTRADA

    2. SI se encontró pareja conocida:
       - Emparejar las 2 cartas
       - Marcar posiciones como emparejadas
       - Incrementar contador de movimientos

    3. SI NO se encontró pareja:
       - Explorar 2 cartas nuevas
       - Guardar en memoria (posición → valor)
       - Incrementar contador de movimientos

FIN
```

## Estructura del Proyecto

```
prueba-1-Aplicaciones-de-Inteligencia-Artificial/
│
├── agenteMemorice.py      # Código principal del agente
└── README.md              # Documentación del proyecto
```

### Componentes del Código

**Clase `AgenteMemorice`:**
- `__init__(tablero)`: Inicializa el agente con un tablero
- `buscar_pareja_conocida()`: Busca parejas en la memoria
- `resolver()`: Ejecuta el algoritmo principal
- `mostrar_estadisticas(tiempo)`: Muestra resultados finales

## Cómo Ejecutar el Código

### Requisitos
- Python 3.6 o superior
- No requiere librerías externas adicionales

### Ejecución

```bash
python agenteMemorice.py
```

### Salida Esperada

```
Explorando posición 0, encontré valor 1
Explorando posición 1, encontré valor 5
Explorando posición 2, encontré valor 2
...
Emparejando posiciones 0 y 4 (valor: 1)
...

=== JUEGO COMPLETADO ===
Movimientos totales: XX
Tiempo de resolución: X.XXXX segundos
Cartas en memoria: XX
```

## Pruebas Realizadas

### Tablero de Prueba

El agente fue probado con un tablero de 36 cartas (18 pares):

```python
tablero_ejemplo = [1, 5, 2, 8, 1, 3, 7, 2, 9, 4, 6, 5,
                  10, 3, 11, 7, 12, 4, 13, 8, 14, 6, 15, 9,
                  16, 10, 17, 11, 18, 12, 13, 14, 15, 16, 17, 18]
```

### Métricas de Rendimiento

El algoritmo garantiza:
-  **Completitud**: Siempre encuentra la solución (empareja todas las cartas)
-  **Optimalidad relativa**: Minimiza movimientos usando memoria
-  **Eficiencia**: Explora 2 cartas por turno en fase de exploración
-  **Memoria perfecta**: No olvida cartas previamente vistas

### Ventajas del Algoritmo

1. **Memoria persistente**: Nunca olvida cartas descubiertas
2. **Exploración eficiente**: Revisa 2 cartas nuevas por turno
3. **Sin backtracking**: No necesita volver atrás
4. **Determinista**: Mismo resultado en cada ejecución con el mismo tablero

## Personalización

Para probar con un tablero diferente, modifica la variable `tablero_ejemplo`:

```python
# Asegúrate de que cada valor aparezca exactamente 2 veces
tablero_personalizado = [1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6,
                         7, 7, 8, 8, 9, 9, 10, 10, 11, 11, 12, 12,
                         13, 13, 14, 14, 15, 15, 16, 16, 17, 17, 18, 18]

agente = AgenteMemorice(tablero_personalizado)
agente.resolver()
```

## Autor

Proyecto desarrollado como parte de la materia Aplicaciones de Inteligencia Artificial.

## Licencia

Este proyecto es de código abierto y está disponible para fines educativos.