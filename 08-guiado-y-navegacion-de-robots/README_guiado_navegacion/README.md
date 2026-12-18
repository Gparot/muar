# 🤖 Robot camarero autónomo — Guiado y Navegación de Robots

Robot móvil diferencial que sirve mesas en un restaurante simulado de 18 × 14 m. Se localiza con un **filtro de Kalman extendido (EKF)**, planifica rutas con **A\*** y reacciona a obstáculos imprevistos con ultrasonidos, ya sea replanificando o rodeándolos.

**Resultado:** misión completa de 4 tramos (52 m en 209 s) **sin ningún choque**, con un error de localización medio de **5 mm**.

![Misión completa](images/mision_completa.png)
*Trayectoria real de cada tramo, planes de A\* descartados (punteados) y tramos con control reactivo (azul claro).*

---

## Resultados clave

| | |
|---|---|
| **Localización (EKF)** | RMSE de posición de **3,35 cm → 0,43 cm** frente a solo odometría (5,51 → 0,33 cm en teleoperación de 219 s). NIS medio 0,95 (ideal: 1) |
| **Planificación (A\*)** | Camino óptimo con **~20× menos nodos** que Dijkstra o búsqueda en anchura |
| **Imprevistos** | 5 replanificaciones y 1 rodeo reactivo durante la misión; paso por la puerta de cocina de 1,2 m sin choques |

## El escenario

- Robot **Marvin** (diferencial) en el simulador **Apolo**, controlado desde **MATLAB**.
- 10 mesas con sillas, cocina, barra y base de carga. **24 balizas** reflectantes para la localización.
- **3 obstáculos que el planificador no conoce**: un camarero, una silla desplazada y un carrito.
- La misión se define como una lista de lugares por nombre (`cocina`, `barra`, `base`, `M1`…`M10`).

![Plano del restaurante](images/plano_restaurante.png)

## Arquitectura

```
Odometría ─┐
           ├─► EKF ─► pose estimada ─► A* (rejilla 10 cm) ─► controlador de puntos ─► robot
Láser   ───┘                               ▲                        ▲
(balizas)                                  │ replanifica            │ toma el mando
                                           │                        │
Ultrasonidos ─► detección de imprevistos ──┴──► control reactivo ───┘
```

### 1. Localización — filtro de Kalman extendido
- Observación **distancia + ángulo** a cada baliza, calculada desde la posición real del láser (desplazado 0,1 m del centro) e incluida en los Jacobianos.
- Número variable de balizas por instante (de 3 a 17), identificadas por id.
- **Validación por distancia de Mahalanobis** (χ² al 99 %) y un **mecanismo de recuperación**: si se rechazan todas las balizas durante 2 s, se infla P para volver a abrir la puerta de validación.
- Q y R **calibrados experimentalmente** (odometría, láser y ultrasonidos, con N = 50 repeticiones por condición).

![Teleoperación con EKF](images/teleoperacion_ekf.png)
*Teleoperación de 218,7 s: el error del EKF se mantiene dentro de las bandas ±3σ.*

![Experimentos EKF](images/experimentos_ekf.png)
*Convergencia desde un error inicial de 0,71 m según P(0|0), validación y recuperación; incertidumbre para distintos Q y R.*

### 2. Planificación — A\* sobre rejilla de ocupación
- Rejilla de 180 × 140 celdas, inflada con el radio del robot (0,40 m) y con un coste por celda que centra el camino en pasillos y puertas.
- Comparativa de 5 métodos: anchura, profundidad, primero el mejor, Dijkstra y A\*.
- Simplificación del camino a unos pocos waypoints.

![Comparativa de planificadores](images/comparativa_planificadores.png)

| Método | Nodos expandidos | Longitud (m) |
|---|---|---|
| Anchura | 12 697 | 15,12 |
| Dijkstra | 13 998 | 15,12 |
| **A\*** | **643** | **15,12** |
| Primero el mejor | 151 | 15,71 |
| Profundidad | 4 490 | 248,71 |

### 3. Control y reacción a imprevistos
- **Controlador de puntos** con ganancias elegidas por análisis de estabilidad (Kα > Kv > 0).
- **Detección de imprevistos**: se compara la lectura de cada ultrasonido con la que *debería* dar según el mapa (ray casting dentro del cono de 9,6°). Si hay discrepancia, el robot frena, marca el obstáculo en la rejilla y **replanifica**.
- **Control reactivo** como último recurso: máquina de estados IR / GIRAR / SEGUIR con condición de salida tipo *Bug*. Sustituyó a una primera versión con campos de potencial, que se quedaba atascada en mínimos locales.

![Ajuste del control reactivo](images/ajuste_reactivo.png)

## Estructura del código

| Módulo | Ficheros principales |
|---|---|
| Localización (EKF) | `ekfIniciar.m`, `ekfPaso.m`, `ekfApoloFun.m`, `ekfTeleop.m`, `experimentosEKF.m` |
| Calibración | `CalibrarOdometria.m`, `CalibrarLaser.m`, `calibrarUltrasonidos.m` |
| Control | `controladorPunto.m`, `controladorReactivo.m`, `navegar.m`, `experimentosReactivo.m` |
| Entorno y planificación | `mapaRestaurante.m`, `generarXMLApolo.m`, `rejillaOcupacion.m`, `buscarCamino.m`, `simplificarCamino.m`, `planificar.m`, `irA.m`, `compararPlanificadores.m` |
| Demostrador | `demostrador.m` |

## Cómo ejecutarlo

1. Abrir el simulador **Apolo** y cargar el mundo generado con `generarXMLApolo.m`.
2. En MATLAB, con las funciones de comunicación de Apolo en el path, ejecutar:
   ```matlab
   demostrador
   ```
3. Para cambiar la misión, editar la lista `mision` en `demostrador.m`.

## Equipo

Proyecto de la asignatura **Guiado y Navegación de Robots** del Máster en Automática y Robótica (ETSII-UPM), curso 2026-27.

- **Gonzalo Parot León**: filtro de localización (EKF): modelos cinemático y de observación, validación y recuperación, experimentos con P(0|0), Q y R, teleoperación.
- **Pedro Fernández López**: calibración de sensores, controlador de puntos y control reactivo.
- **Jon Aingeru Rodríguez**: entorno, planificación, replanificación e integración del demostrador.

## Limitaciones y trabajo futuro

Todos los resultados son de simulación, y el control reactivo se ajustó con un único escenario. Como trabajo futuro: obstáculos móviles, experimentos específicos de pasos estrechos y llevar el sistema a un robot real.

## Créditos

- El esqueleto del EKF parte del ejemplo de la asignatura. La búsqueda de caminos es una traducción a MATLAB del código C++ del laberinto de la asignatura.
- Simulador Apolo (ETSIDI, UPM).
