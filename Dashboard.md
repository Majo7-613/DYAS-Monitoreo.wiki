# Dashboard en Grafana

El dashboard **Tienda - Observabilidad** se abre en <http://localhost:3000> y no se configura a mano: Grafana lo **aprovisiona** al arrancar a partir de archivos del repositorio.

| Archivo | Qué hace |
|---|---|
| [`grafana/provisioning/datasources/datasources.yml`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/grafana/provisioning/datasources/datasources.yml) | Crea las fuentes de datos *Prometheus* y *Jaeger*. |
| [`grafana/provisioning/dashboards/dashboards.yml`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/grafana/provisioning/dashboards/dashboards.yml) | Le dice a Grafana de qué carpeta cargar dashboards. |
| [`grafana/dashboards/tienda.json`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/grafana/dashboards/tienda.json) | El dashboard (paneles y consultas). |

## Dashboard original con tráfico de k6

![Dashboard original](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase2/01-dashboard-original-con-trafico.png)

### Qué muestra cada panel

**Fila 1: Tráfico HTTP (método RED)**

| Panel | Qué se ve | Cómo leerlo |
|---|---|---|
| Peticiones por segundo | `inventario` ≈ 20 req/s, `pedidos` ≈ 18,5 req/s | **Rate.** Una línea plana significa carga constante; una caída repentina sin que k6 se detenga indica que el servicio dejó de atender. |
| Tasa de errores 5xx | 0% en los dos servicios | **Errors.** Tiene una línea roja de umbral en 5% (la misma de la alerta). La consulta termina en `or ... * 0` para dibujar un 0 cuando no hay errores en lugar de dejar el panel vacío. El eje llega a 10000% solo porque Grafana escala automáticamente cuando todos los valores son 0. |
| Latencia p95 | `pedidos` entre 5 y 20 ms, `inventario` ≈ 2 ms | **Duration.** Línea roja de umbral en 500 ms. `pedidos` siempre está por encima porque su tiempo incluye la llamada a inventario. |
| Peticiones por endpoint y código | Una serie por combinación `application + method + uri + status` | Sirve para ver *qué* endpoint aporta el tráfico o los errores. Las series grandes son los 200/201; abajo aparecen 404 (`tablet`) y 409 (`portatil`). |

**Fila 2: Métricas de negocio (propias)**

| Panel | Qué se ve | Cómo leerlo |
|---|---|---|
| Pedidos por resultado (por minuto) | ≈ 510 confirmados/min, ≈ 46 `sin_stock` y ≈ 46 `producto_inexistente` | Counter `pedidos_total` con `increase(...[1m])`. 600 pedidos/min en total, con la proporción 11/13 : 1/13 : 1/13 del script de k6. |
| Stock del inventario | Las líneas bajan despacio; `portatil` siempre en 0 | Gauge `inventario_stock`. Si una línea llegara a 0, empezarían a crecer los `sin_stock` del panel anterior. |

**Fila 3: JVM (método USE)**

| Panel | Qué se ve | Cómo leerlo |
|---|---|---|
| Memoria heap usada | Forma de "diente de sierra". En la primera captura (stack con más de 20 minutos encendido) `pedidos` llega a picos de ~250 MiB; en la segunda (stack recién recreado), entre ~24 y ~56 MiB | La memoria sube mientras se crean objetos y baja de golpe con cada recolección de basura (GC). Si los mínimos de cada diente fueran subiendo con el tiempo, habría una fuga de memoria. |
| Uso de CPU del proceso | Entre 1% y 5% en la primera captura; hasta ~12% en la segunda, justo después de arrancar | Utilización de CPU de cada JVM. Con esta carga hay mucho margen. |

## Paneles agregados

Se agregó una fila nueva, **SLO y negocio (paneles agregados)**, con cinco paneles. Están definidos en `grafana/dashboards/tienda.json` (commit `Agrega métrica de unidades por pedido y paneles de SLO y negocio al dashboard`), así que aparecen solos al levantar el stack.

![Dashboard completo con los paneles nuevos](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase2/02-dashboard-completo-tras-recrear.png)

| Panel | Consulta | Por qué se agregó |
|---|---|---|
| **Peticiones por endpoint en inventario** | `sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))` | El panel que pide el paso 4 de la guía. Muestra que inventario recibe dos tipos de tráfico casi iguales (10 req/s cada uno): consultas de stock que vienen de los clientes y reservas que vienen del servicio de pedidos. Las dos líneas se ven como una sola porque se superponen. |
| **Disponibilidad de POST /api/pedidos (30 min)** | Peticiones sin 5xx / total de peticiones, con `increase(...[30m])` | Reto 5: SLO de 99% de disponibilidad para crear pedidos. Fondo verde si está en 99% o más, rojo si está por debajo. Los 404 y 409 cuentan como éxito: el servicio funcionó y respondió correctamente. |
| **Presupuesto de error restante (SLO 99%)** | `clamp_min(1 - (1 - disponibilidad) / 0.01, 0)` | Un SLO del 99% "permite" que falle el 1% de las peticiones; eso es el **presupuesto de error**. El indicador muestra cuánto de ese 1% queda sin gastar. Es más útil que la disponibilidad sola porque dice qué tan cerca se está de incumplir: 100% = sin errores, 0% = el SLO ya se rompió. |
| **Unidades vendidas por producto (por minuto)** | `sum by (producto) (increase(pedidos_unidades_sum[1m]))` | Reto 4: métrica de negocio nueva. `pedidos_total` cuenta *pedidos*, pero un pedido de 1 unidad no vale lo mismo que uno de 3. Este panel muestra las *unidades* vendidas de cada producto. |
| **Unidades promedio por pedido (5 min)** | `sum(rate(pedidos_unidades_sum[5m])) / sum(rate(pedidos_unidades_count[5m]))` | Tamaño promedio de un pedido. Da **2,00**, que es justo lo esperado: k6 pide entre 1 y 3 unidades al azar con la misma probabilidad. |

### La métrica nueva en el código

En [`PedidoService`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/src/main/java/edu/unisabana/dyas/tienda/pedidos/PedidoService.java) se agregó un **DistributionSummary**, el tipo de métrica de Micrometer para distribuciones de valores que no son tiempos:

```java
private void registrarUnidades(Pedido pedido) {
    DistributionSummary.builder("pedidos.unidades")
            .description("Unidades por pedido confirmado, por producto")
            .tag("producto", pedido.producto())
            .register(registry)
            .record(pedido.cantidad());
}
```

Solo se llama cuando el pedido queda confirmado. Prometheus la recibe como tres series: `pedidos_unidades_count` (cuántos pedidos), `pedidos_unidades_sum` (cuántas unidades) y `pedidos_unidades_max`. La etiqueta `producto` tiene pocos valores posibles (5 productos), así que no hay problema de cardinalidad. Se agregaron dos pruebas en `PedidoServiceTest` (registra las unidades por producto y no registra nada si el pedido falla). `mvn verify` queda con 49 pruebas en verde y la cobertura sobre el 80%.

El panel SLO se pone a prueba de verdad en la página de [Alertas](Alertas): con la falla simulada, la disponibilidad cae por debajo del 99% y el presupuesto de error se agota.

## El panel sobrevive a recrear el stack

Para comprobar que los paneles quedaron versionados y no solo guardados en la base de datos de Grafana:

```sh
docker compose down -v
docker compose up -d --build --wait
```

La salida está en [`evidencias/fase2/recrear-stack.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase2/recrear-stack.txt). Al volver a levantar, la API de Grafana devuelve 17 paneles: los 11 originales más la fila y los 5 nuevos ([`paneles-aprovisionados.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase2/paneles-aprovisionados.txt)). La captura de arriba también se tomó después de recrear el stack.
