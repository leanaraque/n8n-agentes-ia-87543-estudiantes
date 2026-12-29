# Clase 3 · La IA decide la prioridad

Martes 29/12/2026.

## Qué vimos

- **Modelo y agente:** un modelo de lenguaje lee texto y responde texto; no sabe nada del estudio, lo que necesita se lo damos. Un agente es un modelo con instrucciones, trabajando dentro de un flujo. En n8n son dos nodos: **AI Agent** (las instrucciones) y, colgado debajo, el modelo (**Groq Chat Model**).
- **Groq:** donde vive el modelo. Tiene un plan gratuito. n8n entra con una **clave** que va en una **credencial**, nunca en un nodo.
- **El prompt en partes:** rol, tarea (con el criterio de cada opción), formato y el dato. Lo que no está en el prompt, la IA no lo sabe.
- **Datos de un nodo anterior:** cada nodo recibe lo del nodo anterior. Los datos de un nodo más atrás se arrastran desde **INPUT** (vista **Schema**), y n8n escribe de qué nodo vienen: `{{ $('Nueva solicitud').item.json.Nombre }}` se lee "del nodo Nueva solicitud, el pedido, el dato Nombre".
- **Temperatura:** cuánto varía la respuesta. Para clasificar, baja: `0.1`.
- **La ficha:** una respuesta con datos que tienen nombre (prioridad y motivo), cada uno a su columna.

## El problema

Casi todos marcan "No urgente", pero si Carolina lee el detalle, hay pedidos que no pueden esperar. Leer cada uno y decidir qué va primero le lleva tiempo.

## Tu clave de Groq

1. Entra a [console.groq.com/keys](https://console.groq.com/keys) e inicia sesión con **Google** y tu Gmail.
2. En **API Keys**, haz clic en **Create API Key**, escribe el nombre `n8n-curso` y confirma.
3. Copia la clave (empieza con `gsk_`) y pégala en un Bloc de notas tuyo. Se muestra **una sola vez**.

La clave es privada, como una contraseña: no va en el chat ni en un documento compartido. Si se filtra, bórrala en Groq y crea otra.

## El flujo: `Solicitudes_Internas_Estudio_Rivas`

`Nueva solicitud` > **`Decidir prioridad`** (con `Groq Chat Model` y `Structured Output Parser` debajo) > `Registrar solicitud` > `¿Es urgente?` > `Pedido urgente` o `Pedido normal`

La IA va **antes** de la planilla, para que la prioridad quede anotada. Una sola llamada a la IA por pedido.

### `Decidir prioridad` (AI Agent)

Para agregarlo: pasa el mouse sobre la línea entre `Nueva solicitud` y `Registrar solicitud`, clic en el **+**, busca `AI Agent`.

| Campo | Valor |
|---|---|
| Source for Prompt (User Message) | `Define below` |
| Prompt (User Message) | El prompt de abajo. La última línea es `Pedido:` y el dato `Detalle` arrastrado desde INPUT |
| Require Specific Output Format | Activado (desde el PASO 2) |

El prompt:

```text
Eres el asistente de Carolina Rivas, socia de un estudio contable.
Tu tarea: leer un pedido interno del estudio y decidir su prioridad.
Alta: no puede esperar a mañana o pone en riesgo un vencimiento.
Media: hay que resolverlo esta semana.
Baja: puede esperar más de una semana.
Responde la prioridad (Alta, Media o Baja) y el motivo, en una frase corta.

Pedido: {{ $json.Detalle }}
```

Antes del break, la línea del formato era: `Responde solo con una palabra: Alta, Media o Baja.`

### `Groq Chat Model` (en el conector Chat Model)

| Campo | Valor |
|---|---|
| Credencial | **Create new credential** > en **API Key**, tu clave > **Save**. Tiene que aparecer **Connection tested successfully** |
| Model | `openai/gpt-oss-20b`. El que viene escrito (`llama3-8b-8192`) ya no existe en Groq |
| Options | **Add Option** > **Sampling Temperature**: `0.1` |

### `Structured Output Parser` (en el conector Output Parser)

Aparece al activar **Require Specific Output Format** en el agente. **Schema Type**: `Generate From JSON Example`. **JSON Example**:

```json
{
  "prioridad": "Media",
  "motivo": "Hay que resolverlo esta semana"
}
```

### `Registrar solicitud`: dos columnas nuevas

En la planilla, **G1**: `Prioridad` y **H1**: `Motivo`. En el nodo, pasa el mouse sobre **Values to Send** > **Refresh Column List**.

Ahora a la planilla le llega la respuesta de la IA (`output`), no el pedido. Por eso los datos del formulario se arrastran **desde `Nueva solicitud`** (en INPUT, más abajo). **Antes de arrastrar, vacía el casillero** (clic adentro, **Ctrl + A**, **Delete**): si sueltas un dato sobre otro, n8n lo agrega al lado.

| Columna | Se arrastra desde | n8n escribe |
|---|---|---|
| Fecha | `Nueva solicitud` > `submittedAt` | `{{ $('Nueva solicitud').item.json.submittedAt }}` |
| Nombre | `Nueva solicitud` > `Nombre` | `{{ $('Nueva solicitud').item.json.Nombre }}` |
| Tipo | `Nueva solicitud` > `Tipo` | `{{ $('Nueva solicitud').item.json.Tipo }}` |
| Detalle | `Nueva solicitud` > `Detalle` | `{{ $('Nueva solicitud').item.json.Detalle }}` |
| Urgente | `Nueva solicitud` > `Urgente` | `{{ $('Nueva solicitud').item.json.Urgente }}` |
| Estado | Se escribe `Pendiente` | - |
| Prioridad | `output` > `prioridad` | `{{ $json.output.prioridad }}` |
| Motivo | `output` > `motivo` | `{{ $json.output.motivo }}` |

El IF no cambia: lee `Urgente` de lo que devuelve la planilla.

### Comprobación

| Pedido | Urgente (lo que marcó) | Prioridad de la IA | Sale por |
|---|---|---|---|
| Tomás Ferreyra · Insumos · "Se terminó el tóner de la impresora y mañana a primera hora hay que imprimir las declaraciones juradas de tres clientes." | Sí | Alta | `Pedido urgente` |
| Valeria Méndez · Vacaciones · "Pido vacaciones del 4 al 8 de enero. Dejo respondidas las consultas de esa semana." | No | Baja | `Pedido normal` |
| Tomás Ferreyra · Equipos · "La notebook no prende desde esta mañana y el viernes vence la declaración mensual de Panadería Don Julio." | No | Alta | `Pedido normal` (el IF mira lo que marcó Tomás) |

El motivo lo escribe la IA con sus palabras: puede cambiar de una vez a otra. Lo que tiene que coincidir es la prioridad.

**Desafíos extra:**
- Que el IF decida con la prioridad de la IA: en `¿Es urgente?`, vacía **value1** y arrastra `Prioridad`; en **value2**, `Alta`. La notebook sale por `Pedido urgente`.
- En `Pendientes_Estudio_Rivas`, en `Contar pendientes`, **Fields to Split By**: `Prioridad`. Un ítem por prioridad, con su cantidad.

**Documentación:** [AI Agent](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/), [Groq Chat Model](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatgroq/), [credencial de Groq](https://docs.n8n.io/integrations/builtin/credentials/groq/), [Structured Output Parser](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.outputparserstructured/), [modelos de Groq](https://console.groq.com/docs/models) y [límites del plan gratuito de Groq](https://console.groq.com/docs/rate-limits).

## Si algo no funciona

| Lo que ves | Qué revisar |
|---|---|
| Error que nombra `llama3-8b-8192` | **Model** en `Groq Chat Model`: elige `openai/gpt-oss-20b` de la lista |
| *Invalid API Key* | La clave se copió incompleta: crea otra en Groq y pégala en la credencial |
| Error *429* | Muchas llamadas seguidas en el plan gratuito: espera un minuto |
| La fila tiene Nombre, Tipo o Detalle vacíos | Esa columna sigue con el dato del martes: vacíala y arrástrala desde `Nueva solicitud` |
| En una celda aparecen dos valores pegados | Se soltó el dato sin vaciar el casillero |
| Una columna nueva queda vacía, sin ningún error | El nodo no la conoce: **Refresh Column List** en el nodo y arrastra su dato |
| Prioridad aparece con llaves o como `[object Object]` | Arrastra `prioridad` de adentro de `output`, no `output` entero |

## La IA, con cuidado

- Puede equivocarse: la decisión final sigue siendo de una persona. Prueba siempre con casos que sabes qué tienen que dar.
- Lo que va en el prompt sale del estudio hacia Groq: nada de contraseñas ni datos sensibles.

## Tu respaldo: Export JSON

En `Solicitudes_Internas_Estudio_Rivas`: menú de tres puntos > **Export JSON**. Guarda el archivo en `Documentos\Estudio Rivas` (reemplaza al del martes). `Pendientes_Estudio_Rivas` no cambió hoy: su archivo del martes sigue sirviendo.

## Lunes 4/1: tu cuenta 2

La cuenta 1 vence el **jueves 31/12** y n8n borra su espacio. El lunes 4/1 (10 minutos):

1. Ten en `Documentos\Estudio Rivas` los dos archivos: `Solicitudes_Internas_Estudio_Rivas.json` (el de hoy) y `Pendientes_Estudio_Rivas.json` (el del martes 22).
2. Crea la cuenta 2 con `tucorreo+n8n2@gmail.com`, con la guía [Crear una cuenta](../README.md#crear-una-cuenta).
3. Para cada archivo: **Overview** > **Create workflow** > menú de tres puntos > **Import** > **From file** > elige el archivo > **Ctrl + S**.
4. Las credenciales no viajan en el archivo. Créalas otra vez:
   - En `Registrar solicitud` y en `Leer solicitudes`: **Create new credential** > **Sign in with Google** (la segunda vez ya aparece en la lista). Elige tu planilla y tu hoja.
   - En `Groq Chat Model`: **Create new credential** > tu clave de Groq. Si no la guardaste, crea otra en Groq.
5. En `Pendientes_Estudio_Rivas`: **Publish**, para que vuelva a contar cada mañana.

Tu planilla no se pierde: vive en tu Google Drive, no en n8n.

## Los respaldos (solo si te perdiste)

| Carpeta | Qué tiene |
|---|---|
| `pasos/paso-1/` | La IA responde una palabra; la planilla suma Prioridad |
| `pasos/paso-2/` | La ficha (prioridad y motivo), temperatura 0.1; la planilla suma Motivo |
| `final/` | El paso 2, con notas en el lienzo |

Para importar:

1. Abre la página del archivo en GitHub, por ejemplo:

   ```text
   https://github.com/leanaraque/n8n-agentes-ia-87543-estudiantes/blob/main/clase-03/final/Solicitudes_Internas_Estudio_Rivas.json
   ```

2. Botón **Copy raw file**.
3. En n8n, **Overview** > **Create workflow**. Clic en el lienzo vacío y **Ctrl + V**.
4. Ponle el nombre `Solicitudes_Internas_Estudio_Rivas`.
5. En `Groq Chat Model`, elige tu credencial de Groq. En `Registrar solicitud`, tu credencial de Google, tu planilla y tu hoja. En la planilla, **G1** `Prioridad` y **H1** `Motivo`. **Ctrl + S**.

## Tarea (unos 10 minutos)

En tu hoja **Mi tarea** ([cuatro-preguntas.md](../clase-01/cuatro-preguntas.md)), agrega un renglón:

- **Qué decidiría la IA:** qué texto lee, qué decide y con qué opciones (pocas y fijas).

Si tienes poco tiempo esta semana, con las opciones alcanza.

## Próxima clase

**Martes 5/1, 11:00**, ya en tu cuenta 2. La IA lee las consultas de los clientes y avisa por Telegram si alguien escribe enojado. Si no tienes Telegram, instálalo en tu celular antes de la clase.
