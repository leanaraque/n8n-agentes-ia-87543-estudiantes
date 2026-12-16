# Cuatro preguntas para pasar de una tarea a una automatización

Antes de abrir n8n, responde en palabras. Si no puedes responder alguna, todavía no es momento de automatizar.

## 1. ¿Qué lo inicia?
Lo que pasa justo antes de que empiece la tarea. Un formulario que alguien completa, un email que llega, una hora del día.
En n8n es el **disparador** (trigger): siempre el primer nodo.

## 2. ¿Qué datos entran?
La información que necesitas para hacer la tarea. Nombre, fecha, monto, tipo de pedido.

## 3. ¿Qué hay que decidir?
Las preguntas de sí o no que hoy te haces tú. ¿Es urgente? ¿Supera tal monto? ¿Falta algún dato?
En n8n es un **IF**. Cada respuesta tiene su camino, y ninguno queda suelto.

## 4. ¿Qué tiene que pasar al final?
Dónde queda registrado y a quién se le avisa. Una fila en una planilla, un mensaje, un email.

---

## El ejemplo de la Clase 1: los pedidos internos del Estudio Rivas

| Pregunta | Respuesta | En n8n |
|---|---|---|
| ¿Qué lo inicia? | Alguien completa un formulario de solicitud | `Nueva solicitud` (formulario de n8n) |
| ¿Qué datos entran? | Nombre, tipo de pedido, detalle y si es urgente | Los cuatro campos del formulario |
| ¿Qué hay que decidir? | ¿Es urgente? | `¿Es urgente?` (IF) |
| ¿Qué pasa al final? | Por ahora, cada pedido sigue su camino. En la Clase 2, queda anotado en una planilla | `Pedido urgente` y `Pedido normal` |

---

## Mi tarea

Copia esto en un documento y complétalo. Vamos a volver a esta tarea al final de cada clase.

- La tarea que se repite:
- 1. ¿Qué lo inicia?
- 2. ¿Qué datos entran?
- 3. ¿Qué hay que decidir?
- 4. ¿Qué tiene que pasar al final?

