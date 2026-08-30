## Jorge Jaramillo

Ingeniero de telecomunicaciones enfocado en infraestructura de voz y automatización.
Diseño, opero y mantengo plataformas de telefonía IP en producción.

**Ubicación:** Colombia · Disponible para trabajo remoto

---

### En qué trabajo

Construyo y administro plataformas de comunicación telefónica automatizada:
marcación predictiva, IVR dinámico y agentes conversacionales con IA.
Mi día a día combina Asterisk, Linux, Python y bases de datos, con foco
en disponibilidad, costos y diagnóstico de incidentes en producción.

### Stack

**Telefonía** · Asterisk · VICIdial · SIP · RTP · AGI · AMI · AudioSocket · codecs · troubleshooting de audio

**Voz + IA** · Pipecat · LiveKit Agents · VAD (Silero) · STT y TTS en tiempo real · orquestación de LLM en pipelines conversacionales

**Infraestructura** · Linux (Ubuntu) · systemd · Nginx · redes privadas · UFW · TLS

**Datos** · MySQL · MariaDB · diseño de esquemas · optimización de queries e índices

**Lenguajes** · Python (asyncio) · Bash · SQL · PHP

**Operación** · monitoreo de servicios · gestión de logs · backups cifrados · runbooks de incidentes

**Cloud** · DigitalOcean (API, escalado automatizado de instancias)

### En qué estoy profundizando

Docker · Kubernetes · CI/CD · infraestructura como código

### Algunas cosas que he construido y resuelto

**Agente de voz conversacional en tiempo real**
Voicebot telefónico con latencia end-to-end por debajo de 1 segundo: detección de
voz local, transcripción en streaming, generación con LLM y síntesis de voz,
todo encadenado sobre una llamada telefónica en curso. Servidor asyncio
multiconexión, sin tope interno de concurrencia.

**Audio directo entre Asterisk y Python**
Migración del transporte de voz a AudioSocket sobre TCP, eliminando la
dependencia de una plataforma SIP en la nube: menos saltos, menos latencia
y menos costo por minuto.

**Motor de IVR dinámico con clasificación de intención**
Seis tipos de campaña sobre dialplan de Asterisk, desde audio pregenerado hasta
IVR cognitivo con voz libre: transcripción del audio del llamante, clasificación
de intención con LLM y ramificación del flujo según el resultado.
Incluye un compilador que traduce un grafo visual a dialplan.

**Medición y reducción del costo real por minuto**
Instrumentación del consumo real de cada proveedor (tokens, caracteres
sintetizados, segundos transcritos) medido en el punto exacto donde factura
el proveedor, reconciliado contra facturas con 5% de desviación.
El análisis reorientó la estrategia de ahorro hacia el componente que
concentraba el 70% del gasto.

**Caché de síntesis de voz por contenido**
Fragmentación de plantillas en segmentos y cacheo por contenido en lugar de por
destinatario: 90% de reutilización medida sobre tráfico real.

**Rendimiento y estabilidad en base de datos**
Reducción de un proceso periódico de O(histórico) a O(activo): de 56.000
escrituras por minuto a 2.700. Diagnóstico de deadlocks recurrentes hasta su
causa raíz (un índice ausente que convertía un UPDATE trivial en un escaneo
bloqueante de 266.000 filas).

**Diseño de facturación con precio congelado**
Modelo donde cada registro conserva la tarifa vigente al momento del consumo,
garantizando que lo ya facturado nunca se reexprese al cambiar precios.

**Diagnóstico en producción**
Bucles infinitos en menús DTMF, errores de sintaxis en evaluación de variables
de Asterisk, purga de contextos huérfanos de dialplan (32.000 líneas a 20).

### Contacto

jorgejar21@gmail.com
