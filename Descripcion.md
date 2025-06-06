# Descripción

## 1. Antecedentes y Objetivo

El procesamiento de imágenes a gran escala implica una demanda considerable de recursos computacionales, en particular cuando se aplican múltiples transformaciones a archivos de alta resolución. Aunque existen plataformas en la nube (por ejemplo, AWS) que ofrecen soluciones escalables, para organizaciones en etapa inicial puede ser más conveniente una infraestructura local.

Este proyecto tiene dos objetivos principales:

1. **Diseñar e implementar** un sistema distribuido formado por tres equipos interconectados en red, que procese 600 imágenes de gran formato aplicando diferentes transformaciones (escala de grises, espejos, desenfoque).
2. **Comparar** el rendimiento (tiempo de ejecución, MIPS, MB/s) y el costo operativo anual de esta solución local frente a una instalación equivalente en AWS usando instancias con GPU NVIDIA T4.

## 2. Herramientas y Tecnologías

- **Lenguaje de programación**: C (para el procesamiento paralelo de imágenes).
- **NFS (Network File System)** : Compartición de la carpeta `/home/mpiu` entre todos los nodos del clúster para acceso uniforme a imágenes de entrada y archivos de salida; montaje automático vía `/etc/fstab` en cada nodo cliente.
- **OpenSSH** : Configuración de acceso SSH sin contraseña (clave pública) entre los nodos, para habilitar el funcionamiento transparente de MPI y permitir el lanzamiento remoto de procesos desde cualquier equipo.
- **MPICH** : Implementación de MPI instalada en cada nodo para mensajería eficiente entre procesos distribuidos; manejo de la comunicación maestro-worker, envío de tareas y monitoreo de latidos (heartbeat).
- **OpenMP**: paralelización a nivel de píxel dentro de cada nodo.
- **MPI** (OpenMPI): distribución de tareas entre los tres equipos.
- **PyQt5**: desarrollo de la interfaz gráfica para seleccionar carpetas y monitorear el avance.
- **AWS (g4dn.xlarge)**: instancias con GPU NVIDIA T4, para la comparación de costos.
- **GitHub**: alojamiento del código, Wiki y reporte final.

## 3. Elementos que garantizan los resultados

- **Medición de métricas**: se registran tiempos de lectura, conversión, espejado, desenfoque y escritura por imagen; MIPS; MB procesados por segundo; total de localidades leídas/escritas.
- **Control de versiones**: el código fuente y la interfaz están disponibles en este repositorio de GitHub.
- **Reproducibilidad**: todos los parámetros (tamaño de kernel, rutas de entrada/salida) se configuran a través de argumentos de línea de comandos y archivos de configuración.
