# Código Fuente

Este repositorio contiene los archivos principales para el procesamiento distribuido de imágenes en C, utilidades BMP, y la interfaz gráfica en Python (PyQt5):

* **/main.c**         ← Orquestador MPI/OpenMP, tolerante a fallos, procesamiento distribuido
* **/bmp\_utils.c**    ← Utilidades para manejo de archivos BMP
* **/bmp\_utils.h**    ← Definición de la estructura Pixel, cabecera BMP
* **/interfaz.py**    ← GUI completa en PyQt5 (gestión de cluster, avance, logs, métricas)
* **/machinefile**    ← Hosts y slots por nodo (generado por la GUI)
* **/estadisticas.txt**  ← Archivo de métricas (auto-generado)

## 1. Estructura de Archivos

### a) `bmp_utils.h`

```c
#ifndef BMP_UTILS_H
#define BMP_UTILS_H

#include <stdio.h>

// Estructura RGB
typedef struct { unsigned char b, g, r; } Pixel;

// Variables globales accesibles en todo el programa
extern int width, height;
extern unsigned char header[54];

// Funciones para manejo BMP
void readHeader(FILE *in);
void writeBMP(int img, const char *suffix, Pixel *buf, int kernel_size);
void createFolder(const char *path);

#endif
```

### b) `bmp_utils.c`

```c
#include "bmp_utils.h"
#include <stdlib.h>
#include <sys/stat.h>

int width, height;
unsigned char header[54];

void readHeader(FILE *in) {
    if (fread(header, sizeof(header), 1, in) != 1) {
        fprintf(stderr, "[ERROR] Lectura de cabecera BMP fallida\n");
        exit(EXIT_FAILURE);
    }
    width = *(int *)&header[18];
    height = *(int *)&header[22];
}

void createFolder(const char *path) {
    struct stat st;
    if (stat(path, &st) == -1) {
        if (mkdir(path, 0700) != 0) {
            perror("[ERROR] mkdir");
            exit(EXIT_FAILURE);
        }
    }
}

void writeBMP(int img, const char *suffix, Pixel *buf, int kernel_size) {
    char oname[128];
    snprintf(oname, sizeof(oname), "salidas/%06d_%s_%d.bmp", img, suffix, kernel_size);
    FILE *fout = fopen(oname, "wb");
    if (!fout) {
        fprintf(stderr, "[ERROR] No se puede crear '%s'\n", oname);
        return;
    }
    fwrite(header, sizeof(header), 1, fout);
    size_t npix = (size_t)width * height;
    fwrite(buf, sizeof(Pixel), npix, fout);
    fclose(fout);
}
```

### c) `main.c`

* Implementa un **maestro/worker MPI** con heartbeat y re-asignación de tareas tolerante a fallos.
* Cada proceso worker ejecuta las transformaciones en **paralelo** (OpenMP, 4 hilos).
* Los workers lanzan un hilo separado para “heartbeat” y el maestro monitorea nodos caídos.
* El maestro re-asigna tareas en caso de fallo y genera métricas detalladas.

### d) `interfaz.py` (PyQt5)

* Permite seleccionar carpeta de entrada, hosts y slots, y configurar kernel y machinefile desde una GUI.
* Lanza el procesamiento con `mpirun`, monitorea el avance por porcentaje, y muestra logs de consola en tiempo real.
* Extrae y muestra automáticamente las métricas finales de `estadisticas.txt`.

## 2. Ejecución

### 1. Compilación

```bash
mpicc -fopenmp -o programa main.c bmp_utils.c -O3
```

### 2. Preparar el `machinefile`

* Se genera automáticamente desde la GUI, pero manualmente debe tener formato:

```
ip-o-host1:slots
ip-o-host2:slots
ip-o-host3:slots
```

Ejemplo:

```
192.168.1.101:2
192.168.1.102:1
192.168.1.103:1
```

### 3. Ejecución desde la interfaz o terminal

#### Usando la GUI:

1. Ejecuta `python3 interfaz.py`
2. Selecciona la carpeta, los hosts y el kernel.
3. Presiona **“Iniciar procesamiento”**.

#### Manualmente por terminal:

```bash
mpirun -np <total_slots> -f machinefile ./programa 55 ./imagenes
```

* `<total_slots>`: suma de slots definidos en el `machinefile`
* `55`: tamaño del kernel de desenfoque
* `./imagenes`: ruta a la carpeta con imágenes BMP

## 3. Notas y Detalles

* El procesamiento es **completamente tolerante a fallos**: si un nodo deja de responder, el maestro reasigna la tarea.
* Los logs y métricas se almacenan en tiempo real en `estadisticas.txt`, que la interfaz puede leer para mostrar:

  * Tiempo total
  * Localidades leídas/escritas
  * Pixeles por segundo
  * Rendimiento estimado (MIPS)
* El sistema puede ampliarse fácilmente a más nodos o imágenes solo editando el `machinefile` y la carpeta de entrada.
