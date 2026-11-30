# Evaluación Parcial N°3 — Observabilidad de microservicios con Istio, Kiali y CloudWatch

**Asignatura:** Ingeniería DevOps (`DOY0101`)  
**Integrante:** Pablo Díaz

**Repositorio / Carpeta:** `EVA03`

## 1. Contexto y configuración del clúster (`IE1`)
Se configuró el clúster EKS `ep3-istio-eks` en la región `us-east-1` (versión `1.34`) mediante `eksctl` y el archivo `cluster.yaml`, utilizando el rol existente del entorno AWS Academy Learner Lab (`LabRole`) y un grupo de nodos administrado `ng-workers` con instancias `t3.medium` (`2` nodos en estado `Ready`).

- Evidencia: `evidencias/01-identidad-eksctl-rol.png` y `evidencias/02-cluster-eks-nodos-ready.png`.

## 2. Malla de servicios con Istio y Bookinfo (`IE2`)
Se instaló Istio, se habilitó la inyección automática de *sidecars* en el *namespace* `bookinfo` y se desplegó la aplicación Bookinfo con sus *pods* operativos (`2/2` contenedores `Running`).

- Evidencias: `evidencias/03-bookinfo-pods-2-de-2.png` y `evidencias/04-kiali-namespaces-inyeccion.png`.

## 3. Observabilidad de la malla con Kiali y Prometheus (`IE3`)
Se desplegaron Prometheus y Kiali, se expuso Kiali mediante un servicio tipo `LoadBalancer` y se generó tráfico hacia `productpage` verificando respuestas `HTTP 200`.

- Evidencias: `evidencias/05-trafico-bookinfo-http-200.png` (y detalle de lo observado / faltante en el grafo de Kiali).

## 4. Observabilidad de infraestructura con AWS CloudWatch (`IE4`)
Se habilitó la observabilidad en AWS CloudWatch (Container Insights y logs de contenedores), revisando métricas de uso de CPU y memoria del clúster y diferenciando su rol frente a Kiali y Prometheus.

- Evidencia: `evidencias/06-cloudwatch-container-insights.png`.

## 5. Arquitectura de observabilidad y toma de decisiones (`IE5`)
### 5.1 Rol de cada herramienta (malla vs. infraestructura)
- **Istio + Prometheus + Kiali:** Enfocados en el plano de datos y el tráfico entre microservicios (inyección de *sidecars*, comunicación entre servicios, rutas, latencias, tasas de éxito/error y estado de la malla).
- **AWS CloudWatch:** Enfocado en la infraestructura subyacente y el estado general del clúster, nodos, *pods* y contenedores (utilización de CPU, memoria, alarmas de recursos y registros/logs).

### 5.2 Justificaciones técnicas y toma de decisiones
Cuando el sistema presenta fallos, uno debería mirar ambos lados, tanto el como se comunican los servicios como el están rindiendo como máquinas o contenedores, mirar solo una parte es un error grave, porque podrías conseguir información erronea o tardada. Que pasa en casos de que hay algún error o lentitud al llamar a un servicio, siempre mirar ambos lados, las conexiones y el rendimiento de los contenedores y/o máquinas, y poder verificar que ruta puede estar fallando. Si un contenedor o nodo esta al límite de recursos, hay que ajustar los recursos y revisar los logs y la tasa de consumo para poder identificar el problema y optimizar para evitar inconvenientes.

## 6. Limpieza de recursos y control de costos (`IE6`)
Al finalizar las pruebas se procedió a limpiar los recursos del entorno en el AWS Academy Learner Lab (balanceadores/servicios, aplicación y clúster EKS) para evitar consumo innecesario del crédito disponible.

- Se eliminaron los recursos como cualquier conexión, clúster y demás que haya quedado deambulando por ahí, la idea era que al terminar bajar todo lo que se haya hecho para cuidar el presupuesto y dejar el entorno limpio para futuro.

## 7. Conclusiones y reflexiones individuales
- **Conclusión:** Se pudo levantar un Clúster EKS con Istio, Bookinfo, Kiali o también Prometheus y CloudWatch, todo se pudo lograr dentro de las restricciones del entorno de Laboratorio de AWS Academy. En este entorno de laboratorio, se pudo entender como el tráfico si influye en los recursos del clúster. Algunas complicaciones fueron los de tener errores en algunos códigos, problemas con las conexiones y problemas al encontrar ciertas partes específicas que visitar, como CloudWatch. Tras terminar con el laboratorio sin inconvenientes, se pudo borrar todos los recursos para cuidar los créditos del laboratorio y sin ningún inconveniente extra.
- **Reflexión individual:** Durante el laboratorio he podido presenciar lo que es como uno puede observar el tráfico y los clúster, pero creo que mirar un clúster sería mejor dado a la comodidad, rapidez y la capacidad de ver varios en poco tiempo y diferenciandolos. También entendí como movilizarme bien por AWS, buscando las cosas que necesitaba, y lo necesario para continuar con el laboratorio.

## 8. Declaración de uso de inteligencia artificial
Se utilizó Gemini como apoyo puntual durante el desarrollo del encargo para consultar comandos, orientar pasos técnicos y organizar la estructura base de este documento. La ejecución en el entorno, la navegación en la consola de AWS, la validación de resultados y la redacción de las justificaciones técnicas, conclusiones y reflexiones individuales fueron realizadas por el equipo.
