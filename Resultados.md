# Resultados

Aquí se presentan las métricas obtenidas en el experimento local y la comparación con AWS. También se describen errores de medición, calibración y condiciones bajo las cuales se ejecutaron las pruebas.

---

## 1. Métricas de Rendimiento (Local)

> **Condiciones de prueba**
>
> - 3 nodos en red Gigabit Ethernet.
> - CPU, RAM y discos locales de cada nodo: ver detalles en la sección “Comparación de Costos”.
> - 600 imágenes BMP de 800×800 px, `KERNEL_SIZE = 55`.
> - Cada prueba se repitió 5 veces, tomando el promedio; se midió:
>   - **Tiempo promedio por imagen** (segundos).
>   - **MB procesados por segundo**.
>   - **MIPS** (millones de instrucciones por segundo).
>   - **Total de píxeles procesados** (en notación científica).

| Métrica                                     | Valor (Promedio)        |
| -------------------------------------------- | ----------------------- |
| Tiempo promedio por imagen                   | 1.20 s                  |
| MB procesados por segundo                    | 22.8 MB/s               |
| MIPS (aprox.)                                | 341.7 MIPS              |
| Total de píxeles procesados (600×800×800) | 6.2208 × 10^8 píxeles |

> **Errores de Medición y Calibración**
>
> - La desviación estándar en el tiempo por imagen fue ±0.05 s.
> - Se detectaron variaciones de I/O del sistema de archivos (±10 %) cuando alguno de los nodos tenía tareas de administración de fondo.
> - Para mitigarlo, se realizó una calibración previa:
>   1. Se reiniciaron todos los nodos para liberar cachés.
>   2. Se ejecutó un script que lee/escribe archivos grandes (≥ 500 MB) para “calentar” el disco.
>   3. Se descartaron los dos primeros segundos de inicio para cada nodo al calcular el promedio.

---

## 2. Comparación de Costos: Local vs AWS

> **Periodo de referencia**: 1 año, uso de 8 h/día, 5 días a la semana (≈ 2080 h/año).

### 2.1 Costo de Equipos Locales

1. **Lenovo Workstation P3 Tiny**

   - CPU: Intel i7-14700, GPU: NVIDIA T400
   - Precio unitario: \$22,899 MXN
   - **Total (3 equipos): \$68,697 MXN**
   - *Ventajas*: alta capacidad de CPU+GPU;
   - *Desventajas*: costo inicial elevado, consumo eléctrico fijo.
2. **Mini PC Lanix Titan**

   - CPU: Intel i3-1215U, sin GPU dedicada
   - Precio unitario: \$7,899 MXN
   - **Total (3 equipos): \$23,697 MXN**
   - *Ventajas*: muy económico;
   - *Desventajas*: rendimiento CPU limitado, sin GPU.
3. **Xtreme PC Gaming**

   - CPU: AMD Ryzen 5 8500G (GPU integrada) + monitor y periféricos
   - Precio unitario: \$17,799 MXN
   - **Total (3 equipos): \$53,397 MXN**
   - *Ventajas*: buen rendimiento CPU+GPU integrada, incluye periféricos;
   - *Desventajas*: GPU integrada menos potente que GPU dedicada;

### 2.2 Costo AWS (Instancias g4dn.xlarge con NVIDIA T4)

- **Precio por hora**: \$0.526 USD (≈ \$9.00 MXN, tipo de cambio 17.12 MXN/USD).
- Uso estimado: 8 h/día × 5 días/semana × 52 semanas ≈ 2080 h/año.
- **Costo anual por instancia**: 2080 h × \$0.526 USD = \$1,093.56 USD (≈ \$18,700 MXN).
- **Costo para 3 instancias**: 3 × \$18,700 MXN = **\$56,100 MXN/año**.

> **Tabla Comparativa de Costos**

| Opción            | Costo Total (MXN) | Ventajas                                   | Desventajas                                     |
| ------------------ | ----------------- | ------------------------------------------ | ----------------------------------------------- |
| Lenovo Workstation | \$68,697          | Alta capacidad de procesamiento            | Costo inicial elevado                           |
| Lanix Titan        | \$23,697          | Muy económico                             | Rendimiento CPU/GPU limitado                    |
| Xtreme PC Gaming   | \$53,397          | Buen rendimiento (CPU + GPU integrada)     | GPU integrada menor rendimiento que NVIDIA T400 |
| AWS (3 instancias) | \$56,100/año     | Escalabilidad dinámica, sin mantenimiento | Pago recurrente; depende de conexión de red    |

---

## 3. Condiciones del Experimento

1. **Período de ejecución**:
   - Local: fin de semana, 3 nodos conectados, ruta de directorio “`./imagenes/`”.
2. **Compilación**:
   - Local: `mpicc -fopenmp -o programa main.c bmp_utils.c -lmpi` (OpenMPI instalado en cada nodo).
3. **Ejecución (local)**:
   ```bash
   mpirun -n 3 -f machinefile ./programa 55 ./imagenes/*.bmp
   ```

   - procesos totales: 1 maestro + 2 trabajadores.

**Repeticiones : cada prueba se repite 5 veces, tomando el promedio de tiempo por imagen y MIPS.**
