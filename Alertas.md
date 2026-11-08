# Alertas

Las reglas están en [`prometheus/alertas.yml`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/prometheus/alertas.yml) y **no se modificaron**:

| Regla | Condición | `for` |
|---|---|---|
| `TasaDeErroresAlta` | Más del 5% de las peticiones de un servicio terminan en 5xx (ventana de 1 minuto) | 30 s |
| `LatenciaP95Alta` | El p95 de la latencia de un servicio supera 500 ms (ventana de 1 minuto) | 30 s |

Ambas agrupan por `application`, así que hay una instancia de la alerta por servicio. Prometheus las evalúa cada 5 s (`evaluation_interval`).

Las horas de esta página están en hora local (UTC−5); los JSON guardados por `GET /api/v1/alerts` usan UTC (+5 h). La línea de tiempo completa, con el archivo que respalda cada hora, está en [`linea-de-tiempo.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase4/linea-de-tiempo.txt).

## Línea de tiempo del ejercicio

| Hora | Acción | Qué pasó |
|---|---|---|
| 22:44 | — | Las dos reglas en **Inactive**. |
| 22:45:21 | `POST /api/fallas?tasaError=0.3` | Inventario empieza a fallar en el 30% de sus operaciones. |
| 22:45:38 | | `TasaDeErroresAlta{inventario}` → **Pending** (5,62%). |
| 22:45:43 | | `TasaDeErroresAlta{pedidos}` → **Pending**. |
| 22:46:11 | | `inventario` → **Firing** (23,14%); `pedidos` todavía Pending (13,73%). |
| ~22:46:15 | | Las dos instancias en **Firing** (inventario 31,82%, pedidos 19,54%). |
| 22:47:55 | `POST /api/fallas?latenciaMs=800` | Los errores vuelven a 0 y cada operación de inventario tarda 800 ms. |
| 22:48:03 | | `LatenciaP95Alta` → **Pending** para los dos servicios (753 ms y 770 ms). |
| 22:48:37 | | `LatenciaP95Alta` → **Firing** (inventario 798 ms, pedidos 869 ms). `TasaDeErroresAlta` sigue en Firing, ya bajando (11% y 6%). |
| 22:51:17 | `DELETE /api/fallas` | Todo vuelve a la normalidad. |
| 22:52:18 | | Las dos reglas de nuevo en **Inactive**. |

## TasaDeErroresAlta

**Inactive (inicio):**

![Inactive inicial](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/01-alertas-inactive-inicio.png)

**Pending:** 17 segundos después de activar los errores. No es inmediato porque `rate(...[1m])` promedia el último minuto y al principio la mayoría de ese minuto todavía no tenía errores; el valor tiene que *subir* hasta pasar el 5%.

![Pending](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/02-tasa-errores-pending.png)

**Firing:** después de 30 s seguidos por encima del 5% (`for: 30s`). Primero inventario y unos segundos después pedidos.

![Firing inventario](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/03-tasa-errores-firing.png)

![Firing los dos servicios](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/04-tasa-errores-firing-ambos.png)

El valor de la anotación (`descripcion`) para cada servicio quedó en [`04-tasa-errores-firing-ambos.json`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase4/04-tasa-errores-firing-ambos.json): *"31.82% de las peticiones terminan en error 5xx (umbral: 5%)"* para inventario y *"19.54%..."* para pedidos.

**Dashboard en el mismo intervalo:**

![Dashboard con errores](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/05-dashboard-con-errores.png)

- **Tasa de errores 5xx:** inventario sube al ~31% y pedidos al ~20%, los dos por encima de la línea roja del 5%.
- **Pedidos por resultado:** aparece la serie `error_inventario` (≈ 180 por minuto) y bajan los `confirmado`.
- **Peticiones por segundo:** pedidos baja de 18,5 a ~16 req/s. No es que lleguen menos pedidos: k6 solo consulta el pedido (`GET /api/pedidos/{id}`) cuando se creó bien, y ahora el 30% falla.
- **Disponibilidad de POST /api/pedidos (panel agregado):** cae a **94,92%**, en rojo, y el **presupuesto de error** llega a **0%**. En términos de SLO, unos pocos minutos de esta falla bastaron para gastar todo el margen de errores de 30 minutos.

**Consulta 5 del paso 3 con errores activos:**

![Consulta 5 con errores](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase1/08-consulta5-con-errores.png)

Ahora sí devuelve resultado: inventario ≈ 0,32 (32%, coherente con la tasa configurada de 0,3; la diferencia es azar) y pedidos ≈ 0,21. **¿Por qué pedidos tiene menos que el 30%?** Porque no todas sus peticiones dependen de inventario: los `GET /api/pedidos/{id}` responden desde la memoria de pedidos y nunca fallan, así que "diluyen" la tasa. Solo falla el `POST`, cuando la reserva en inventario falla.

**Errores por excepción:**

```promql
sum by (application, status, exception) (rate(http_server_requests_seconds_count{status=~"5.."}[1m]))
```

![Errores por excepción](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/06-errores-por-excepcion.png)

| Servicio | Status | Excepción | Interpretación |
|---|---|---|---|
| inventario | 500 | `FallaSimuladaException` | El error **original**. |
| pedidos | 503 | `InventarioNoDisponibleException` | La **consecuencia**: pedidos no puede reservar y responde 503 (*Service Unavailable*) porque el problema es de una dependencia, no suyo. |

Solo con esta consulta ya se ve la cadena causa → efecto entre servicios. La etiqueta `exception` se llena porque `ManejadorErrores` registra la excepción en la observación HTTP; sin eso diría `none`.

## LatenciaP95Alta

**Pending:** solo **8 segundos** después de activar la latencia, mucho más rápido que la alerta de errores. El p95 es sensible a la cola: basta con que más del 5% de las peticiones del último minuto sean lentas para que el percentil 95 salte, mientras que la tasa de errores tenía que llegar a un 5% *promedio*.

![Latencia Pending](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/07-latencia-pending.png)

**Firing:**

![Latencia Firing](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/08-latencia-firing.png)

En esta captura las **dos** reglas están en Firing. La de errores sigue disparada casi un minuto después de haber quitado los errores, porque `rate(...[1m])` todavía "recuerda" los errores del último minuto.

**Dashboard:**

![Dashboard con latencia](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/09-dashboard-con-latencia.png)

El panel **Latencia p95** salta de ~20 ms a ~800 ms para inventario y ~870 ms para pedidos, por encima de la línea roja de 500 ms. El de pedidos queda por encima del de inventario porque incluye la llamada.

Un detalle: el **throughput no baja** aunque cada pedido tarde 40 veces más. k6 usa el ejecutor `constant-arrival-rate`: si las respuestas tardan, abre más usuarios virtuales para mantener las 10 iteraciones por segundo. Un sistema real con usuarios que esperan la respuesta antes de seguir sí vería caer el tráfico. Por eso la alerta de latencia es necesaria: el throughput solo no habría avisado.

Qué servicio causa la latencia se ve en la [traza lenta](Trazas): 99% del tiempo dentro de inventario.

## Regreso a Inactive

`curl -s -X DELETE http://localhost:8082/api/fallas` → `{"latenciaMs":0,"tasaError":0.0}`. Un minuto después (22:52:18) las dos reglas estaban de nuevo en **Inactive**:

![Inactive final](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/10-alertas-inactive-final.png)

![Dashboard recuperado](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase4/11-dashboard-recuperado.png)

En esta captura de 20 minutos se ve el ciclo completo: operación normal, la "montaña" de errores, la "meseta" de latencia y el regreso a la normalidad en los tres paneles RED.

## Observaciones

- **El `for: 30s` funciona como filtro de ruido.** En la página de [Métricas](Metricas) se documentó un *Pending* de un instante al arrancar k6 (la JVM "calentando") que no llegó a Firing gracias a este tiempo.
- **Las alertas son síntomas, no causas.** Las dos reglas se dispararon para *pedidos* aunque pedidos no tenía ningún problema propio. Si solo existieran estas alertas, alguien podría ponerse a revisar el servicio equivocado. La etiqueta `exception` y las trazas son las que apuntan a inventario.
- **Sin Alertmanager nadie se entera.** En este taller las alertas solo se ven entrando a <http://localhost:9090/alerts>. En un sistema real habría que agregar Alertmanager para notificar (correo, Slack, Teams) y para agrupar las dos instancias de la misma falla en una sola notificación.
