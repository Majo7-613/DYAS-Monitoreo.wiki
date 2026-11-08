# Arquitectura de observabilidad

## Diagrama

```mermaid
flowchart LR
    subgraph cliente[Generador de tráfico]
        k6[k6<br/>10 iteraciones/s]
    end

    subgraph app[Aplicación - misma imagen Docker, distinto perfil]
        pedidos[pedidos :8081<br/>Spring Boot]
        inventario[inventario :8082<br/>Spring Boot + simulador de fallas]
    end

    subgraph obs[Stack de observabilidad]
        prom[(Prometheus :9090<br/>series de tiempo + reglas de alerta)]
        jaeger[(Jaeger :16686<br/>almacén de trazas)]
        grafana[Grafana :3000<br/>dashboards]
    end

    k6 -- "HTTP: GET stock" --> inventario
    k6 -- "HTTP: POST/GET pedidos" --> pedidos
    pedidos -- "HTTP + encabezado traceparent" --> inventario

    prom -. "PULL: GET /actuator/prometheus cada 5 s" .-> pedidos
    prom -. "PULL: GET /actuator/prometheus cada 5 s" .-> inventario

    pedidos == "PUSH: spans por OTLP/HTTP :4318" ==> jaeger
    inventario == "PUSH: spans por OTLP/HTTP :4318" ==> jaeger

    grafana -- "PromQL" --> prom
    grafana -- "búsqueda por traceId" --> jaeger
```

Las flechas indican **quién inicia** la comunicación. Línea punteada: Prometheus va a buscar las métricas (*pull*). Línea gruesa: cada servicio empuja sus spans a Jaeger (*push*).

## Qué hace cada componente

**pedidos e inventario (la aplicación).** Son los dos servicios que se observan. No saben nada de Prometheus ni de Grafana; solo hacen dos cosas extra además de su trabajo:

- Publican sus métricas en `/actuator/prometheus` en formato de texto. Eso lo hacen Spring Boot Actuator y Micrometer: las métricas HTTP y de la JVM salen solas, y las de negocio (`pedidos_total`, `inventario_stock`, `pedidos_unidades`) las escribimos en el código.
- Crean un span por cada petición que reciben y por cada llamada que hacen, y los envían a Jaeger. Cuando pedidos llama a inventario, el `RestClient` autoconfigurado agrega el encabezado `traceparent` con el traceId, y así los spans de los dos servicios quedan en la misma traza.

Además, Spring Boot escribe el traceId y el spanId en cada línea de log, que es lo que permite pasar de un log a una traza.

**Prometheus.** Es una base de datos de series de tiempo. Cada 5 segundos le pide a cada servicio sus métricas y las guarda con su hora. Con PromQL se consultan (tasas, percentiles, sumas por etiqueta). También evalúa cada 5 segundos las reglas de `alertas.yml` y cambia su estado entre *Inactive*, *Pending* y *Firing*. Que sea Prometheus el que pregunta tiene una ventaja: si un servicio se cae, Prometheus se entera porque el scrape falla (`up = 0`); en un modelo push simplemente dejarían de llegar datos y no se sabría si es porque el servicio no tiene nada que contar.

**Jaeger.** Recibe los spans por OTLP (el protocolo estándar de OpenTelemetry), los agrupa por traceId y permite buscarlos por servicio, operación, duración o error. También calcula el grafo de dependencias entre servicios a partir de las trazas. Como los servicios hablan OTLP y no un protocolo propio de Jaeger, se podría cambiar Jaeger por Grafana Tempo u otro backend sin tocar el código.

**Grafana.** No guarda datos: consulta a Prometheus (y a Jaeger) y dibuja. Las fuentes de datos y el dashboard se cargan desde archivos del repositorio al arrancar (*provisioning*), así que cualquiera que haga `docker compose up` obtiene exactamente el mismo dashboard.

**k6.** Simula usuarios a una tasa constante. Solo corre cuando se invoca con `docker compose run --rm k6` (tiene `profiles: ["trafico"]`).

## Por qué tres herramientas y no una

| Pregunta | Herramienta | Por qué esa |
|---|---|---|
| ¿Cuántas peticiones fallan? ¿Está empeorando? | Prometheus + Grafana | Las métricas son números agregados: ocupan poco, se guardan mucho tiempo y sirven para alertar. Pero pierden el detalle de cada petición. |
| ¿Por qué falló *esta* petición? | Logs | Tienen el mensaje exacto, pero son muchos y cada servicio tiene los suyos. |
| ¿Por qué servicios pasó y dónde se demoró? | Jaeger | La traza une los pasos de una petición entre servicios. Es lo único que muestra la relación causa → efecto entre servicios. |

El **traceId** es el hilo que une las tres: está en los logs y es el identificador de la traza (ver [Correlación](Correlacion)).

## Componentes del repositorio que arman esto

| Archivo | Rol |
|---|---|
| `pom.xml` | Dependencias: Actuator, `micrometer-registry-prometheus`, `spring-boot-starter-opentelemetry`. |
| `src/main/resources/application.properties` | Expone `/actuator/prometheus`, activa el histograma para el p95, traza el 100% de las peticiones y define el destino OTLP. |
| `comun/TrazasConfig.java` | No envía a Jaeger las trazas de `/actuator`. |
| `comun/ManejadorErrores.java` | Marca los 5xx como error en la métrica y en la traza. |
| `prometheus/prometheus.yml` y `alertas.yml` | Qué leer, cada cuánto y las reglas de alerta. |
| `grafana/provisioning/` y `grafana/dashboards/tienda.json` | Fuentes de datos y dashboard versionados. |
| `docker-compose.yaml` | Levanta todo con un comando. |
