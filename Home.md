# Wiki del Proyecto: Red IoT WAN para la Gestión del Agua en Sabana Centro

## Arquitectura de Red y Fundamentos de Conectividad

El diseño e implementación de este sistema de monitoreo hídrico requirió trascender las limitaciones de una red local convencional para modelar una infraestructura a escala departamental, simulando las condiciones reales de transmisión de datos desde el embalse del Tominé. Para lograr este alcance, se estructuró una topología híbrida basada en una red de área extensa inalámbrica (**WAN Celular**) integrada con una red de área local corporativa (**LAN**). El nodo de captura en campo, operado por un microcontrolador ESP32 equipado con un módulo de interfaz móvil, se conecta de forma inalámbrica a través de una torre de telecomunicaciones (*Cell Tower*) que gestiona el acceso de radiofrecuencia.

El tráfico generado por el sensor abandona la red móvil e ingresa al núcleo de telecomunicaciones a través de un servidor central de oficina (*Central Office Server*). Este dispositivo funge como el enrutador principal y pasarela de enlace (*Gateway*), traduciendo y transportando los paquetes hacia la red local cableada. En esta sección interna, protegida por un Switch de distribución, opera el servidor central de la plataforma IoT (Broker) y las terminales de visualización del operador.

A nivel de protocolos, la arquitectura opera bajo una pila robusta de comunicación. En la capa de transporte se emplea el protocolo **TCP/IP**, garantizando la entrega confiable y ordenada de los paquetes de telemetría a través de los diferentes saltos de red. En la capa de aplicación, la plataforma aprovecha un modelo de publicación/suscripción adaptado al entorno de simulación para la ingesta de las variables físicas, mientras que el acceso al panel de control se rige bajo el protocolo **HTTP**, permitiendo que los dispositivos observadores soliciten y rendericen los flujos de datos en tiempo real mediante interfaces web dinámicas.

## Validación End-to-End en Cisco Packet Tracer

La verificación operativa del sistema se estructuró bajo un modelo estricto de separación de responsabilidades entre el hardware de borde, la infraestructura de transporte y el servidor central. Durante la validación, el microcontrolador actúa exclusivamente como un agente publicador que recopila los valores analógicos del entorno y los transmite de forma remota. Por su parte, la infraestructura celular otorga una identidad lógica al nodo mediante asignación dinámica de red, permitiendo que los paquetes atraviesen la pasarela central sin pérdida de información.

El núcleo de procesamiento y almacenamiento recae sobre el servidor de la plataforma, el cual autentica las credenciales del dispositivo emisor y centraliza la base de datos de la telemetría hídrica. La validación culmina cuando el operador, utilizando un equipo terminal conectado a la red local, solicita la interfaz gráfica al servidor mediante su dirección IP corporativa. El sistema procesa la sesión, valida los permisos de usuario y actualiza de manera fluida las métricas del agua, cerrando con éxito el ciclo completo de adquisición, transporte y visualización de datos.


## Desafíos de Ingeniería, Errores y Estrategias de Depuración

El camino hacia la estabilización de la red estuvo marcado por diversos retos técnicos de enrutamiento, direccionamiento físico y compatibilidad de hardware que exigieron un riguroso proceso de análisis y depuración.

### Evolución del protocolo de acceso inalámbrico

En las etapas iniciales, el diseño contemplaba un enlace de corto alcance mediante un enrutador doméstico Wi-Fi. Sin embargo, las restricciones topológicas del simulador frente a las necesidades de cobertura departamental evidenciaron la inviabilidad de esta aproximación. La solución consistió en una migración arquitectónica total hacia un esquema de red celular 3G/4G. Esto requirió intervenir físicamente el microcontrolador para desinstalar la antena inalámbrica genérica e incorporar un módulo de interfaz móvil, permitiendo un acoplamiento realista con la torre de telecomunicaciones.

### Resolución de colisiones en el direccionamiento IP

Uno de los conflictos lógicos más complejos surgió al momento de configurar los servicios de red. El servidor central de oficinas integraba un bloque de direcciones predeterminado de fábrica para la asignación dinámica de los dispositivos celulares, el cual colisionaba directamente con el segmento de red estático que se había asignado inicialmente a la infraestructura de servidores locales. Esta superposición de subredes provocaba un bucle de enrutamiento que denegaba la entrega de direcciones IP al microcontrolador. La estrategia de solución consistió en segmentar rigurosamente el dominio de colisión: se aisló la red de acceso móvil bajo un esquema de direccionamiento específico, mientras que la red local cableada de servidores y terminales se reubicó de manera limpia en un segmento independiente.

### Sintonización de capas físicas y enlaces de red

La interconexión directa entre los servidores de infraestructura presentó fallas recurrentes evidenciadas por indicadores de estado en los enlaces físicos. Debido a las reglas estrictas de la capa de transmisión de datos en medios cableados, la conexión directa entre dispositivos de una misma jerarquía impedía la sincronización de las interfaces. Para superar este obstáculo, se rediseñó la topología incorporando un Switch de conmutación intermedio y aplicando los criterios normativos de cableado estructurado. Adicionalmente, se configuró de manera estricta el estado administrativo de los puertos y se establecieron las rutas predeterminadas de enlace en cada servidor, asegurando que las respuestas del Broker encontraran el camino de retorno hacia la red celular sin excepciones.