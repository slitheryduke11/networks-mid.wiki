# Resultados

Aquí se presentan las métricas obtenidas en el experimento local y la comparación con AWS, así como observaciones sobre las condiciones bajo las cuales se ejecutaron las pruebas.

## 1. Métricas de Rendimiento (Local)

> **Condiciones de prueba**
>
> * 3 nodos en red Gigabit Ethernet.
> * Cada nodo: Xtreme PC Gaming, CPU AMD Ryzen 5 8500G, GPU integrada, Linux Mint, discos locales SSD.
> * 600 imágenes BMP de 800×800 px, `KERNEL_SIZE = 55`.
> * Se realizaron **3 experimentos independientes**.

| Experimento | Tiempo Total (min\:seg) | MIPS (millones de instrucciones por segundo) |
| ----------- | ----------------------- | -------------------------------------------- |
| 1           | 17:40                   | 729.81                                       |
| 2           | 16:37                   | 943.21                                       |
| 3           | 21:20                   | 653.12                                       |

> **Observaciones:**
>
> * El tiempo total incluye procesamiento, I/O de disco y latencia de red.
> * Se aprecia variabilidad entre pruebas debido a carga de I/O y tareas en segundo plano.
> * La **MIPS más alta** se registró en la segunda corrida, reflejando un uso más eficiente de CPU y recursos.

## 2. Comparación de Costos: PCs Locales vs AWS

> **Periodo de referencia:** primer, segundo y tercer año de uso; considerando el costo anual de AWS y el costo único de PCs.

| Concepto                              | PCs Locales (MXN) | AWS (MXN) | Diferencia (MXN) |
| ------------------------------------- | ----------------- | --------- | ---------------- |
| **Costo único de 3 Xtreme PC Gaming** | 53,397            | —         | —                |
| **Costo anual AWS (3 g4dn.xlarge)**   | —                 | 56,100    | —                |
| Comparación en el **primer año**      | 53,397            | 56,100    | –2,703           |
| Comparación **acumulada 2º año**      | 53,397            | 112,200   | –58,803          |
| Comparación **acumulada 3º año**      | 53,397            | 168,300   | –114,903         |

> **Notas:**
>
> * El costo de AWS corresponde al uso de 3 instancias g4dn.xlarge corriendo 8 h/día, 5 días a la semana.
> * El costo de las PCs es único; no se incluyen gastos de electricidad o mantenimiento.
> * A partir del segundo año, el modelo local resulta considerablemente más económico.

## 3. Condiciones del Experimento

* **Período de ejecución:** Pruebas locales en fin de semana con los 3 nodos conectados vía switch Gigabit.
* **Preparación:** Reinicio previo de nodos, calibración de disco mediante lecturas/escrituras grandes antes de medir.
* **Compilación:**

  ```bash
  mpicc -fopenmp -o programa main.c bmp_utils.c -O3
  ```
* **Ejecución:**

  ```bash
  mpirun -np 4 -f machinefile ./programa 55 ./imagenes
  ```

  > *(3 workers + 1 maestro; cada experimento se repitió 3 veces para garantizar reproducibilidad)*

## 4. Observaciones sobre Medición y Calibración

* Se identificaron variaciones de ±10% en I/O dependiendo de procesos en background.
* Para reducir el sesgo:

  1. Se reiniciaron todos los nodos antes de cada corrida.
  2. Se “calentaron” los discos ejecutando operaciones de lectura/escritura previas.
  3. Las métricas de tiempo no consideran los primeros 2 segundos de arranque.
* La interfaz gráfica permitió monitorear el avance y exportar logs para diagnóstico.

## 5. Conclusiones Principales

* El sistema distribuido es **competitivo en rendimiento** con soluciones cloud de AWS para cargas de trabajo intensivas y constantes.
* La inversión inicial en PCs locales es amortizable en menos de un año si el sistema se utiliza regularmente.
* La escalabilidad dinámica de AWS es conveniente para cargas variables o picos ocasionales, pero a largo plazo el costo local es menor.
* La automatización de la medición y la tolerancia a fallos fue fundamental para obtener resultados consistentes.
