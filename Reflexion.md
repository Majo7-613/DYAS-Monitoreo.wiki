# Reflexión final

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad? Un ejemplo con este taller

El **monitoreo** responde preguntas que ya sabíamos que íbamos a hacer. Alguien decidió de antemano que "más del 5% de errores" o "p95 sobre 500 ms" es un problema, escribió la regla, y Prometheus la vigila. Es como una alarma de humo: avisa muy bien de lo que fue diseñada para detectar, y de nada más.

La **observabilidad** es poder responder preguntas que **nadie anticipó**, con los datos que el sistema ya produce. No requiere haber previsto la falla.

En este taller se vieron las dos cosas:

- **Monitoreo:** al activar `tasaError=0.3`, `TasaDeErroresAlta` pasó a Firing para pedidos e inventario. La regla hizo exactamente su trabajo. Pero la alerta de *pedidos* por sí sola podría haber mandado a alguien a revisar el código de pedidos, que no tenía ningún problema.
- **Observabilidad:** con el traceId de un log de pedidos se encontró el log de inventario y la traza, y se vio que el error nació en inventario (`FallaSimuladaException`) 24 ms antes de que pedidos respondiera 503. Ninguna regla preguntaba "¿cuál servicio originó el error?"; la respuesta salió de explorar los datos.
- **El mejor ejemplo fue el que no planeamos.** Mientras tomaba las capturas de la página de [Métricas](Metricas), el p95 de pedidos subió a ~2 s y `LatenciaP95Alta` se disparó sola, sin tocar el simulador. Mirando juntos el throughput, la latencia de cada servicio y la CPU, la explicación fue que la máquina estaba saturada: no era un error del código. Nadie había escrito una regla para "el computador del desarrollador está ocupado tomando capturas", y aun así se pudo diagnosticar. Eso es observabilidad.

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio **esconde a los usuarios que peor la pasan**, que son justamente los que importan.

Con los datos de este taller: en operación normal pedidos atiende ~1.100 peticiones por minuto con un p95 de ~15 ms. Si 50 de esas peticiones (menos del 5%) tardaran 2 s por un problema puntual, el promedio subiría de unos 10 ms a ~100 ms, un valor que no describe a nadie: ni a los 1.050 usuarios que recibieron respuesta en 10 ms ni a los 50 que esperaron 2 s. El p99 sí mostraría los 2 s.

Además:

- **El usuario no vive el promedio.** Una página que hace 20 llamadas a pedidos casi siempre va a "tocar" una del 5% más lento. Para ese usuario el p95 es lo normal.
- **Los percentiles avisan antes.** En el ejercicio, `LatenciaP95Alta` pasó a Pending **8 segundos** después de activar la latencia: bastó que el 5% del último minuto fuera lento. Un promedio habría tardado mucho más en cruzar el umbral.
- **Los SLO se escriben con percentiles** ("el 95% de las peticiones en menos de 500 ms") porque son una promesa sobre la experiencia de casi todos los usuarios, no sobre un número artificial.

Una aclaración técnica: Prometheus no calcula el p95 exacto, lo **estima** a partir de los *buckets* del histograma (`http_server_requests_seconds_bucket`). Por eso `application.properties` activa `percentiles-histogram`: sin esa línea solo se publica conteo, suma y máximo, y el p95 no se podría calcular.

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque **no son fallas del servicio**: son respuestas correctas a peticiones que no se pueden cumplir. `tablet` no existe (404) y `portatil` no tiene stock (409). El sistema funcionó perfecto y le dijo la verdad al cliente.

Si se contaran:

- La tasa de "errores" estaría en ~15% **todo el tiempo** (2 de cada 13 productos de k6), así que la alerta estaría siempre disparada. Una alerta que siempre suena se ignora, y el día que haya una falla real nadie la va a ver.
- Un cliente mal programado que pida productos inexistentes podría "tumbar" el SLO sin que el servicio tenga ningún problema. La responsabilidad estaría en el lugar equivocado.

La regla del taller sigue el principio de **alertar sobre síntomas que el equipo puede y debe arreglar**. Un 5xx significa "el servidor falló"; un 4xx significa "el cliente pidió algo que no se puede". Por la misma razón, en el panel de SLO agregado (`Disponibilidad de POST /api/pedidos`) los 404 y 409 cuentan como respuestas exitosas.

Matiz interesante encontrado en las [trazas](Trazas): OpenTelemetry sí marca como error el span **cliente** (`http post` de pedidos hacia inventario) cuando inventario responde 404 o 409, porque desde el punto de vista de quien llama la petición no se cumplió. Si un `sin_stock` creciera mucho tampoco sería técnico sino de negocio, y lo vería la métrica `pedidos_total{resultado="sin_stock"}`, no la alerta de errores.

## 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada **funcionaría igual**: el pedido se crearía, las pruebas pasarían y las métricas se verían bien. Pero **la traza se partiría en dos**.

`RestClient.create()` crea un cliente "desnudo". El `RestClient.Builder` que inyecta Spring Boot ya viene configurado con la instrumentación de observación, que hace dos cosas: crea el span cliente (`http post`) y escribe el encabezado `traceparent` en la petición. Sin eso:

1. Desaparecería el span `http post` de pedidos (no se mediría cuánto tarda la llamada vista desde pedidos).
2. Inventario recibiría la petición **sin `traceparent`**, creería que es una petición nueva y empezaría una traza **con otro traceId**.
3. En Jaeger aparecerían dos trazas separadas: una de pedidos con 1 span y otra de inventario con 1 span.

Consecuencias concretas sobre lo que hicimos en el taller:

- En la [traza lenta](Trazas) no se habría visto que el 99% del tiempo estaba en inventario: la traza de pedidos mostraría 808 ms "dentro de pedidos" sin explicar por qué.
- La [correlación](Correlacion) no funcionaría: el log de pedidos y el de inventario tendrían traceIds distintos y `grep` por traceId no encontraría la línea de inventario.
- El grafo de dependencias de Jaeger no mostraría `pedidos → inventario`.

Es una falla silenciosa: nada se rompe, solo se pierde visibilidad. Por eso es una buena práctica usar siempre los clientes HTTP autoconfigurados y, mejor aún, tener una prueba que verifique que la llamada lleva el encabezado `traceparent`.

## 5. ¿Qué tendríamos que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3?

Nuestro proyecto es **AsisTec** ([repositorio](https://github.com/amyjeanine/soporte-tecnico-corte2)): soporte técnico en aulas con un QR en cada equipo. Tiene un backend **Node.js/Express en arquitectura hexagonal**, un solo proceso con Socket.IO para el tiempo real y SQLite, y una app Expo como cliente. En el Corte 2 definimos este SLO **antes** de las pruebas de carga:

| Indicador | Objetivo |
|---|---|
| p95 de crear solicitud (`POST /api/solicitudes`) | ≤ 500 ms |
| p95 de consultar la cola | ≤ 300 ms |
| Errores | < 1% |

Hoy ese SLO solo se verifica cuando corremos k6 a mano. La bonificación pide que se vea **siempre**, con el sistema en marcha. El taller es Java/Spring y nosotros usamos Node, así que no se copia el código, pero sí la arquitectura: Prometheus, Grafana, Jaeger y el `docker-compose.yaml` se reutilizan casi tal cual.

| Requisito de la bonificación | Equivalente en el taller | Qué haríamos en AsisTec |
|---|---|---|
| Cada servicio expone métricas y aparece en UP | Actuator + `micrometer-registry-prometheus` | Agregar **`prom-client`** al backend y exponer `GET /metrics`. Un *middleware* de Express registra un histograma `http_server_requests_seconds` con etiquetas `method`, `route` (la ruta con parámetros, p. ej. `/api/solicitudes/:id`, **nunca** la URL con el id) y `status`. `collectDefaultMetrics()` da CPU, memoria y **event loop lag**. Añadir el target `backend:3000` a `prometheus.yml`. |
| Dashboard aprovisionado con p95, tasa de error y throughput ligados al SLO | `grafana/` y la fila RED | Copiar `grafana/` y la fila RED, pero con **nuestros umbrales**: línea roja en 500 ms para el p95 de crear, en 300 ms para el de la cola y en 1% para errores. Reusar los dos paneles que agregué en este taller (**Disponibilidad** y **Presupuesto de error restante**), cambiando el objetivo por el nuestro. |
| Al menos una métrica de negocio propia, graficada | `pedidos_total`, `inventario_stock`, `pedidos_unidades` | `solicitudes_creadas_total{tipo, sede}` (Counter), `solicitudes_escaladas_total{nivel}` (Counter, la cadena de escalación), `solicitudes_en_cola` y `tecnicos{estado}` (Gauges) y `tiempo_hasta_asignacion_seconds` (Histogram), que mide lo que de verdad le importa al docente: cuánto tarda en saber que alguien va en camino. Etiquetas solo de pocos valores: nada de código de equipo ni id de solicitud. |
| Al menos una regla de alerta | `alertas.yml` | Tres reglas, una por indicador del SLO (p95 crear > 0,5 s, p95 cola > 0,3 s, errores 5xx > 1%), con `for: 1m`. Una cuarta que no existía en el taller: `solicitudes_en_cola > 0` durante más de `MINUTOS_EN_COLA`, porque significa que hay un docente esperando y la escalación no lo está resolviendo. |
| Trazas que atraviesan al menos dos servicios o componentes | OpenTelemetry + Jaeger | Nuestro backend es un solo proceso, así que la traza atravesaría **componentes**: `@opentelemetry/sdk-node` con las instrumentaciones automáticas de HTTP y Express, exportando por OTLP a `jaeger:4318` como en el taller. Con un span manual por caso de uso (`CrearSolicitud`, `AsignarManualmente`...) y otro por acceso a SQLite, la traza de "escanear QR → crear solicitud" mostraría **adaptador HTTP → caso de uso → repositorio SQLite → publicador Socket.IO**. Es decir, las capas del hexágono vistas en tiempo real. |
| Logs con traceId | Spring lo hace solo | En Node no viene por defecto: usar un logger estructurado (pino) con la instrumentación de OpenTelemetry para pino, que agrega `trace_id` y `span_id` a cada línea. |

Lo que aprendimos en este taller y aplica directo a AsisTec:

1. **Graficar el event loop lag.** En el taller el pico de latencia se explicó por CPU saturada. Node atiende todo en un solo hilo, así que si la cola o el programador de escalación hacen trabajo pesado, *todas* las peticiones esperan. En la prueba de estrés del Corte 2 el quiebre fue a ≈140 solicitudes/s; con el event loop lag en el dashboard se vería **por qué** se quiebra ahí y no solo que se quiebra.
2. **Excluir `/metrics` y `/health` de las métricas y trazas**, igual que `TrazasConfig` y los filtros `uri!~"/actuator.*"`. Si no, el scrape de Prometheus cada 5 s infla el throughput y baja artificialmente el p95.
3. **Medir también Socket.IO.** El reto de tiempo real no pasa por HTTP. Un Counter `eventos_emitidos_total{evento}` y un Gauge de clientes conectados mostrarían si los técnicos realmente están recibiendo las solicitudes.
4. **Proteger lo operativo.** Ya exigimos `JWT_SECRET` en el compose; hay que hacer lo mismo con la contraseña de Grafana y no publicar `/metrics` fuera de la red de Docker.
5. **Correr k6 durante la sustentación** (ya tenemos `perf/scripts/pico.js`) para que el dashboard muestre datos reales. Con el simulador de fallas del taller como referencia, se puede demostrar la alerta de p95 en vivo.

## Aprendizajes

- **Las tres señales se necesitan entre sí.** La métrica sola dijo "hay 20% de errores en pedidos", lo cual era cierto pero engañoso. El log dijo "inventario respondió 500" y la traza confirmó que la causa estaba en inventario. Ninguna de las tres por separado daba el diagnóstico completo.
- **Hay que validar los números contra lo esperado.** Calcular cuánto tráfico debía generar k6 (18,5 req/s en pedidos) y ver que Prometheus medía exactamente eso dio confianza en la instrumentación. Lo mismo con el promedio de 2,00 unidades por pedido.
- **Configuración como código.** Recrear todo con `docker compose down -v && up` y ver los paneles nuevos sin hacer nada a mano es lo que hace que el dashboard sea del equipo y no de un computador.
- **Los detalles de las ventanas importan.** La alerta de errores siguió en Firing casi un minuto después de quitar los errores, por la ventana `[1m]`. Entender eso evita pensar que "el arreglo no funcionó".
