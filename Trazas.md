# Trazas distribuidas con Jaeger

Cada servicio crea *spans* con Micrometer Tracing + OpenTelemetry y los envía a Jaeger por OTLP/HTTP (`http://jaeger:4318/v1/traces`). La interfaz está en <http://localhost:16686>.

## Búsqueda de trazas

![Búsqueda en Jaeger](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase3/01-jaeger-busqueda.png)

Servicio `pedidos`, operación `http post /api/pedidos`. Cada resultado indica cuántos spans tiene y por qué servicios pasó (`inventario (1)` y `pedidos (2)`). La gráfica de arriba muestra la duración de cada traza: la mayoría entre 15 y 60 ms, con algunas hasta ~120 ms.

> La traza más reciente de la lista aparece con **2 spans** y solo `pedidos`. No es una traza rota: cada servicio envía sus spans a Jaeger por lotes cada pocos segundos, y en el momento de la búsqueda el lote de inventario todavía no había llegado. Para comprobarlo se consultaron por su traceId las 200 trazas de `POST /api/pedidos` de 3 minutos de tráfico: **las 200 tienen 3 spans** ([`verificacion-trazas.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase3/verificacion-trazas.txt)).

> En la lista aparecen algunas trazas con un indicador rojo de **1 error** aunque no había fallas activadas. Al revisarlas, todas corresponden a pedidos de `tablet` (404) o `portatil` (409): en la misma verificación hubo 28 spans con error, los 28 en el span `http post` de pedidos (13 con 404 y 15 con 409) y ninguno en un span de servidor ([`verificacion-trazas.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase3/verificacion-trazas.txt)). El span que queda marcado es `http post` (la llamada **cliente** de pedidos hacia inventario), no el span del servidor. Es la convención de OpenTelemetry: para quien **hace** la llamada, recibir un 4xx significa que su petición falló; para quien **responde**, un 4xx es una respuesta correcta a una petición inválida. Por eso el span `http post /api/inventario/{producto}/reservas` de inventario no aparece en rojo.

## Traza normal

![Traza normal](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase3/02-traza-normal.png)

Traza `6ef6e24210f5ef3b8c69c812c56feeb3` (pedido de 2 unidades confirmado, 201). Tiempos tomados de la API de Jaeger ([`traza-normal-spans.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase3/traza-normal-spans.txt)):

| Span | Servicio | Empieza en | Duración | Qué representa |
|---|---|---|---|---|
| `http post /api/pedidos` | pedidos | +0,0 ms | **21,0 ms** | La petición que recibió pedidos (span raíz). |
| `http post` | pedidos | +3,3 ms | 13,5 ms | La llamada saliente a inventario hecha con `RestClient`. |
| `http post /api/inventario/{producto}/reservas` | inventario | +8,8 ms | 4,2 ms | La petición vista desde inventario. Es hija del span anterior porque viajó con el encabezado `traceparent`. |

**Análisis de dónde se va el tiempo:**

- **Inventario** (reservar el stock): 4,2 ms → 20% del total.
- **Red y manejo HTTP entre contenedores**: 13,5 − 4,2 = **9,3 ms** → 44%. Es la diferencia entre la llamada vista desde el cliente y la misma llamada vista desde el servidor: serializar el JSON, abrir/usar la conexión, pasar por la red de Docker y deserializar.
- **Pedidos** (validar, guardar, responder): 21,0 − 13,5 = 7,5 ms → 36%.

En operación normal la llamada entre servicios cuesta más que el trabajo útil de inventario. Es un costo propio de partir un sistema en microservicios.

## Traza lenta (latenciaMs = 800)

Con `curl -X POST "http://localhost:8082/api/fallas?latenciaMs=800"` cada operación de inventario tarda 800 ms más.

![Traza lenta](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase3/03-traza-lenta.png)

Traza `fa6229175831ac64dd64f5e7df0e3136` ([`traza-lenta-spans.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase3/traza-lenta-spans.txt)):

| Span | Servicio | Empieza en | Duración |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | +0,0 ms | **807,9 ms** |
| `http post` | pedidos | +0,6 ms | 806,4 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | +4,3 ms | **800,9 ms** |

**El servicio responsable es inventario**: de los 807,9 ms que tardó el pedido, 800,9 ms (el **99,1%**) se fueron dentro del span de inventario. Pedidos solo agrega unos 7 ms, igual que en la traza normal. En la imagen se ve a simple vista: la barra naranja de inventario ocupa casi todo el ancho de la barra azul de pedidos.

Sin trazas, la métrica de latencia p95 **de pedidos** también estaría en ~800 ms (ver [Alertas](Alertas)) y no habría forma directa de saber si el problema está en pedidos o en lo que pedidos llama. Habría que comparar a mano las métricas de cada servicio y suponer la relación entre ellos. La traza lo muestra en una sola vista.

![Búsqueda durante la latencia](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase3/05-busqueda-con-latencia.png)

Durante la falla, todas las trazas de la búsqueda están entre 800 y 870 ms.

## Grafo de dependencias

Jaeger calcula las dependencias entre servicios a partir de las trazas. En *System Architecture*, después de un minuto de tráfico con k6 (`docker compose run --rm -e DURACION=60s k6`):

![System Architecture en Jaeger](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase3/04-arquitectura-sistema.png)

El grafo muestra `pedidos → inventario` con **599 llamadas**. El número cuadra con la carga: k6 crea 10 pedidos por segundo durante 60 s (≈ 600) y cada `POST /api/pedidos` hace exactamente una llamada de reserva a inventario. Los pedidos de `tablet` y `portatil` también cuentan, porque pedidos igual le pregunta a inventario aunque la respuesta sea 404 o 409.

Durante la sesión completa del taller, la API (`/api/dependencies`, guardado en [`dependencias.json`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase3/dependencias.json)) devolvió:

```json
[{"parent":"pedidos","child":"pedidos","callCount":8361},
 {"parent":"pedidos","child":"inventario","callCount":8340}]
```

```mermaid
graph LR
  k6([k6 / cliente]) --> pedidos
  pedidos -- "8.340 llamadas" --> inventario
```

`pedidos → inventario` es la llamada de reserva. `pedidos → pedidos` aparece porque el span cliente (`http post`) es hijo del span raíz y los dos pertenecen al mismo servicio; Jaeger cuenta esa relación padre-hijo como una "llamada" interna. Este grafo no se dibujó a mano: Jaeger lo descubrió solo, mirando las trazas.

## Trazas que no se envían

En Jaeger no aparecen trazas de `/actuator/prometheus` ni de `/actuator/health`, aunque Prometheus y Docker las llaman cada pocos segundos. [`TrazasConfig`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/src/main/java/edu/unisabana/dyas/tienda/comun/TrazasConfig.java) las filtra: serían cientos de trazas por minuto sin valor para diagnosticar y taparían las de usuarios reales.
