# Clase 1 · Los pedidos del estudio: tu primer workflow

Jueves 17/12/2026.

## Qué vimos

- **Automatizar** es decirle a la computadora: cuando pase esto, haz aquello.
- **Cuatro preguntas para pensar cualquier automatización, antes de abrir n8n:**
  1. **¿Qué lo inicia?** Un formulario, un email, una hora del día.
  2. **¿Qué datos entran?** Lo que necesitas saber para hacer la tarea.
  3. **¿Qué hay que decidir?** Las preguntas de sí o no que hoy te haces tú.
  4. **¿Qué tiene que pasar al final?** Cada respuesta tiene su camino.
- **Las piezas de un workflow:** el **workflow** es la automatización completa; el **disparador**, el nodo que la pone en marcha; un **nodo**, un paso con una sola tarea; un **ítem**, lo que viaja de un nodo al siguiente (hoy, un pedido).
- **Clave y valor:** cada dato que entra tiene un nombre (la clave) y lo que escribió la persona (el valor). Se ven en las vistas **Table** y **JSON**.
- **Decidir con un IF:** una pregunta de sí o no. El dato no se escribe: se arrastra desde **INPUT**.

El método y la hoja para tu tarea: [cuatro-preguntas.md](cuatro-preguntas.md).

## El problema

Tomás y Valeria le piden cosas a Carolina (tóner, vacaciones, una notebook) por WhatsApp, por mail o en el pasillo. Lo urgente, a veces se entera tarde.

## El flujo: `Solicitudes_Internas_Estudio_Rivas`

| Pregunta | Respuesta | Nodo |
|---|---|---|
| ¿Qué lo inicia? | Alguien completa el formulario de pedido | `Nueva solicitud` (n8n Form, **On form submission**) |
| ¿Qué datos entran? | Nombre, tipo (Insumos, Vacaciones, Equipos), detalle y si es urgente (Sí o No) | Los cuatro campos del formulario |
| ¿Qué hay que decidir? | ¿Es urgente? | `¿Es urgente?` (If) |
| ¿Qué pasa al final? | Cada pedido sigue su camino | `Pedido urgente` (salida true) y `Pedido normal` (salida false), dos nodos No Operation |

**El formulario**, campo por campo (los cuatro con el interruptor **Required Field** activado):

| Label | Element Type | Opciones |
|---|---|---|
| `Nombre` | Text Input | - |
| `Tipo` | Dropdown | `Insumos`, `Vacaciones`, `Equipos` |
| `Detalle` | Textarea | - |
| `Urgente` | Dropdown | `Sí`, `No` |

El **Label** es también el nombre del dato que llega a n8n: por eso, palabras simples.

**El IF:** en **value1**, arrastra `Urgente` desde **INPUT**. n8n escribe `{{ $json.Urgente }}`, que se lee "de lo que llega, el dato Urgente". Operador **String** > **is equal to**. En **value2**, `Sí`, con tilde: tiene que ser igual a la opción del formulario. Con `Si` sin tilde, todos los pedidos salen por false, sin ningún error en rojo.

**Documentación:** [n8n Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/), [If](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/), [No Operation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.noop/), [cómo son los datos en n8n](https://docs.n8n.io/data/data-structure/) y [descargar e importar workflows](https://docs.n8n.io/workflows/export-import/).

### Comprobación

Con **Execute workflow** se abre el formulario de prueba. Envía estos dos pedidos:

| Pedido | Urgente | Sale por | Termina en |
|---|---|---|---|
| Tomás Ferreyra · Insumos · "Se terminó el tóner de la impresora y mañana a primera hora hay que imprimir las declaraciones juradas de tres clientes." | Sí | true | `Pedido urgente` |
| Valeria Méndez · Vacaciones · "Pido vacaciones del 4 al 8 de enero. Dejo respondidas las consultas de esa semana." | No | false | `Pedido normal` |

## Tu respaldo: Export JSON

Al final de cada clase: menú de tres puntos del workflow > **Export JSON**. Guarda el archivo en `Documentos\Estudio Rivas`. Tu cuenta 1 vence el **jueves 31/12**: con este archivo recuperas tu trabajo en la cuenta 2 (**...** > **Import** > **From file**).

## Los respaldos (solo si te perdiste)

El flujo se construye en vivo, paso a paso. Estos archivos son para quien se perdió o faltó:

| Carpeta | Qué tiene |
|---|---|
| `pasos/paso-1/` | El formulario |
| `final/` | + la decisión y los dos caminos, con notas en el lienzo |

Para importar:

1. Abre la página del archivo en GitHub, por ejemplo el final:

   ```text
   https://github.com/leanaraque/n8n-agentes-ia-87543-estudiantes/blob/main/clase-01/final/Solicitudes_Internas_Estudio_Rivas.json
   ```

2. Botón **Copy raw file**.
3. En n8n, **Overview** > **Create workflow**. Clic en el lienzo vacío y **Ctrl + V**.
4. Ponle el nombre `Solicitudes_Internas_Estudio_Rivas` y **Ctrl + S**.

## Tarea (unos 15 minutos)

Escribe tu tarea repetitiva con las cuatro preguntas, en la hoja **Mi tarea** de [cuatro-preguntas.md](cuatro-preguntas.md). La vamos a usar al final de cada clase y la construimos en la última.

## Próxima clase

**Martes 22/12, 11:00.** Todos los pedidos quedan anotados en una planilla de Google, para que Carolina vea los pendientes de un vistazo. Ten a mano tu cuenta de Gmail.
