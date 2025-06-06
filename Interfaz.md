# Interfaz Gráfica PyQt5 (`inter.py`)

La interfaz gráfica permite operar el clúster distribuido de procesamiento de imágenes de manera intuitiva, sin requerir comandos por terminal. **Todas las funciones clave (selección de carpeta, hosts, parámetros, avance, métricas y logs) están disponibles visualmente**.

## Vista general de la aplicación
![Pantalla Completa](./docs/interfaz.png)
**Figura 1: Pantalla principal al iniciar la aplicación**

![Pantalla principal](./docs/interfaz_inicio.png)

> *Al abrir la interfaz, se muestra la opción para arrastrar una carpeta de imágenes o seleccionarla manualmente.*

## Selección de carpeta y configuración de clúster

**Figura 2: Selección de carpeta de imágenes y configuración de hosts**

![Selección de carpeta y hosts](./docs/interfaz_hosts.png)

> *Después de seleccionar una carpeta de imágenes, puedes añadir las direcciones IP/hostnames y la cantidad de procesos (“slots”) para cada nodo del clúster. Además, puedes importar un archivo “machinefile” existente.*

---

## Parámetros y ejecución

**Figura 3: Configuración del kernel y lanzamiento**

![Configuración y procesamiento](./docs/interfaz_kernel_procesar.png)

> *Puedes ajustar el tamaño del kernel para el filtro de desenfoque y, una vez listos los parámetros, iniciar el procesamiento. El botón “Iniciar Procesamiento” solo se habilita si todos los campos requeridos están configurados.*

---

## Monitoreo en tiempo real

**Figura 4: Barra de progreso y logs**

![Logs](./docs/interfaz_logs.png)

![Progreso](./docs/interfaz_progreso.png)

> *Durante la ejecución, se muestra una barra de progreso, el porcentaje de avance y los logs en tiempo real de todos los nodos. Los logs ayudan a detectar problemas de comunicación o caídas de nodos.*

---

## Visualización de métricas

**Figura 5: Métricas de procesamiento**

![Métricas finales](./docs/interfaz_metricas.png)

> *Al finalizar, la interfaz muestra automáticamente las métricas extraídas del archivo `estadisticas.txt`, incluyendo localidades leídas/escritas, pixeles por segundo y rendimiento en MIPS.*

## Ventajas de la interfaz

* **Usabilidad:** No es necesario conocer comandos de MPI ni editar archivos manualmente.
* **Automatización:** La interfaz genera el archivo `machinefile` a partir de la configuración de hosts/slots.
* **Monitoreo:** Progreso y logs unificados en tiempo real; facilita la detección de problemas.
* **Flexibilidad:** Permite editar el clúster y parámetros sin reiniciar la aplicación.
* **Portabilidad:** Puede ejecutarse desde cualquier nodo con acceso a la carpeta compartida y el binario C.

## Requisitos para su funcionamiento

* Tener instalado PyQt5 (`pip install PyQt5`).
* El archivo `./programa` (binario compilado en C) debe estar en el mismo directorio que la interfaz.
* Acceso por red y SSH sin contraseña entre los nodos especificados.
* La carpeta de imágenes y el directorio de salida (`salidas/`) deben ser accesibles por todos los nodos.

## Flujo de uso típico

1. **Abrir la aplicación.**
2. **Seleccionar o arrastrar la carpeta de imágenes** a procesar.
3. **Agregar hosts e indicar la cantidad de slots** (procesos MPI por máquina).
4. (Opcional) **Importar un machinefile** existente.
5. **Ajustar el Kernel Size** si es necesario.
6. **Iniciar el procesamiento** y observar el avance y los logs.
7. **Al terminar, revisar las métricas** y los archivos procesados en la carpeta `salidas/`.
