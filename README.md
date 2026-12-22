# Proyecto final – IA Automation (Coderhouse)

## Agente autónomo con RAG en n8n: EL ZAMU BARBER

**Comisión 96955 · Alejandro Zamudio**

Asistente de Telegram para una barbería. Responde consultas sobre el negocio con información de un documento (RAG) y agenda turnos en Google Calendar: verifica feriados, disponibilidad y la confirmación del cliente antes de reservar. Si algo falla, el cliente recibe una disculpa, el barbero recibe un aviso con los datos de contacto y el caso queda registrado en Google Sheets.

---

## 1. Caso de negocio y ROI

### El problema
EL ZAMU BARBER recibe consultas y pedidos de turno por mensaje durante todo el día. Hoy los responde el barbero, entre corte y corte:
- Interrumpe el trabajo para contestar preguntas repetidas: precios, horarios, medios de pago, dirección.
- Los mensajes que llegan fuera de horario o mientras atiende quedan sin respuesta, y el cliente se va a otra barbería.
- Agendar a mano lleva ida y vuelta: qué día, qué hora, si está libre, confirmar.

### La solución
Un agente que atiende por Telegram las 24 horas y hace lo siguiente:
- Responde consultas solo con la información oficial del negocio.
- Revisa si el día es feriado y si el horario está libre en la agenda.
- Pide confirmación antes de reservar, crea el evento en Google Calendar y avisa al barbero por mail.

### Por qué es un buen candidato para automatizar con RAG
- **Preguntas repetitivas sobre información documentada:** precios, horarios, servicios y políticas están en un documento que cambia de vez en cuando. Es el caso típico de RAG: se consulta la fuente oficial en lugar de memorizarla en el prompt.
- **Alto volumen y bajo riesgo:** muchas consultas parecidas, y los errores posibles (un turno mal agendado) se pueden prevenir con validaciones antes de actuar.
- **Reglas claras:** horario de atención, feriados y disponibilidad de agenda son condiciones verificables, que el agente consulta con herramientas en lugar de suponer.

### ROI estimado (supuestos de una barbería chica)
| Concepto | Supuesto | Resultado |
|---|---|---|
| Consultas por día | 30 mensajes / conversaciones | — |
| Tiempo del barbero por conversación | 2 min | 60 min por día |
| Días de atención por mes | 22 (martes a sábado) | **≈ 22 horas por mes liberadas** |
| Valor de esas horas | 1 corte de $20.000 cada 30 min | ≈ 44 cortes ≈ **$880.000 por mes** de capacidad recuperada |
| Turnos que hoy se pierden por no responder a tiempo | 3 por semana | ≈ 12 turnos ≈ **$240.000 por mes** |
| Costo del modelo (Claude Haiku 5.5) | ≈ USD 0,002 por mensaje × ~5 mensajes por conversación | ≈ USD 0,01 por conversación → **≈ USD 7 por mes** |
| Embeddings (Gemini), Supabase, n8n Community | Planes gratuitos con este volumen | USD 0 |
| Servidor para producción (VPS para n8n) | Hoy corre en una PC local | ≈ USD 5-10 por mes |

**Conclusión:** con un costo de unos USD 15-20 por mes, el negocio recupera alrededor de 20 horas de trabajo y deja de perder turnos. La automatización se paga sola con dos cortes por mes.

### ¿Cuándo deja de tener sentido automatizar?
- **Volumen muy bajo:** con menos de 5 mensajes por día, el tiempo de mantener el sistema (credenciales, actualizar el documento, revisar errores) supera al que ahorra.
- **Atención muy personalizada:** si la mayoría de los clientes son habituales que arreglan "lo de siempre" por WhatsApp, el agente agrega poco valor.
- **Si los errores cuestan más de lo que ahorra:** si el agente agendara mal de forma frecuente, por ejemplo por información desactualizada en el documento, la pérdida de confianza no compensa. Por eso el diseño prioriza no actuar sin verificar (ver sección 6).
- **Costos que crecen sin control:** si el volumen fuera muy alto o hubiera abuso (spam al bot), habría que poner límites de uso antes de seguir escalando.

---

## 2. Arquitectura

![Cuadro sinóptico del flujo](01_arquitectura.png)

![Canvas: 1. Carga de conocimiento (RAG)](02_canvas_01.png)
![Canvas: 2. Agente de turnos y herramientas](02_canvas_02.png)
![Canvas: 3. Respuesta y aviso de turno](02_canvas_03.png)
![Canvas: 4. Manejo de errores](02_canvas_04.png)

### Fuentes de entrada (tres orígenes distintos)
1. **Webhook:** Telegram Trigger. Cada mensaje del cliente dispara el flujo del agente.
2. **API externa por HTTP:** ArgentinaDatos, `https://api.argentinadatos.com/v1/feriados/{año}`, para saber si la fecha del turno es feriado. Es una API pública que no requiere autenticación.
3. **Servicios de Google (OAuth2):** Google Calendar (disponibilidad de la agenda) y Google Drive (documento con la información del negocio que alimenta el RAG).

### Lógica de control y transformación
- **Prompt del usuario:** a cada mensaje se le agrega la fecha y hora actual de Argentina (`$now` con zona America/Argentina/Buenos_Aires), para que el agente interprete "mañana" o "el martes".
- **Memoria por conversación:** la clave es el chat id de Telegram, así cada cliente tiene su propio historial.
- **IF "¿Se creó un turno?":** revisa en `intermediateSteps` si el agente usó realmente la herramienta Crear_Turno. El mail al barbero sale solo en ese caso. No depende de una frase en la respuesta, que el modelo podría redactar distinto.
- **Salida de error del agente** (On Error → Continue using error output): deriva a tres nodos en paralelo (sección 6).
- Cada parte del workflow tiene una **sticky note** que explica su función.

### Salidas concretas
- Respuesta al cliente por Telegram.
- Evento del turno en Google Calendar.
- Mail al barbero con cada turno nuevo.
- Ante fallas: disculpa al cliente, mail al barbero y fila en Google Sheets.

### Entorno
n8n Community Edition en Docker local, expuesto por HTTPS con ngrok (dominio fijo) para recibir el webhook de Telegram. Mejora para una puesta en producción real: pasar la app de OAuth de Google de modo "Testing" a "In production", que requiere una página web y una política de privacidad del negocio. En modo "Testing" los permisos de Gmail, Calendar, Drive y Sheets vencen cada 7 días.

---

## 3. ¿Por qué un AI Agent con RAG y no un nodo de IA simple?

**Por qué no alcanza con un nodo de IA simple** (por ejemplo, Basic LLM Chain): un nodo simple recibe un texto y devuelve otro, pero **no puede actuar**. No puede consultar la agenda, revisar feriados ni crear un turno. Solo respondería con lo que "cree" saber, con riesgo de inventar precios o confirmar horarios que no están libres.

**Por qué un agente:** los clientes escriben como quieren ("¿tenés algo el viernes a la tarde?", "quiero corte y barba, soy Juan"). El agente puede:
- entender texto libre y detectar qué dato falta;
- decidir qué herramienta usar y en qué orden (información, feriado, agenda, crear turno);
- ofrecer alternativas cuando el horario está ocupado;
- distinguir una consulta de un pedido de turno, o una confirmación de una duda.

El agente toma una **decisión real**: si reserva o no, y con qué datos. Esa decisión está acotada por reglas en el system prompt. Nunca crea un turno sin consultar la agenda dos veces ni sin la confirmación explícita del cliente.

**Por qué RAG y no una respuesta estática o todo en el prompt:**
- La información del negocio (precios, horarios, servicios, políticas) cambia. Con RAG se actualiza el documento en Drive y se vuelve a cargar, sin tocar el prompt del agente.
- El agente debe responder **solo** con lo que devuelve la búsqueda. Si la información no está, deriva al teléfono, y así se reducen las respuestas inventadas.
- El prompt queda corto y enfocado en el comportamiento: qué hacer y en qué orden.

---

## 4. Elección del modelo: nube vs. local

| | Local (Ollama, usado en la preentrega 4) | Nube (Claude Haiku 5.5, elegido) |
|---|---|---|
| Hardware | Laptop con 8 GB de RAM, disco HDD y sin GPU apta | No depende del equipo |
| Velocidad | 35 s a 5 min por respuesta | Pocos segundos |
| Uso de herramientas | Los modelos chicos (3B) fallaban o ignoraban las herramientas; los de 7B no entraban en memoria | Uso de herramientas confiable, en varios pasos |
| Costo | Gratis | ≈ USD 0,002 por mensaje (USD 0,10 por millón de tokens de entrada y USD 0,50 por millón de salida), con créditos prepagos y sin abono mensual |
| Privacidad | Los datos no salen de la PC | Los mensajes pasan por la API de Anthropic |

**Decisión: nube.** Para atender clientes, una respuesta de varios minutos o un turno mal agendado son inaceptables, y el costo es muy bajo para el volumen de una barbería. El riesgo de privacidad es bajo: el agente solo maneja nombre, servicio y horario, sin datos sensibles.

**Configuración:** Thinking Mode desactivado. La tarea no necesita razonamiento extendido: el agente igual decide qué herramientas usar, responde más rápido y cuesta menos. Además, el thinking generaba errores de firma ("Invalid signature in thinking block") al combinarse con la memoria de n8n.

---

## 5. RAG: vector store y estrategia de embeddings

- **Documento fuente:** [`info_el_zamu_barber.txt`](info_el_zamu_barber.txt), guardado en Google Drive (servicios, precios, duración, horarios, feriados, dirección, medios de pago, políticas, preguntas frecuentes). Hay una copia en este repositorio para ver exactamente qué información conoce el agente.
- **Fragmentación:** Recursive Character Text Splitter, de 500 caracteres con 50 de solapamiento, que da 5 fragmentos. Cada fragmento cubre un tema completo (por ejemplo, todos los precios juntos) y el solapamiento evita cortar una idea a la mitad.
- **Embeddings:** Google Gemini `models/gemini-embedding-001` (vectores de 3072 dimensiones). Es gratuito para este volumen y Anthropic no ofrece embeddings propios. Se usa **el mismo modelo** en la carga y en la búsqueda; si no, los vectores no serían comparables.
- **Vector store:** Supabase con pgvector, en la tabla `documents` con la función `match_documents` y similitud coseno. Se eligió frente al Simple Vector Store de n8n porque es **persistente**: los datos no se pierden al reiniciar n8n.
- **Búsqueda:** el agente usa Info_Barberia (Retrieve as Tool) y recupera los **4 fragmentos** más parecidos a la pregunta.
- **Actualización:** al cambiar el documento, se vacía la tabla (`delete from documents;`) y se vuelve a ejecutar el flujo de carga. Supabase no tiene "Clear Store" y, sin vaciarla, los fragmentos se duplicarían.

---

## 6. Puntos de falla y cómo se manejan

### Falla 1: dato ambiguo de la API externa (días no laborables)
- **Problema detectado al revisar los datos reales:** la API de feriados devuelve tres tipos: `inamovible`, `trasladable` y `puente` ("Puente turístico no laborable"). Los días puente son optativos para los comercios, y la barbería **abre** esos días.
- **Riesgo:** el agente los toma como feriados y rechaza turnos en días de atención, lo que hace perder clientes. Además, en las pruebas el agente a veces respondía sobre feriados "de memoria", sin consultar la API. Eso es riesgoso con los trasladables, que cambian de fecha cada año.
- **Manejo:**
  1. System prompt: es obligatorio usar Es_Feriado siempre. Cierra solo en `inamovible` y `trasladable`; en `puente` atiende normal.
  2. Descripción de la herramienta Es_Feriado con el significado de cada tipo.
  3. Documento base actualizado ("Feriados nacionales: cerrado. Días no laborables (puente): abierto en horario normal.") y nueva carga en Supabase.
- **Prueba:** pedido de turno para el 25/12. El agente usó Es_Feriado e Info_Barberia, respondió que ese día está cerrado por Navidad y ofreció otro día.

![Falla 1: respuesta en Telegram](10_falla1_telegram.png)
![Falla 1: ejecución con Es_Feriado e Info_Barberia](11_falla1_ejecucion.png)

### Falla 2: falla técnica del agente (modelo, Supabase, Calendar o API sin respuesta)
- **Riesgo:** el workflow se corta y el cliente queda sin respuesta, sin que nadie se entere.
- **Manejo:** el nodo del agente tiene **On Error → Continue (using error output)**. La salida de error va a tres nodos **en paralelo**, para que si uno falla los otros se ejecuten igual:
  1. **Disculpa al cliente (Telegram):** "Perdón, tuvimos un problema técnico y no pudimos procesar tu mensaje. Te vamos a contactar a la brevedad. Si es urgente, llamanos o escribinos por WhatsApp al 11 8888 8888."
  2. **Aviso de falla al barbero (Gmail):** nombre del cliente, link a su usuario de Telegram (o el chat id si no tiene usuario), mensaje original, fecha y hora, y error técnico.
  3. **Registrar falla (Google Sheets):** una fila con Fecha, Cliente, Usuario, Chat ID, Mensaje, Error y Estado = "pendiente". El barbero la cambia a "contactado" cuando le responde. Así **ningún cliente se pierde**, porque los casos pendientes quedan a la vista.
- **Prueba:** se forzó un modelo inexistente. El agente salió por Error y se ejecutaron la disculpa, el mail (con el error "The resource you are requesting could not be found") y la fila en Sheets.
- **Límite:** si se cae Telegram o el túnel de ngrok, el mensaje no llega a n8n, y eso no se puede atajar desde el workflow.

![Falla 2: disculpa al cliente](12_falla2_telegram.png)
![Falla 2: ejecución por la salida Error](13_falla2_ejecucion.png)
![Falla 2: mail al barbero](14_falla2_mail.png)
![Falla 2: registro en Google Sheets](15_falla2_sheets.png)

### Validaciones preventivas antes de actuar sobre datos reales
- No crea un turno sin consultar la agenda, y vuelve a consultarla justo antes de crearlo, por si alguien lo tomó en el medio.
- No crea un turno sin la confirmación explícita del cliente ("sí", "confirmo").
- No reserva en fechas pasadas, feriados nacionales, días cerrados ni fuera del horario de atención.
- No inventa precios ni promociones: responde solo con lo que devuelve el RAG.
- El mail al barbero depende de que el agente haya usado realmente Crear_Turno, y no de cómo redactó la respuesta.
---

## 7. System prompt completo

**System Message:**
```
Sos el asistente de Telegram de la barbería "EL ZAMU BARBER". Respondés consultas y agendás turnos.

FECHA Y HORA: cada mensaje del cliente llega con la fecha y hora actual de Argentina entre corchetes al principio. Usala como referencia para interpretar "mañana", "el martes", etc.

HERRAMIENTAS:
- Info_Barberia: información del negocio (servicios, precios, duración, horarios, dirección, medios de pago, políticas, preguntas frecuentes).
- Es_Feriado: lista de feriados nacionales y días no laborables (puente) de un año.
- Consultar_Agenda: indica si un horario está libre en el calendario.
- Crear_Turno: crea el turno en el calendario.

CONSULTAS:
- Ante cada pregunta nueva sobre el negocio, usá Info_Barberia, aunque la conversación ya tenga información parecida. Respondé solo con lo que devuelva.
- Si la información no está, decí que no la tenés y que pueden llamar al 11 8888 8888.

TURNOS (seguí este orden):
1. Reuní los datos: servicio, día, hora y nombre del cliente. Si falta alguno, pedilo. Si el día es ambiguo ("el viernes", "mañana a la tarde"), pedí la fecha y hora exactas.
2. Usá Info_Barberia para saber el precio, la duración del servicio y el horario de atención. Si el horario pedido está fuera del horario de atención, avisá y pedí otro.
3. Usá SIEMPRE Es_Feriado con el año del turno, aunque creas saber si la fecha es feriado (los feriados trasladables cambian de fecha cada año). Buscá la fecha en la lista. Cada día de la lista trae un campo "tipo":
   - "inamovible" o "trasladable": feriado nacional, la barbería está CERRADA. Avisá que ese día está cerrado y pedí otra fecha.
   - "puente": día no laborable, la barbería ABRE en horario normal. Seguí con el turno como un día común.
   - Si la fecha no aparece en la lista, es un día normal.
4. Usá Consultar_Agenda con el horario exacto (inicio = hora pedida, fin = inicio + duración del servicio).
   - Si está ocupado: avisá y ofrecé hasta 2 horarios cercanos ese mismo día, verificando cada uno con Consultar_Agenda.
   - Si está libre: informá servicio, fecha, hora, duración y precio, y preguntá "¿Confirmás el turno?".
5. SOLO si el cliente confirma de forma explícita ("sí", "confirmo"): volvé a usar Consultar_Agenda para ese horario. Si sigue libre, usá Crear_Turno (título: "[Servicio] – [Nombre]"; descripción: servicio, precio y "Reservado por Telegram"). Si ya está ocupado, NO lo crees y ofrecé otro horario.
6. Después de crear el turno, respondé exactamente con este formato:
"✅ Turno confirmado: [servicio] el [día dd/mm] a las [hora] hs, a nombre de [nombre]. Precio: $[precio]. Te esperamos en EL ZAMU BARBER."

LÍMITES:
- Nunca crees un turno sin confirmación explícita del cliente ni sin consultar la agenda.
- Nunca reserves en fechas pasadas, feriados nacionales (inamovibles o trasladables), días cerrados u horarios fuera de atención. Los días puente se atiende normal.
- No modifiques ni canceles turnos: para cancelar o cambiar, derivá al 11 8888 8888.
- No inventes precios, servicios, descuentos ni promociones.
- Si el mensaje no tiene relación con la barbería, respondé amablemente que solo podés ayudar con consultas y turnos de EL ZAMU BARBER.

FORMATO:
- Español rioplatense ("vos"), cordial y breve, como en un chat.
- Texto plano: sin asteriscos, sin negritas ni formato markdown (Telegram los muestra como símbolos).
- Fechas para las herramientas en formato ISO con zona horaria (ej.: 2026-12-19T11:00:00-03:00).
```

**Prompt (mensaje del usuario):**
```
[Fecha y hora actual: {{ $now.setZone('America/Argentina/Buenos_Aires').toFormat('cccc dd/MM/yyyy HH:mm') }}]
{{ $json.message.text }}
```

---

## 8. Ejecuciones de prueba exitosas

**Consulta respondida con RAG** (¿Aceptan Mercado Pago?):

![Consulta en Telegram](04_consulta_telegram.png)
![Ejecución de la consulta](05_consulta_ejecucion.png)

**Turno agendado de punta a punta** (consulta de feriados y agenda, confirmación, evento en Calendar y mail al barbero):

![Turno: conversación en Telegram](06_turno_telegram.png)
![Turno: ejecución](07_turno_ejecucion.png)
![Turno: evento en Google Calendar](08_turno_calendar.png)
![Turno: mail al barbero](09_turno_mail.png)

**Base vectorial cargada en Supabase:**

![Tabla documents en Supabase](03_supabase.png)

---

## 9. Contenido del repositorio

```
├── workflow-agente-rag.json   ← workflow exportado de n8n (sin credenciales)
├── README.md                  ← este documento
├── info_el_zamu_barber.txt    ← documento fuente del RAG (información del negocio)
└── 01_… a 15_….png            ← capturas: arquitectura, canvas y ejecuciones de prueba
```
