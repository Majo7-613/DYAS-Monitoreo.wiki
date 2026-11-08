# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana (2026)

## Integrante

| Nombre | Correo institucional |
|---|---|
| María José Almanza Caviedes | mariaalmca@unisabana.edu.co |

## Propósito

Instrumentar una aplicación de dos servicios (`pedidos` e `inventario`) y montar el stack con el que se puede saber si el sistema funciona bien y, cuando no, encontrar la causa a partir de datos:

- **Métricas** con Spring Boot Actuator, Micrometer y Prometheus.
- **Dashboards** en Grafana, versionados en el repositorio.
- **Alertas** sobre errores y latencia evaluadas por Prometheus.
- **Trazas distribuidas** con OpenTelemetry y Jaeger.
- **Correlación** entre logs y trazas usando el traceId.

Todo se levanta con un solo comando:

```sh
docker compose up -d --build
docker compose run --rm k6        # tráfico
```

## Contenido

| Página | Contenido |
|---|---|
| [Arquitectura](Arquitectura) | Diagrama del stack y qué hace cada componente. |
| [Métricas](Metricas) | Targets, consultas PromQL del paso 3 con resultado e interpretación. |
| [Dashboard](Dashboard) | Panel por panel, y los 5 paneles agregados (SLO, presupuesto de error y métrica de negocio nueva). |
| [Trazas](Trazas) | Traza normal y traza lenta, con el análisis de dónde se va el tiempo. |
| [Alertas](Alertas) | Ciclo completo Inactive → Pending → Firing → Inactive de las dos reglas. |
| [Correlación](Correlacion) | Recorrido métrica → log → traza con el mismo traceId. |
| [Reflexión](Reflexion) | Respuestas a las preguntas del taller y plan para la entrega 3. |

## Verificación del repositorio

- `mvn -B verify`: **49 pruebas**, 0 fallos, cobertura sobre el 80%, BUILD SUCCESS ([evidencia](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase0/mvn-verify.txt)). Son las 47 originales más 2 de la métrica nueva `pedidos_unidades`.
- `docker compose up -d --build`: `pedidos`, `inventario`, `prometheus` y `grafana` en *healthy* y `jaeger` en *Up* (su imagen no trae herramientas para un healthcheck), sin configuración manual ([evidencia](https://github.com/Majo7-613/DYAS-Monitoreo/blob/main/evidencias/fase0/docker-compose-ps.txt)).
- El pipeline de GitHub Actions (`.github/workflows/ci.yml`) corre pruebas, cobertura y build de la imagen en cada push a `main`.

Todas las capturas y salidas de comandos están en la carpeta [`evidencias/`](https://github.com/Majo7-613/DYAS-Monitoreo/tree/main/evidencias) del repositorio, organizadas por fase.

## Cambios hechos al repositorio original

| Cambio | Archivo |
|---|---|
| Integrantes | `integrantes.txt`, `README.md` |
| Métrica de negocio nueva `pedidos_unidades` (DistributionSummary) y sus pruebas | `PedidoService.java`, `PedidoServiceTest.java` |
| Fila de 5 paneles nuevos en el dashboard | `grafana/dashboards/tienda.json` |
| Evidencias | `evidencias/` |

Las reglas de alerta (`prometheus/alertas.yml`) no se modificaron.

---

Material base del taller: César Augusto Vega Fernández, *Diseño y Arquitectura de Software*, Universidad de La Sabana. Licencia CC BY-NC-SA 4.0.
