# Automatización y Agentes IA con N8N · Comisión 87543

Repositorio del curso "Automatización y Agentes IA con N8N" de Educación IT. Cada clase se publica acá a medida que avanza el curso, con su guía paso a paso y los workflows de respaldo, por si te perdiste o quieres comparar tu trabajo.

Durante el curso trabajamos con el **Estudio Rivas**, una consultora contable y de gestión. En cada clase partimos de una necesidad concreta del estudio, la pensamos entre todos y construimos el flujo en n8n. Al final de cada clase aplicas lo mismo a una tarea de tu propio trabajo.

## Clases

| Clase | Fecha | Tema | Carpeta |
|---|---|---|---|
| 1 | Jue 17/12 | Los pedidos del estudio: tu primer workflow (formulario de n8n e IF) | [clase-01](clase-01/) |
| 2 | Mar 22/12 | La planilla de pendientes (Google Sheets, Schedule Trigger, Filter y Summarize) | [clase-02](clase-02/) |
| 3 | Mar 29/12 | La IA decide la prioridad (AI Agent con Groq, prompt, temperatura y ficha) | [clase-03](clase-03/) |

Todas las clases son de 11:00 a 13:00 (hora de Buenos Aires). La tabla se completa con cada clase.

## Lo que necesitas

| Qué | Para qué |
|---|---|
| Google Chrome | n8n funciona mejor en Chrome, y es el navegador que usamos en clase |
| Una cuenta de Gmail | Crear tu cuenta de n8n Cloud |

Lo que haga falta para cada clase se avisa antes, con tiempo.

## n8n Cloud: las tres cuentas

Usamos la prueba gratuita de [n8n Cloud](https://n8n.io) ([documentación](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial)). Dura 14 días y, cuando vence, n8n borra el espacio. El curso dura más, así que usamos tres cuentas, con tu mismo Gmail:

| Cuenta | Cuándo la creas | Correo | Vence | Cubre |
|---|---|---|---|---|
| 1 | Jueves 17/12, en clase | `tucorreo+n8n1@gmail.com` | 31/12 | Clases 1 a 3 |
| 2 | Lunes 4/1 | `tucorreo+n8n2@gmail.com` | 18/1 | Clases 4 a 7 |
| 3 | Lunes 18/1 | `tucorreo+n8n3@gmail.com` | 1/2 | Clases 8 y 9 |

Si tu Gmail es `ana.perez@gmail.com`, la cuenta 1 es `ana.perez+n8n1@gmail.com`. Gmail te entrega ese correo en tu misma casilla, pero para n8n es un correo distinto.

### Crear una cuenta

1. Entra a [n8n.io](https://n8n.io) y haz clic en **Get started**.
2. Completa el registro con el correo de la tabla, tu nombre y una contraseña.
3. Si n8n pide un nombre para el espacio de trabajo, escribe `rivas-` y tu nombre (por ejemplo, `rivas-ana`). Si ya existe, agrega tu apellido.
4. Abre el correo de verificación de n8n en tu Gmail y haz clic en el enlace. Si no lo ves, búscalo en Promociones o en Spam.
5. Responde las preguntas de bienvenida y avanza hasta ver **Overview**.

| Si pasa esto | Haz esto |
|---|---|
| No llega el correo de verificación | Busca "n8n" en todas las carpetas de Gmail, también Promociones y Spam |
| n8n dice que el correo ya está en uso | Usa `+n8n1b` antes de la arroba |
| El nombre del espacio no está disponible | Agrega tu apellido: `rivas-ana-perez` |
| La página se ve cortada o no avanza | Abre n8n.io en una ventana de incógnito de Chrome |

### Exporta al final de cada clase

Al final de cada clase descargas tu workflow: en el workflow abierto, menú **...** > **Export JSON**, y lo guardas en `Documentos\Estudio Rivas`. Cuando una cuenta vence, entras a la siguiente y lo vuelves a importar con **...** > **Import** > **From file** ([documentación](https://docs.n8n.io/workflows/export-import/)).

## Cómo importar un workflow de este repositorio

1. Abre el link del archivo `.json` que figura en la guía de la clase.
2. En la página de GitHub, botón **Copy raw file**.
3. En n8n: **Create workflow** > clic en el lienzo vacío > **Ctrl + V**.
4. Ponle al workflow el nombre que indica la guía y guarda con **Ctrl + S**.

Los workflows no traen credenciales: después de importar, abre cada nodo con un triángulo rojo y elige la tuya.
