# Clase 2 · La planilla de pendientes

Martes 22/12/2026.

## Qué vimos

- **Una lista de ítems:** los corchetes `[ ]` abren y cierran una lista; cada par de llaves `{ }` es un ítem. En una planilla, **cada clave es una columna y cada ítem es una fila** (por eso n8n tiene la vista **Table**).
- **La credencial:** el permiso de n8n para entrar a tu Google. Se crea una sola vez, con **Sign in with Google**, y sirve para todos los nodos de Google Sheets. n8n nunca ve tu contraseña.
- **Arrastrar datos a las columnas:** cada columna de la planilla recibe un dato arrastrado desde **INPUT**.
- **Un disparador por hora:** el **Schedule Trigger** arranca el flujo todos los días a la hora que elijas, en la zona horaria del workflow. Corre solo cuando el workflow está **publicado** (**Publish**).
- **Filter frente a IF:** el IF separa en dos caminos; el Filter se queda solo con lo que cumple y descarta el resto.
- **Contar:** el **Summarize** resume muchos ítems en uno; con **Count**, dice cuántos hay.

## El problema

Los pedidos llegan, y después se pierden: Carolina no sabe cuáles ya resolvió y cuáles siguen esperando.

## La planilla (Google Sheets)

Planilla `Solicitudes Estudio Rivas`, hoja `Solicitudes`. En la fila 1, un título por columna:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Fecha | Nombre | Tipo | Detalle | Urgente | Estado |

n8n lee la fila 1 para saber dónde escribir. Cuando Carolina resuelve un pedido, cambia el Estado de `Pendiente` a `Hecho`, a mano.

## Flujo 1: `Solicitudes_Internas_Estudio_Rivas` (el de la Clase 1, con la planilla)

`Nueva solicitud` > **`Registrar solicitud`** > `¿Es urgente?` > `Pedido urgente` o `Pedido normal`

La planilla va **antes** del IF: todo pedido queda anotado, urgente o no. Para meterla en el medio, pasa el mouse sobre la línea que une `Nueva solicitud` con `¿Es urgente?` y haz clic en el **+**. Busca `Google Sheets` > **Append row in sheet**.

**`Registrar solicitud`** (Google Sheets):

| Campo | Valor |
|---|---|
| Credencial | **Create new credential** > **Sign in with Google** > tu cuenta > aceptar. Tiene que aparecer **Account connected** |
| Document | From list > `Solicitudes Estudio Rivas` |
| Sheet | From list > `Solicitudes` |
| Mapping Column Mode | Map Each Column Manually (ya viene así) |

**Values to Send**, columna por columna:

| Columna | Qué recibe | n8n escribe |
|---|---|---|
| Fecha | Arrastra `submittedAt` | `{{ $json.submittedAt }}` |
| Nombre | Arrastra `Nombre` | `{{ $json.Nombre }}` |
| Tipo | Arrastra `Tipo` | `{{ $json.Tipo }}` |
| Detalle | Arrastra `Detalle` | `{{ $json.Detalle }}` |
| Urgente | Arrastra `Urgente` | `{{ $json.Urgente }}` |
| Estado | Escribe `Pendiente` | - |

El IF no cambia: la planilla devuelve las seis columnas que escribió, con `Urgente` adentro.

### Comprobación

Con **Execute workflow**, envía el pedido de Tomás (Insumos, urgente) y el de Valeria (Vacaciones, no urgente), los mismos de la Clase 1:

| Pedido | En la planilla | Sale por | Termina en |
|---|---|---|---|
| Tomás Ferreyra · Insumos · Sí | Fila 2, Estado `Pendiente` | true | `Pedido urgente` |
| Valeria Méndez · Vacaciones · No | Fila 3, Estado `Pendiente` | false | `Pedido normal` |

## Flujo 2: `Pendientes_Estudio_Rivas` (nuevo)

`Cada mañana a las 8` > `Leer solicitudes` > `Solo pendientes` > `Contar pendientes`

| Pregunta | Respuesta | Nodo |
|---|---|---|
| ¿Qué lo inicia? | Una hora: todos los días a las 8 | `Cada mañana a las 8` (**Add first step** > **On a schedule**) |
| ¿Qué datos entran? | Todas las filas de la planilla, un ítem por fila | `Leer solicitudes` (Google Sheets, **Get row(s) in sheet**) |
| ¿Qué hay que decidir? | ¿Está pendiente? Solo esas siguen | `Solo pendientes` (Filter) |
| ¿Qué pasa al final? | Un número: cuántos pendientes hay | `Contar pendientes` (Summarize) |

- **`Cada mañana a las 8`:** Trigger Interval `Days`, Days Between Triggers `1`, **Trigger at Hour** `8am`, Trigger at Minute `0`.
- **La zona horaria:** con **Execute workflow**, la salida del disparador termina con la línea **Timezone**. Si no es la tuya: menú de tres puntos del workflow > **Settings** > **Timezone** > `America/Argentina/Buenos Aires` (en México, `America/Mexico City`) > **Save**.
- **`Leer solicitudes`:** la misma credencial, la misma planilla y la misma hoja. Filters, nada.
- **`Solo pendientes`:** en **value1**, arrastra `Estado` (n8n escribe `{{ $json.Estado }}`). Operador **String** > **is equal to**. En **value2**, `Pendiente`, igual que en la planilla.
- **`Contar pendientes`:** **Aggregation** `Count`. En **Field**, escribe `Nombre` como texto (acá no se arrastra). El resultado se llama `count_Nombre`.
- Para que corra solo cada mañana: **Publish**. Al día siguiente, en **Executions**, aparece la ejecución de las 8.

### Comprobación

| Planilla | Leer solicitudes | Solo pendientes | Contar pendientes |
|---|---|---|---|
| Tomás y Valeria en `Pendiente` | 2 ítems | 2 | `count_Nombre: 2` |
| Valeria en `Hecho` | 2 ítems | 1 (Tomás) | `count_Nombre: 1` |

Cuidado: si en el Filter escribes `Pendientes` (en plural), no pasa nada, `Contar pendientes` no se ejecuta y no aparece ningún error en rojo. Por eso se prueba siempre con un caso que sabes cuánto tiene que dar.

**Desafío extra:** en `Contar pendientes`, **Fields to Split By**: `Tipo`. Ahora sale un ítem por tipo de pedido, con su cantidad.

**Documentación:** [Google Sheets](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/), [credencial de Google](https://docs.n8n.io/integrations/builtin/credentials/google/), [Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/), [Filter](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.filter/), [Summarize](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.summarize/) y [ajustes del workflow (zona horaria)](https://docs.n8n.io/build/manage-workflows/configure-workflow-settings).

## Si algo no funciona

| Lo que ves | Qué revisar |
|---|---|
| Values to Send no muestra columnas | La fila 1 de la hoja tiene que tener los seis títulos. En **Sheet**, elige la hoja otra vez |
| En Document no aparece tu planilla | La credencial es de otra cuenta de Google: créala con la cuenta donde está la planilla |
| Error que habla de columnas al ejecutar | Cambiaste un título de la fila 1 después de configurar el nodo: vuelve a elegir la hoja en **Sheet** |
| `Solo pendientes` deja pasar 0 | **value2**: `Pendiente`, con mayúscula y sin espacios |
| `Contar pendientes` no encuentra el campo | **Field**: `Nombre`, como texto, sin llaves |

## Tu respaldo: Export JSON (dos archivos)

En cada workflow: menú de tres puntos > **Export JSON**. Guarda `Solicitudes_Internas_Estudio_Rivas.json` y `Pendientes_Estudio_Rivas.json` en `Documentos\Estudio Rivas`. Tu cuenta 1 vence el **jueves 31/12**.

El archivo guarda los nodos, no tu planilla ni tu credencial: en la cuenta nueva, abre cada nodo de Google Sheets y vuelve a elegir la credencial, la planilla y la hoja.

## Los respaldos (solo si te perdiste)

| Carpeta | Qué tiene |
|---|---|
| `pasos/paso-1/` | Solicitudes: el flujo de la Clase 1 con `Registrar solicitud` |
| `pasos/paso-2/` | Pendientes: hora, leer, filtrar y contar |
| `final/` | Los dos workflows, con notas en el lienzo |

Para importar:

1. Abre la página del archivo en GitHub, por ejemplo:

   ```text
   https://github.com/leanaraque/n8n-agentes-ia-87543-estudiantes/blob/main/clase-02/final/Pendientes_Estudio_Rivas.json
   ```

2. Botón **Copy raw file**.
3. En n8n, **Overview** > **Create workflow**. Clic en el lienzo vacío y **Ctrl + V**.
4. Ponle el nombre del archivo, sin `.json`.
5. Abre cada nodo de Google Sheets y elige tu credencial, tu planilla y tu hoja. **Ctrl + S**.

## Tarea (unos 10 minutos)

En tu hoja **Mi tarea** (la de la Clase 1, [cuatro-preguntas.md](../clase-01/cuatro-preguntas.md)), agrega dos renglones:

- **Qué queda anotado:** qué columnas tendría la planilla de tu tarea.
- **Qué se revisa a una hora fija:** si hay algo que mirarías todos los días a la misma hora.

Y mañana, después de las 8, entra a **Executions** de `Pendientes_Estudio_Rivas`: tiene que haber una ejecución que nadie hizo a mano.

## Próxima clase

**Martes 29/12, 11:00.** La inteligencia artificial lee el detalle de cada pedido y dice si es de prioridad alta, media o baja.
