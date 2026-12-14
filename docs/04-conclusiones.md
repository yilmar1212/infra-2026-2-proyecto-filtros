# Conclusiones

## 1. Síntesis de resultados

### 1.1 Rendimiento del motor paralelo (OpenMP)
Las mediciones del motor en C++17 sobre una imagen de $4096 	imes 4096$ píxeles (Intel Core i5-12450H, contenedor en WSL2 con 12 hilos lógicos, `g++ 14.4`, comparando $T(1)$ frente a $T(8)$ hilos con `schedule(static)`) confirman aceleraciones significativas en todos los filtros:

| Filtro | $T(1)$ (ms) | $T(8)$ (ms) | Aceleración $S(8)$ | Eficiencia $E(8)$ |
|---|---|---|---|---|
| `gaussiano` | 216.04 | 95.31 | 2.27 | 0.28 |
| `gaussiano_bloques` | 144.73 | 37.41 | 3.87 | 0.48 |
| `sobel` | 254.09 | 65.36 | 3.89 | 0.49 |
| `otsu` | 24.60 | 6.77 | 3.63 | 0.45 |
| `ecualizar` | 26.14 | 7.25 | 3.61 | 0.45 |
| `cadena` | 582.64 | 195.66 | 2.98 | 0.37 |

- **Localidad espacial y *tiling*:** `gaussiano_bloques` alcanza $S(8) = 3.87$ ($37.41	ext{ ms}$) frente a $S(8) = 2.27$ ($95.31	ext{ ms}$) del gaussiano por filas, reduciendo el tiempo en un 60.7 % al mantener los bloques de trabajo dentro de las cachés L1/L2.
- **Reducciones sin contención:** Tanto `otsu` ($S(8) = 3.63$) como `ecualizar` ($S(8) = 3.61$) evitan condiciones de carrera y *false sharing* mediante histogramas locales por hilo (`std::vector<int> hist_local(256, 0)`) consolidados en una sección crítica final de apenas 256 enteros.

### 1.2 Escalabilidad del servicio distribuido
En el despliegue local con Docker Compose sobre un lote de 64 imágenes de $1024 	imes 1024$ (Intel Core i7-1165G7, 4 núcleos físicos / 8 hilos, `OMP_NUM_THREADS=2`, concurrencia 8):

| Configuración | Trabajadores | Hilos/trabajador | Tiempo (s) | Throughput (img/s) | Aceleración $S$ | Eficiencia $E$ |
|---|---|---|---|---|---|---|
| Base | 1 | 2 | 4.21 | 15.19 | 1.00 | 1.00 |
| Escalado | 4 | 2 | 1.46 | 43.91 | 2.89 | 0.72 |

El throughput crece $2.89	imes$ al cuadruplicar los contenedores, validando que el paralelismo híbrido (paralelismo de datos entre peticiones HTTP mediante un `Service` y paralelismo intra-imagen con OpenMP) aprovecha múltiples núcleos de forma efectiva.

## 2. Límites identificados y trabajo futuro

1. **Saturación de memoria y núcleos físicos:** En los filtros limitados por ancho de banda de memoria (especialmente `gaussiano` sin bloques), la eficiencia con 8 hilos cae a $0.28$ porque los hilos compiten por el bus de memoria del procesador híbrido (i5-12450H). En el servicio local, 4 trabajadores $	imes$ 2 hilos OpenMP suman 8 hilos activos sobre 4 núcleos físicos, generando contención por hiperhilos y serialización por E/S de red/disco.
2. **Fracción secuencial (Ley de Amdahl):** En `cadena` ($S(8) = 2.98$) y `otsu`, las asignaciones de memoria intermedia, la lectura/escritura de archivos PPM y el cálculo secuencial del umbral limitan la aceleración máxima teórica.
3. **Concurrencia interna del trabajador:** El servidor HTTP en Python (`HTTPServer`) atiende peticiones de forma secuencial por réplica; para cargas con alta latencia de red conviene combinar un servidor ASGI/WSGI multiproceso o ajustar el número de réplicas según la capacidad de CPU asignada (`requests`/`limits`).
4. **Endurecimiento de seguridad pendiente (SonarQube):** Se mantienen documentados dos avisos menores de análisis estático para futuras iteraciones: la sanitización explícita de parámetros en el registro de eventos de `motor/src/main.cpp` y la fijación de versiones de paquetes junto con un usuario sin privilegios (`USER`) en `despachador/Dockerfile`.
