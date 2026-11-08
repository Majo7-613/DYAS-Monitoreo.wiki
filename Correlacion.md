# Correlación: métrica → log → traza

Este ejercicio se hizo con los errores activados (`tasaError=0.3`) y recorre el diagnóstico completo de una falla, como se haría en un incidente real.

## 1. La métrica avisa

La alerta `TasaDeErroresAlta` pasa a **Firing** para `inventario` y `pedidos` (ver [Alertas](Alertas)). En este punto se sabe **que** algo falla y **dónde se nota**, pero no **por qué** ni en qué petición. La métrica es un número agregado: ~20% de error en pedidos, ~31% en inventario.

## 2. El log dice qué pasó y en qué petición

Se buscan las líneas `ERROR` de pedidos:

```sh
docker compose logs pedidos | grep ERROR
```

```text
2026-11-08T03:47:13.957Z ERROR 1 --- [pedidos] [nio-8081-exec-7] [a5f600c4cd6bad2a14bf4de2d0c8926d-4ce20db6cb6a27a2] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: El inventario respondió 500
```

([`pedidos-error.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase5/pedidos-error.txt))

El bloque entre corchetes lo agrega Spring Boot automáticamente mientras hay una traza activa:

| Parte | Valor | Qué es |
|---|---|---|
| traceId | `a5f600c4cd6bad2a14bf4de2d0c8926d` | Identifica la petición completa, en todos los servicios. |
| spanId | `4ce20db6cb6a27a2` | Identifica la operación dentro de **este** servicio. |

El mensaje dice que el problema no es de pedidos: *"El inventario respondió 500"*.

## 3. El mismo traceId en el otro servicio

```sh
docker compose logs inventario | grep a5f600c4cd6bad2a14bf4de2d0c8926d
```

```text
2026-11-08T03:47:13.933Z ERROR 1 --- [inventario] [nio-8082-exec-9] [a5f600c4cd6bad2a14bf4de2d0c8926d-8612d614289b7b24] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

([`inventario-mismo-traceid.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase5/inventario-mismo-traceid.txt))

| | pedidos | inventario |
|---|---|---|
| Hora | 03:47:13.**957** | 03:47:13.**933** |
| traceId | `a5f600c4cd6bad2a14bf4de2d0c8926d` | `a5f600c4cd6bad2a14bf4de2d0c8926d` |
| spanId | `4ce20db6cb6a27a2` | `8612d614289b7b24` |
| Mensaje | El inventario respondió 500 | **Falla simulada en el servicio de inventario** |

- El **traceId es el mismo**: es la misma petición, aunque las dos líneas están en contenedores y archivos de log diferentes. Viajó de un servicio a otro en el encabezado HTTP `traceparent`.
- El **spanId cambia** porque cada servicio registra su propio span.
- El error de inventario ocurrió **24 ms antes** que el de pedidos: inventario falló primero y pedidos solo reportó la consecuencia. Ya se sabe cuál es la causa raíz.

Sin el traceId, con decenas de errores por segundo en cada servicio, sería imposible saber cuál línea de inventario corresponde a cuál línea de pedidos. La hora no alcanza: en el mismo milisegundo puede haber varias peticiones.

## 4. La traza muestra el recorrido

Se abre `http://localhost:16686/trace/a5f600c4cd6bad2a14bf4de2d0c8926d` (o se pega el traceId en *Lookup by Trace ID*):

![Traza con error](https://github.com/Majo7-613/DYAS-Monitoreo/raw/main/evidencias/fase5/02-traza-con-error.png)

Los **tres spans** tienen el ícono rojo de error. Detalle de cada uno, obtenido de la API de Jaeger ([`traza-spans.txt`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase5/traza-spans.txt)):

| Span | spanId | Duración | Status | Excepción registrada |
|---|---|---|---|---|
| pedidos · `http post /api/pedidos` | `4ce20db6cb6a27a2` ← el del log de pedidos | 49,5 ms | 503 | `InventarioNoDisponibleException`: El inventario respondió 500 |
| pedidos · `http post` (llamada a inventario) | `b2b15829887610d5` | 34,0 ms | 500 | `InventarioNoDisponibleException` |
| inventario · `http post /api/inventario/{producto}/reservas` | `8612d614289b7b24` ← el del log de inventario | 20,9 ms | 500 | `FallaSimuladaException`: Falla simulada en el servicio de inventario |

Los spanId de los logs coinciden exactamente con los spans de la traza: el log de pedidos corresponde al span raíz y el log de inventario al span de inventario. El span del medio (`http post`) no tiene log propio porque es la llamada cliente; no pasa por `ManejadorErrores`.

La traza muestra también datos que el log no tiene: la URL exacta (`/api/inventario/mouse/reservas?cantidad=3`), cuánto duró cada paso y la jerarquía (quién llamó a quién).

## Por qué la traza queda marcada como error

Los errores se manejan con `@ExceptionHandler` en [`ManejadorErrores`](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/src/main/java/edu/unisabana/dyas/tienda/comun/ManejadorErrores.java). Como la excepción se "atrapa" antes de llegar a Spring, Spring no se entera de que hubo un error. El manejador la registra a mano en la observación HTTP (para que la métrica tenga la etiqueta `exception`) y en el span actual (para que Jaeger lo pinte en rojo y guarde el evento `exception`). Sin esas dos líneas, la métrica diría `exception="none"` y la traza aparecería como exitosa aunque haya devuelto un 503.

## Resumen del recorrido

```mermaid
sequenceDiagram
    participant A as Alerta (métrica)
    participant LP as Log de pedidos
    participant LI as Log de inventario
    participant J as Traza en Jaeger
    A->>LP: TasaDeErroresAlta firing → buscar ERROR en pedidos
    LP->>LI: traceId a5f600c4... → grep en inventario
    LI->>J: mismo traceId → abrir /trace/a5f600c4...
    J-->>A: causa: FallaSimuladaException en inventario
```

| Señal | Pregunta que respondió |
|---|---|
| **Métrica** | ¿Hay un problema? Sí: 20–31% de errores 5xx. |
| **Log** | ¿Qué pasó en una petición concreta? Pedidos no pudo reservar porque inventario respondió 500. |
| **Traza** | ¿Por dónde pasó y dónde se originó? En inventario, en `/reservas`, con `FallaSimuladaException`, 24 ms antes de que pedidos respondiera 503. |
