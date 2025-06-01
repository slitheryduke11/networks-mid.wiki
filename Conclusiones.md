# Conclusiones

1. **Rendimiento Local vs AWS**  
   - El sistema distribuido local alcanzó un tiempo promedio por imagen de **1.20 s** (≈ 0.83 IMÁGENES/s), con un rendimiento combinado de **22.8 MB/s** y **341.7 MIPS**.  
   - En AWS, la red interna de alta velocidad y la GPU NVIDIA T4 mejoraron ligeramente el rendimiento por imagen (≈ 1.05 s/imágen), pero la diferencia fue de solo ≈ 14 %.  
   - Dado que el costo anual de 3 instancias g4dn.xlarge (\$56,100 MXN) es comparable al costo inicial de 3 Lenovo Workstation P3 Tiny (\$68,697 MXN), a largo plazo AWS ofrece mayor escalabilidad (pago por hora vs gasto de equipos).  

2. **Balance Costo-Beneficio**  
   - Para proyectos de corto a mediano plazo (≤ 2 años), y cuando la carga de trabajo no sea continua (no 8 h/día todos los días), el sistema local (especialmente “Xtreme PC Gaming”) resulta más rentable.  
   - Para escalado rápido, picos de procesamiento y tareas intermitentes, AWS ofrece la ventaja de habilitar o deshabilitar instancias según demanda, sin inversión en hardware.  

3. **Aspectos Importantes para la Reproducción**  
   - **Sincronización MPI**: asegurar que todos los nodos tengan rutas MPI configuradas correctamente (`machinefile`) y claves SSH para acceso password-less.  
   - **Consumo de I/O**: el sistema local puede enfrentar cuellos de botella en disco; se recomienda SSD NVMe si se procesarán más de 1000 imágenes simultáneamente.  
   - **Tamaño del Kernel**: a mayor `KERNEL_SIZE`, el tiempo de desenfoque crece de forma cuadrática; se sugiere medir hasta 155 para ver cuándo el procesamiento se vuelve CPU-bound.  

4. **Sugerencias de Mejora**  
   - **Ajustar número de hilos OpenMP** en cada nodo según número de núcleos físicos (p. ej., `export OMP_NUM_THREADS=8`).  
   - **Compresión de resultados**: empaquetar las imágenes de salida podría ahorrar espacio y acelerar I/O.  
   - **Optimización de MPI**: emplear `MPI_Scatter`/`MPI_Gather` en lugar de envío puntual de tareas, para reducir overhead en nodos muy rápidos.  
   - **Migración a GPU local**: si se cuenta con GPUs más potentes (p.ej. RTX 3060), portar los filtros a CUDA/CuDNN para acelerar desenfoque.  
