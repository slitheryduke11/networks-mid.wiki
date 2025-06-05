# Metodología

En esta sección se describe el diseño del sistema distribuido para procesamiento de imágenes, la arquitectura del clúster de computadoras utilizado, así como las herramientas, entradas, salidas y condiciones de operación del experimento.

## 1. Diseño y Arquitectura del Cluster

### 1.1 Arquitectura General

El sistema está basado en **computación distribuida con MPI** sobre un clúster de 3 computadoras físicas, todas corriendo **Linux Mint** con acceso por red local. Cada nodo tiene instalado:

* **mpich v4.0** para la mensajería MPI
* **NFS (Network File System)** para compartir la carpeta `/home/mpiu` (exportada desde un nodo, montada en los demás)
* **OpenSSH server** para acceso sin contraseña por SSH
* Configuración de usuarios y permisos:

  * El usuario `mpiu` existe en todos los hosts
  * Mount: `sudo mount ip=/home/mpiu /home/mpiu`
  * Permisos: `chmod -R 700 /home/mpiu/.ssh` y `chmod 600 /home/mpiu/.ssh/authorized_keys`

El clúster se opera mediante un archivo `machinefile`, donde se especifican los hosts y el número de slots (procesos MPI) a lanzar en cada máquina.

### 1.2 Herramientas y Automatización

Se desarrolló una **interfaz gráfica en Python (PyQt5)** que automatiza la configuración, ejecución y monitoreo del procesamiento distribuido. La interfaz permite:

* Seleccionar la carpeta de imágenes de entrada
* Editar la lista de hosts y slots (dinámicamente o cargando un machinefile existente)
* Configurar el parámetro de tamaño de kernel
* Lanzar el procesamiento distribuidamente con `mpirun`
* Monitorear el avance y las métricas (lecturas, escrituras, rendimiento, logs) en tiempo real
* Visualizar el log de ejecución y métricas extraídas de `estadisticas.txt`

La interfaz ejecuta, vía subprocess, el comando:

```bash
mpirun -np <total_slots> -f <machinefile> ./programa <kernel_size> <directorio_imagenes>
```

## 2. Funcionamiento Interno: main.c y distribución de tareas

### 2.1 Maestro (Rank 0)

* **Lectura de nombres de archivos**: Escanea la carpeta de entrada y prepara una lista de imágenes BMP a procesar.
* **Broadcast**: Difunde al resto de nodos la lista de archivos.
* **Distribución dinámica de tareas**: Atiende peticiones de trabajo de los workers. Asigna imágenes a procesar, monitorea latidos (heartbeat) y re-asigna tareas si detecta nodos caídos.
* **Recolección y registro de métricas**: Al finalizar, escribe en `estadisticas.txt` el tiempo total, lecturas, escrituras, throughput (pixeles/segundo) y rendimiento estimado (MIPS).

### 2.2 Workers (Ranks 1..N)

* **Inicialización**: Reciben la lista de imágenes por broadcast y se sincronizan.
* **Heartbeat**: Hilo separado envía señales periódicas al maestro para reportar “vida” (detectando caídas/fallos).
* **Bucle de trabajo**:

  * Solicitan una tarea (imagen a procesar).
  * Reciben el índice de la imagen a procesar, o señal de término.
  * Leen la imagen BMP.
  * Ejecutan en **paralelo (OpenMP, 4 threads)** las siguientes transformaciones:

    * Conversión a escala de grises
    * Espejo horizontal/vertical (color y grises)
    * Filtro de desenfoque (blur, por convolución con ventana KERNEL\_SIZE)
  * Guardan las 6 variantes generadas por imagen en la carpeta `salidas/` con nombre:

    ```
    <id>_gris_<kernel>.bmp
    <id>_esp_h_<kernel>.bmp
    <id>_esp_v_<kernel>.bmp
    <id>_esp_h_gris_<kernel>.bmp
    <id>_esp_v_gris_<kernel>.bmp
    <id>_blur_<kernel>.bmp
    ```
  * Libera buffers y repite.

### 2.3 Robustez y Resiliencia

* El maestro detecta workers caídos (si no recibe latidos) y reasigna tareas automáticamente.
* Las estadísticas reportan posibles caídas y reintentos, para diagnóstico.

## 3. Flujo de Datos y Parámetros

### Entradas

* **Carpeta de imágenes BMP**: 600 archivos de 800x800 px
* **KERNEL\_SIZE**: tamaño del filtro de blur, configurable (rango 55-155)
* **machinefile**: hosts y slots

### Salidas

* **Directorio `salidas/`**: Para cada imagen, 6 archivos BMP procesados, siguiendo la nomenclatura mencionada.
* **Archivo `estadisticas.txt`**: Incluye tiempo total, operaciones, throughput, rendimiento estimado.

## 4. Condiciones de Operación y Experimentos

* Todos los nodos deben comunicarse por MPI y montar la carpeta compartida por NFS.
* Se utiliza un switch Ethernet con baja latencia (<1 ms ping).
* Se ejecutan pruebas de 600 imágenes, repitiendo el experimento 5 veces y reportando el promedio.
* La interfaz gráfica puede ejecutarse desde cualquier nodo (idealmente el maestro).

## 5. Resumen Visual del Flujo

1. El usuario lanza la interfaz → selecciona carpeta, kernel y hosts → clic en “Iniciar procesamiento”
2. Se genera el machinefile y se ejecuta `mpirun`
3. Maestro y workers coordinan tareas vía MPI y procesan imágenes
4. El progreso se muestra en la GUI en tiempo real
5. Al terminar, se reportan métricas y archivos de salida listos para análisis

## 6. Ventajas y Consideraciones

* Permite configuración dinámica y ejecución completamente automatizada desde la GUI.
* Alta tolerancia a fallos de workers.
* **Fácil extensión:** se puede modificar el número de imágenes, el kernel, y los hosts de manera flexible.
