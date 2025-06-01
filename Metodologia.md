# Metodología

En esta sección se describe cómo está diseñado el sistema distribuido, cuáles son las entradas y salidas, y las condiciones de operación del experimento.

---

## 1. Diseño del Sistema Distribuido  
### 1.1 Arquitectura General  
- **Nodos**: 3 equipos heterogéneos conectados en red local (Ethernet).  
- **Maestro** (rank 0):  
  1. Lee la lista de 600 imágenes de entrada (directorio).  
  2. Envía peticiones de tarea a los trabajadores (ranks 1, 2 y 3) mediante MPI.  
  3. Recibe solicitudes y asigna índices de archivos hasta que no queden más.  
  4. Registra tiempo total de procesamiento en `estadisticas.txt`.
- **Trabajadores** (ranks 1–3):  
  1. Envían solicitud de tarea al maestro.  
  2. Reciben índice de imagen; si es válido, leen el archivo BMP (cabecera + píxeles).  
  3. Aplican en paralelo (OpenMP) todas las transformaciones solicitadas.  
  4. Guardan los resultados con sufijos en el directorio `salidas/`.  
  5. Reiteran hasta que el maestro responda “no más tareas”.

### 1.2 Flujo de datos (Entradas y Salidas)  
- **Entradas**  
  - Parámetros de ejecución:  
    1. `KERNEL_SIZE`: tamaño del filtro de desenfoque (55–155).  
    2. `DIRECTORIO_IMAGENES`: carpeta que contiene los 600 archivos `.bmp`.  
  - Archivos BMP originales: 600 imágenes de 800×800 píxeles.  
- **Salidas**  
  - En `salidas/`: por cada imagen original (ID n):  
    1. `n_gris_<kernel>.bmp`  
    2. `n_esp_h_<kernel>.bmp`  
    3. `n_esp_v_<kernel>.bmp`  
    4. `n_esp_h_gris_<kernel>.bmp`  
    5. `n_esp_v_gris_<kernel>.bmp`  
    6. `n_blur_<kernel>.bmp`  
  - Archivo de métricas: `estadisticas.txt`, con:  
    - Tiempo total del maestro.  
    - Opcional: (se pueden agregar líneas para cada trabajador con lecturas/escrituras).

### 1.3 Detalles de Implementación  
1. **Lectura de cabeceras** (función `readHeader` en `bmp_utils.c`):  
   - Recupera `width`, `height` y toda la cabecera BMP de 54 bytes.  
2. **Creación de carpeta de salida** (`createFolder("salidas")`):  
   - Si no existe, crea `salidas/` con permisos `0700`.  
3. **Distribución de tareas con MPI**:  
   - Maestro usa tags:  
     - `TASK_REQUEST = 1`  
     - `TASK_ASSIGNMENT = 2`  
     - `NO_MORE_TASKS = 3`  
   - Trabajadores envían un entero “dummy” con tag `TASK_REQUEST`.  
   - Maestro responde con índice de imagen o con `NO_MORE_TASKS`.  
4. **Procesamiento en cada trabajador**:  
   - **Variables globales**  
     ```c
     extern int width, height;
     extern unsigned char header[54];
     static int KERNEL_SIZE;
     ```
   - **Buffering de píxeles** (arrays dinámicos):  
     - `buf_orig`, `buf_gray`, `buf_tmp`, `buf_blur`, `buf_hmirror`, `buf_vmirror`, `buf_hgray`, `buf_vgray`.  
   - **Pasos de transformación** (cada uno paralelo con OpenMP):  
     1. **Grises**:  
        ```c
        #pragma omp parallel for schedule(static)
        for (size_t j = 0; j < npix; j++) {
            unsigned char lum = (unsigned char)(0.21f * buf_orig[j].r 
                                               + 0.72f * buf_orig[j].g 
                                               + 0.07f * buf_orig[j].b);
            buf_gray[j].r = buf_gray[j].g = buf_gray[j].b = lum;
        }
        ```  
     2. **Espejo Horizontal y Vertical (color)**:  
        ```c
        #pragma omp parallel for collapse(2) schedule(static)
        for (int y = 0; y < height; y++) {
            for (int x = 0; x < width; x++) {
                size_t idx = y * width + x;
                buf_hmirror[idx] = buf_orig[y * width + (width - 1 - x)];
                buf_vmirror[idx] = buf_orig[(height - 1 - y) * width + x];
            }
        }
        ```  
     3. **Espejo Horizontal y Vertical sobre la imagen en escala de grises** (similares a los anteriores, pero usando `buf_gray`).  
     4. **Desenfoque (blur)**:  
        - Primero se aplica un filtro de “barrido” horizontal: promedia vecinos en el eje X.  
        - Luego un “barrido” vertical sobre `buf_tmp` para obtener `buf_blur`.  
        - Ambos bucles anidados van de `y = 0..height-1` y `x = 0..width-1`, usando ventana de tamaño `KERNEL_SIZE / 2` a cada lado.  
5. **Escritura de cada BMP modificado** (`writeBMP` en `bmp_utils.c`):  
   - Forma nombre: `salidas/%06d_%s_%d.bmp` (donde `%06d` es el ID de imagen, `%s` el sufijo de transformación, `%d` el kernel).  
   - Escribe la cabecera (54 bytes) y luego el arreglo de píxeles.

### 1.4 Condiciones de Operación del Experimento  
- **Red local**:  
  - Los tres nodos deben poder intercambiar mensajes MPI sin pérdidas (ping constante < 1 ms).  
- **Hardware (opciones comparadas)**:  
  - Nodos locales: tres PCs idénticos o heterogéneos (ver sección Comparación de Costos).  
  - Parámetros fijos: 600 imágenes de 800×800 px, `KERNEL_SIZE = 55`.  
  - Festiva de entradas/salidas: sistema de archivos local con I/O capaz de al menos 50 MB/s.  
- **Duración**:  
  - Cada prueba lanza el programa como:  
    ```bash
    mpirun -n 4 -f machinefile ./programa 55 ./imagenes/*.bmp
    ```  
  - Se repite cinco veces y se toma el promedio (ver sección Resultados).

