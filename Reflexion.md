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

El taller deja casi todo hecho; lo que falta es **aplicarlo a nuestros servicios** y **ligarlo al SLO del Corte 2**. Revisando la checklist de la sección 6 del enunciado, el plan sería:

| Requisito de la bonificación | Qué ya tenemos del taller | Qué hay que hacer en el proyecto |
|---|---|---|
| Cada servicio expone métricas y aparece en UP | Dependencias y `application.properties` | Agregar Actuator + `micrometer-registry-prometheus` a cada servicio (o `prom-client` / `prometheus-client` si alguno no es Java) y poner sus nombres de host en `prometheus.yml`. |
| Dashboard aprovisionado con p95, tasa de error y *throughput* ligados al SLO | `grafana/` completo y los paneles RED | Copiar `grafana/` y cambiar los umbrales rojos por **los valores de nuestro SLO del Corte 2** (en lugar de 500 ms y 5%). Reusar los paneles agregados en este taller: **Disponibilidad (30 min)** y **Presupuesto de error restante**, ya escritos para un SLO del 99%. |
| Al menos una métrica de negocio propia, graficada | Ejemplos de Counter, Gauge y DistributionSummary | Elegir la que mejor describa nuestro dominio (por ejemplo, operaciones confirmadas vs. rechazadas, con una etiqueta `resultado` de pocos valores) y graficarla. Cuidar la cardinalidad: nunca usar ids de usuario como etiqueta. |
| Al menos una regla de alerta | `alertas.yml` | Copiarlo y ajustar umbrales al SLO. Mantener `for:` para no alertar por picos. |
| Trazas que atraviesan al menos dos servicios | `spring-boot-starter-opentelemetry` + Jaeger | Usar siempre `RestClient.Builder` / `WebClient.Builder` inyectados en las llamadas entre servicios. Si hay base de datos, también se pueden ver sus consultas como spans. |
| Logs con traceId (y, si se elige, centralizados) | Spring Boot ya lo hace | Opcional: agregar Loki + Grafana Alloy para buscar logs por traceId desde Grafana, en vez de `docker compose logs`. |

Además, lo que aprendimos en este taller que conviene llevar al proyecto:

1. **Graficar también USE (CPU y memoria).** El pico de latencia de la página de Métricas se explicó por saturación de CPU. Si en la sustentación todo corre en un portátil, eso puede pasar y conviene poder demostrarlo.
2. **Excluir `/actuator` de las métricas y trazas** (como hacen las consultas con `uri!~"/actuator.*"` y `TrazasConfig`), porque si no, el tráfico de Prometheus y de los healthchecks infla el throughput y baja artificialmente la latencia.
3. **Proteger los endpoints de operación.** En el taller `/actuator` y Grafana (`admin/admin`) están abiertos. En la entrega hay que cambiar la contraseña de Grafana con variables de entorno y no publicar el puerto de `/actuator` fuera de la red de Docker.
4. **Agregar Alertmanager** si se quiere que las alertas realmente le lleguen a alguien.
5. **Generar tráfico antes de mostrar el dashboard** con k6 (ya lo usamos en pruebas de carga), para que en la sustentación se vean datos reales y no paneles vacíos.

## Aprendizajes

- **Las tres señales se necesitan entre sí.** La métrica sola dijo "hay 20% de errores en pedidos", lo cual era cierto pero engañoso. El log dijo "inventario respondió 500" y la traza confirmó que la causa estaba en inventario. Ninguna de las tres por separado daba el diagnóstico completo.
- **Hay que validar los números contra lo esperado.** Calcular cuánto tráfico debía generar k6 (18,5 req/s en pedidos) y ver que Prometheus medía exactamente eso dio confianza en la instrumentación. Lo mismo con el promedio de 2,00 unidades por pedido.
- **Configuración como código.** Recrear todo con `docker compose down -v && up` y ver los paneles nuevos sin hacer nada a mano es lo que hace que el dashboard sea del equipo y no de un computador.
- **Los detalles de las ventanas importan.** La alerta de errores siguió en Firing casi un minuto después de quitar los errores, por la ventana `[1m]`. Entender eso evita pensar que "el arreglo no funcionó".
