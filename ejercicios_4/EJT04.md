# T04 - Ejercicios de clase

Ejercicios cortos para resolver en el aula.  
**Dificultad:** `(b)` básico, `(m)` medio, `(r)` reto.

---

## EC4.1 ¿IaaS, PaaS o SaaS? `(b)`

Clasifica los siguientes servicios reales como IaaS, PaaS o SaaS:

| # | Servicio | IaaS | PaaS | SaaS |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Amazon EC2 | X | | |
| 2 | Google Workspace (Gmail, Docs) | | | X |
| 3 | Heroku (desplegar una web) | | X | |
| 4 | GitHub | | | X |
| 5 | Salesforce | | | X |
| 6 | Azure Virtual Machines | X | | |
| 7 | Microsoft 365 | | | X |
| 8 | Google App Engine | | X | |

---

## EC4.2 Modelos de despliegue `(b)`

Distingue entre *cloud* pública, privada, híbrida, comunitaria y *multi-cloud*. Para cada uno de estos escenarios, marca el modelo que mejor se ajusta:

| Escenario | Modelo |
| :--- | :--- |
| Una pyme TIC de 10 personas contrata Google Workspace. | Cloud pública |
| Una consultoría IT aloja una aplicación en AWS para un cliente bancario europeo que obliga a mantener todos los datos en la UE. | Cloud pública (con soberanía/residencia de datos configurada en regiones de la UE) |
| Varios hospitales públicos catalanes comparten una plataforma de gestión de pruebas médicas. | Cloud comunitaria |
| Una empresa de SaaS distribuye su servicio entre AWS y Azure para evitar depender de un único proveedor. | Multi-cloud |

---

## EC4.3 ¿Qué gestiona el cliente? `(b)`

Rellena esta tabla indicando qué gestiona el cliente y qué gestiona el proveedor en cada nivel:

| Nivel | Qué gestiona el cliente | Qué gestiona el proveedor |
| :--- | :--- | :--- |
| **IaaS** | Sistema operativo, *runtime*, *middleware*, datos y aplicaciones. | Servidores físicos, virtualización, almacenamiento subyacente y red/centro de datos. |
| **PaaS** | Datos y aplicaciones (y configuración de despliegue/escalado). | Servidores, virtualización, sistema operativo, *runtime*, *middleware* y mantenimiento de plataforma. |
| **SaaS** | Uso de la aplicación, usuarios, permisos y sus datos/configuración funcional. | Toda la infraestructura, plataforma, código de la aplicación, actualizaciones, seguridad base y disponibilidad. |

---

## EC4.4 Funciones principales de la cloud `(b)`

Relaciona cada función con su ejemplo concreto:

| Función | Ejemplo |
| :--- | :--- |
| 1. Procesamiento de datos | AWS Lambda |
| 2. Intercambio de información | CloudFront CDN |
| 3. Ejecución de aplicaciones | Azure App Service |
| 4. Almacenamiento | Amazon S3 |

> **Ejemplos disponibles (uno por casilla):** Amazon S3, AWS Lambda, CloudFront CDN, Amazon EC2, Azure App Service, Google Cloud SQL.

---

## EC4.5 ¿Edge o cloud? `(m)`

Decide si cada uno de estos escenarios se debería resolver en el *edge* o en la *cloud*. Justifica cada decisión en una frase:

| Escenario | Edge | Cloud | Justificación |
| :--- | :---: | :---: | :--- |
| 1. Un coche autónomo detecta un peligro inminente y debe frenar. | X | | La latencia de red hacia la nube es incompatible con una respuesta de seguridad crítica en milisegundos. |
| 2. Una web de comercio electrónico recomienda productos basándose en el historial del cliente. | | X | Requiere consultar y cruzar grandes volúmenes de historial centralizado donde la latencia de red es asumible. |
| 3. Gafas AR que quieren reconocer objetos en menos de 50 ms. | X | | Depender del viaje ida y vuelta a la nube suele superar o comprometer el umbral estricto de `< 50 ms`. |
| 4. Entrenamiento mensual de un modelo de IA con datos de los últimos 30 días. | | X | Exige potencia de cómputo masiva y almacenamiento centralizado sin requisito de respuesta en tiempo real. |
| 5. Sensor de una fábrica que debe filtrar lecturas normales y solo enviar alarmas. | X | | Filtrar en origen ahorra ancho de banda y evita saturar la red con datos irrelevantes. |
| 6. Un dispositivo médico que debe seguir funcionando aunque la red caiga. | X | | La continuidad operativa local exige autonomía sin dependencia de conectividad externa. |

---

## EC4.6 Cloud vs. edge vs. fog vs. mist `(m)`

Lee la afirmación siguiente y responde:

> *"Edge, fog y mist no compiten con la cloud, sino que colaboran con ella: cada nivel se encarga de una parte del procesamiento según la latencia, el ancho de banda y la privacidad requeridas."*

Completa esta tabla poniendo cada actividad en el nivel correcto (*cloud*, *edge*, *fog*, *mist*) y justificando brevemente:

| Actividad | Nivel | Justificación |
| :--- | :--- | :--- |
| Control de un brazo robótico en tiempo real (ms). | Edge | Requiere respuesta determinista en milisegundos junto al actuador sin pasar por capas superiores ni nube. |
| Agregación de datos de 50 sensores de una nave industrial cada segundo. | Fog | Consolida y preprocesa flujos de múltiples dispositivos locales en una red de área local/planta antes de subir a la nube. |
| Cálculo mensual de KPIs de producción de toda la planta. | Cloud | Agrega datos históricos amplios con cómputo centralizado y sin urgencia de baja latencia. |
| Filtrado de una lectura de temperatura dentro del propio sensor. | Mist | El procesamiento ocurre en el extremo más cercano al fenómeno físico, dentro del propio dispositivo sensor. |
| Entrenamiento de un modelo de IA con 1 año de datos. | Cloud | Necesita gran capacidad de cómputo, memoria/GPU y consolidación histórica de larga duración. |
| Pasarela entre críticas dentro de un clúster de dispositivos IoT. | Fog | Actúa como nodo intermedio de red/control entre subredes o clústeres locales y el resto de la arquitectura. |

---

## EC4.7 Ventajas de la cloud en sistemas conectados `(m)`

La empresa **IoT Broker SL** gestiona 100 000 sensores de clientes distribuidos por toda Europa. Han decidido migrar la plataforma de recepción y procesamiento de datos a *cloud* pública.

Identifica **5 ventajas concretas** que esta migración les puede aportar, teniendo en cuenta la variabilidad del volumen de datos (un sensor industrial genera pocos datos, pero a veces miles de sensores generan picos repentinos).

1. **Auto escalado ante picos de ingesta:** cuando miles de sensores reportan a la vez, la cloud permite escalar horizontalmente colas, *brokers* y trabajadores de ingesta sin que el sistema colapse.
2. **Pago por uso (optimización de costes variables):** en periodos de tráfico bajo o estable solo se paga por los recursos consumidos, evitando mantener servidores sobredimensionados todo el año para picos puntuales.
3. **Alta disponibilidad y resiliencia geográfica en Europa:** facilita desplegar en múltiples zonas/regiones europeas con redundancia ante fallos de nodo o zona.
4. **Capacidad elástica de almacenamiento y procesamiento analítico:** absorbe ráfagas de telemetría y permite procesar históricos grandes sin bloquear la ingesta en tiempo real.
5. **Menor carga operativa de infraestructura base:** delega mantenimiento de hardware y red al proveedor, permitiendo que el equipo se centre en la lógica de ingestión, fiabilidad y SLA de clientes.

---

## EC4.8 Arquitectura híbrida para una consultora IT `(r)`

Una consultora IT de 80 personas quiere montar una plataforma de monitorización remota para clientes industriales con requisitos variados (algunos quieren datos en la UE, otros no; algunos requieren latencia muy baja, otros no).

Diseña (en texto + un diagrama ASCII o Mermaid) una arquitectura híbrida que combine *cloud* pública, *cloud* privada, *edge* y *fog* según los requisitos. Explica:

- **Dónde va cada componente.**
- **Qué datos viajan entre capas.**
- **Qué ventajas obtienes de la combinación.**
- **Qué riesgo principal ves y cómo lo mitigas.**

### Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph Planta["Entorno Industrial del Cliente"]
        M["Mist / Edge<br/>Sensores, PLCs, control local y buffer offline"]
        F["Fog<br/>Gateway local: agregación, normalización y reglas"]
        M <--> F
    end

    subgraph Priv["Cloud Privada (UE / Dedicada)"]
        CP["Ingesta, BD y reglas<br/>Clientes con exigencia de aislamiento o UE estricta"]
    end

    subgraph Pub["Cloud Pública (Multi-región)"]
        ING["Ingesta elástica y analítica<br/>Clientes sin restricción / cargas de pico"]
        BI["Portal de monitorización, alertas y ML"]
    end

    F -- "Telemetría filtrada / alarmas (clientes con requisito estricto)" --> CP
    F -- "Telemetría agregada / eventos (clientes estándar)" --> ING
    ING --> BI
    CP -. "Métricas anonimizadas o agregadas (si procede)" .-> BI
```

### Explicación de la arquitectura

- **Dónde va cada componente:**
  - **Edge / Mist:** en las máquinas y líneas de producción de cada cliente (sensores, PLCs y nodos de control local).
  - **Fog:** en pasarelas industriales o servidores locales de la planta (red OT/IT local).
  - **Cloud privada:** en infraestructura dedicada y controlada (en centros de datos dentro de la UE cuando el cliente exija soberanía o aislamiento estricto).
  - **Cloud pública:** en servicios gestionados de ingesta, almacenamiento, analítica y paneles de visualización para cargas elásticas y clientes sin requisito de entorno privado.
- **Qué datos viajan entre capas:**
  - **Mist → Fog:** lecturas crudas de alta frecuencia y estados operativos locales.
  - **Fog → Cloud (pública o privada):** datos filtrados, agregados por ventanas de tiempo, alarmas y lotes diferidos tras desconexiones de red.
  - **Cloud → Fog/Edge:** políticas de configuración, umbrales de alerta y actualizaciones de reglas o firmware.
- **Qué ventajas obtienes de la combinación:**
  - Cumplimiento flexible de requisitos de residencia de datos (UE) y aislamiento por cliente sin sobredimensionar toda la plataforma.
  - Baja latencia y continuidad operativa local en planta incluso si falla la conexión WAN.
  - Ahorro de ancho de banda al filtrar y agregar en *fog* antes de subir a la nube, manteniendo escalabilidad elástica en cloud pública para picos y analítica global.
- **Qué riesgo principal ves y cómo lo mitigas:**
  - **Riesgo principal:** complejidad operativa y brechas de seguridad o cumplimiento al gestionar múltiples entornos (fuga o enrutamiento erróneo de datos entre regiones/tenants o exposición de pasarelas de planta).
  - **Mitigación:** segmentación estricta por cliente y región desde el diseño, cifrado extremo a extremo (TLS/mTLS), autenticación mutua de dispositivos, conexiones únicamente salientes desde planta (sin puertos entrantes abiertos) y automatización/auditoría centralizada de configuraciones.

---

### Para saber más (nivel avanzado)
- Tema 04, sección 7 «Ventajas de la cloud en sistemas conectados».
- Artículos y casos en el tema 04, apartado «Para saber más (nivel avanzado)».