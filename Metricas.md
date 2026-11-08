# Métricas con Prometheus y PromQL

Todas las consultas se ejecutaron en <http://localhost:9090/query> con el stack levantado y k6 generando tráfico de forma continua (`docker compose run --rm -e DURACION=120m -e TASA=10 k6`), después de más de 5 minutos de carga estable. Los valores numéricos exactos de las 9 consultas quedaron guardados en [`evidencias/fase1/consultas-promql.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase1/consultas-promql.txt).

## Carga que genera k6 (para poder interpretar los números)

El script [`k6/trafico.js`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/k6/trafico.js) ejecuta **10 iteraciones por segundo**. En cada una:

1. Consulta el stock en `inventario` (`GET /api/inventario/{producto}`).
2. Crea un pedido en `pedidos` (`POST /api/pedidos`), y `pedidos` a su vez llama a `inventario` para reservar.
3. Si el pedido quedó creado (201), lo consulta (`GET /api/pedidos/{id}`).

El producto se elige al azar entre 13 opciones: 11 con stock, `portatil` (sin stock, 409) y `tablet` (no existe, 404). Con esto se puede calcular cuánto tráfico **debería** ver cada servicio y comparar con lo que mide Prometheus:

| Servicio | Cálculo | Esperado | Medido (consulta 3) |
|---|---|---|---|
| `inventario` | 10 consultas de stock + 10 reservas por segundo | 20 req/s | **19,9 req/s** |
| `pedidos` | 10 POST + 10 × 11/13 GET de pedidos creados | 18,5 req/s | **18,5 req/s** |

Que los números coincidan confirma que la instrumentación está midiendo bien.

## Targets

![Targets de Prometheus](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/01-prometheus-targets.png)

Los dos servicios del job `tienda` (`pedidos:8081` e `inventario:8082`) aparecen en **UP**. Prometheus los lee cada 5 segundos (`scrape_interval: 5s`) haciendo `GET /actuator/prometheus`. Es el modelo *pull*: la aplicación no sabe que Prometheus existe, solo publica sus métricas en ese endpoint. La consulta 1 (`up{job="tienda"}`) devuelve `1` para ambos, que es la misma información vista como métrica.

## Consulta 3: Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 3](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/02-consulta3-rate.png)

**Resultado:** `inventario` ≈ 19,9 req/s y `pedidos` ≈ 18,5 req/s.

**Interpretación:** es la **R** del método RED. Se ve la rampa cuando arranca k6 (03:06) y luego una línea plana, porque k6 usa un ejecutor de tasa constante. `inventario` recibe un poco más de tráfico que `pedidos` y la mitad de sus peticiones no vienen de k6 sino del propio servicio de pedidos (las reservas). Se excluye `/actuator` para no contar las lecturas de Prometheus ni los *healthchecks* de Docker, que no son tráfico de usuarios.

Hacia las 03:10 se ve una caída breve en la línea de `inventario`. Coincide con el pico de latencia que se explica en la consulta 6.

## Consulta 4: Rate por código de estado

```promql
sum by (application, status) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 4](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/03-consulta4-rate-por-status.png)

Aparecen 200 y 201 (éxito), 404 (`tablet`) y 409 (`portatil`) en los dos servicios. El 404 y el 409 de `inventario` se propagan a `pedidos` porque pedidos pregunta primero a inventario.

**¿Deberían contar como errores para la alerta?** No. Un 404 o un 409 significa que el sistema **funcionó bien** y le respondió correctamente al cliente que pidió algo que no existe o que no hay. Es un resultado de negocio. Si se contaran, la tasa de "errores" sería de ~15% todo el tiempo (2 de cada 13 productos) y la alerta estaría siempre disparada, lo que la vuelve inútil. Por eso la consulta 5 solo cuenta los `5xx`, que sí indican que **el servicio** falló.

## Consulta 5: Errors (tasa de errores 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m]))
  /
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 5 sin fallas](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/04-consulta5-errores-sin-fallas.png)

**Resultado en operación normal:** *Empty query result*.

**Interpretación:** es la **E** del método RED. No hay ninguna serie con `status=~"5.."`, así que el numerador no existe y la división no devuelve nada. Esto **no** es un error de la consulta: significa 0% de errores. (Por eso el panel del dashboard usa `or ... * 0`, para dibujar un 0 en lugar de dejar el panel vacío.) El resultado de esta misma consulta **con errores activos** (tasa de error del 30% en inventario) está en la página de [Alertas](Alertas), donde se ve el valor medido para cada servicio.

## Consulta 6: Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

![Consulta 6 estable](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/05-consulta6-latencia-p95.png)

![Consulta 6 tabla](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/05a-consulta6-tabla.png)

**Resultado en régimen estable:** p95 de `pedidos` entre 9 y 15 ms; p95 de `inventario` alrededor de 1,5–2 ms.

**Interpretación:** es la **D** del método RED. El 95% de las peticiones a `pedidos` termina en menos de ~15 ms. `pedidos` siempre es más lento que `inventario` porque su latencia **incluye** la llamada HTTP a inventario más el tiempo de red entre contenedores: la latencia de un servicio que llama a otro nunca puede ser menor que la de su dependencia. Ambos están muy lejos del umbral de la alerta (500 ms).

### Anomalía detectada: pico de latencia por saturación de la máquina

![Pico de p95](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/05b-consulta6-pico-por-saturacion-del-host.png)

Durante la toma de capturas apareció un pico real: el p95 de `pedidos` subió hasta **~2 s** entre las 03:10 y las 03:13 (UTC), mientras que `inventario` casi no se movió. La causa no estuvo en la aplicación: en ese momento se estaban abriendo varias instancias de navegador sin interfaz para las capturas y la CPU del computador quedó saturada. Todos los contenedores comparten la misma máquina.

Lo interesante es cómo los datos lo cuentan:

- En la consulta 3 el *throughput* cae en el mismo minuto: las peticiones esperaban CPU.
- `pedidos` sufre mucho más que `inventario` porque cada petición suya hace más trabajo (recibe, llama a inventario, espera, responde) y tiene más hilos compitiendo.
- El pico superó los 500 ms durante más de 30 s, que es exactamente lo que vigila la regla `LatenciaP95Alta`. Consultando la serie `ALERTS` de Prometheus se comprobó que la alerta **sí se disparó sola**, sin usar el simulador de fallas: *Pending* de 03:11:04 a 03:11:29 y *Firing* de 03:11:34 a 03:12:29 para `pedidos` (ver [`alerta-latencia-espontanea.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase1/alerta-latencia-espontanea.txt)). Además hubo un *Pending* de un instante a las 03:06:19, justo al arrancar k6: las primeras peticiones son lentas mientras la JVM "calienta" (carga clases, compila con JIT), y el `for: 30s` evitó que ese pico de pocos segundos se convirtiera en una falsa alarma.

Es un buen ejemplo de por qué conviene graficar también el método USE (CPU, memoria) junto con RED: la latencia avisó del síntoma y la causa estaba en un recurso compartido.

## Consulta 7: Métrica de negocio (pedidos por resultado)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

![Consulta 7 gráfica](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/06-consulta7-pedidos-por-resultado.png)

![Consulta 7 tabla](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/07-consulta7-tabla.png)

**Resultado (últimos 5 minutos):** ≈ 2.528 `confirmado`, ≈ 230 `producto_inexistente` y ≈ 230 `sin_stock` en la captura de la tabla. En `consultas-promql.txt`, tomado unos segundos después, la ventana ya se había movido: 2.529, 241 y 218.

**Interpretación:** es la métrica propia `pedidos_total`, un **Counter** que se incrementa en `PedidoService` con la etiqueta `resultado`. En 5 minutos k6 crea 3.000 pedidos (10/s × 300 s); la proporción medida (≈ 84% / 8% / 8%) coincide con la esperada (11/13, 1/13 y 1/13). A diferencia de las métricas HTTP, esta responde una pregunta **de negocio**: no "¿cuántas peticiones POST hubo?" sino "¿cuántos pedidos se pudieron vender?". Si mañana `sin_stock` creciera, el problema no sería técnico sino de inventario, y solo esta métrica lo mostraría.

La gráfica sube durante los primeros 5 minutos porque `increase(...[5m])` necesita que la ventana completa tenga datos; después se estabiliza.

> El contador crudo (consulta 2) no sirve para graficar: solo crece y su valor depende de cuándo arrancó el servicio. Por eso siempre se usa con `rate` o `increase`.

## Consultas 8 y 9 (complementarias)

| # | Resultado | Interpretación |
|---|---|---|
| 8. `inventario_stock` | teclado = 46.285, mouse = 46.431, audífonos = 26.394, monitor = 17.591, portátil = 0 | **Gauge**: sube y baja. Cada pedido confirmado descuenta unidades; `portatil` está en 0, que explica los 409. |
| 9. Heap por JVM | `pedidos` ≈ 94 MB, `inventario` ≈ 49 MB | Método USE sobre la memoria. Es una foto de un instante: el heap sube y baja con cada recolección de basura (ver el panel *Memoria heap usada* del [Dashboard](Dashboard)), así que lo importante no es el valor puntual sino que los mínimos no crezcan con el tiempo. `pedidos` usa más porque guarda en memoria todos los pedidos creados. |
